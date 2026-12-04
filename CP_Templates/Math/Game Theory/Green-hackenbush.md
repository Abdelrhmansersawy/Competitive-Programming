# **ICPC Cheat-Sheet — Green Hackenbush**

## **Fusion Principle**

- Vertices belonging to the same cycle can be fused without changing the Grundy number in standard Green Hackenbush.
- Self-loops contribute `1` each through XOR.
- If moves depend on additional vertex states (weights, tokens, colors, costs), verify move-equivalence before applying fusion.

## **Colon Principle (Trees)**

For a rooted tree where a move cuts an edge and removes the disconnected subtree:

```
G(u) = XOR over children v of (G(v) + 1)
G(leaf) = 0
```

```
int dfs(int u, int p){
    int g = 0;
    for(auto v : adj[u])
        if(v != p) g ^= (dfs(v,u) + 1);
    return g;
}
```

## **Vertex-cut → Edge-cut**

Treat removing a vertex as cutting its incoming edge.

```
int dfs(int u, int p){
    int g = 0;
    for(auto v : adj[u])
        if(v != p) g ^= dfs(v,u);
    return g + 1;
}
```

Includes the possibility of removing `u` itself.

## **Weighted Edges**

For `w` parallel edges between two vertices:

```
w == 1       → G(v) + 1
w > 1, odd   → G(v) ^ 1
w > 1, even  → G(v)
```

```
ll get(ll g, ll w){
    if(w == 1) return g + 1;
    return g ^ (w & 1LL);
}

ll dfs(int u, int p){
    ll g = 0;
    for(auto [v,w] : adj[u])
        if(v != p) g ^= get(dfs(v,u),w);
    return g;
}
```

## **Weighted Nodes**

A move decreases a vertex's weight by exactly `1`. When its weight becomes zero, its entire subtree is removed.

Treat `w[v]` as the weight of its incoming edge.

```
ll get(ll g, ll w){
    if(w == 1) return g + 1;
    return g ^ (w & 1LL);
}

ll dfs(int u, int p){
    ll g = 0;
    for(auto v : adj[u])
        if(v != p) g ^= get(dfs(v,u),w[v]);
    return g;
}
```

- Permanent root: `dfs(root,-1)`
- Removable root: `get(dfs(root,-1),w[root])`

## **Weighted Nodes — Rerooting DP (All Roots)**

Calculate the Grundy number for every possible root in \\(O(n)\\).

```
vector<int> adj[N];
ll w[N], dp[N], ans[N];

ll get(ll g, ll w){
    if(w == 1) return g + 1;
    return g ^ (w & 1LL);
}

void dfs(int u, int p){
    dp[u] = 0;
    for(auto v : adj[u]){
        if(v == p) continue;
        dfs(v,u);
        dp[u] ^= get(dp[v],w[v]);
    }
}

void reroot(int u, int p, ll up){
    ans[u] = dp[u] ^ up;
    for(auto v : adj[u]){
        if(v == p) continue;
        ll other = ans[u] ^ get(dp[v],w[v]);
        reroot(v,u,get(other,w[u]));
    }
}
```

```
dfs(1,-1);
reroot(1,-1,0);
```

**Definitions:**

- `dp[u]`: Grundy number of the subtree of `u`.
- `up`: contribution from outside the subtree.
- `ans[u]`: Grundy number of the entire tree rooted at `u`.
- `get(ans[u],w[u])`: answer if the root itself is removable.

**Transition:**

```
ans[u] = dp[u] ^ up
other  = ans[u] ^ get(dp[v], w[v])
up[v]  = get(other, w[u])
```

For weighted edges instead of weighted nodes, use the weight of edge `(u,v)` in both `get()` calls in the rerooting transition.

**Time:** \\(O(n)\\).

**Space:** \\(O(n)\\).

## **Subgraph / Move Set Grundy — S(G)**

For a game with move set `S(G)` and an additional permitted transition from state `t` to `t-1`:

```
F_t(G) = mex({F_{t-1}(G)} ∪ {F_t(g') : g' ∈ S(G)})

F_1(G) = mex({0} ∪ {F_1(g') : g' ∈ S(G)})
```

- `S(G)`: set of reachable subgraphs.
- `F_t(G)`: Grundy number at state `t`.
- `mex(S)`: minimum excluded non-negative integer.

This recurrence assumes the additional transition is a legal move, not simply the passage of a turn.

## **Winner**

```
cout << (grundy ? "Alice" : "Bob") << '\n';
```

**Important:** The weighted parity rule applies to parallel edges or unit-decrement vertex weights, not arbitrary weight reductions or edges representing chains of length `w`.
