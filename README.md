# Vul-detection
## Overall Architecture 
```
Vul-detection/                            # Project root directory
│
├── Code/                                  # Project source codes
│   └── Fusion&Training/
│   │   └──Training.py                      # main
│   └── executable_feature_extraction/
│   │   └── executable_feature_extraction.py       # Binary feature extraction
│   │       └──vit_model.py        # Vit modal
│   └── source_code_feature_extraction/                   
│       ├── source_code_feature_extraction.py   # Source feature extraction
│       └── unixcoder.py    # 测试验证功能
├── Datasets/                                  # Project datasets
│   └── code_vulnerability_java/
│   │   └──java.md                    
│   └── Devign/
│   │   └── Devign.pkl         
│   └── Reveal/                   
│       └── Reveal.pkl     
├── Results/                                  # Experimental results
│   └── code_vulnerability_java/
│   │   └──RQ-1----RQ-4                     
│   └── Devign/
│   │   └── RQ-1----RQ-4         
│   └── Reveal/                   
│       └── RQ-1----RQ-4     
├── requirements.txt         # List of dependencies
└── README.md                # Project Description (Current Document)
```
## Code module  
This module includes source code feature extraction (source_code_feature_extraction), executable feature extraction (executable_feature_extraction), feature fusion, and model training (Fusion&Training). Please replace the data saving paths in Training.py with your actual paths.
```
# Run the script and specify the dataset path
python Training.py "C:/datasets/my_data"
❗ Note: 'C:/datasets/my_data' is the path to your local dataset
```
## Datasets module  
This module includes the dataset used during our model's runtime. Please save it locally when using. If you require data in additional formats, please contact us.
## Results
In this module, we present partial runtime results from both the Devign and code_vulnerability_java datasets. To maintain appropriate length for the paper, we have retained only the discussion of the Reveal dataset in the manuscript.
In the Results section, we created three separate subfolders for the three datasets used, as shown in the structure above. Each subfolder has the same structure and stores the results of RQ-1 to RQ-2 from section 4.Experiment of the paper, presented in the form of images, keeping the same order as in the paper for easy reference.
