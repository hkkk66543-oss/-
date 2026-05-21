# 电商用户行为分析与可视化 Dashboard

## 项目简介

本项目基于 2019 年 10 月电商平台用户行为数据，使用 Python 完成数据清洗、行为分析与指标计算，并使用 Power BI 搭建可视化 Dashboard，对用户浏览、加购、购买行为及转化情况进行分析。

项目重点包括：

- 数据清洗与异常值处理
- 用户行为漏斗分析
- 用户活跃时段分析
- 商品类别购买分析
- Power BI 数据可视化 Dashboard 搭建

---

## 数据来源
本项目使用 Kaggle 上的电商用户行为数据集：
[E-commerce Behavior Data from Multi Category Store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)
由于原始数据文件体积较大，未直接上传至本仓库。项目中使用 Pandas 分块读取方式对原始数据进行抽样处理，并基于抽样后的清洗数据完成分析与可视化。
- Kaggle E-commerce Behavior Data 2019
- 数据时间范围：2019 年 10 月
- 数据包含：
  - 浏览（view）
  - 加购（cart）
  - 购买（purchase）
  等用户行为日志数据

---

## 技术栈

- Python
- Pandas
- Power BI
- Excel
- Jupyter Notebook

---

## 项目流程

### 1. 数据读取与抽样

由于原始数据量较大，采用 Pandas 分块读取（chunksize）方式进行抽样，降低内存占用。

### 2. 数据清洗

完成以下数据处理：

- 去除重复值
- 去除 price = 0 的异常数据
- 转换时间字段
- 处理缺失值

### 3. 时间特征处理

原始时间字段为 UTC 时间。

项目中进行 UTC+8 时区校正，并提取：

- 小时（hour）
- 日期（day）
- 星期（weekday）

用于用户活跃时段分析。

### 4. 用户行为分析

统计：

- 浏览行为数量
- 加购行为数量
- 购买行为数量

分析用户行为结构与占比情况。

### 5. 用户行为漏斗分析

计算核心指标：

- 浏览购买转化率
- 用户购买率
- 加购到购买转化率

用于分析用户流失环节与转化效率。

### 6. 用户活跃时段分析

分析用户在 24 小时内的行为变化趋势，识别高活跃时间段。

### 7. 商品类别分析

统计购买量最高的商品类别，识别核心成交品类。

---

## Dashboard 展示

![Dashboard](dashboard_final.png)

---

## 核心分析结论

### 1. 用户行为以浏览为主

浏览行为占比超过 95%，说明平台用户主要停留在浏览阶段。

### 2. 主要流失发生在“浏览 → 加购”阶段

浏览到加购转化率较低，说明用户兴趣转化仍有优化空间。

### 3. 加购用户购买意愿较强

加购到购买转化率达到 82.82%，说明加购用户具备较强购买倾向。

### 4. 用户活跃时间集中在晚间

用户行为高峰主要集中在晚间与深夜时段，适合进行重点运营与营销活动。

### 5. 智能手机类商品购买量最高

electronics.smartphone 为核心成交商品类别。

---

## 项目文件结构

```text
ecommerce-user-behavior-analysis/
│
├── ecommerce_user_behavior_analysis.ipynb
├── ecommerce_dashboard.pbix
├── cleaned_ecommerce_data.csv
├── dashboard_final.png
└── README.md
