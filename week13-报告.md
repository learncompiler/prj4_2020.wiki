# week13-报告

## 进展

本周主要在对relay.build发生错误的情况进行解决。

经过对代码的研究，发现问题出在求导的模式上，对于higher_order的ad，会产生RefCreateNode，RefReadNode，RefWriteNode等节点，而这些节点relay.build是不支持的（graph runtime不支持），因此导致了错误。但是对于first_order的ad，则不会创建这些节点，故可以被graph runtime所支持，同时我们所要实现的mlp等模型，实际上正属于first_order的范畴，因此使用first_order的ad即可解决该问题，事实上这也正对应我上周提到的第一种思路。

上周的第二种思路实际上是不可行的，因为pass优化只能消除静态的部分，而RefCreateNode，RefReadNode，RefWriteNode等节点存在动态的部分，因此无法被消除。





## 下一步

1. 进一步测试first_order的ad在cnn上是否能够正常工作
2. 对比executor，build，pytorch三者的性能