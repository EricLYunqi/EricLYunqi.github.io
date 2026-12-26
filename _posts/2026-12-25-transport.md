---
layout: post
title: "NOIP2015 D2T3 运输计划 题解"
tags: [algorithm]
---

## 题目描述

在[这里](https://www.luogu.com.cn/problem/P2680)阅读题面，简单来说，给定一棵树，每条边有一个权值。再给定一些简单路径，在可以把树上某一条边的权值置为0的情况下，使得路径的最大值最小。

## 二分答案

“最大值最小”是二分答案的经典信号，因为路径的最大值满足单调性 —— 如果删掉一条边可以让所有路径满足小于等于 $T$，那么对任何比 $T$ 大的值也成立。因此我们确定，二分路径的最大值 $T$（也就是“答案”），每次检查这个答案是否成立，即只删掉一条边是否可以使路径最大值不超过 $T$。

注意到题目给定 $n$ 范围在 $3 \times 10^5$，因此每次检查的复杂度必须控制在 $O(n)$。这里我们想到，可以找出所有比 $T$ 长的路径，然后看看他们有没有共同的边，如果有，我们就需要删除权值最大的一条。这里找到共同的边可以用（边）差分，本质上给树上每条边维护一个计数器，对每条树上简单路径，我们把它所有边的计数器都加一，如果有 $m'$ 条路径，那么最后计数器值为 $m'$ 的边即为所求。边差分一般还是实现为点差分，具体可以看[OI wiki的例图和介绍](https://oi.wiki/basic/prefix-sum/#%E8%BE%B9%E5%B7%AE%E5%88%86)。

我们需要先算出每条路径的长度，枚举的上界是最长的路径。这里最好是用[倍增求LCA](https://oi.wiki/graph/lca/#%E5%80%8D%E5%A2%9E%E7%AE%97%E6%B3%95)的办法，顺路维护路径长度 —— 对于树上的点 $u$，用 `fa[i][u]` 表示 $u$ 的第 $2^i$ 个祖先和到它的距离，因此 $u$ 和 $v$ 路径的长度可以在往上跳求LCA的时候算出来。然后对于一个 $T$，拿到比它大的路径，通过边差分确定有没有共同的边，检查删除它（们）能否满足最大值小于等于 $T$。

但题目到这里还没有完，因为最后一个点**卡常**，因此我们需要考虑几个小优化：

1. 二分答案的下界不一定是0，可以是最长路径减去最长边权。
2. 朴素的树上差分每次都依赖DFS从下往上计算子树和，但是这里可以先预处理出DFS序，然后每次汇总差分时直接使用循环。
3. 开始算每条路径的长度时需要用到LCA，这时把它们存下来避免之后差分时重复计算。

```cpp
// 第二点优化伪代码
for (int i = n - 1; i > 0; --i) {
    x = order[i];     // DFS序
    d[fa[x]] += d[x]; // 贡献给父节点
}
```

## 第二种做法

如果不想被卡常，那么还有一种方法可以考虑。不难发现，被置为0的边一定是最长路径上的。如果有多条路径都为最长，那一定是任意一条上的。因为如果多条最长路径没有一个共同的边，那么置零任意一个都无法改变最后的答案。因此我们随便取一条最长路径枚举它的边就可以了。

记我们选的最长路径为 $L$，对于它的一条边 $e$，我们需要考虑 $L - e$ 的长度以及不包含 $e$ 的最长路径 $L'$ 的长度，这二者取最大值是删除 $e$ 后所有路径长度的最大值。那问题就转化为了，先找 $L$，然后枚举每一个 $e$，求$$\operatorname*{arg\,min}_e \max(L - e, L')$$。

但是$n$ 范围在 $3 \times 10^5$，因此我们必须高效地对每一个 $e$ 维护它的 $L'$。那么这里**逆向思维**就非常重要了，我们可以考虑，对于每一条路径，它会改变哪些 $e$ 维护的 $L'$ 的值。

下图我们假设 $e_1$ 到 $e_8$ 组成 $L$，那么对于任意以 $u, v$为端点的简单路径，他们一定只在一个连续的片段相交（这是显然的）。我们只需要考虑不相交的部分，即下图的prefix和suffix。因此对于 $(u, v)$，我们维护prefix和suffix中的边的 $L'$ 的最长值，这里可以用类似差分的思想来维护，因为端点是固定的。我们用两个数组 $d_1[i]$ 和 $d_2[j]$ 来维护（以 $i$ 为终点）prefix和（以 $j$ 为起点）suffix的$L'$ 长度最大值，对 $(u, v)$，更新:

$$d_1[2] = \max(d_1[2], \text{len}(u, v))$$

$$d_2[5] = \max(d_2[5], \text{len}(u, v))$$

注意，在最后汇总每条边的 $L'$ 时，对于 $d_1$ 数组要从后往前扫，对于 $d_2$则是反过来的。

```
        u           v
        |           |
0---1---2===3===4===5---6---7---8
 e1  e2  e3  e4  e5  e6  e7  e8

|<----->|           |<--------->|
  prefix                suffix
```

这里我们已经解决了维护 $L'$ 的问题，只剩最后一部分，就是怎么快速算出来 $(u, v)$ 和 $L$ 相交的部分。这里我们考虑接下来一种结构，把 $L$ 横过来，然后整棵树以横着的 $L$ 为中心：

```
0---1---2---3---4---5---6---7---8
        |           |       |
        a           c       d
       / \          |
      b   u         v
```

我们对树上每个点维护一个 `pos` 数组，代表 $L$ 上哪个点挂着它，然后我们就可以把相交的路径轻松表示为 `pos[u] ~ pos[v]`。`pos` 数组可以通过 $O(n)$ 的DFS处理，每次以 $L$ 上的一个点为起点出发，不访问其他 $L$ 上的点即可。

那到这里我们已经做完了，这里放上我的代码：
```cpp
#include <iostream>
#include <cstdio>
#include <vector>
#include <climits>
using namespace std;

const int N = 3e5 + 5;
const int logN = 19;
pair<int, int> fa[logN + 1][N];
vector<pair<int, int>> t[N];
bool visited[N], oc[N];
int depth[N], pos[N];
vector<int> mpv, mpe;
int n, m;

struct Path {
    int u, v, w;
};
Path e[N];

void dfs(int root, int fat, int w) {
    visited[root] = true;
    fa[0][root] = make_pair(fat, w);
    depth[root] = depth[fat] + 1;
    for (int i = 1; i <= logN; ++i) {
        fa[i][root].first = fa[i - 1][fa[i - 1][root].first].first;
        fa[i][root].second = fa[i - 1][root].second + fa[i - 1][fa[i - 1][root].first].second;
    }
    for (const auto &p : t[root]) 
        if (!visited[p.first])
            dfs(p.first, root, p.second);
}

int lca(int x, int y, int &len) {
    if (depth[x] < depth[y])
        swap(x, y);
    int diff = depth[x] - depth[y];
    len = 0;
    while (diff) {
        int j = __builtin_ctz(diff);
        len += fa[j][x].second;
        x = fa[j][x].first;
        diff &= diff - 1;
    }
    if (x == y)
        return x;
    for (int i = logN; i >= 0; --i)
        if (fa[i][x].first != fa[i][y].first) {
            len += (fa[i][x].second + fa[i][y].second);
            x = fa[i][x].first, y = fa[i][y].first;
        }
    len += (fa[0][x].second + fa[0][y].second);
    return fa[0][x].first;
}

void dfs2(int root, int v) {
    pos[root] = v;
    oc[root] = true;
    for (const auto &p : t[root])
        if (!oc[p.first])
            dfs2(p.first, v);
}

void solve(int mmax, int mpv_size, int mpe_size) {
    vector<int> d1(mpv_size + 1, INT_MIN), d2(mpv_size + 1, INT_MIN), ampe(mpe_size, 0);
    
    for (int i = 0; i < m; ++i) {
        int pu = pos[e[i].u], pv = pos[e[i].v];
        if (pu > pv)
            swap(pu, pv);
        d1[pu] = max(d1[pu], e[i].w);
        d2[pv] = max(d2[pv], e[i].w);
    }
    
    int ans = INT_MAX;
    for (int i = mpv_size - 2; i >= 0; --i)
        d1[i] = max(d1[i + 1], d1[i]);
    for (int i = 1; i < mpv_size; ++i)
        d2[i] = max(d2[i - 1], d2[i]);
    for (int i = 0; i < mpe_size; ++i) {
        ampe[i] = max(d1[i + 1], d2[i]);
        int cur = max(mmax - mpe[i], ampe[i]);
        ans = min(ans, cur);
    }
    
    printf("%d\n", ans == INT_MAX ? 0 : ans);
}

int main() {
    cin >> n >> m;
    for (int i = 0; i < n - 1; ++i) {
        int a, b, tt;
        cin >> a >> b >> tt;
        t[a].emplace_back(b, tt);
        t[b].emplace_back(a, tt);
    }
    
    dfs(1, 0, 0);
    
    pair<int, int> mp;
    int mmax = INT_MIN, ml;
    for (int i = 0; i < m; ++i) {
        int x, y, len;
        cin >> x >> y;
        int tmp = lca(x, y, len);
        e[i].u = x, e[i].v = y, e[i].w = len;
        if (len > mmax) {
            mmax = len;
            mp = make_pair(x, y);
            ml = tmp;
        }
    }
    
    int l = mp.first, r = mp.second;
    while (l != ml) {
        mpv.emplace_back(l);
        mpe.emplace_back(fa[0][l].second);
        oc[l] = true;
        l = fa[0][l].first;
    }
    mpv.emplace_back(ml);
    oc[ml] = true;
    vector<int> tmpv, tmpe;
    while (r != ml) {
        tmpv.emplace_back(r);
        tmpe.emplace_back(fa[0][r].second);
        oc[r] = true;
        r = fa[0][r].first;
    }
    mpv.insert(mpv.end(), tmpv.rbegin(), tmpv.rend());
    mpe.insert(mpe.end(), tmpe.rbegin(), tmpe.rend());
    
    // for (const auto &v : mpv) cout << v << " ";
    // cout << endl;
    // for (const auto &e : mpe) cout << e << " ";
    // cout << endl;

    int mpv_size = mpv.size(), mpe_size = mpe.size();
    for (int i = 0; i < mpv_size; ++i)
        dfs2(mpv[i], i);
    
    solve(mmax, mpv_size, mpe_size);
    return 0;
}
```

## 总结

这道题目还是很适合练习LCA的，标准做法需要注意卡常，优化的核心思想是**不要在二分答案检查函数中进行任何重复（之前做过的）计算**。而第二种不会被卡常，但是思维量更大，关键在于两点：

1. 在一端固定的情况下，我们也能用类似差分的思想维护区间最大值。
2. 用 `pos` 数组求出相交的路径。