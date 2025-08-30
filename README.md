Overview

This project focuses on developing a predictive application for detecting fractures in the pelvis and femur using a Feedforward Neural Network (FNN). The model predicts whether a fracture is present based on extracted bone parameters.

Dataset

The dataset consists of real-world hospital records in Tunisia, capturing a wide range of patient data. This diversity ensures that the model can generalize across different conditions and patient profiles.

Parameters Used

The model uses the following bone parameters:

Patient Info:

Age

Bone Volume / Area:

BV (mm³)

TV (mm³)

BV/TV

Connectivity Metrics:

Tb.Th Mean (mm)

Tb.Th Std Dev (mm)

Tb.Th Max (mm)

Euler Characteristic

Corr. Euler

Conn.D (mm³)

Bone Thickness Metrics:

Tb.Sp Mean (mm)

Tb.Sp Std Dev (mm)

Tb.Sp Max (mm)

Additional Measures:

Bone Mineral Density (BMD)

DA

Target Variable:

1 → Fracture

0 → No Fracture

Technologies

Python

TensorFlow

PyTorch

NumPy / Pandas
