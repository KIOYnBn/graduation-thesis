# Conformal inference for reliable single cell RNA-seq annotation

> 未知作者 · bioinformatics · 

[打开 PDF](origin.pdf)

## 收获

## 创新点
1. 基于“共形预测”
## 研究问题
细胞类型注释的不确定性量化
## 背景
1. 当前的细胞类型注释模.型忽略了不确定注释的量化
2. 尽管现有的方法整合了拒绝机制， 但其仍然基于主观的假设， 并且没有提供统计保证
3. 
## 本文工作
1. 提出一种基于共形预测框架， 不依赖于任何数据分布假设的前提下， 给出统计保证。
2. 该方法既可以有效识别未知细胞类型， 又实现了基于良好校准预测集， 实现可靠的细胞注释的不确定性量化
3. 基于10个不同组织的数据集， 三个分类方法（standard, classwise and cluster)和三个非共形方法, 评估了异常检测器和不确定性感知器， 表现出良好的性能

## 关键结论
### 1. the performance of the anomaly detector in lung dataset
1. 以Recall, FDR, FPR为评估函数
2. conditional v.s marginal分别指平均值和高概率
![image](assets/p5-20261204-224639.png)
2. 表明该方法在患病数据集中表现很差

![image](assets/p6-20261204-225235.png)
### 2. the performance of uncertainty-aware annotation in breast tissue
1. 三种分类方法(standar, classwise, cluster)比较的覆盖范围
2. 三种评估方法(coverage, covgap, averagesize)
![image](assets/p7-20261204-225337.png)

### 3. how the OOD detector’s threshold affects both detection and the reliability of the annotations

![image](assets/p8-20261204-231410.png)

## 待办

- [ ] pretend
- [ ] plausible
- [ ] assign
- [ ] bluff
- [ ] scheme
- [ ] tradeoff
- [ ] keep in mind
- [ ] anomaly
- [ ] naive
- [ ] tumor
- [ ] withheld
