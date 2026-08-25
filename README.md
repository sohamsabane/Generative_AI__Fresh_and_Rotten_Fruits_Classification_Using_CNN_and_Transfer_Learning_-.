# Fresh and Rotten Fruits Classification Using CNN and Transfer Learning

## Objective

The primary objective of this project is to classify fruits as fresh or rotten using deep learning and image classification techniques. Two different approaches are implemented and compared: a custom Convolutional Neural Network (CNN) and Transfer Learning using MobileNetV2.

The project focuses on understanding how CNNs can be used for image classification and how a pretrained model can improve classification performance.

---

## Dataset & Task

- **Dataset:** Fresh and Rotten Fruits Dataset
- **Task:** Multi-class Image Classification
- **Number of Classes:** 6
- **Image Size:** 128 × 128 pixels

The dataset contains images belonging to six different categories:

- Fresh Apple
- Fresh Banana
- Fresh Orange
- Rotten Apple
- Rotten Banana
- Rotten Orange

The images are resized to 128 × 128 pixels before being given to the models.

---

## Methodology

### 1. Custom CNN Architecture

- **Input:** 128 × 128 RGB images
- **Convolution Layer:** 32 filters
- **Max Pooling**
- **Convolution Layer:** 64 filters
- **Max Pooling**
- **Flatten Layer**
- **Dense Layer:** 64 neurons
- **Output Layer:** 6 neurons with Softmax activation

The custom CNN is trained from scratch and is used as the baseline model for comparison.

### 2. Transfer Learning using MobileNetV2

The second approach uses **MobileNetV2 with pretrained ImageNet weights**.

The MobileNetV2 base model is kept frozen and a new classification head is added:

- **Global Average Pooling**
- **Dense Layer:** 128 neurons
- **Dropout:** 0.3
- **Output Layer:** 6 neurons with Softmax activation

Transfer learning allows the model to use features that were already learned from the ImageNet dataset.

### 3. Training

Both models are trained using the following configuration:

- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Cross-Entropy
- **Batch Size:** 32
- **Epochs:** 5
- **Image Size:** 128 × 128

---

## Model Evaluation

The models are evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score

### Results

| Metric | Custom CNN | MobileNetV2 |
| :--- | :---: | :---: |
| Accuracy | 93.29% | **99.48%** |
| Precision | 94.22% | **99.48%** |
| Recall | 93.02% | **99.44%** |
| F1-Score | 93.46% | **99.46%** |

MobileNetV2 achieved better performance than the custom CNN across all the evaluation metrics.

---

## Feature Map Visualization

Feature maps from different layers of MobileNetV2 are visualized to understand how the model extracts features from fruit images.

The visualization helps in observing the patterns and features learned by the pretrained network at different stages.

---

## Repository Structure

- `Fresh_and_Rotten_Fruits_Classification_Using_CNN_and_Transfer_Learning.ipynb`: Main Jupyter Notebook containing the dataset preparation, model implementation, training, evaluation and visualizations.
- `README.md`: Project documentation.

---

## Execution and Testing

To run this project:

1. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
2. Download and prepare the Fresh and Rotten Fruits dataset.
3. Make sure the required Python libraries are installed.
4. Run the notebook cells sequentially.
5. Train the Custom CNN model.
6. Train the MobileNetV2 transfer learning model.
7. Compare the performance of both models using the evaluation metrics.

Required libraries include:

- `tensorflow`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`

---

## Conclusion

The project compares a custom CNN with a MobileNetV2 transfer learning approach for fresh and rotten fruit classification.

The Custom CNN achieved an accuracy of **93.29%**, while MobileNetV2 achieved **99.48%** accuracy.

The results show that the MobileNetV2 transfer learning approach performed better for this classification task.

---

## Team Members

- Rushikesh Hande
- Soham Sabane
- Yadnesh Tayade

---

## Project

**Fresh and Rotten Fruits Classification Using CNN and Transfer Learning**
