# Multimodal AI for Personalized Medicine: Early Detection & Risk Triage of MASLD

A deep learning decision support system designed for early detection and severity grading of **Metabolic Dysfunction-Associated Steatotic Liver Disease (MASLD)**. 
By combining B-mode liver ultrasound images with clinical and laboratory data, this tool helps clinicians streamline case finding, improve early-stage diagnostic accuracy, and accelerate specialized referrals.

---

## 📌 Overview

MASLD affects approximately **38% of the global adult population** [1]. 
Early-stage MASLD frequently goes undetected because standard B-mode ultrasound exhibits low diagnostic sensitivity across the subtle boundary between a healthy liver (S0) and mild steatosis (S1). 
While higher-accuracy diagnostic procedures exist, they are often cost-prohibitive for routine early screening.

This project addresses this clinical gap by providing a cost-effective, high-accuracy decision support tool.
**It is designed not to replace clinicians, but to empower them** with actionable insights to optimize patient referral pathways and speed up specialized fibrosis assessments.

The code is under the src directory. Each file is a .ipynb file. 
`EDA.ipynb` contains exploratory data analysis that is used to understand the data.
`Classical_Models.ipynb` trained a random forest and a XGBoost model with different target types. This was done to see if keeping the problem as a multi-class problem or converting it into a binary problem would be better.
`Advanaced_Models.ipynb` contains the code that creates, trains, and evaluates 3 neural network models.

The files were run using Python 3.12.3. The the libraries and versions used can be found in `requirements.txt`.

---

## 🗂️ Data
The BEHSOF dataset used can be found [here](https://figshare.com/articles/dataset/BEHSOF_Advanced_Non-alcoholic_fatty_liver_dataset_with_clinical_metadata_and_ultrasound_images_for_Deep_learning_Models/26389069/1).

Version 1 is used since the other versions require passwords to unzip the data.

The data was unzipped and placed in top-level directory named `data`. If you are attempting to run the notebooks make sure the to have this top-level `data` directory and that it directly contains the `BEHSOF_images.csv` and `Demo_data.csv` files and the `image_Data` directory.

---

## 📚 References
[1] Younossi, Z. M., Kalligeros, M., Henry, L. (2025). Epidemiology of metabolic dysfunction-associated steatotic liver disease. Clinical and Molecular Hepatology, 31(Suppl), S32–S50.

[2] Feng, X., Ye, J., Deng, H., Li, X., Xu, L., Feng, S., Dong, Z., Liao, B., Dong, Z., & Zhong, B. (2023). An Optimized Strategy Based on Conventional Ultrasound for Diagnosing Metabolic Dysfunction-Associated Steatotic Liver Disease. Diagnostics (Basel, Switzerland), 13(23), 3503. https://doi.org/10.3390/diagnostics13233503 
