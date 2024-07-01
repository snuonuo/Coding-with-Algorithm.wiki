## 构造思维贪心
|题目|思路|
|--|--|
|[C. Add, Divide and Floor](https://codeforces.com/problemset/problem/1901/C)|将所有数通过floor(a_i+x)/2变成相同的数最小操作数，贪心地每次的x设为现在数组的min值，直到最大值和最小值相等|
|[B. Milena and Admirer](https://codeforces.com/problemset/problem/1898/B)|将每个数变为ai-x与x，使得原序列不递减的最小操作数。 <br> 这里贪心的从后往前枚举，将前面这个数划分为小于等于后一个数：要将一个数x以不断除二的方式拆分成k个数，需要操作k-1次。 <br> k为多少呢？ai=v1+v2+...+vk<=lst+lst+..+lst=k*lst,则k=ceil(ai/lst)，重要技巧上取整的写法ceil(ai/k)=(ai+k-1)/k <br> 那么lst又会更新成多少呢？将ai分成了k份，每一份为ai/k下取整 <br> 有关数字怎么拆分的是重要技巧|
|[C. Card Game](https://codeforces.com/problemset/problem/1882/C)| [tutorial](https://codeforces.com/blog/entry/120792)|
|[C. Swap Adjacent Elements](https://codeforces.com/problemset/problem/920/C)|a是1-n的一个排列，s是一个0-1序列，如果s[i]=1表示a[i]可以与a[i+1]交换，问能不能使得变成有序序列. <br>  **分组排序**重要技巧，0会将整个数组分成若干部分，每一部分之内分组排序，最后判断一遍a[i]==i就好了|
|[C. Valera and Elections](https://codeforces.com/problemset/problem/369/C)| 前期1600比现在的1400简单多了，一棵树有好边和坏边，可以选一些点操作使得他到1的路径上所有边变成好边，问n-1条边全为好边的最小操作次数。 <br> 以1为根，每个节点的所有儿子互相不能覆盖，儿子可以被自己的儿子覆盖，因此DFS统计即可，没有被覆盖的儿子要选中，备覆盖了就不用管了直接把他子树的值加过来即可。|
|[B. Binary Palindromes](https://codeforces.com/contest/1251/problem/B)|将n个0-1字符串通过任意的两两字符交换，最多能得到多少个回文串 <br> 构造+分类讨论，首先奇数长度的字符串自身交换可以达到回文；<br> 剩下偶数长度的，如果1的个数是偶数，则他们可以通过交换达到回文； <br> 否则，偶数长度，奇数个1奇数个0单独放一个串里，其他人构成回文。|
|[C. Watering an Array](https://codeforces.com/problemset/problem/1917/C)|每天从两种操作中选一种操作，一共操作d天（d<1e9），问最多能得多少分？ 操作一：在第i天，将前bi个数加一；操作二：将a清零，分数+=a中ai==i的个数。 <br> 由于d很大，可以想到有规律可循，然后可以想到，当a数组为[0000..]之后，经过操作每次分数只能+1，于是贪心的操作是：一半用于+1，一半用于清零统计答案。于是现在问题变成枚举a何时第一次清零，由于d很大，显然不能枚举到d天，由于一次清零操作最多为答案贡献n（n个位置），于是当枚举天数超过2n时就不划算了，因为2n天全部浪费掉了没有贡献任何答案，但是如果按照一开始的清零策略也能贡献2n/2=n的答案。于是只用枚举到min(d,2n)就好了.|
|[E2. Unforgivable Curse (hard version)](https://codeforces.com/problemset/problem/1800/E2)| 可以交换s[i]与s[i+k]和s[i+k+1]，问能不能通过交换使得s==t。<br> 通过观察可以知道有很多位置是连通的可以互相交换，每一个联通块只要满足与t中的字母数量相等就ok。现在找联通块：s[0] -> s[k+1] -> s[1] 即 s[i] -> s[i+k+1] -> s[i+1] 于是"中转站" i+k+1<n就可以实现0->i连通；再从n考虑 s[n-1] -> s[n-1-k-1] -> s[n-2], 即 s[i] -> s[i-k-1] -> s[i-1] 于是"中转站" i-k-1<n就可以实现n-1->i连通；剩下的位置不能交换（左右都超出范围[0,n)）。|
|[D. Bracket Coloring](https://codeforces.com/contest/1837/problem/D)|将一个括号序列分成最少的子序列，使得每一个子序列都是一个合法括号序列（从左读合法或者从右读合法） <br> 很容易想到所有从左读合法的序列可以组成一个大的序列，所有从右读合法的序列可以组成一个大的序列，因此最多有2个；<br> 现在就是要确定哪些括号属于哪些序列，可以使用数形结合的思路，前缀和为正数就放到左序列里，前缀和为负数就放到右序列里，如果最后有多余的（最后一个位置不为0）就说明不合法输出-1.|
|[C - Minimum Notation](https://codeforces.com/contest/1730/problem/C)| 给定一个由0-9组成的字符串，现在可以操作任意次：将任意字符c删掉，将min(c+1,9)插入任意位置，求字典序最小的结果。 \br 挡在更小的值之前就要+1移到后面，从后往前遍历，遇到比后面的最小值更大就要操作+1，最后排序就好了|
|[1198B - Welfare State](https://codeforces.com/problemset/problem/1198/B)|长为n的数组a, q个操作: 1 x y 表示将a[x]变成y.2 x 表示将所有小于x的数变成x。输出最终的a[i] <\br> 最终答案就是max(1操作在a[i]上的最后一个值， 在这个最后操作之后的操作2的最大值)，因此每次遇到1操作就直接改a[i]，并且要记录操作的时间T[i]；最后统计一下操作2的后缀最大值，去的时候取suffix[T[i]]就可以取到操作2的值了|
|[845C - Two TVs](https://codeforces.com/problemset/problem/845/C)|问能否将n个闭区间分成两组互不相交的集合？ 先按照左端点排序，后面再挨着判断是否能加入集合1，不能则判断是否能加入集合2，这两个集合由于排序之后是有序的，因此状态只取决于最后一个闭区间的右端点，所以不存在什么策略，就是简单的遍历一遍看每个闭区间合不合法就结束了。|
|[1978D - Elections](https://codeforces.com/contest/1978/problem/D)|n个候选人，每个人有ai个粉丝给他投票，另外有c个人会投给票最少的人，候选人弃权之后他的粉丝数会加到c上。现在要求让每个人赢至少指定多少个候选人弃权。 <br> 1. 如果一个人本来 就能赢，答案是指定0人弃权。 2. 如果一个人一开始不能赢，至少要将所有比他小的候选人弃权，这样他的值才能增加（c只会加给最小值）。 3. 如果还不能赢，就让最大值弃权加过来c上，这样一定能赢了（最大值加过来了，最大值本来就比其他剩下的所有值都大）。将数组排序之后，答案是: 0->i-1->i.|
|[1759E - The Humanoid](https://codeforces.com/problemset/problem/1759/E)|给定n，h和数组a。初始时sum=h，每次可以选择将ai<sum的值删掉，然后sum+=ai/2. sum可以有两次机会*2和一次机会*3. 问最多能删掉多少个数？ <br> 一开始写了一个最朴素的贪心：排序之后，不能删了就*2，*3，*4，*6，*12这几种可能从小到大试。但是这样贪心是错的，倍乘的顺序也很重要。因此直接枚举倍乘的顺序(2,2,3),(2,3,2),(3,2,2)这三种情况然后再贪心，得到最值就好了。<br> 注意代码的写法。|


|全排列构造||
|---|---|
|[1978C - Manhattan Permutations](https://codeforces.com/contest/1978/problem/C)|求一个n的全排列，使得\sum(abs(pi-i))=k。<br> 1. k是奇数不可能 2. k大于[n,n-1,...,1]排列的和不可能，这是最大能构造出来的值。 <br> 3. 其他值都可能，3.1 1与x(2<=x<=n)交换可以构造出所有[2,2*(n-1)]之间的偶数; 3.2 2与x(2<=x<=n)交换可以构造出所有[2,2*(n-3)]之间的偶数;... 所有[2, mx]之间的偶数都可以被构造出来。| 


|左右区间[l,r]||
|---|---|
|[Nested Segments](https://codeforces.com/contest/976/problem/C)|给n个区间，找出一个lj<=li<=ri<=rj的一对i,j(j>i)，没有输出-1,-1. <br> 按左端点排序，遍历i，只要ri<=之前的一个rj就是合法答案了。因为左端点是顺序遍历的lj一定<=li, 只需要维护一个rj的最大值就好了。 <br> 方法二，按照左端点和区间长度排序，每个i往后找一个就是j，找不到直接遍历下一个i，因为最短的都不符合，更长的更加不符合，但是要特判区间端点相等的情况。|

|0-1串||
|---|---|
|[Binary String Copying](https://codeforces.com/contest/1849/problem/C)|给一个0-1串s，给m个操作，每个操作输入l,r表示将s复制一份t，将t[l,r]之间的部分排序。问经过m次操作，最后能得到多少个不同的t。 <br>  对于每次操作，将l移动到这个区间第一个出现1的位置，将r移动到这个区间第一个出现0的位置，这之间的元素会进行重排序。所有经过移动后的[l,r]相等则认为操作之后的t是一样的。 要用O(1)或者O(logn)的时间来做到移动区间，可以考虑二分，这里使用预处理的方式，预处理出，每个位置的右边第一个1和左边第一个0，这样移动区间的时候可以O(1)访问。|



|有正负数求值的问题|这种问题一般分正负考虑，并且绝对值最大最小的那些数也是考量的重点，注意特殊情况0|
|---|---|
|[934 A](https://codeforces.com/problemset/problem/934/A)|删除a数组的一个元素，要求最小化ai*bj的最大值。 \br 最大值只在a[0]*b[0] a[0]*b[m-1] a[n-1]*b[0] a[n-1]*b[m-1]中产生，只需要删掉产生最大值的ai即可。|
|[45I - TCMCF+++](https://codeforces.com/problemset/problem/45/I)| 选择一些数，使得他们的乘积最大（至少选择一个）：选绝对值最大的偶数个负数和所有的正数，其他的不要。|



## 哈希表

|同余同差哈希表记录状态||
|---|---|
|[560. 和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/) <br> [525. 连续数组](https://leetcode.cn/problems/contiguous-array/)|前缀和+同差为定值k <br> 求满足要求的方案数|
|[974. 和可被 K 整除的子数组](https://leetcode.cn/problems/subarray-sums-divisible-by-k/) <br> [1590. 使数组和能被 P 整除](https://leetcode.cn/problems/make-sum-divisible-by-p/) <br> [523. 连续的子数组和](https://leetcode.cn/problems/continuous-subarray-sum/) |前缀和+模k为0(注意负数的处理方式) <br> 不会，重写 <br> 不会，重写|
|[C. Torn Lucky Ticket](https://codeforces.com/problemset/problem/1895/C)|使用二维哈希表或者map<pair,int>记录状态，重点在于如何快速划分字符串，并且枚举对称轴时要避免重复统计（当对称轴在整个字符串一侧时只要枚举一次）|
|[F. You Are So Beautiful](https://codeforces.com/contest/1883/problem/F)|题目有点绕：统计所有的合法区间(l, r)，合法区间指a的子序列a[l,r]（连续）在a中是唯一的子串（不连续） <br> 于是对于每一个合法的(l, r)，al要是最左边的数字al, ar要是最右边的数字ar <br> 对于每个最右边的ar前面有多少个最左边的al就是与他能组成合法(l,r)的数量，对每个最右边的ar都做这样的统计即得到答案。 <br> 这个操作可以使用前缀和+哈希做到 <br> 值得注意的是使用unordered_map TLE了，换成map成功通过。|

|进阶两数之和||
|---|---|
|[C. Good Array](https://codeforces.com/problemset/problem/1077/C)|一个数组中的其他元素等于某个元素的和的时候就称为好数组；给一个a数组，删除a的一个下标i使得a成为好数组就称i为好下标。输出所有的好下标。进阶版的两数之和，问现在有没有一个数等于(s-a[i])//2，判断一下特殊情况就是a[i]。|


## 前后缀
|前缀后缀||
|---|---|
|[C. Theofanis' Nightmare](https://codeforces.com/problemset/problem/1903/C)| 将一个数组拆分成k个子数组使得$$\sum_{i=1}^{k}{i*part_i}$$最大，求这个最大和。<br> 上述和可以拆分成后缀表达的形式：即sum=suf[1]+suf[2]+...+suf[k-1]+suf[k],其中下标是每一个子集的最左边元素下标（简单的数学变换）,于是只要枚举每个位置是否要作为某个划分的最左边下标即可，这取决于他是否大于0，只有大于0的值才会给答案做贡献！ <br> 最后要知道suf[1]是必须要算进答案里的，以保证前面的值不会丢失。 |
|[1178B - WOW Factor](https://codeforces.com/problemset/problem/1178/B)|经典前后缀分解，前缀记录有多少个"w"，后缀记录有多少个"W"，枚举每一个"o"的位置i:ans=ans+pre[i]*suf[i]|



## bitmask
|bitmask||
|---|---|
|[Iva & Pav](https://codeforces.com/problemset/problem/1878/E)| 给定q个询问，每个询问给定l和k，问f(l,r)>=k的最大的r, 其中f(l,r)表示[l,r]所有元素相与。 <br> 首先，对于每一的二进制位统计l之后一段连续的1的长度，表示这一位从l开始最大可以保留到哪儿（倒序枚举）。然后，对于每一个询问，都进行二分答案，对于二分的答案mid，如果每一位bit如果len[bit]>=mid-l+1，就贡献到答案中，如果答案大于k说明mid是一个合法的答案。|
|[E. Vlad and a Pair of Numbers](https://codeforces.com/problemset/problem/1790/E)| **重要恒等式：a+b=aXORb+2(aANDb)**, 根据题意的方程和恒等式化简得：aANDb=(aXORb)/2；无解：aXORb是奇数或者aXORb和aANDb同一位同时为1就无解（只有0XOR1=1 这时0AND1=0不可能同时为1）；剩下情况有解，构造一组解 a=XOR|AND, b=AND|
|[1513B - AND Sequences](https://codeforces.com/problemset/problem/1513/B)|最小的值就是所有元素and起来，所有等于这个AND值的数放在最左边和最右边：A(cnt,2)种方案，剩下的数全排列。一看就会，一想就废|
|[C - Interesting Sequence](https://codeforces.com/contest/1775/problem/C)| 给定n和x,求最小的m使得[n,m]之间所有书的AND=x,若不存在输出-1.<\br> 这题很好想，实现的时候稍微需要一点技巧。 x&(x+1) <=> 将x的最低的一段连续的1变为0. 所以只需要不断地使用lowbit将最低位的一段连续的1去掉直到与x相等，操作的次数就是+n就是m。m=n+lowbit(n) = 将n的最低的一段1去掉后的结果.然后将n的最后一段连续的1置0 -> n=n&m.|
|[](https://codeforces.com/problemset/problem/1362/C)|给定n，求popcount(1^2)+popcount(2^3)+popcount(3^4)+...+popcount(n-1^n),popcount(a)=a中1的个数|n^(n-1)只会在n的最低位1后面的位置全部变成1，对任意数n与n-1最后一位不同贡献1，对于偶数n第二位与n-1不同贡献1，对于4的倍数n第三位与n-1不同贡献1, .... , n+n/2+n/4+n/8+...|



## 双指针+滑动窗口

|||
|---|---|
|[C. Smilo and Monsters](https://codeforces.com/problemset/problem/1891/C)|杀n堆怪兽，两种杀法：1.一个一个杀 2.放大招杀，大招x是累计前面第一种方式杀掉怪兽的个数; <br> 最少操作数：一半一个一个杀，另一半放大招杀；但是由于放大招只能杀同一堆怪兽，因此一次性杀死最多的怪兽是更优的； <br> 考虑贪心的从后枚举要用大招杀死的怪兽堆j，要尽可能的把大堆怪兽不浪费大招的情况下杀死 <br> 于是考虑使用另一个指针i从前往后枚举积攒大招，判断大招如果不能杀死j堆，就累加a[i]; 如果 积攒的大招+a[i] 超过了a[j]能就杀一部分a[i]刚好满足杀死a[j]；一堆杀完了指针就往对向移动直至ij相遇 <br> 最后要特判i==j的情况：先放大招杀死x，再将剩余的分成两部分一部分一个个杀一部分放大招杀，这里要特判只剩下1个的情况，只剩下1答案+1，否则+剩下一半+1|
|[G1. Dances (Easy version)](https://codeforces.com/problemset/problem/1883/G1)|同时删掉a,b序列中的两个数字（分别删掉任意一个）使得最后ai<bi的最小操作次数 <br> 排序之后，将最小的a值与第一个比他大的b值配对，遍历一遍，最后不能配对的就是必须删掉的，也就是满足题意的最小操作次数。(在两个序列上使用双指针 有序数组配对两个指正都只会向前移动后)|
|[C. Cellular Network](https://codeforces.com/problemset/problem/702/C)|基站覆盖村庄；多指针滑动窗口,枚举第一个数组的每个位置求离他最近的左边和右边两个基站的坐标l,r，ans=max(min((a[i]-b[l]),(b[r]-a[i])))|

## 二分

|||
|---|---|
|[D. Jumping Through Segments](https://codeforces.com/problemset/problem/1907/D)|每次跳x，问最小的x能从第一个线段跳到最后一个线段 <br> 二分答案，check答案：a,b记录最小值和最大值，a=max(a-mid,l[i]), b=max(b+mid, r[i]) |
|[C. Schedule Management](https://codeforces.com/contest/1701/problem/C)|给定n,m表示有n个工人要完成m个任务，给定a数组，ai表示第i个任务是a[i]这名工人擅长的，其他工人都不擅长；擅长的任务要1时间完成，不擅长的任务要2时间完成；求完成所有任务的最少时间。 二分答案：check的时候从头到尾遍历一遍，记录两个值：一个是剩余劳动时间a，一个是某些工人不能在答案时间内完成任务的总时间b，只要a>=b*2就说明答案合法。|
|[E. Tracking Segments](https://codeforces.com/problemset/problem/1843/E)|给定 n和k，初始长度为n的数组全部是0，给定k个区间左右端点l, r; 给定m个操作，每个操作给定一个下标i，表示即将下标i的位置变成1； m个操作是顺序的，问最少操作多少次的时候可以使得k个区间中至少有一个是优美的（意味着区间中1的个数大于0的个数）| 二分答案，每次check的时候使用，统计一遍1的前缀和sum，然后再判断一遍每个区间的1的个数(sum[r]-sum[l-1])*2 > (r-l+1)的就好了。经典二分 |
|[Final Boss](https://codeforces.com/problemset/problem/1985/F)|有n种攻击，每种攻击值为ai，冷却时间为ci，boss血为h。每秒可以使用所有不冷却的攻击进行攻击，问打死boss要多少秒？第一次出完sum(a)之后，剩余的血，将a和c绑定后按照c排序，二分答案，每次从时间短的地方往后枚举，mid时间内可以使用sum((mid/ci)*ai)，如果可以打死boss就是合法答案返回true否则返回false。|
|[Wooden Toy Festival](https://codeforces.com/contest/1840/problem/D)|在数轴上建造三个加油站，使得所有点到它最近的加油站加油的距离的最大值最小。 <br> 使用二分法枚举答案，每次check答案mid分成三段：第一段: [a[1],a[1]+2*mid], 第二段: [a[1]+2*mid+1, a[1]+4*mid+1]，第三段: [a[1]+4*mid+2, a[1]+6*mid+2],判断第三段能不能覆盖到最后a[n]即可。（也可以前后缀，判断中间是否能覆盖：l>r||a[r]-a[l]<=2*mid）|

## 数据结构

|||
|---|---|
|[D. In Love](https://codeforces.com/problemset/problem/1883/D)| 给定n个操作，加入一个区间或者删除一个区间，操作之后输出是否存在重叠的区间：只需要记录所有区间左端点maxl的最大值和所有区间右端点的最小值minr,如果maxl>minr就代表不存在重合的区间。 <br> 于是现在的问题变成了如何快速的维护一堆数的最大值和最小值，并且还要支持插入删除操作。 <br> 最先想到的是priority_queue存最值和支持插入操作，unordered_map辅助维护删除操作。 <br> 一个之前不会用的STL容器：multiset<int>他可以支持插入删除并且自己是有序的，为这道题量身定制。|
|[923B - Producing Snow](https://codeforces.com/problemset/problem/923/B)|第i天造v[i]大小的雪人，第i天每个雪人融化t[i]大小，输出每天一共融化多少雪人体积? <br> 使用小根堆记录雪人大小，因为不方便修改堆里的元素，使用s维护堆里的雪人累计融化了多少，每次将剩余体积<=s+t[i]的弹出加到答案里，剩下的雪人每个对答案贡献t[i]。 后放入堆的时候要操作一下+s，表示前面的累计融化的s对后面才堆好的雪人不影响。|
|[650A - Watchmen](https://codeforces.com/problemset/problem/650/A)|统计一堆点，有多少对欧氏距离=曼哈顿距离：就是沿坐标轴上的点对有多少对，使用hash表统计同一个x,y的点数；但是这里涉及重复统计的问题：要让每个点对x和y同时相等（就是在同一个位置）的点数减掉，因此要多加一个map统计每个位置重复的点对个数。|
|[Permutation of Rows and Columns](https://codeforces.com/problemset/problem/1980/E)|有一个n*m的排列放置在n*m的矩阵中，一个a矩阵，一个b矩阵，问能不能通过交换一些行，交换一些列，使得a==b。 <br> 思维简单只有800，只要判断一下在a中在同行的元素是否在b中还是同行的，并且在a中在同列的元素是否在b中还是同列的即可。<br> 如何实现呢？ 使用map+set统计：将a和b中元素分别放到行和列作为key的map中；遍历一遍排列元素i，stx[posx1[i]].insert(posx2[i]),即表示所有在第一个矩阵中是posx1[i]的元素i在矩阵b中都得是posx2[i]，于是每个set stx[i]和sty[i]的元素个数都得是1，否则就是不能。|
|[1862E - Kolya and Movie Theatre](https://codeforces.com/problemset/problem/1862/E)|给一个n长的数组a，给一个m,一个d。求f(b)=sum(b)-i*d的最大值。其中b是a的一个长度不超过m的子序列，i表示b的最后一个元素在a中的下标。 <br> 首先，想怎么贪心：因为b为空时答案是0，所以可以把负数去掉不考虑，于是变成一个全是正数的序列求不超过m的子序列b的sum，显然越长sum越大，并且相同sum下最后一个下标越靠前值越大。于是长度小于m时就ans=max(ans,sum(a1-ai)-i*d). 长度大于m就使用小根堆q来维护sum，越往后走只有sum变大（即枚举的ai>q.top()）才可能更新答案：ans=max(ans,sum(q)-i*d)|



## 数学题

|组合数学||
|---|---|
| [B. Alice and the List of Presents](https://codeforces.com/problemset/problem/1236/B) | n种球每种无限个，放到m个盒子里，每个盒子不能放相同的球，可以有空盒，问有多少种方案。  <br>  对于1个球放到m个盒子中有2^m种方案-1（全为空），每个球是独立的，因此满足乘法原理 有(2^m-1)^n种方案。|
|[Effects of Anti Pimples](https://codeforces.com/problemset/problem/1876/B)| 选择一些a[i]涂黑，然后将所有图黑的a[i]的倍数全部涂黑，然后记这样一次操作的值为所有被涂黑的最大值，然后统计所有涂黑方案的值的和。 <br>  ans=sum(a[i]*num[i])， a[i]为被涂黑的最大值，其他的被涂黑的值怎么选呢？首先必须全部比a[i]小，然后他们的倍数没有比a[i]大的，这样的数一共有k个，然后num[i]=2^k.|
|[C. Watering an Array](https://codeforces.com/contest/1917/problem/C)|求数组中乘积最小的triplet个数<br> 重要的是x个a, y个b，z个c，有多少种组合（a<=b<=c）？ 这个的话就分类讨论一下，x>=3就说明全相等:x*(x-1)*(x-2)/6; x=2就说明前两个固定了:z;  x=1再按照上边思路讨论剩下两个是否相等。|

|复杂度计算||
|---|---|
|[B - Pleasant Pairs](https://codeforces.com/contest/1541/problem/B)|每个元素都互不相同，因此枚举的时候复杂度不会超过O(nlongn)|


## digit
|数位||
|---|---|
|[1907E - Good Triples](https://codeforces.com/contest/1907/problem/E)|给一个n，问有多少个triplet(a,b,c)使得，三数之和为n，digtsum(a)+digtsum(b)+digtsum(c)=digtsum(n) <br> 观察可得如果三个数每一位分别考虑，如果某一位和进位了则永远不可能和他们和的digtsum相等。 于是每一位可以单独考虑，枚举每一位可能的a和b，然后各个位数互不影响乘法原理。|
|[D-Function](https://codeforces.com/problemset/problem/1985/G)|问10^l到10^r之间有多少数满足：D(kn)=k*D(n)，D(x)表示x的所有数位和。<br>  只有每一位都满足：digit*k<=9就好了，每一位的选择范围是9/k，然后乘法原理。|




## DP
|||
|---|---|
|[E. Block Sequence](https://codeforces.com/problemset/problem/1881/E)|求删除一些数，使得原数组变成一系列blocks的形式，每个block都以他的长度开头，问最少删除多少个元素。 <br> 简单小DP，dp[i]表示以i为第一个元素最少删除多少个，从后往前枚举，第i个元素删或者不删，dp[i]=min(dp[i+a[i]+1], dp[i+1]+1)|
|[1875D - Jellyfish and Mex](https://codeforces.com/contest/1875/problem/D)| 每次删除数组a中一个数，删完之后ans+=mex(a)，求ans的最小值。 <br>  f[i]=min(f[i], f[j]+cnt[i]*j)，假设删完之后的mex是i,则f[i]表示达到这个状态的最小ans是多少，他要从所有比他大的j转移过来，在消灭掉cnt[i]个i之前，会有cnt[i]个比他大的j贡献到答案中。最后答案-m。|
