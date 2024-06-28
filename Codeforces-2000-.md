## 图

|二分图染色|题解|
|---|---|
|[D. Mike and Fish](https://codeforces.com/contest/547/problem/D)|给n个点，给每个点染色，使得每一行和每一列黑白色数量差不超过一。 <br> 每一行每一列点两两配对连边，然后染色就好了。|

## 思维
|||
|---|---|
|[1978E - Computing Machine](https://codeforces.com/contest/1978/problem/E)||


## 数据结构

|单调栈/队列||
|---|---|
|[1237D - Balanced Playlist](https://codeforces.com/problemset/problem/1237/D)|听歌听到a[i]*2小于之前听过的最好听的歌就停止，问从每一个位置开始听歌，最多能听多少首歌，无限循环输出-1. <br> 双指针+单调队列联合做这道题。2024年6月13茶|

|并查集||
|---|---|
|[1851G - Vlad and the Mountains](https://codeforces.com/problemset/problem/1851/G)|有一个无向图，每个点i有高度h[i]，现在有q个询问（a,b,e）表示从a能不能到e，从i走到相邻点j需要>=h[j]-h[i]的能量才行，初始能量是e. <br> 考虑离线操作，然后使用并查集维护联通，如果目前的询问a和b联通了就表示可以，否则不可以。<br> 那么如何维护联通，由条件可知a和b联通，得至少有一条路径上的所有点j满足h[j]<=e+h[a]，于是按照e+h[a]排序，按照h[j]排序，然后使用双指针枚举如果h[j]<=h[a]+e了|
|||
|||


## 前后缀、差分
|||
|---|---|
|[Maximize the Largest Component (Hard Version)](https://codeforces.com/problemset/problem/1985/H2)|给一个grid，只有.和#，现在要选择一行和一列将他们全部变成#，求最大#联通块的大小。 <br> 求每一个位置可以贡献size的范围：dfs统计出每一块的大小，最大x，最小x，最大y，最小y，并且向两边扩展一层（因为，上下左右 一层变成#之后一定可以跟这个快连起来）。每一行可以贡献的个数为R[i]，每一列可以贡献的个数为C[i]，但是有重复的rc[i][j]表示要减掉的同时在行上贡献和在列上贡献的。每一行和每一列.的个数为freeR[i]和freeC[i]。统计这些数组时要用到一维差分数组和二维差分数组。最后统计：ans=max(ans,R[i]+C[j]-rc[i][j]+freeR[i]+freeC[j]-(g[i][j]=='.'))。|