# week7 报告

[ppt](files/week7_zzx.pptx)

## 进展

阅读了论文《The Deep Learning Compiler: A Comprehensive Survey》，对DL Compiler的类型以及一般架构有了一定了解。

大概明白了最终要实现的东西以及目前存在的问题。最终是要支持TVM训练，目前梯度算子和自动求导都已有部分代码，但还不能更新权重。

## 问题

TVM代码较为复杂，需要找到关键部分看，避免做无用功。

需要找到不能更新权重的确切原因并试着解决。