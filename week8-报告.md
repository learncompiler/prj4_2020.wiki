# week8-报告

## 进展

阅读文档：

1. 如何添加pass：https://tvm.apache.org/docs/dev/relay_add_pass.html
2. TVM的pass管理：https://tvm.apache.org/docs/dev/pass_infra.html
3. 用一种语言去调用另一种语言定义的函数：https://tvm.apache.org/docs/dev/runtime.html#tvm-runtime-system

利用python控制来支持训练，目前可以支持一个简单的mlp网络（在mnist数据集上）



## 下一步

1. 整合进TVM，并优化接口，使其更易用、鲁棒
2. 效率优化
3. 考虑通过pass方式来实现更新梯度，但是可能存在一定局限性，后面再确定是否要这样做