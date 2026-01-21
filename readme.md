### checkpoints文件夹
此文件夹存放各个数据集训练最优的AE模型
### data文件夹
此文件夹存放数据集
### figures文件夹
此文件夹存放聚类图
### model文件夹
此文件夹存放AE模型和PGM模型的实现类
### results文件夹
此文件夹存放两个模型的对比结果
### utils文件夹
此文件夹存放聚类分析所需要的评估指标计算、数据预处理、AE和PGM训练、可视化的代码
其中metrics.py是评估指标计算代码文件，
preprocess.py是数据预处理代码文件，
train_multinomial_mixture.py是PGM训练的代码文件，
train.py是AE训练的代码文件，
visualize.py是可视化聚类结果的代码文件
### 主文件夹下的脚本文件说明
run_main.py是同时运行所有数据集在AE和PGM的代码文件
run_ablation.py是消融实验的代码文件
ablation_results.csv是记录消融实验的结果
results_summary.csv是记录AE和PGM聚类效果对比结果
tips.txt是记录优化代码时的策略方案
### 代码复现指令
在主文件夹目录下直接运行python run_main.py即可