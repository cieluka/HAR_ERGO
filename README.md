## Results
### Activity classification — Random Forest vs SVM
| Model | Accuracy | Macro-F1 |
|-------|----------|----------|
| Random Forest | 0.938 ± 0.003 | 0.941 ± 0.002 |
| SVM (RBF) | 0.918 ± 0.007 | 0.924 ± 0.006 |

*5-fold stratified cross-validation on UCI HAR dataset (n=10,299 windows)*

### Sensor modality ablation

| Sensor setup | Features | Macro-F1 |
|--------------|----------|----------|
| Accelerometer only | 39 | 0.884 |
| Accelerometer + Gyroscope | 75 | 0.944 |
| **Gyroscope contribution** | | **+6.0 pp** |
Adding gyroscope data improves macro-F1 by **6%**, meaning directly relevant to ergonomic risk detection in nursing care.
