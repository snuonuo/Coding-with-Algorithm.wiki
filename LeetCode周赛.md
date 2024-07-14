Welcome to the LeetCode wiki!

## [第 406 场周赛](https://leetcode.cn/contest/weekly-contest-406/)

第四题：[100367. 切蛋糕的最小总开销 II](https://leetcode.cn/problems/minimum-cost-for-cutting-cake-ii/)

第三题是一个小数据范围，随便记忆化搜索或者dp都可以搞定：dfs(l,r,u,d)表示枚举一个小方块上下左右边界最小的切割代价。

第四题考虑一个O(2^max(m,n))的dp做法：dfs(i,j,ph,pv)表示使用了h[i]和v[j]的最小切割代价，每次枚举使用横切还是竖切，每次竖切之后后面的横切都要多使用一次，同样每次使用横切之后后面的竖切都要多使用一次（中间砍断了，h[i]在左右两边都要再使用一次）。当时比赛的时候就先到这里了，是超时的。
其实可以直接贪心，每次只用考虑最大的那一刀（无论是横着的还是竖着的），这样就变成了O(n+m)的双指针做法，可以轻松通过。

```
class Solution:
    def minimumCost(self, m: int, n: int, horizontalCut: List[int], verticalCut: List[int]) -> int:
        horizontalCut.sort(reverse=True)
        verticalCut.sort(reverse=True)
        ans = i = j = 0
        while i < m - 1 or j < n - 1:
            if j == n - 1 or i < m - 1 and horizontalCut[i] > verticalCut[j]:
                ans += horizontalCut[i] * (j + 1)  # 横切
                i += 1
            else:
                ans += verticalCut[j] * (i + 1)  # 竖切
                j += 1
        return ans



```

## [第 405 场周赛](https://leetcode.cn/contest/weekly-contest-405/)

第四题：[3213. 最小代价构造字符串](https://leetcode.cn/problems/construct-string-with-minimum-cost/)

给定target字符串，给定words和costs。组成target的最小cost.

一个最朴素的做法是使用dp. target[i-len(words[j]):i]==word[j]: dp[i]=min(dp[i-len(words[j]))+cost[j])， 枚举每个Word并且字符串比较复杂度过高，考虑优化。

方法一：使用字符串hash进行优化：省掉了字符串对比的时间。并且按照长度将字符串哈希值进行分类，枚举转移的时候可以直接写。

```

class Solution:
    def minimumCost(self, target: str, words: List[str], costs: List[int]) -> int:
        n = len(target)
        # 多项式字符串哈希（方便计算子串哈希值）
        # 哈希函数 hash(s) = s[0] * BASE^(n-1) + s[1] * BASE^(n-2) + ... + s[n-2] * BASE + s[n-1]
        MOD = 1_070_777_777
        BASE = randint(8 * 10 ** 8, 9 * 10 ** 8)  # 随机 BASE，防止 hack
        pow_base = [1] + [0] * n  # pow_base[i] = BASE^i
        pre_hash = [0] * (n + 1)  # 前缀哈希值 pre_hash[i] = hash(s[:i])
        for i, b in enumerate(target):
            pow_base[i + 1] = pow_base[i] * BASE % MOD
            pre_hash[i + 1] = (pre_hash[i] * BASE + ord(b)) % MOD  # 秦九韶算法计算多项式哈希

        # 每个 words[i] 的哈希值 -> 最小成本
        min_cost = defaultdict(lambda: inf)
        for w, c in zip(words, costs):
            h = 0
            for b in w:
                h = (h * BASE + ord(b)) % MOD
            min_cost[h] = min(min_cost[h], c)

        # 有 O(√L) 个不同的长度
        sorted_lens = sorted(set(map(len, words)))

        f = [0] + [inf] * n
        for i in range(1, n + 1):
            for sz in sorted_lens:
                if sz > i:
                    break
                # 计算子串 target[i-sz:i] 的哈希值（计算方法类似前缀和）
                sub_hash = (pre_hash[i] - pre_hash[i - sz] * pow_base[sz]) % MOD
                # 手写 min，避免超时
                res = f[i - sz] + min_cost[sub_hash]
                if res < f[i]:
                    f[i] = res
        return -1 if f[n] == inf else f[n]

```



## [第 134 场双周赛](https://leetcode.cn/contest/biweekly-contest-134/)


##  [第 404 场周赛](https://leetcode.cn/contest/weekly-contest-404/)

第三题：[100358. 找出有效子序列的最大长度 II](https://leetcode.cn/problems/find-the-maximum-length-of-valid-subsequence-ii/)

多种做法的dp
1. 线性dp（特殊子序列）：dp[i][j]表示最后一个数是j，前一个数是j的最长子序列长度，由于只与前一项相关(i+j)%k决定了这个子序列的每一项，只能从dp[j][i]转移过来：dp[i][j]=dp[j][i]+1. <br> 比赛的时候没有想清楚取模之后的值是什么情况，于是就用dp[i][j]表示尾项是i模数是j的最长子序列长度：预处理处理了所有能转移到dp[i][j]的状态。

2. 其他的dp定义方式也是可以解决的。

注意：(a+b)%k==c -> a%k+b%k==c -> 因此可以将nums中每一个数全部%k之后进行dp。

第四题：[100318. 合并两棵树后的最小直径](https://leetcode.cn/contest/weekly-contest-404/problems/find-minimum-diameter-after-merging-two-trees/)

给两棵树，现在要将两颗树用一条边连起来，求连起来之后的最小直径是多少？

每一个颗树分别树dp求直径。连起来之后的最小值有几种情况：

1. 有一棵树直径很大，另一棵树连过来之后，总的 直径还是原来那个

2. 合并之后的直径分成三部分：第一棵树的直径的一半 + 第二颗树直径的一半 + 中间的连边1 （为什么是直径的一半呢？可以使用反证法）

答案是（d1>d2）：(d1+1)//2+max(d1//2,(d2+1)//2+1)

## [第 403 场周赛](https://leetcode.cn/contest/weekly-contest-403/)

第三题：[100337. 最大化子数组的总成本](https://leetcode.cn/problems/maximize-total-cost-of-alternating-subarrays/)

cost(l, r) = nums[l] - nums[l + 1] + ... + nums[r] * (−1)r − l，
将数组分成若干部分，每一部分cost按照上述公式计算，问最大cost和是多少？

状态机DP：

dp[i][0]表示第i个数在奇数位置(+)的最大cost;

dp[i][1]表示第i个数在偶数位置(-)的最大cost.

dp[i][0]=max(dp[i-1][0], dp[i-1][1])+nums[i];

dp[i][1]=dp[i-1][0]-nums[i].


第四题：[3197. 包含所有 1 的最小矩形面积 II](https://leetcode.cn/problems/find-the-minimum-area-to-cover-all-ones-ii/)

0-1矩形，用恰好三个矩形把所有的1覆盖掉，求这样三个矩形的最小面积和。

![image](https://github.com/snuonuo/Coding-with-Algorithm/assets/59784931/7ae006a7-a102-4ffa-b329-8b279c7138df)

如图所示6种情况，分别枚举两个分割线，然后在3个区域内分别找最小的矩形就好了。

大模拟题。

## [第 133 场双周赛](https://leetcode.cn/contest/biweekly-contest-133/)

第四题：[100333. 统计逆序对的数目](https://leetcode.cn/problems/count-the-number-of-inversions/)

一个多维线性DP，之前没有做过的类型，有点困难。0-(n-1)的排列，满足(endi,cnti)：前缀[0,endi]有cnti个逆序对。求所有可能的排列方案数。

dp[i][j]表示，使用前i个数组成j个逆序对的方案数；

如果i-1下标没有限制：dp[i][j]=sum(dp[i-1][j-k])； 

如果i-1下标有限制：dp[i][j]=dp[i-1][r]

## [第 402 场周赛](https://leetcode.cn/contest/weekly-contest-402/)

第一题，第二题：[3185. 构成整天的下标对数目 II](https://leetcode.cn/problems/count-pairs-that-form-a-complete-day-ii/)

一个进阶版的两数之和，同模数分组分到一个哈希值上。Python可以直接写成(-i)%24.

```
ans+=hs[(24-i%24)%24]
hs[i%24]+=1
```

第三题：[3186. 施咒的最大总伤害](https://leetcode.cn/problems/maximum-total-damage-with-spell-casting/)

给定一些伤害操作a，使用了伤害ai之后就不能使用ai-1,ai-2,ai+1,ai+2，问最后能打出的最大伤害值是多少？

两种写法都是经典DP。

#### 方法一
使用set离散化之后可以当成一个打家劫舍来做，但是这种做法有局限性，如果ai+k和ai-k这样的范围就没法写了。

#### 方法二
考虑使用二分/双指针优化的dp，排序，去重之后，dp[i]表示前i个攻击的最大值，转移的时候二分小于等于a[i]-2的位置转移过来。

贴一个双指针版本：

```
def maximumTotalDamage(self, power: List[int]) -> int:
        hs=defaultdict(int)
        for x in power:
            hs[x]+=x
        power=list(hs.items())
        n = len(power)
        dp = [0] * (n+1)
        # print(power)
        power.sort()
        j=0
        for i in range(n):
            while power[j][0]<power[i][0]-2:
                j+=1
            dp[i+1] = max(dp[i], power[i][1] + dp[j])

        return dp[-1]

```



第四题：[3187. 数组中的峰值](https://leetcode.cn/problems/peaks-in-array/)

给一个长度为n的数组，给定q个操作[xi,yi,zi]：xi=1询问[yi,zi]之间的峰值个数（不包括子区间两端点）；xi=2将a[yi]修改为zi。

使用树状数组解决单点修改，区间查询的问题，顺便附上一个LeetCode树状数组的模板。

```
def countOfPeaks(self, a: List[int], queries: List[List[int]]) -> List[int]:
        n = len(a)
        ft = FenwickTree(n)

        # 预处理峰值元素个数
        for i in range(1, n-1):
            if a[i] > a[i-1] and a[i] > a[i+1]:
                ft.update(i, 1)

        # 处理查询
        results = []
        for x, y, z in queries:
            if x == 2:
                # 重置之前的值
                for j in range(max(1, y-1), min(y+1, n-2)+1):
                    if a[j]>a[j-1] and a[j]>a[j+1]:
                        ft.update(j,-1)
                a[y]=z
                # 更新新的值
                for j in range(max(1, y-1), min(y+1, n-2)+1):
                    if a[j]>a[j-1] and a[j]>a[j+1]:
                        ft.update(j,1)
            else:
                # 查询区间内的峰值元素个数
                if z-y<2: results.append(0)
                else:
                    results.append(ft.query(z-1) - ft.query(y))

        return results

```


树状数组LeetCode专用模板：

```
class FenwickTree:
    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n+1)

    def update(self, i, val):
        while i <= self.n:
            self.tree[i] += val
            i += i & -i

    def query(self, i):
        res = 0
        while i > 0:
            res += self.tree[i]
            i -= i & -i
        return res
```




## [第 132 场双周赛](https://leetcode.cn/contest/biweekly-contest-132/)

第一题：[3174. 清除数字](https://leetcode.cn/problems/clear-digits/)

将数字字符前面第一个字符删掉，输出剩余字符串？
怎么写都能过，我写的一个随便的模拟，更方便的做法是栈。

```
class Solution:
    def clearDigits(self, s: str) -> str:

        st=[]
        for c in s:
            if c.isdigit():
                st.pop()
            else:
                st.append(c)
        return "".join(st)
```



第二题：[3175. 找到连续赢 K 场比赛的第一位玩家](https://leetcode.cn/problems/find-the-first-player-to-win-k-games-in-a-row/)

从第一个人开始，与后面的人进行比较，大的继续往后比，小的排到整个序列的末尾；输出第一个连赢k场的人的下标。

方法：模拟，练习写代码了。如果轮过一圈了，说明最后的赢家一定是整个序列的最大值了。没有轮一圈的时候就用打擂台的方式进行模拟。

```
class Solution:
    def findWinningPlayer(self, skills: List[int], k: int) -> int:

        l=-1
        max_ix=0
        for i,x in enumerate(skills):
            if skills[max_ix]<x:
                max_ix=i
                l=0
            l+=1
            if l==k: break
        return max_ix
```


第三题：[3176. 求出最长好子序列 I](https://leetcode.cn/problems/find-the-maximum-length-of-a-good-subsequence-i/)

找出一个最长的子序列满足，相邻元素不相等的对数不超过K.

经典dp，类似LIS，但是要多一个状态记录有多少个相邻元素不相等。

dfs(i,j)表示前i个元素中，相邻元素不超过j的子序列最大值。

退出条件想清楚：i==0时，不超过k对不相等是满足的，返回1而不是0.

```
class Solution:
    def maximumLength(self, nums: List[int], k: int) -> int:
        n=len(nums)
        @cache
        def dfs(i,j):
            if j<0: return 0
            if i==0: return 1
                # if j==0 or j==1: return 1
                # else: return 0
            x=0
            print(i,j)
            for p in range(0, i):
                if nums[i]==nums[p]:
                    x=max(x, dfs(p,j)+1)
                else:
                    x=max(x, dfs(p,j-1)+1)
            return x
        
        return max([dfs(i, k) for i in range(n)])
```


第四题：[3177. 求出最长好子序列 II](https://leetcode.cn/problems/find-the-maximum-length-of-a-good-subsequence-ii/)

数据加强版，要优化掉一维循环，可以记录mx[j]表示

```
class Solution:
    def maximumLength(self, nums: List[int], k: int) -> int:
        fs = {}
        mx = [0] * (k + 2)
        for x in nums:
            if x not in fs:
                fs[x] = [0] * (k + 1)
            f = fs[x]
            for j in range(k, -1, -1):
                f[j] = max(f[j], mx[j]) + 1
                mx[j + 1] = max(mx[j + 1], f[j])
        return mx[-1]

```




## [第 401 场周赛](https://leetcode.cn/contest/weekly-contest-401/)

**第一题：**[3178. 找出 K 秒后拿着球的孩子](https://leetcode.cn/problems/find-the-child-who-has-the-ball-after-k-seconds/)
n个小孩传球，传到末尾往前传，问第k秒传到了谁的手里？

方法一：模拟

```
class Solution:
    def numberOfChild(self, n: int, k: int) -> int:
        ans=0
        d=1
        for i in range(k):
            if d==1:
                ans=ans+1
                if ans==n:
                    ans=n-2
                    d=-1
            else:
                ans=ans-1
                if ans==-1:
                    ans=1
                    d=1
        return ans
```

方法二：数学

```
class Solution:
    def numberOfChild(self, n: int, k: int) -> int:
        a,b=divmod(k,n-1)
        return b if a%2==0 else n-1-b 
```


**第二题：**[3179. K 秒后第 N 个元素的值](https://leetcode.cn/problems/find-the-n-th-value-after-k-seconds/)

n个数，求k次前缀和，输出最后一个数是多少？

方法一：直接模拟

方法二：数学

斜着看就是一个杨辉三角可以用组合数解决；
观察可知要得到的值是第k+n-1行的第n-1个值，是C(k+n-1, n-1)=C(k+n-1, k);

```
class Solution:
    def valueAfterKSeconds(self, n: int, k: int) -> int:
        return comb(n + k - 1, k) % 1_000_000_007
```



**第三题：**[3180. 执行操作可获得的最大总奖励 I](https://leetcode.cn/problems/maximum-total-reward-using-operations-i/)

n个数，每次那一个加到总和val中，下次拿的数不能比目前的总和少，问最多能拿多少总和？

方法一：0-1背包

```

class Solution:
    def maxTotalReward(self, rewardValues: List[int]) -> int:
        n=len(rewardValues)
        val=2*max(rewardValues)-1
        rewardValues.sort()
        dp=[False]*(val+1)
        dp[0]=True
        ans=0
        for i in range(n):
            for j in range(val,-1,-1):
                if j<2*rewardValues[i] and j-rewardValues[i]>=0:
                    dp[j]=dp[j] | dp[j-rewardValues[i]]
                if dp[j]==True:
                    ans=max(ans, j)
        return ans

```


方法二：记忆化搜索

```
class Solution:
    def maxTotalReward(self, rewardValues: List[int]) -> int:
        n=len(rewardValues)
        ans=0
        path=defaultdict(int)
        @cache
        def dfs(res:int):
            is_fi=True
            for i in range(n):
                val=rewardValues[i]
                if val>res and path[i]==0:
                    is_fi=False
                    path[i]=1
                    dfs(res+val)
                    path[i]=0
            if is_fi: 
                nonlocal ans
                ans=max(ans, res)
            
        dfs(0)
        return ans

```




**第四题：**[3181. 执行操作可获得的最大总奖励 II](https://leetcode.cn/problems/maximum-total-reward-using-operations-ii/)

是第三题的数据加强版，因为是bool值背包，可以使用biset来优化。

```
for v in rewardsvalues:
    dp[i]=dp[i]|dp[i-v]

```

将dp数组看成一个二进制大数，所有符合要求的状态：一个是不选v就是f本身，第二个就是低v位表示和小于v的状态，现在把这低v位左移v位表示移到i-v的对齐的位置。
dp = dp | (dp&((1<<v) - 1))<<v



## [第 377 场周赛](https://leetcode.cn/contest/weekly-contest-377/)

第二题：要注意最大值取模 ≠ 取模的最大值，平时统计的是方案数取模或者都是“加减乘”这样就可以一路取模得到最终答案；但是这题是求最值，这样中间判断最值的时候不能取模，要等最后再算面积。

第四题：[100158. 转换字符串的最小成本 II](https://leetcode.cn/problems/minimum-cost-to-convert-string-ii/) DP+Trie+Foyd，多写几遍。



## [第 375 场周赛](https://leetcode.cn/contest/weekly-contest-375/)

第二题：python pow(a,b,m)可以直接实现快速幂；

第三题：uuper_bound，或者写双指针都可以写，多写几遍很经典，要手速快；滑动窗口，多写写，经典又容易写错

第四题：区间合并+简单组合数学（或者不思考找规律）划分。


## [第 374 场周赛](https://leetcode.cn/contest/weekly-contest-374/)

[第二题](https://leetcode.cn/problems/minimum-number-of-coins-to-be-added/description/)：归纳法，很经典的题目，拼凑连续的区间[灵神的题解](https://leetcode.cn/problems/minimum-number-of-coins-to-be-added/solutions/2551707/yong-gui-na-fa-si-kao-pythonjavacgo-by-e-8etj/)

[第三题](https://leetcode.cn/problems/count-complete-substrings/description/)：滑动窗口，多写写，经典又容易写错

[第四题](https://leetcode.cn/problems/count-the-number-of-infection-sequences/description/)：纯数学题，组合数学+公式计算组合数+逆元

## [第 373 场周赛](https://leetcode.cn/contest/weekly-contest-373/)

[第三题](https://leetcode.cn/problems/make-lexicographically-smallest-array-by-swapping-elements/)：分组排序+思维

[第二题，第四题](https://leetcode.cn/problems/count-beautiful-substrings-ii/)：哈希表记录同余状态+分解质因数处理平方同余


## [第 371 场周赛](https://leetcode.cn/contest/weekly-contest-371/)

第三题：思维题：求最小操作数

[第四题：Tire或者字符串hash](https://leetcode.cn/problems/maximum-strong-pair-xor-ii/description/)


## [第 370 场周赛](https://leetcode.cn/contest/weekly-contest-370/)

第三题：树DP， f[i]=max(values[i], sum(son)) 

[第四题：数据结构优化DP，树状数组优化DP](https://leetcode.cn/problems/maximum-balanced-subsequence-sum/description/)


## [第 369 场周赛](https://leetcode.cn/contest/weekly-contest-369/)

[第三题：有限制条件的序列DP选或不选的问题](https://leetcode.cn/problems/minimum-increment-operations-to-make-array-beautiful/)

[第四题：树形DP](https://leetcode.cn/problems/maximum-points-after-collecting-coins-from-all-nodes/)


## [第 367 场周赛](https://leetcode.cn/contest/weekly-contest-367/)

[2905. 找出满足差值条件的下标 II](https://leetcode.cn/problems/find-indices-with-index-and-value-difference-ii/)
：双指针维护最大最小值

[2906. 构造乘积矩阵](https://leetcode.cn/problems/construct-product-matrix/)：前后缀分解


