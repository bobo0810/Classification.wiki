## 文档

* [最佳实践](https://github.com/bobo0810/Classification/wiki/%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5)⭐️

* [模型部署](https://github.com/bobo0810/Classification/wiki/%E6%A8%A1%E5%9E%8B%E9%83%A8%E7%BD%B2)

## 自定义

* [自定义数据集](https://github.com/bobo0810/Classification/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E6%95%B0%E6%8D%AE%E9%9B%86)
* [自定义主干网络](https://github.com/bobo0810/Classification/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E4%B8%BB%E5%B9%B2%E7%BD%91%E7%BB%9C)

* 自定义图像预处理
> 1. 入口`DataSets/preprocess.py` 具体实现,命名为`MyProcess`。
> 2. 配置启用`Process = "MyProcess"`


* 自定义损失函数
> 1. 入口`Loss/loss.py` 具体实现,命名为`MyLoss`。
> 2. 配置启用`Loss = "MyLoss"`

* 自定义优化器
> 1. 入口`Optimizer/optimizer.py` 具体实现,命名为`MyOptimizer`。
> 2. 配置启用`Optimizer = "MyOptimizer"`

* 自定义学习率调度器
> 1. 入口`Scheduler/scheduler.py` 具体实现,命名为`MyScheduler`。
> 2. 配置启用`Scheduler = "MyScheduler"`

