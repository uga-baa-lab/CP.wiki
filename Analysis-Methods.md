# Analysis Methods

## Kinematic Parameters

### Initial Movement Direction Error (IDE)
IDE measures the angular difference between the initial movement direction and the ideal straight path to the target. Calculation steps:
1. Identify movement onset
2. Calculate movement vector at RT+50ms
3. Compare with ideal vector to target

### Path Length Ratio (PLR)
PLR quantifies movement efficiency by comparing actual path length to ideal straight-line distance:
```python
PLR = actual_path_length / straight_line_distance
```

### Path Variability (PVar)
PVar measures movement consistency across trials:
1. Time-normalize trajectories
2. Calculate point-by-point standard deviation
3. Sum deviations across trajectory

### End Point Error
Measures final position accuracy relative to target position.

## Regression Analysis

The software performs regression analysis to:
1. Identify movement patterns
2. Remove outlier trials
3. Calculate trial-specific metrics 