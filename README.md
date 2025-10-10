# Vul-detection
## Code module  
Vul-detection/                # 项目根目录
│
├── Code/                 # GitHub 配置（Action、Issue 模板）
│   └── Fusion&Training/
│       └──Training.py        # 自动化测试脚本
│
├── executable_feature_extraction/         # 核心源码目录
│       └── executable_feature_extraction.py       # 日志工具
│           └──vit_model.py        # 自动化测试脚本
├── source_code_feature_extraction/                   # 测试用例目录
│   ├── source_code_feature_extraction.py   # 测试计算功能
│   └── unixcoder.py    # 测试验证功能
│
├── examples/                # 示例代码目录
│   └── quick_start.py       # 快速上手示例
│
├── requirements.txt         # 依赖包列表
└── README.md                # 项目说明（当前文件）
This module includes source code feature extraction (source_code_feature_extraction), executable feature extraction (executable_feature_extraction), feature fusion, and model training (Fusion&Training). Please replace the data saving paths in Training.py with your actual paths.
```bash
# 运行脚本并指定数据集路径
python Training.py "C:/datasets/my_data"
❗ 注意：上述命令是运行程序的关键，其中”C:/datasets/my_data“为你的本地数据集路径
```
## Datasets module  
This module includes the dataset used during our model's runtime. 使用时请保存到本地，If you require data in additional formats, please contact us.
## Results
In this module, we present partial runtime results from both the Devign and code_vulnerability_java datasets. To maintain appropriate length for the paper, we have retained only the discussion of the Reveal dataset in the manuscript.结果部分的结构如下所示。
  - code_vulnerability_java
    - RQ-1            #储存论文的4.Experiment中的RQ-1部分的结果
    - RQ-2
    - RQ-3
    - RQ-4
  - Devign
    - RQ-3
  - Reveal
    - RQ-3
在Results部分，我们为所使用的三个数据集分别创建三个独立的子文件夹，如上面的架构所示，每个子文件夹包括的结构相同，保存论文的4.Experiment中RQ-1--RQ-2的结果，以图片的形式呈现，与论文中的顺序保持一致，便于查看。
