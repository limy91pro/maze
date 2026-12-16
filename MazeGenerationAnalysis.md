# 迷宫随机生成方案分析：唯一路径 + 可调复杂度

> 结论先行：**"入口到出口只有一条路径"等价于迷宫通行图是一棵生成树（Spanning Tree）**。任何能生成生成树的算法都满足这条硬约束，剩下的"复杂度"就是在选树形结构与树的形状分布。

---

## 一、为什么"生成树"是唯一性保证

把每个格子看成顶点，格子间可通行边看成无向边。要求：

- 入口到出口连通
- 入口到出口只有一条简单路径

无向图中两点间路径唯一 ⟺ 两点间所有路径边都是**桥**。最省事的做法就是直接生成一棵覆盖所有格子的树（N 个格子、N-1 条通路），此时任意两点间路径必然唯一，且全图无环。

一旦有多余边（拆墙）就会形成环，环上的任意两点就有两条路径。**所以"事后随便拆墙"一定会破坏唯一性**，复杂度只能在生成阶段控制。

---

## 二、经典生成算法横评

| 算法 | 走廊形态 | 死胡同 | 分支 | 视觉复杂度 | 备注 |
|---|---|---|---|---|---|
| 递归回溯 / DFS | 长而蜿蜒 | 中 | 少 | 高 | 最常用，走廊长，易迷路 |
| 随机 Prim | 短而碎 | 多 | 多 | 低 | 分支极多，容易辨认方向 |
| 随机 Kruskal | 团块 + 短走廊 | 中 | 中 | 中 | 实现简单，天然带并查集 |
| Aldous-Broder / Wilson | 杂乱 | 多 | 中 | 高 | 均匀随机生成树（所有树等概率），最"真随机" |
| Eller | 长走廊 | 中 | 少 | 中 | 内存 O(宽度)，适合超大网格 |
| Recursive Division | 房间感强 | 少 | 少 | 低 | 分治切分，划分深度可控 |
| **Growing Tree** | **可插值** | **可插值** | **可插值** | **任意** | **见下文，最适合当"复杂度旋钮"** |

---

## 三、核心推荐：Growing Tree 作为单旋钮控制

Growing Tree 每次从"活跃集合"里挑一个格子继续挖。挑选策略的偏移量就是复杂度旋钮：

```csharp
// m_selectRate ∈ [0, 1]
// 0 → 永远挑最新（DFS，长走廊，高复杂度）
// 1 → 永远随机挑（Prim，短分支，低复杂度）
private void GenerateGrowingTree()
{
    m_active.Clear();
    int start = m_rng.Next(m_cellCount);
    m_visited[start] = true;
    m_active.Add(start);

    while (m_active.Count > 0)
    {
        int index = m_rng.NextDouble() < m_selectRate
            ? m_active.Count - 1
            : m_rng.Next(m_active.Count);

        int cell = m_active[index];
        int neighborCount = CollectUnvisitedNeighbors(cell, m_candidates);
        if (neighborCount == 0)
        {
            m_active.RemoveAt(index);
            continue;
        }

        int next = m_candidates[m_rng.Next(neighborCount)];
        Carve(cell, next);
        m_visited[next] = true;
        m_active.Add(next);
    }
}
```

单一公式即可让复杂度在"低 → 高"间连续变化：

```
selectRate = 1 - complexity     // complexity 越高越偏 DFS 的长走廊
```

---

## 四、把"复杂度"拆成可量化的子维度

单一 `selectRate` 只能调"走廊长度 / 分支密度"。若要更细粒度，建议一个 `complexity ∈ [0,1]` 映射到多个独立旋钮：

| 维度 | 低复杂度做法 | 高复杂度做法 | 实现方式 |
|---|---|---|---|
| 走廊长度 | 短 | 长 | `selectRate` 向 DFS 偏移 |
| 直行偏好 | 倾向转弯 | 倾向直行 | 选邻居时给"上次方向"加权 |
| 死胡同密度 | 少 | 多 | 生成后加权：某些树顶优先保留 |
| 分支因子 | 高（棋盘感） | 低（单链条） | `selectRate` 调向 BFS |
| 路径回旋度 | 接近曼哈顿距离 | 远大于曼哈顿距离 | 校验指标，见下 |
| 网格分辨率 | 小 | 大 | 格子边长 / 行列数 |
| 房间注入 | 多 | 少 | 房间需多入口，会破坏唯一性 → 慎用 |

可量化的验收指标（生成完立刻算，不通过就重生成或降低参数）：

```
pathLength / manhattanDistance   // 回旋度，1.0 最直，越大越绕
deadEndCount / cellCount         // 死胡同占比
branchPointCount / cellCount     // 分支占比
turnCount / pathLength           // 拐弯率
```

---

## 五、进阶空间：支路可以成环

"入口到出口唯一"**不等于"全图无环"**。环只要不在入口-出口路径上，唯一性依然成立。所以高复杂度迷宫可以这样"加料"：

1. 先用生成树得到唯一路径 `P`（入口→出口）。
2. 删掉 `P` 上的所有边，剩余图分裂成若干连通块；每个连通块最多含 `P` 上的一个顶点（树的性质保证）。
3. 只在**同一连通块内部**随机补边，就只会产生支路环，不会造出第二条入口-出口路径。

判定是否安全的简洁写法：对非 `P` 边做并查集，若两端点属于同一连通块就允许补边，否则跳过（可选：排除 `P` 的端点入口/出口，避免入口处绕圈歧义）。这一步能把"视觉信息量"显著拉高，同时严格保住唯一解。

---

## 六、Unity 落地要点（对齐项目规范）

- **墙用位掩码**：`uint[] m_walls`，每格 4 bit（N/E/S/W），零 GC、无 `new bool[,]` 临时数组。
- **活跃集合预分配**：`List<int> m_active` 与 `int[] m_candidates` 在 `Awake` 建好，生成时 `Clear()` 复用，禁止在生成循环里 `new`。
- **种子可复现**：`System.Random m_rng = new(m_seed)`，调试时固定种子，便于复现某个"难度怪"迷宫。
- **算法类型用枚举**：`MazeAlgorithm { GrowingTree, Kruskal, Eller, AldousBroder }` + `switch`，禁止字符串或整数分派。
- **参数走 Inspector**：`[SerializeField][Range(0f, 1f)] private float m_complexity`，配 `[Header]` + 中文 `[Tooltip]`；`m_selectRate` 这类派生值在生成入口处算一次，别每格重算。
- **生成时机**：一次 `Start` 或关卡切换时完成，禁止在 `Update` 里生成或调用 `Resources.Load`。
- **复用池化**：沿用项目现有生成器的池化思路（`TreeVineGenerator` / `TrapGeneratorBase` 的模式），生成结果写进预分配数组，别每关重建 GameObject 树。

---

## 七、工程上建议的最小方案

如果只想要一个可靠可调的实现：

1. 网格尺寸固定（如 `Width × Height`），`int[]` 记录父节点以便后续求路径。
2. 用 Growing Tree + `selectRate = 1 - complexity`。
3. 生成后做一次 BFS 求入口→出口路径 `P`，记录并统计回旋度 / 死胡同占比。
4. 若指标不在期望区间（比如复杂度 0.8 却拿到 0.2 的回旋度），最多重试 3 次取最接近目标的一次；仍不达标就用加权直行偏好做二次微调。
5. 想让画面更"满"，再按第五节方案在支路内部补环。

这样单一 `complexity` 数值就能覆盖从"简单示意"到"高难回廊"的整个区间，且**唯一路径始终由生成树的构造性质保证，不依赖事后检查**。
