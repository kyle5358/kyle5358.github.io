---
date: '2026-07-19T18:24:19+08:00'
draft: false
title: 'Cs336_assignment1'
tags:
  - CS336
  - algorithm
---



（1）tinystory数据集如果不切分，容易被kill进程

一开始的思路是：每次迭代

pair_count扫一遍，找到最大的pair

word_count根据最大的pair，扫一遍，更新word_count，再更新pair_count。结果是跑了2小时左右也无结果



（2）上面的方法每执行一次就要遍历所有的word，pair_counts就要遍历所有的相邻pair，但是每次 BPE 合并，只会影响包含本轮待合并 pair 的那些 word。

因此就引入pair_to_words，也就是反向索引，记录每个 pair 出现在哪些 word 中，只更新受影响的 word。

起初multiprocess设置是20，结果是跑2个小时也没跑完

设置为1000后：效果如下：

![image-20261030142648809](C:\Users\kyle\AppData\Roaming\Typora\typora-user-images\image-20261030142648809.png)

（3）每轮寻找最大 pair 也可能很慢

为了找到每轮合并的最大max_pair，每轮都要扫描整个 `pair_counts`。

保留上一轮最优的pairs，只把受影响的 pair 加入候选集合。

此时的候选集合里是上一轮的频率为最大的pairs和受合并影响频次改变的pairs，如果候选集中找到不少于上一轮最高频词的pair，直接选中；如果目前的max_pair的频率小于上一轮，重新扫描整个pair

![image-20261030150006683](C:\Users\kyle\AppData\Roaming\Typora\typora-user-images\image-20261030150006683.png)

（4）原来的 token 数据结构开销比较大

原来word_count pair_counts pair_to_word中的键或值，使用的是byte:(b'a',bb")

改成(104, 101)这种，整数 tuple 在 token 创建和词频统计方面明显更快，具体测试约快 2～4.6 倍，效果如下：

![image-20261030150053359](C:\Users\kyle\AppData\Roaming\Typora\typora-user-images\image-20261030150053359.png)