# JOINTLY——interpretable joint clustering of single-cell transcriptomes

> 未知作者 ·  · 

[打开 PDF](origin.pdf)

## 收获

## 创新点
提出联合聚类来解决批次效应
## 研究问题
RNA-seq数据的批次效应
## 背景
1. RNA-seq和sxRNA-seq常被用于描绘细胞的转录组状态， 然后技术bais可能会掩盖其生物学效应
## 方法
1. Highly variable feature selection every batch
2. Normalisation and dimensional reduction.
3. Cell-cell similarity estimation using a kernel.
4. Optimising factors using hybrid linear and non-linear non- negative matrix factorisation.
5. Identification of gene modules.
6. Clustering and visualisation.
![image](assets/p2-20261212-115657.png)
### 评估函数
1. ARI（Adjusted Rand Index，调整兰德指数）:-1~1.聚类中， 两个样本是否被分到同一组中
## 关键结论
### 1. 与PCA的比较

![image](assets/p2-20261212-115718.png)
### 2. 与state of the art方法比较

![image](assets/p4-20261212-120313.png)
## 待办
