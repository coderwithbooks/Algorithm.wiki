### Tarjan
Q:
1. 为什么割点和割边的概念仅仅限于无向图中。
2. 通过一次深搜标记出所有割点与桥，原理是什么

A:

2. 访问所有的边， 第一次经过某个顶点时赋值，回溯时尝试更新。
#### tips:
割点与桥（割边）的关系：

1）有割点不一定有桥,有桥一定存在割点

2）桥一定是割点依附的边。

下图中顶点C为割点，但和C相连的边都不是桥。

Ref:![](https://images2018.cnblogs.com/blog/834468/201803/834468-20180322002254750-778712479.png)

https://www.cnblogs.com/nullzx/p/7968110.html<br>
https://www.youtube.com/watch?v=zxa4ZXnbMVw

https://www.youtube.com/watch?v=TyWtx7q2D7Y :right?

https://algs4.cs.princeton.edu/home/



