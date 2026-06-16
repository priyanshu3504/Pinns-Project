# Physics-Informed Neural Networks (PINNs)

Implementation of Physics-Informed Neural Networks (PINNs) for solving and identifying partial differential equations (PDEs) using TensorFlow 1.x.

This repository contains implementations of PINNs for problems such as:

* Navier-Stokes Equation
* Korteweg–de Vries (KdV) Equation
* Schrödinger Equation
* Other examples from the original PINNs framework

---

## Requirements

### Software

* Python 3.7
* TensorFlow 1.15.0
* NumPy
* SciPy
* Matplotlib
* pyDOE

---

## Installation

### Option 1: Using Conda (Recommended)

Create a new environment:

```bash
conda create -n pinn_env python=3.7
conda activate pinn_env
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

### Option 2: Using environment.yml

Create the environment directly:

```bash
conda env create -f environment.yml
conda activate pinn_env
```

---

## Project Structure

```text
PINNs/
│
├── Data/
│   ├── KdV.mat
│   ├── cylinder_nektar_wake.mat
│   └── ...
│
├── Utilities/
│   ├── plotting.py
│   ├── IRK_weights/
│   └── ...
│
├── main/
│   ├── continuous_time_identification/
│   ├── discrete_time_identification/
│   └── ...
│
├── requirements.txt
├── environment.yml
└── README.md
```

---

## Running an Example

Navigate to the desired example directory:

```bash
cd main/discrete_time_identification\ (KdV)
```

Run:

```bash
python KdV.py
```

For the Navier-Stokes example:

```bash
cd main/continuous_time_identification\ (Navier-Stokes)
python NavierStokes.py
```

---

## GPU Support

This project was originally developed using TensorFlow 1.x.

TensorFlow 1.15 supports GPU acceleration only with compatible NVIDIA GPUs and CUDA versions.

For faster training, it is recommended to use:

* Google Colab GPU
* Kaggle GPU Notebooks
* NVIDIA GPU-enabled machines

Integrated GPUs may result in significantly longer training times.

---

## Common Issues

### ModuleNotFoundError: No module named 'Utilities'

Run the script from the example directory and ensure the repository structure is preserved.

---

### LaTeX / Matplotlib Plotting Error

If you encounter an error similar to:

```text
Expected main, found '\'
```

it is caused by Matplotlib attempting to render LaTeX table environments.

Possible fixes:

1. Comment out the table plotting section.
2. Replace the LaTeX table with plain text.
3. Install a LaTeX distribution such as MiKTeX.

---

### TensorFlow GPU Not Detected

Check available GPUs:

```python
import tensorflow as tf
print(tf.config.list_physical_devices('GPU'))
```

If no GPU is detected, training will run on the CPU.

---

## Notes

* This repository uses TensorFlow 1.15 and Python 3.7 for compatibility with the original PINNs implementation.
* Training times can vary significantly depending on hardware.
* L-BFGS optimization may take substantially longer than Adam optimization.

---

## Reference

M. Raissi, P. Perdikaris, G. E. Karniadakis

"Physics-Informed Neural Networks: A Deep Learning Framework for Solving Forward and Inverse Problems Involving Nonlinear Partial Differential Equations"

https://arxiv.org/abs/1711.10561

---

## License

This project is intended for educational and research purposes.
