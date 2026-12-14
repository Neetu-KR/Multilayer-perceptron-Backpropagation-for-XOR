# Experiment 3: Multilayer Perceptron (MLP) with Backpropagation for XOR

## Aim
To design, implement, and evaluate a Multilayer Perceptron (MLP) trained with backpropagation to solve the non-linearly separable XOR logic gate problem using both a scratch NumPy implementation and a TensorFlow/Keras model.

## Folder Structure
```text
experiment-3-mlp-xor/
├── README.md
├── requirements.txt
├── experiment_3_xor_mlp.py
└── outputs/
    └── xor_mlp_experiment_outputs.png
Setup and Run
Install dependencies:

Bash
pip install -r requirements.txt
Run the script:

Bash
python experiment_3_xor_mlp.py
Dataset Summary
Dataset: Synthetic XOR truth table (4 states) and noisy XOR points (400 samples, 2 features, 2 classes)

Split: 70% training, 15% validation, 15% testing

Model Architecture and Parameters
Input Layer: 2 inputs (0 parameters)

Hidden Layer: 2 units (tanh / sigmoid) -> (2 * 2) + 2 = 6 parameters

Output Layer: 1 unit (sigmoid) -> (2 * 1) + 1 = 3 parameters

Total Trainable Parameters: 9

Key Results
2–2–1 MLP (tanh + Adam): 100.00% train, validation, and test accuracy on the sample run

Visualization: Saved at outputs/xor_mlp_experiment_outputs.png (dataset plot, loss/accuracy curves, confusion matrix, and decision boundary)



