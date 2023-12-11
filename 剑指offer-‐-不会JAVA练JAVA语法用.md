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





