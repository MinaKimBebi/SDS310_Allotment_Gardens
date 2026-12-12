# sds310_Biodiversity_Garden
*SDS210 Project Mina-Kim Bebi*
## Introduction
This project is part of the UZH module SDS320 "Spatial Data Analytics"(HS26) by Hendrik Wulf. For further information visit the course webpage: https://[hendrikwulf.github.io/sds320-jb/](https://hendrikwulf.github.io/sds320-jb) 

The aim of this project is XXX

## Repository structure
```text
project/
├── code/
│   ├── 1_data_download.ipynb
│   ├── 2_training_data.ipynb
│   ├── 3_model_training.ipynb
│   └── 4_postprocessing_final_val.ipynb
├── data/
│   ├── raw/
│       ├── vector/
│           ├── clean_arealplan2056.gpkg
│           └── split_area.gpkg
│       └── vexcel/
│   └── processed/
│       ├── training/
│       ├── test/
│       └── validation
├── models
├── outputs
├── .gitignore
├── README.md
├── requirements.txt **(XXX)**
└── project_report.pdf **(XXX)**
```

## Setup
This analysis contains Python code (Jupyter notebook). Files can be found in the "code" folder. After cloning the repository from GitHub, set up the Python environment, then run the Jupyter Notebooks in the follwing order:

- 1_data_download.ipynb: *Downloads vexcel dataset*
- 2_training_data.ipynb: *merges imagery and labels, generates trainng tiles*
- 3_model_training.ipynb: *training of the model and testing on test tile*
- 4_postprocessing_final_val.ipynb: *executes postprocessing on test, segmentening and processing final validation*

For additional details on the workflow and results consult the provided report "**XXX**".

### Python setup
This project uses **venv** to manage python packages. All used packages are listed in the file *requirements.txt*
Create a virtual environment in the project root:
```bash
# 1. create new environment
python -m venv .venv 
# 2. activate on OS/linux
source .venv/bin/activate 
# 2. activate on Windows
.venv\Scripts\activate
# 3. install packages
pip install -r requirements.txt
```
