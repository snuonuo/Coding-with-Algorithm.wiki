## 构造题思维题
|||
|--|--|
|[C. Add, Divide and Floor](https://codeforces.com/problemset/problem/1901/C)|将所有数通过floor(a_i+x)/2变成相同的数最小操作数，贪心地每次的x设为现在数组的min值，直到最大值和最小值相等|
|[B. Milena and Admirer](https://codeforces.com/problemset/problem/1898/B)|将每个数变为ai-x与x，使得原序列不递减的最小操作数。 <br> 这里贪心的从后往前枚举，将前面这个数划分为小于等于后一个数：要将一个数x以不断除二的方式拆分成k个数，需要操作k-1次。 <br> k为多少呢？ai=v1+v2+...+vk<=lst+lst+..+lst=k*lst,则k=ceil(ai/lst)，重要技巧上取整的写法ceil(ai/k)=(ai+k-1)/k <br> 那么lst又会更新成多少呢？将ai分成了k份，每一份为ai/k下取整 <br> 有关数字怎么拆分的是重要技巧|
|||
|||

