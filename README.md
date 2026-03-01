**🍽️ Food Recognition \& Calorie Estimation using Deep Learning**

**📌 Project Overview**



This project focuses on building a deep learning–based system that can recognize food items from images and estimate their calorie content. The model helps users track dietary intake and make informed food choices by automatically identifying food from images.



The solution uses transfer learning with MobileNetV2 and the Food-101 dataset, achieving efficient and accurate food classification across 101 categories.



**🎯 Objectives**



Recognize food items from input images



Classify images into one of 101 food categories



Provide a foundation for estimating calorie values per food item



Save trained models and results for reuse without retraining



**🗂️ Dataset**



**Dataset Name:** Food-101



**Total Classes:** 101



**Images:** ~100,000 food images



**Structure:**



food-101/

└── images/

&nbsp;   ├── pizza/

&nbsp;   ├── burger/

&nbsp;   ├── sushi/

&nbsp;   └── ...



**🧠 Model Architecture**



Base Model: MobileNetV2 (pretrained on ImageNet)



Approach: Transfer Learning



Custom Layers:



GlobalAveragePooling2D



Dense layer with Softmax activation



Loss Function: Sparse Categorical Crossentropy



Optimizer: Adam



**⚙️ Technologies Used**



Python



TensorFlow / Keras



NumPy



Matplotlib



Jupyter Notebook



**📁 Project Structure**

PRODIGY\_ML\_05/

├── dataset/

│   └── food-101/

│       └── images/

├── results/

│   ├── model/

│   │   └── food\_model.h5

│   ├── plots/

│   │   └── accuracy.png

│   └── predictions/

│       └── prediction.txt

├── food\_recognition\_calorie\_estimation.ipynb

└── README.md

**📊 Results**



Successfully trained a food classification model on 101 classes



Generated accuracy and validation accuracy plots



Saved trained model for reuse without retraining



Implemented image-based food prediction



**🚀 How to Run the Project**



Place the Food-101 dataset inside the dataset folder



Open the Jupyter Notebook



Run cells in order (imports → data loading → model → training)



Use saved model for prediction without retraining



**📌 Conclusion**



This project demonstrates the effective use of transfer learning for real-world image classification tasks. It can be further extended by integrating a nutritional database to calculate exact calorie values per food item.

