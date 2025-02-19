Welcome to the CP wiki!
# CHEATCP Kinematic Analysis Wiki

Welcome to the CHEATCP Kinematic Analysis documentation. This wiki provides detailed information about the project's functionality, setup, and usage.

## Quick Navigation

- [Installation Guide](Installation)
- [Usage Guide](Usage)
- [Data Requirements](Data-Requirements)
- [Analysis Methods](Analysis-Methods)
- [Output Files](Output-Files)
- [API Reference](API-Reference)
- [Troubleshooting](Troubleshooting)

## Overview

CHEATCP is a Python-based analysis pipeline for processing kinematic data from reaching and interception trials. The software calculates various kinematic parameters including:

- Initial Movement Direction Error (IDE)
- Path Length Ratio (PLR)
- Path Variability (PVar)
- End Point Error
- Reaction Time (RT)
- Movement Time (MT)

## Project Structure

```
CHEATCP-Kinematic-Analysis/
├── CHEATCP_Final_With_IE.py     # Core functionality
├── InitialEstimateFinalCode.py  # Initial estimate calculations
├── CP_Main_Final.py             # Main execution script
├── Pvar_final.py                # Path variability calculations
├── Utils.py                     # Utility functions
├── Config.py                    # Configuration settings
├── TrialPlots.py               # Visualization functions
└── ReportGenerator.py          # Report generation
``` 