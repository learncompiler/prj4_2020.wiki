# week12-报告

## 进展

本周主要在找relay.build发生错误的原因以及读`gradient.cc`代码（求导的pass），整理了一份`gradient.cc`代码的梳理。

目前发现relay.build发生错误的原因主要是graph runtime（在realy.build中需要使用）并不支持对RefCreateNode，RefReadNode，RefWriteNode进行操作，而这些节点在`gradient.cc`中进行了创建。

解决这个问题目前有两种思路，一个是修改`gradient.cc`代码，使得它不使用RefCreateNode，RefReadNode，RefWriteNode等即可完成求导的功能。另一个是增加一个自定义的pass，来消除RefCreateNode，RefReadNode，RefWriteNode等节点。



## 下一步

1. 思考从修改`gradient.cc`的角度如何操作
2. 思考如何通过自定义的pass来消除RefCreateNode，RefReadNode，RefWriteNode等节点