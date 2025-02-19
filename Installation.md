# Installation Guide

## Prerequisites

- Python 3.x
- Git (for cloning the repository)

## Dependencies

The following Python packages are required:
- NumPy
- Pandas
- SciPy
- Matplotlib
- Seaborn
- scikit-learn

## Installation Steps

1. Clone the repository:
```bash
git clone https://github.com/Brain-Action-Lab/CHEATCP-Kinematic-Analysis.git
cd CHEATCP-Kinematic-Analysis
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Configure paths in `Config.py`:
```python
BASE_DIR = '/path/to/your/project'
DATA_DIR = os.path.join(BASE_DIR, 'data')
RESULTS_DIR = os.path.join(BASE_DIR, 'results')
``` 