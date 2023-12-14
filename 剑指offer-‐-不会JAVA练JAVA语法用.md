[LCR 120. 寻找文件副本](https://leetcode.cn/problems/shu-zu-zhong-zhong-fu-de-shu-zi-lcof/)

1. 一种非常直接的方式是使用哈希表，JAVA里的h哈希表：Set<int> mp = new Hashset<>()定义。

2. 使用原地操作，使得额外空间复杂度变为O(1)。由于题目的额外信息：nums[i]在[0, n-1]之间，nums[i]的正确位置是nums[i]，于是从头往后枚举，将nums[i]放到他的正确位置，如果发生了碰撞则说明有相同的值存在。


[LCR 121. 寻找目标值 - 二维数组](https://leetcode.cn/problems/er-wei-shu-zu-zhong-de-cha-zhao-lcof/)

之前面抖音电商客户端开发遇到过，当时啥也不会简历一片空白更没写过LeetCode硬着头皮面试，写了一个五六十行的C++数据结构写这题，面试官不会C++，果不其然挂了，太蠢了，没准备好别去面试留下黑历史影响后面投简历。

说回正题，从右上角开始往左往下遍历，如果nums[i][j]>target:i--,nums[i][j]<target:j++.简单的很呐。

[LCR 122. 路径加密](https://leetcode.cn/problems/ti-huan-kong-ge-lcof/) 

使用JAVA字符串StringBuilder，有些概念：首先String不能原地修改；String.toCharArray()之后才能对每个字符进行操作；StringBuilder。toString()转换成String类型；使用字符串函数对StringBuilder进行操作。


[LCR 123. 图书整理 I](https://leetcode.cn/problems/cong-wei-dao-tou-da-yin-lian-biao-lcof/)

使用JAVA写链表翻转,链表的使用，以及栈的使用。


[LCR 124. 推理二叉树](https://leetcode.cn/problems/zhong-jian-er-cha-shu-lcof/)

前序遍历，中序遍历构建二叉树。

[LCR 126. 斐波那契数](https://leetcode.cn/problems/fei-bo-na-qi-shu-lie-lcof/)

斐波那切数列，简单小DP，如果能写个矩阵快速幂或者手推公式就会很加分。

[LCR 127. 跳跃训练](https://leetcode.cn/problems/qing-wa-tiao-tai-jie-wen-ti-lcof/)

斐波那切数列，与上题一致。

[LCR 128. 库存管理 I](https://leetcode.cn/problems/xuan-zhuan-shu-zu-de-zui-xiao-shu-zi-lcof/)

二分法，奇怪的二分，注意好边界

[LCR 129. 字母迷宫](https://leetcode.cn/problems/ju-zhen-zhong-de-lu-jing-lcof/)

dfs: 注意同一个类中的函数参数互相不能访问，记得把变量开在类里，或者将参数直接传进参数里。


[LCR 130. 衣橱整理](https://leetcode.cn/problems/ji-qi-ren-de-yun-dong-fan-wei-lcof/)

BFS: java的bfs用到了java容器


[LCR 131. 砍竹子 I](https://leetcode.cn/problems/jian-sheng-zi-lcof/description/)

DP写法比较难

贪心要证明

数学推导更加要证明 

总之多写几遍比较好


[LCR 132. 砍竹子 II](https://leetcode.cn/problems/jian-sheng-zi-ii-lcof/)

在前一个题目的基础上加上一个快速幂

[LCR 133. 位 1 的个数](https://leetcode.cn/problems/er-jin-zhi-zhong-1de-ge-shu-lcof/)

普通的O(n)过滤一遍

使用lowbit O(1的个数)过滤一遍

[LCR 134. Pow(x, n)](https://leetcode.cn/problems/shu-zhi-de-zheng-shu-ci-fang-lcof/)

快速幂

[LCR 135. 报数](https://leetcode.cn/problems/da-yin-cong-1dao-zui-da-de-nwei-shu-lcof/)

全排列生成大整数

[LCR 136. 删除链表的节点](https://leetcode.cn/problems/shan-chu-lian-biao-de-jie-dian-lcof/)

删除链表的一个指定节点

[LCR 137. 模糊搜索验证](https://leetcode.cn/problems/zheng-ze-biao-da-shi-pi-pei-lcof/)

两个字符串上DP，参考最长公共子序列，进行模糊匹配。

[LCR 138. 有效数字](https://leetcode.cn/problems/biao-shi-shu-zhi-de-zi-fu-chuan-lcof/)

很麻烦的题目，使用java map来实现

[LCR 139. 训练计划 I](https://leetcode.cn/problems/diao-zheng-shu-zu-shun-xu-shi-qi-shu-wei-yu-ou-shu-qian-mian-lcof/)

双指针，类似于快速排序里面的两个指针进行交换


[LCR 140. 训练计划 II](https://leetcode.cn/problems/lian-biao-zhong-dao-shu-di-kge-jie-dian-lcof/)

链表快慢指针


[LCR 141. 训练计划 III](https://leetcode.cn/problems/fan-zhuan-lian-biao-lcof/)

链表翻转

[LCR 143. 子结构判断](https://leetcode.cn/problems/shu-de-zi-jie-gou-lcof/)

二叉树递归

[LCR 142. 训练计划 IV](https://leetcode.cn/problems/he-bing-liang-ge-pai-xu-de-lian-biao-lcof/)

合并有序链表

[LCR 144. 翻转二叉树](https://leetcode.cn/problems/er-cha-shu-de-jing-xiang-lcof/)

翻转二叉树 - 递归二叉树


[LCR 145. 判断对称二叉树](https://leetcode.cn/problems/dui-cheng-de-er-cha-shu-lcof/)

递归check二叉树

[LCR 146. 螺旋遍历二维数组](https://leetcode.cn/problems/shun-shi-zhen-da-yin-ju-zhen-lcof/)

螺旋打印矩阵

[LCR 147. 最小栈](https://leetcode.cn/problems/bao-han-minhan-shu-de-zhan-lcof/)

手写栈，保存最小元素 - 单调栈

[LCR 148. 验证图书取出顺序](https://leetcode.cn/problems/zhan-de-ya-ru-dan-chu-xu-lie-lcof/)

出栈序列判断























