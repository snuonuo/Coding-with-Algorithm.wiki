
# 线性DP

## LCS
|||
|---|---|
|[1143. 最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/) <br> [583. 两个字符串的删除操作](https://leetcode.cn/problems/delete-operation-for-two-strings/) <br> [1035. 不相交的线](https://leetcode.cn/problems/uncrossed-lines/)|LCS裸体|
|[1458. 两个子序列的最大点积](https://leetcode.cn/problems/max-dot-product-of-two-subsequences/)|LCS相同的思考方式，选不选nums[i]*nums[j]|
|[712. 两个字符串的最小ASCII删除和](https://leetcode.cn/problems/minimum-ascii-delete-sum-for-two-strings/) <br> [72. 编辑距离](https://leetcode.cn/problems/edit-distance/)|操作字符串：<br> 注意初始化条件：分别把两个字符串删成空 <br> 只在1上进行三种操作使得s1i变成与s2j相等，三种操作分别对应(i,j-1),(i-1,j),(i-1,j-1)|
|[97. 交错字符串](https://leetcode.cn/problems/interleaving-string/)|dp[i][j][k]表示能否用s1[j]和s2[k]组成s3[i]|
|[115. 不同的子序列](https://leetcode.cn/problems/distinct-subsequences/)|t在s子序列中出现的次数。等：dp[i][j]=dp[i+1][j]+dp[i][j], 不等：dp[i][j]=dp[i+1][j]|
|[1092. 最短公共超序列](https://leetcode.cn/problems/shortest-common-supersequence/)|LCS变形，最短公共超序列|



## LIS

|题目||
|---|---|
|[300. 最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/) <br> [2826. 将三个组排序](https://leetcode.cn/problems/sorting-three-groups/) <br> [1964. 找出到每个位置为止最长的有效障碍赛跑路线](https://leetcode.cn/problems/find-the-longest-valid-obstacle-course-at-each-position/)|经典LIS，要会nlogn做法 <br> 求方案数，倒着回去，跟背包找方案数差不多| 
|[1671. 得到山形数组的最少删除次数](https://leetcode.cn/problems/minimum-number-of-removals-to-make-mountain-array/)|经典LIS + 前后缀分解|
|[1277. 统计全为 1 的正方形子矩阵](https://leetcode.cn/problems/count-square-submatrices-with-all-ones/)|与上题一模一样|
|||

## 状态机DP
|||
|---|---|
|[3196. 最大化子数组的总成本](https://leetcode.cn/problems/maximize-total-cost-of-alternating-subarrays/)||
|||
|||

## 划分型DP


|能否划分||
|---|---|
|[2369. 检查数组是否存在有效划分](https://leetcode.cn/problems/check-if-there-is-a-valid-partition-for-the-array/)|数组每一段都必须满足一定的条件，满足条件了就可以作为一段切分出来。|
|[139. 单词拆分](https://leetcode.cn/problems/word-break/)|s是否由wordsDict中的单词组成，如果是就可以转移过来没有成本。如果没有能转移的就说明f[i]=f[i-1]+1|
|||


|划分最优值||
|---|---|
|[132. 分割回文串 II](https://leetcode.cn/problems/palindrome-partitioning-ii/)|将s划分成很多段回文串，使得划分的段数最少。如果能划分就可以成为一段，不能划分就是inf。|
|[2707. 字符串中的额外字符](https://leetcode.cn/problems/extra-characters-in-a-string/)|与单词拆分差不多的转移方式，就是某个位置不要的时候就+1，要不然就从前面合适的 地方转移过来。|
|[2767. 将字符串分割为最少的美丽子字符串](https://leetcode.cn/problems/partition-string-into-minimum-beautiful-substrings/)|跟回文差不多，判断的条件不一样。|
|[91. 解码方法](https://leetcode.cn/problems/decode-ways/)|f[i]表示以i结尾的方案数，判断合法方案合法就可以转移。|
|[639. 解码方法 II](https://leetcode.cn/problems/decode-ways-ii/)|与上题同，就是check合法转移的时候比较麻烦，可以参考提交的函数check的方法。|
|||



## 前缀后缀之间转移
|||
|---|---|
|[2944. 购买水果需要的最少金币数](https://leetcode.cn/problems/minimum-number-of-coins-for-fruits/)|可以状态机：p[i][0]表示不选i最小价格，dp[i][1]表示选i最小价格。转移的时候从[(i+1)//2, i-1]都可以转。<br> 也可以前后缀之间转移： prices[i - 1] += min(prices[i: i * 2 + 1])|
|[2140. 解决智力问题](https://leetcode.cn/problems/solving-questions-with-brainpower/)|j是i能影响到的位置,f[j] = max(f[j], f[i] + point)|
|[983. 最低票价](https://leetcode.cn/problems/minimum-cost-for-tickets/)|dp(i) 来表示从第 i 天开始到一年的结束，我们需要花的钱。dp[i]=min(dp[i+day[j]]+cost[j]), 不需要旅行就直接跳过。|
|[871. 最低加油次数](https://leetcode.cn/problems/minimum-number-of-refueling-stops/)|从第一个站到最后一个站，最少加多少次油，每个站可以加所有油也可以不加油，每走1耗油1. <br> dp[i][j]表示走到第i个站加了j次油最远能走到哪里，dp[i][j]=max(dp[i-1][j](前提是要能走到i dp[i-1][j]>station[i][0]), dp[i-1][j-1]+station[i][1]). 本质上是一个0-1背包问题。|
|[2896. 执行操作使两个字符串相等](https://leetcode.cn/problems/apply-operations-to-make-two-strings-equal/)|将s变成s2的最小代价，1. 将s1[i]和s1[i+1]翻转代价为1；2. 将s1[i]和s1[j]翻转代价为x. <br> 不能贪心，因为会受后面操作的影响。 <br> dfs(i,j,pre_rev)表示第i个位置，前面反转了j次，上一个位置是否翻转。每次可以有三种情况：1. dfs(i-1, j+1, False)+x 2. dfs(i-1,j, True)+1 3. dfs(i-1,j-1,False) . <br> 退出条件是到了最后位置还有剩余操作情况。或者前一个位置反转了并且相等了，这个位置就不用翻转了直接下一个位置。|
|[2167. 移除所有载有违禁货物车厢所需的最少时间](https://leetcode.cn/problems/minimum-time-to-remove-all-cars-containing-illegal-goods/)|从头或者从尾移除代价是1，直接从中间移出代价是2，问移除所有有问题车厢的最小代价是多少？ <br> 前后缀分解，分别求最小代价再合并。<br> dp[i]表示前i个问题车厢移出后的最小代价, dp[i]=min(dp[i-1]+2, i+1) ,没问题就直接跳过。|


|加一个简单的条件判断O(n^2)||
|---|---|
|[2901. 最长相邻不相等子序列 II](https://leetcode.cn/problems/longest-unequal-adjacent-groups-subsequence-ii/)|dp[i]=dp[j]+1, 枚举j，并且判断合法（满足题目中的两个条件）|
|[3144. 分割字符频率相等的最少子字符串](https://leetcode.cn/problems/minimum-substring-partition-of-equal-character-frequency/)|dp[i]=min(dp[j]+1),其中[j+1,i]是平衡字符串，关于平衡字符串怎么判断可以用字符种类len(cnt)*max_cnt==(i-j+1)|



## 特殊子序列

与数值有关而不是像LIS那样与下标有关.

|||
|---|---|
|[2501. 数组中最长的方波](https://leetcode.cn/problems/longest-square-streak-in-an-array/)|dp[ai*ai]=dp[ai]+1|
|[1218. 最长定差子序列](https://leetcode.cn/problems/longest-arithmetic-subsequence-of-given-difference/)|dp[ai+diff]=dp[ai]+1|
|[1027. 最长等差数列](https://leetcode.cn/problems/longest-arithmetic-subsequence/)|dp[ai+diff]=dp[ai]+1, 比上题多一维枚举diff|
|[873. 最长的斐波那契子序列的长度](https://leetcode.cn/problems/length-of-longest-fibonacci-subsequence/)|dp[i,j]表示以(i,j)结尾的fabonacci的 最长长度：dp[i][j]=max(dp[k][i]+1, 3)|
|[446. 等差数列划分 II - 子序列](https://leetcode.cn/problems/arithmetic-slices-ii-subsequence/)|dp[i][d]表示尾项是ai，公差是d的最长等差子序列长度。dp[i][d]=dp[j][d]+1|
|[1048. 最长字符串链](https://leetcode.cn/problems/longest-string-chain/)|找最长字符串链。 <br> f[s] = max(res, f.get(s[:i] + s[i + 1:], 0))+ 1，枚举每一个位置缺失，转移过来。|
|[3098. 求出所有子序列的能量和](https://leetcode.cn/problems/find-the-sum-of-subsequence-powers/)|枚举最小差值d=aj-ai，前面dp找所有长度为m-1的差值大于d的子序列数量，后面dp找所有长度为m-1的差值大于等于d的子序列数量，方案数相乘。考虑的是最小的这个差值贡献了多少个答案。|

## 子矩形
|||
|---|---|
|[3148. 矩阵中的最大得分](https://leetcode.cn/problems/maximum-difference-score-in-a-grid/)|求grid中 右下某个值-左上某个值的最大差值。 <br> 统计左上矩阵的最小值.|
|[221. 最大正方形](https://leetcode.cn/problems/maximal-square/)|dp[l,i,j]表示边长为l,右下角坐标为(i,j)的正方形是否存在 <br> 不用dp，直接前缀和数组判断一遍就好了。|
|[2088. 统计农场中肥沃金字塔的数目](https://leetcode.cn/problems/count-fertile-pyramids-in-a-land/)|问有多少个正/倒三角形。<br> 只需要考虑有多少个正三角，翻转矩阵之后做两遍就好了。 <br> dp[i][j]表示以(i,j)为顶点的正三角. <br> grid[i][j]==1: dp[i][j]=min(dp[i+1][j-1], dp[i+1][j], dp[i+1][j+1])+1, ans+=dp[i][j]-1 <br> grid[i][j]==0, dp[i][j]=0了。其实很简单，但是由于是个异形问题让人一开始摸不着头脑。|


## 多维线性dp
一般地，定义状态dp[i][j]表示前i个/次, 操作了/一共j次。

|轮数||
|---|---|
|[2400. 恰好移动 k 步到达某一位置的方法数目](https://leetcode.cn/problems/number-of-ways-to-reach-a-position-after-exactly-k-steps/)| 从start每次向左或者向右移动1，恰好移动k次到end的方案数。 <br> dp[i]表示移动到位置i的方案数，由于是无限数轴要离散化一下。然后外层枚举i:k，内层遍历第i-1次的位置u能转移的方案。dp[u+1]+=dp[u],dp[u-1]+=dp[u]|
|[1269. 停在原地的方案数](https://leetcode.cn/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/)|本质上和上题一模一样。<br> 虽然数组长度有范围，但是枚举到1e6会超时，同样使用map来存，因为steps<500，map中的数对不会超过500条。 <br> 关于要不要重置ans数组，上一题不能停在原地因此要重置ans为0, 这题可以停在原地不用重置ans，要保留停住不走的结果。|
|[2370. 最长理想子序列](https://leetcode.cn/problems/longest-ideal-subsequence/)|dp[i]表示以i=ord(s[i])-ord('a')结尾的子序列最长是多少. 满足abs(j-ord(s[i])<=k的都可以转移过来。记得复制数组。 注意python复制，浅拷贝，深拷贝的区别。|
|[3122. 使矩阵满足条件的最少操作次数](https://leetcode.cn/problems/minimum-number-of-operations-to-satisfy-conditions/)|将矩阵的每一列变成相同的数，相邻行变成不同数的最小操作次数，改变一个格子称为操作一次。 <br> 枚举n列，第i列只与前一列的状态有关，dp[j]表示前i列变成j的最小操作次数。ans[j]=min(ans[j], dp[k]+x[i][j]) ,k≠j。|
|[576. 出界的路径数](https://leetcode.cn/problems/out-of-boundary-paths/)|在m*n的grid中从起始位置将球移出grid的方案数，最多能移maxMove次。<br> 与前面题一样枚举maxMove，dp[j]表示移动到(j//n, j%n)位置的方案数。 因为是最多枚举maxMove次，遍历i时，超出范围就ans+=dp[j]|



|带条件跳转（不带条件是排列）||
|---|---|
|[403. 青蛙过河](https://leetcode.cn/problems/frog-jump/)|每次跳只能跳到石头上，上次跳了k,这次只能跳k,k-1,k+1，问能不能从第一个石头到最后一个石头。 <br> dfs(i,j)表示现在在哪儿，用了j次跳过来。|
|[1575. 统计所有可行路径](https://leetcode.cn/problems/count-all-possible-routes/)|从start出发有fuel燃料，问能到finish的方案数。 <br> 初始化：dp[finish][i]=1, 答案：dp[start][fuel]|
|[3154. 到达第 K 级台阶的方案数](https://leetcode.cn/problems/find-number-of-ways-to-reach-the-k-th-stair/)|跳台阶：dfs(i,j,k)表示跳到第i阶台阶，目前可用jump为j, 这一次能不能使用-1操作用k表示。 dfs(1,0,1) <br> 对于这种可以重入的问题，dfs返回时可以使用：res=1 if i==n else 0|

|转移时有限制条件||
|---|---|
|[1223. 掷骰子模拟](https://leetcode.cn/problems/dice-roll-simulation/)|dp[j][k]表示连续抛出了j次i的方案数 <br> dp[j][0]=sum(dp[l][...]), j!=l <br> dp[j][k]=dp[l][k-1], j==lmk=1...rollMax[j]|
|[2318. 不同骰子序列的数目](https://leetcode.cn/problems/number-of-distinct-roll-sequences/)|掷n次骰子，相邻数值gcd=1,相等数值距离不小于2.问方案数？  <br> dp[i][j][k]定义为现在面值i,上次面值j,上上次面值k的方案数。这样很难初始化。于是改变状态：f(len, last1, last2)第一维表示长度， dp[0][7][7]=1 7与1-6都互质是满足的条件的起始状态。|

|切割/覆盖||
|---|---|
|[2209. 用地毯覆盖后的最少白色砖块](https://leetcode.cn/problems/minimum-white-tiles-after-covering-with-carpets/)|s使用n个长度相等的地毯覆盖格子，使得露在外面的白色格子最少<br> f[i][j]表示用i个毯子覆盖前j个格子最小的白色未覆盖块个数。 <br> f[i][j]=min(f[i][j-1]+(floor[j]=='1'), f[i-1][j-carpetLen])|
|[1444. 切披萨的方案数](https://leetcode.cn/problems/number-of-ways-of-cutting-a-pizza/)|将n*m的披萨切k刀，每一部分都至少有一个苹果的方案数。<br> dfs(c,i,j)表示切了c刀后，还剩下(j+1到m，k+1到n)的方案数. 每次举切的位置，然后二维前缀和判断一下被切走的区域苹果数是否大于1.|

|逆序对||
|---|---|
|[1420. 生成数组](https://leetcode.cn/problems/build-array-where-you-can-find-the-maximum-exactly-k-comparisons/)|长度为i的花费为s的最大值为j的方案数：f[i][s][j] = f[i - 1][s][j] * j + f[i - 1][s - 1][j0]|
|[629. K 个逆序对数组](https://leetcode.cn/problems/k-inverse-pairs-array/)|定义f[i][j]为考虑使用数值 [1,i]，凑成逆序对数量恰好为j的数组个数。不优化的O(n^2k)复杂度十分好想，但是过不了要优化。加上前缀和优化：f[i][j]=f[i][j-1]+f[i-1][j]-f[i-1][j-i]. 答案是f[n][k]|
|||




| 题目 | 题解 |
|  ----  | ----  |
| [LCR 126. 斐波那契数](https://leetcode.cn/problems/fei-bo-na-qi-shu-lie-lcof/description/) <br>  [1137. 第 N 个泰波那契数](https://leetcode.cn/problems/n-th-tribonacci-number/submissions/476436105/) <br> [45. 跳跃游戏 II](https://leetcode.cn/problems/jump-game-ii/) <br> [LCP 07. 传递信息](https://leetcode-cn.com/problems/chuan-di-xin-xi/) | 1. 简单的记忆化搜索 <br> 2. 矩阵快速幂 <br> 3.线性DP经典模板  [两种算法的题解](https://leetcode.cn/problems/fei-bo-na-qi-shu-lie-lcof/solutions/2494390/ji-yi-hua-sou-suo-ju-zhen-kuai-su-mi-by-no6aj/) |
| [97. 交错字符串](https://leetcode.cn/problems/interleaving-string/description/) <br> [1143. 最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/) <br> [1035. 不相交的线](https://leetcode.cn/problems/uncrossed-lines/) <br> [583. 两个字符串的删除操作](https://leetcode.cn/problems/delete-operation-for-two-strings/)| 记忆化搜索，经典的在两个字符串上DP | [代码](https://leetcode.cn/problems/interleaving-string/solutions/2495857/dpji-yi-hua-sou-suo-by-shen-nuo-you-o8rg/) |
|[剑指 Offer II 003. 前 n 个数字二进制中 1 的个数](https://leetcode.cn/problems/w3tCBm/) | | 
|[剑指 Offer 42. 连续子数组的最大和](https://leetcode-cn.com/problems/lian-xu-zi-shu-zu-de-zui-da-he-lcof/) <br> [467. 环绕字符串中唯一的子字符串](https://leetcode.cn/problems/unique-substrings-in-wraparound-string/) |经典统计子串问题：不是按照下标的顺序的逻辑组织DP状态，按照结尾字母是什么 | 
|[799. 香槟塔](https://leetcode.cn/problems/champagne-tower/) | | 
|[808. 分汤](https://leetcode.cn/problems/soup-servings/) | 有意思的概率DP，从上到下和从下到上两种思考方式| 
|[688. 骑士在棋盘上的概率](https://leetcode.cn/problems/knight-probability-in-chessboard/description/) <br> [576. 出界的路径数](https://leetcode.cn/problems/out-of-boundary-paths/)|经典的记忆化搜索/有步数限制的棋盘上DP | 
|[650. 只有两个键的键盘](https://leetcode.cn/problems/2-keys-keyboard/) |使用因数进行状态转移的经典DP | 
|[91. 解码方法](https://leetcode.cn/problems/decode-ways/)| 分情况进行转移->转移方程不止一种按条件选择| 
| [1218. 最长定差子序列](https://leetcode.cn/problems/longest-arithmetic-subsequence-of-given-difference/) <br> [873. 最长的斐波那契子序列的长度](https://leetcode.cn/problems/length-of-longest-fibonacci-subsequence/) <br> [446. 等差数列划分 II - 子序列](https://leetcode.cn/problems/arithmetic-slices-ii-subsequence/)| DP+哈希记录状态 <br><br><br>DP+每个位置记录一个公差哈希表|
|[1668. 最大重复子字符串](https://leetcode.cn/problems/maximum-repeating-substring/)| 经典的转移方程，字符串上的DP+字符串哈希优化|
|[673. 最长递增子序列的个数](https://leetcode.cn/problems/number-of-longest-increasing-subsequence/) <br> [646. 最长数对链](https://leetcode.cn/problems/maximum-length-of-pair-chain/) <br><br> [368. 最大整除子集](https://leetcode.cn/problems/largest-divisible-subset/) <br> [334. 递增的三元子序列](https://leetcode.cn/problems/increasing-triplet-subsequence/) <br> [354. 俄罗斯套娃信封问题](https://leetcode.cn/problems/russian-doll-envelopes/)|LIS+重置计数 <br> 二维LIS + 为什么对是因为按a排序[a, b]计算f[a]的时候，所有的f[x]其中[x,b]中b<a都已经算好了满足无后效性 <br> LIS变形题 <br> O(nlogn)的做法或者固定长度的LIS使用O(n)的做法 <br> 二维LIS|
|[139. 单词拆分](https://leetcode.cn/problems/word-break/)|与字符串算法相结合（哈希表，tire树）|
|[940. 不同的子序列 II](https://leetcode.cn/problems/distinct-subsequences-ii/)|序列DP，处理重复的子序列问题，可以使用f[s]表示以s结尾的串|



# 背包DP

求方案数的时候，特别注意初始化条件和循环枚举的次数和范围，非常注意细节，不重不漏。

## **0-1背包**

dp[i][j] 表示使用了前i个物品，占用了j体积的最大价值：dp[i][j]=max(dp[i-1][j],dp[i-1][j-v[i]]+w[i])

由于，状态转移只会依赖i-1中的两个状态（dp[i-1][j]和dp[i-1][j-v[i]]），因此可以考虑优化掉一维，由于第二维使用的是j和 j-v[i],于是考虑倒着枚举体积：

dp[j] 表示使用了体积j所获得的最大价值：dp[j]=max(dp[j], dp[j-v[i]]+w[i]).

|||
|--|--|
|[2915. 和为目标值的最长子序列的长度](https://leetcode.cn/problems/length-of-the-longest-subsequence-that-sums-to-target/)<br>|和为target的子序列最大**长度**？注意初始化条件，要求恰好等于就要把dp初始化成负值，dp[0]=0;要是不超过就把dp初始化成全为0就好了。|
|[2787. 将一个数字表示成幂的和的方案数](https://leetcode.cn/problems/ways-to-express-an-integer-as-sum-of-powers/)|自己构造物品序列，求**方案数**|
|[1774. 最接近目标价格的甜点成本](https://leetcode.cn/problems/closest-dessert-cost/)|必须只能加一种原料，可以加多种辅料(0ok)但是每种辅料最多不超过两份。问最接近target价格的方案价格。原料作为初始化数组，辅料*1和辅料*2分别作为两种物品的0-1背包。|

|自己构造容量||
|--|--|
|[LCR 101. 分割等和子集](https://leetcode.cn/problems/NUPfPr/)|01背包变形: 能不能选择一些物品使得总和为target'(sum/2),**布尔值**背包|
|[494. 目标和](https://leetcode.cn/problems/target-sum/)| X-Y=target,X+Y=s => X=(target+s)/2，求**方案数**|
|[1049. 最后一块石头的重量 II](https://leetcode.cn/problems/last-stone-weight-ii/)|转换成目标和一样的题，X-Y=?,让?最小，即?=s-2Y|

|二维约束||
|--|--|
|[474. 一和零](https://leetcode.cn/problems/ones-and-zeroes/)|求0不超过m,1不超过n的子集最大**个数**，选或者不选，不选贡献0，之前那个长度问题，和为特定值，见到不合法状态不能直接转移；这个题见到不合法状态可以直接转移|

|bitset优化bool 0-1背包||
|--|--|
|[3181. 执行操作可获得的最大总奖励 II](https://leetcode.cn/problems/maximum-total-reward-using-operations-ii/)|写出0-1背包之后使用bitset优化|

## **完全背包**

dp[i][j]=max(dp[i-1][j],dp[i][j-v[i]]+w[i])

依赖于dp[i]于是要正向枚举，确保dp[i]已经被更新过了。

形式上，我们只需要将 01 背包问题的「一维空间优化」解法中的「容量维度」遍历方向从「从大到小 改为 从小到大」就可以解决完全背包问题。

但本质是因为两者进行状态转移时依赖了不同的格子：

01 背包依赖的是「上一行正上方的格子」和「上一行左边的格子」。

完全背包依赖的是「上一行正上方的格子」和「本行左边的格子」。

|||
|--|--|
|[279. 完全平方数](https://leetcode.cn/problems/perfect-squares/) <br> [LCR 103. 零钱兑换](https://leetcode.cn/problems/gaM7Ch/) <br> [518. 零钱兑换 II](https://leetcode.cn/problems/coin-change-ii/)|非常直接的完全背包 <br> 非常直接的完全背包统计最小值 <br> 非常直接的完全背包统计方案|
|[1449. 数位成本和为目标值的最大数字](https://leetcode.cn/problems/form-largest-integer-with-digits-that-add-up-to-target/)|完全背包，但是要注意dp枚举是有顺序的，而答案数字的排列是无顺序的，要贪心的从大到小枚举，很多背包在做之前都要排序.|



## **多重背包**

每个物品有多个，朴素的写法是在0-1背包的基础上加一维，枚举每种物品的数量。无论是二维的写法还是优化成一维前两维的枚举顺序都与0-1背包一致。

```
class Solution {
    public int maxValue(int N, int C, int[] s, int[] v, int[] w) {
        int[] dp = new int[C + 1];
        for (int i = 0; i < N; i++) {
            for (int j = C; j >= v[i]; j--) {
                for (int k = 0; k <= s[i] && j >= k * v[i]; k++) {
                    dp[j] = Math.max(dp[j], dp[j - k * v[i]] + k * w[i]);
                }
            }
        }
        return dp[C];
    }
}
```

注意循环顺序。

|||
|---|---|
|[2585. 获得分数的方法数](https://leetcode.cn/problems/number-of-ways-to-earn-points/)|方案数的时候枚举每个物品的个数从1开始要不然会重复相加|

多重背包的优化 - 二进制优化：

使用log(num[i])个数来代替第i个物品可能的被选择数量。

```
class Solution {
    public int maxValue(int N, int C, int[] s, int[] v, int[] w) {
        // 扁平化
        List<Integer> worth = new ArrayList<>();
        List<Integer> volume = new ArrayList<>();

        // 我们希望每件物品都进行扁平化，所以首先遍历所有的物品
        for (int i = 0; i < N; i++) {
            // 获取每件物品的出现次数
            int val = s[i];
            // 进行扁平化：如果一件物品规定的使用次数为 7 次，我们将其扁平化为三件物品：1*重量&1*价值、2*重量&2*价值、4*重量&4*价值
            // 三件物品都不选对应了我们使用该物品 0 次的情况、只选择第一件扁平物品对应使用该物品 1 次的情况、只选择第二件扁平物品对应使用该物品 2 次的情况，只选择第一件和第二件扁平物品对应了使用该物品 3 次的情况 ... 
            for (int k = 1; k <= val; k *= 2) { 
                val -= k;
                worth.add(w[i] * k);
                volume.add(v[i] * k);
            }
            if (val > 0) {
                worth.add(w[i] * val);
                volume.add(v[i] * val);
            }
        }

        // 0-1 背包问题解决方案
        int[] dp = new int[C + 1];
        for (int i = 0; i < worth.size(); i++) {
            for (int j = C; j >= volume.get(i); j--) {
                dp[j] = Math.max(dp[j], dp[j - volume.get(i)] + worth.get(i));
            }
        }
        return dp[C];
    }
}
```


多重背包的优化 - 单调队列优化：

状态f[i]只能由f[i-k*v[i]]转移过来，即f[i]只由模体积v[i]同余的比她更小的状态转移过来。

于是内层循环（固定余数的前提下），使用单调队列来记录状态，以达到O(1)时间进行状态转移。

```
class Solution {
    public int maxValue(int N, int C, int[] s, int[] v, int[] w) {
        int[] dp = new int[C + 1];
        int[] g = new int[C + 1]; // 辅助队列，记录的是上一次的结果
        int[] q = new int[C + 1]; // 主队列，记录的是本次的结果

        // 枚举物品
        for (int i = 0; i < N; i++) {
            int vi = v[i];
            int wi = w[i];
            int si = s[i];

            // 将上次算的结果存入辅助数组中
            g = dp.clone();

            // 枚举余数
            for (int j = 0; j < vi; j++) {
                // 初始化队列，head 和 tail 分别指向队列头部和尾部
                int head = 0, tail = -1;
                // 枚举同一余数情况下，有多少种方案。
                // 例如余数为 1 的情况下有：1、vi + 1、2 * vi + 1、3 * vi + 1 ...
                for (int k = j; k <= C; k+=vi) {
                    dp[k] = g[k];
                    // 将不在窗口范围内的值弹出
                    if (head <= tail && q[head] < k - si * vi) head++;
                    // 如果队列中存在元素，直接使用队头来更新
                    if (head <= tail) dp[k] = Math.max(dp[k], g[q[head]] + (k - q[head]) / vi * wi);
                    // 当前值比对尾值更优，队尾元素没有存在必要，队尾出队
                    while (head <= tail && g[q[tail]] - (q[tail] - j) / vi * wi <= g[k] - (k - j) / vi * wi) tail--;
                    // 将新下标入队 
                    q[++tail] = k;
                }
            }
        }
        return dp[C];
    }
}
```




## **混合背包**

混合背包其实就是综合了「01 背包」、「完全背包」和「多重背包」三种传统背包问题。

我们知道在一维空间优化方式中「01 背包」将当前容量 j 按照“从大到小”进行遍历，而「完全背包」则是将当前容量 j 按照“从小到大”进行遍历。

同时「多重背包」可以通过「二进制优化」彻底转移成「01 背包」。

所以我们只需要根据第 i 个物品是「01 背包」物品还是「完全背包」物品，选择不同的遍历顺序即可。


```
class Solution {
    public int maxValue(int N, int C, int[] w, int[] v, int[] s) {
        // 构造出物品的「价值」和「体积」列表
        List<Integer> worth = new ArrayList<>();
        List<Integer> volume = new ArrayList<>();
        for (int i = 0; i < N; i++) {
            int type = s[i];
            
            // 多重背包：应用「二进制优化」转换为 0-1 背包问题
            if (type > 0) { 
                for (int k = 1; k <= type; k *= 2) {
                    type -= k;
                    worth.add(w[i] * k);
                    volume.add(v[i] * k);
                }
                if (type > 0) {
                    worth.add(w[i] * type);
                    volume.add(v[i] * type);
                }
                
            // 01 背包：直接添加
            } else if (type == -1) {
                worth.add(w[i]);
                volume.add(v[i]);
                
            // 完全背包：对 worth 做翻转进行标记
            } else {
                worth.add(-w[i]);
                volume.add(v[i]);
            }
        }
        
        // 使用「一维空间优化」方式求解三种背包问题
        int[] dp = new int[C + 1];
        for (int i = 0; i < worth.size(); i++) {
            int wor = worth.get(i);
            int vol = volume.get(i);
            
            // 完全背包：容量「从小到大」进行遍历
            if (wor < 0) { 
                for (int j = vol; j <= C; j++) {
                    // 同时记得将 worth 重新翻转为正整数
                    dp[j] = Math.max(dp[j], dp[j - vol] - wor); 
                }
                
            // 01 背包：包括「原本的 01 背包」和「经过二进制优化的完全背包」
            // 容量「从大到小」进行遍历
            } else { 
                for (int j = C; j >= vol; j--) {
                    dp[j] = Math.max(dp[j], dp[j - vol] + wor);
                }
            }
        }
        return dp[C];
    }
}

```




## **分组背包**

物品分成若干个组，每组中物品只能选一个（组内互斥）：

```
for (int i = 1; i <= N; i++) {
            int[] vi = v[i - 1];
            int[] wi = w[i - 1];
            int si = S[i - 1];
            for (int j = 1; j <= C; j++) {
                dp[i][j] = dp[i - 1][j];
                for (int k = 0; k < si; k++) {
                    if (j >= vi[k]) {
                        dp[i][j] = Math.max(dp[i][j], dp[i - 1][j - vi[k]] + wi[k]);
                    }
                }
            }
        }
```

优化后与0-1背包写法一致：

```
for (int i = 1; i <= N; i++) {
            int[] vi = v[i - 1];
            int[] wi = w[i - 1];
            int si = S[i - 1];
            for (int j = C; j >= 0; j--) {
                for (int k = 0; k < si; k++) {
                    if (j >= vi[k]) {
                        dp[j] = Math.max(dp[j], dp[j - vi[k]] + wi[k]);
                    }
                }
            }
        }
```
|||
|---|---|
|[1155. 掷骰子等于目标和的方法数](https://leetcode.cn/problems/number-of-dice-rolls-with-target-sum/)| 分组背包裸题，注意优化了以后统计方案的时候dp[j]=0，第一次要从i-1个组更新过来，如果不置零，就会累加在前面的组内。|


## **多维背包**

|||
|---|---|
|[474. 一和零](https://leetcode.cn/problems/ones-and-zeroes/)||
|[879. 盈利计划](https://leetcode.cn/problems/profitable-schemes/)||


## **树上背包**

树形背包又称为「树上背包」或是「有依赖的背包」，其是「树形 DP」与「分组背包」的结合。
物品之间的依赖关系形成了一棵树。

|||
|---|---|
|洛谷 P1064 [NOIP2006 提高组] 金明的预算方案|普通写法+二进制枚举写法|
|||




# 区间DP

注意区间DP的写法：

1. 一种是枚举区间长度l，然后枚举左端点i：这种写法仅适用于连续的一段值的统计；

2. 对于子序列问题（不连续的一段[i,j]），使用倒序枚举左端点i，从i开始正序枚举右端点j的方式写。

| 题目 | 题解 | 
|---|---|
| [678. 有效的括号字符串](https://leetcode.cn/problems/valid-parenthesis-string/description/) | 关于括号匹配的问题，有O(n)的写法，不是区间DP经典问题但是一个经典的括号匹配问题 | 
| [516. 最长回文子序列](https://leetcode.cn/problems/longest-palindromic-subsequence/) <br> [1312. 让字符串成为回文串的最少插入次数](https://leetcode.cn/problems/minimum-insertion-steps-to-make-a-string-palindrome/)| 回文子序列:区间DP子序列的经典写法 <br> len(s)-最长回文子序列的长度 |
| [96. 不同的二叉搜索树](https://leetcode.cn/problems/unique-binary-search-trees/) | 区间DP: 卡特兰数 |
| [877. 石子游戏](https://leetcode.cn/problems/stone-game/) | 区间DP+博弈论|
| [375. 猜数字大小 II](https://leetcode.cn/problems/guess-number-higher-or-lower-ii/description/) | 区间DP+minmax二分|
| [1039. 多边形三角剖分的最低得分](https://leetcode.cn/problems/minimum-score-triangulation-of-polygon/) <br> [312. 戳气球](https://leetcode.cn/problems/burst-balloons/) <br> [1547. 切棍子的最小成本](https://leetcode.cn/problems/minimum-cost-to-cut-a-stick/) <br> [1000. 合并石头的最低成本](https://leetcode.cn/problems/minimum-cost-to-merge-stones/)| 模板题 <br> <br> f[l][r]=max(f[l][k-1]+f[k+1][r]+nums[k]*nums[l-1]*nums[r+1]) <br> <br> f[i][j] = min(f[i][j], f[i][k - 1] + f[k + 1][j])+cuts[j + 1] - cuts[i - 1]; <br> <br> 跟切棍子一样的状态转移方程，但是要隔k个枚举而不是挨着枚举。|


# 状压DP
| 题目 | 题解 |
|---|---|
|[526. 优美的排列](https://leetcode.cn/problems/beautiful-arrangement/)|简单的状压DP（更像是二进制记录状态的DFS），用二进制位来代表选过的数字|
|[691. 贴纸拼词](https://leetcode.cn/problems/stickers-to-spell-word/)|经典又有意思的状压DP|
|[847. 访问所有节点的最短路径](https://leetcode.cn/problems/shortest-path-visiting-all-nodes/) <br> [943. 最短超级串](https://leetcode.cn/problems/find-the-shortest-superstring/)|旅行商问题变形-访问到所有点 <br> 旅行商问题变形-接单词并处理最后的母串|
|[1879. 两个数组最小的异或值之和](https://leetcode.cn/problems/minimum-xor-sum-of-two-arrays/)|两个数组上的状压 DP经典的状态使用|
|[1994. 好子集的数目](https://leetcode.cn/problems/the-number-of-good-subsets/)| 数值范围内进行DP，分解子集|
|[2305. 公平分发饼干](https://leetcode.cn/problems/fair-distribution-of-cookies/)|经典的状压DP枚举子集的思路，注意枚举state子集的写法|



# 状态机DP
| 题目 | 题解 | 
|---|---|
|[198. 打家劫舍](https://leetcode.cn/problems/house-robber/) <br> [213. 打家劫舍 II](https://leetcode.cn/problems/house-robber-ii/) <br> [740. 删除并获得点数](https://leetcode.cn/problems/delete-and-earn/) <br> [978. 最长湍流子数组](https://leetcode-cn.com/problems/longest-turbulent-subarray/) | 经典选子序列问题：每个位置选或不选 <br> <br>打家劫舍变形题目 <br> 每个位置分情况的打家劫舍（状态方程怎么选取决于与上一个元素的大小比较）| 
|[LCR 091. 粉刷房子](https://leetcode.cn/problems/JEj789/)|经典题|
|[926. 将字符串翻转到单调递增](https://leetcode.cn/problems/flip-string-to-monotone-increasing/)| f(i, 0)表示将这一位改为0，f(i,1)表示将这位改为1，然后再转移，经典的状态机思考模型|
|[552. 学生出勤记录 II](https://leetcode.cn/problems/student-attendance-record-ii/)|dp[长度，A 的数量，结尾连续 L 的数量]|
|[790. 多米诺和托米诺平铺](https://leetcode.cn/problems/domino-and-tromino-tiling/)|在序列的基础上每个位置有特殊的状态，他可以由前面的序列状态转移过来|
|[801. 使序列递增的最小交换次数](https://leetcode.cn/problems/minimum-swaps-to-make-sequences-increasing/)|在两个数组上状态机dp, 考虑好限制条件就好了|

# 数位DP
| 题目 | 题解 | 
|---|---|
|[1012. 至少有 1 位重复的数字](https://leetcode.cn/problems/numbers-with-repeated-digits/)||
|[902. 最大为 N 的数字组合](https://leetcode.cn/problems/numbers-at-most-n-given-digit-set/) | 
|[233. 数字 1 的个数](https://leetcode.cn/problems/number-of-digit-one/) <br> [面试题 17.06. 2出现的次数](https://leetcode.cn/problems/number-of-2s-in-range-lcci/)||
|[600. 不含连续1的非负整数](https://leetcode.cn/problems/non-negative-integers-without-consecutive-ones/)||
|[788. 旋转数字](https://leetcode.cn/problems/rotated-digits/)||

# 树形DP
| 题目 | 题解 | 
|---|---|
|[124. 二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/) <br> [2246. 相邻字符不同的最长路径](https://leetcode.cn/problems/longest-path-with-different-adjacent-characters/)|当前节点作为最高的点统计答案,然后选其中一条链向上传递 | 
|[310. 最小高度树](https://leetcode.cn/problems/minimum-height-trees/) | | 
|[834. 树中距离之和](https://leetcode.cn/problems/sum-of-distances-in-tree/)| 经典换根DP:从父亲的答案和子树的数量计算转移过来，要首先dfs预处理子树数量|


# 博弈论DP
| 题目 | 题解 | 
|  ----  | ----  | 
| [464. 我能赢吗](https://leetcode.cn/problems/can-i-win/description/) <br> [913. 猫和老鼠](https://leetcode.cn/problems/cat-and-mouse/description/)<br>[1728. 猫和老鼠 II](https://leetcode.cn/problems/cat-and-mouse-ii/description/) | 1.记忆化搜索 2.博弈论  [题解](https://leetcode.cn/problems/can-i-win/solutions/2497390/ji-yi-hua-sou-suo-dpbo-yi-lun-by-shen-nu-8uxt/) <br> [官方题解](https://leetcode.cn/problems/cat-and-mouse/solutions/1190205/mao-he-lao-shu-by-leetcode-solution-444x/)->朴素的写法已经超时了，要用toposort后面再回来写,猫和老II也是用拓扑排序实现的后面再写| 
