# Plotting Gotham Crime Data with Matplotlib

Turn fictional Gotham City crime reports into scatter plots with pandas and Matplotlib. Start with a simple graph, then group incidents by suspect, build subplots, and customize date ticks, labels, and colors.

## 🎥 Video Tutorial

This repository was created as part of my Matplotlib video tutorial:

<a href="https://youtu.be/0UEulGBoXyc" target="_blank"><img width="600" alt="Python Matplotlib Thumbnail - Mariya Sha" src="https://github.com/user-attachments/assets/84cd1a84-fe4c-4bd2-bfbf-c3d15f57bb85"></a>

## Quick Start

Make sure you have Git and Conda installed. Open your terminal or Anaconda Prompt and follow these steps.

### 1. Clone the repository

```bash
git clone https://github.com/MariyaSha/Gotham_Crime_Data.git
```

### 2. Navigate to the project folder

```bash
cd Gotham_Crime_Data
```

### 3. Create a Conda environment

```bash
conda create -n gotham python=3.12 pip -y
```

### 4. Activate the environment

```bash
conda activate gotham
```

### 5. Install the required libraries

```bash
pip install pandas matplotlib jupyterlab ipykernel
```

### 6. Launch Jupyter

```bash
jupyter lab
```

### 7. Load the dataset and start exploring OR
```python
import pandas as pd
import matplotlib.pyplot as plt

data = pd.read_csv("gotham_crime.csv")
data.head()
```

### 8. Explore Gotham_Matplotlib_Workflow.ipynb
