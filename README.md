# sds310_Biodiversity_Garden
*SDS210 Project Mina-Kim Bebi*
## Introduction
This project is part of the UZH module SDS320 "Spatial Data Analytics"(HS26) by Hendrik Wulf. For further information visit the course webpage: https://[hendrikwulf.github.io/sds320-jb/](https://hendrikwulf.github.io/sds320-jb) 

The aim of this project is XXX

## Repository structure
```text
project/
├── code/
│   ├── x
│   └── x
├── data/
│   ├── raw/
│   └── processed/
├── models
├── .gitignore
├── README.md
├── .env
├── requirements.txt (XXX)
```

## Setup
This analysis contains Python code (Jupyter notebook). Files can be found in the "code" folder. Set up the Python environment, then run first the Jupyter Notebook in the follwoing order:
xx
notebook -  *what it does*

For additional details on the workflow and results consult the provided report "XX".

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

## Data cataloge


### Dataset 1: swissimage orthophoto
- Provider: SWISSIMAGE
- Access URL or API: "https://data.geo.admin.ch/api/stac/v1/search"
- Version or collection ID:"ch.swisstopo.swissimage-dop10"
- Licence: ???
- Citation or attribution text:
- Data type: raster
- Study area fit: good
- Time period fit: okay (coverage only winter), JAN 2025
- Resolution: 0.1m, rgb
- Format: GeoTIFF
- Main use in project: main data
- Main limitation: only rbg, only leaf-off coverage
- Decision: compare to vexcel (temporal)

### Dataset 2: Vexcel orthofoto and CIR
- Provider: Vexcel
- Access URL or API: https://api.vexcelgroup.com/v2/ortho/extract
- Version or collection ID: n47e9-de-bw-engen-2024
- Licence: ???
- Citation or attribution text:???
- Data type: raster
- Study area fit: good
- Time period fit: okay (coverage only summer) 2024
- Resolution: 7.5 cm, RGB & NIR
- Format: geoTIFF
- Main use in project: main data
- Main limitation: only leaf-on data
- Decision: use as main data, if leaf-on is not sufficient --> use swissimage dataset as reference

### Dataset 3: Arealplan 
- Provider: fgvaa (familiengarten verein Altstetten-Ablisrieden)
- Access URL or API: -
- Version or collection ID: -
- Licence: ???
- Citation or attribution text:???
- Data type: vector(ish)
- Study area fit: good
- Time period fit: unknown
- Resolution: -
- Format: pdf
- Main use in project: auxilliary data 
- Main limitation: not georeferenced
- Decision: use to help make training data