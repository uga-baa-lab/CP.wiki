# Data Requirements

## Input Data Format

### KINARM Trial Data
- Format: .mat files
- Required fields:
  - Hand position (X, Y)
  - Target position
  - Trial timing information
  - Movement condition
  - Subject information

### Master Data File
- Format: Excel (.xlsx)
- Required columns:
  - Subject ID
  - Visit information
  - Group classification
  - Demographics

## Data Structure

```
data/
├── matfiles/
│   ├── CHEAT-CP[subject][day].mat
│   └── ...
└── master/
    └── KINARM_AllVisitsMaster.xlsx
```

## Data Processing Pipeline

1. Raw data loading
2. Signal filtering
3. Event detection
4. Parameter calculation
5. Quality control
6. Statistical analysis 