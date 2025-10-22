<<<<<<< HEAD
Plant Disease Detection System

This project is a web application built to help farmers and gardeners identify plant diseases by analyzing images of plant leaves. It uses a Deep Learning model to classify the disease and provides the user with a prediction.

The application is built with Streamlit, providing a simple and interactive user interface.

✨ Features

Image-Based-Prediction: Upload an image of a plant leaf (potato, tomato, etc.).

Instant Classification: The app uses a pre-trained Convolutional Neural Network (CNN) to instantly predict if the leaf is healthy or diseased.

Disease Identification: If the leaf is diseased, the model identifies the specific disease (e.g., "Potato___Early_blight", "Tomato___Leaf_Mold").

Confidence Score: Displays the confidence of the model's prediction.

🛠️ Technologies Used

Python: The core programming language.

TensorFlow & Keras: For building, training, and running the deep learning model.

Streamlit: To create and serve the interactive web application.

Pillow (PIL): For image processing and manipulation.

NumPy: For numerical operations and handling image arrays.

🚀 How to Run This Project

Follow these steps to set up and run the project on your local machine.

1. Clone the Repository

git clone [https://github.com/bayyasrinivas/Plant-Disease-Detection-System.git](https://github.com/bayyasrinivas/Plant-Disease-Detection-System.git)
cd Plant-Disease-Detection-System


2. Create and Activate a Virtual Environment

It's highly recommended to use a virtual environment to manage dependencies.

# Create the virtual environment
python -m venv .venv

# Activate it (on Windows PowerShell)
.\.venv\Scripts\Activate.ps1


3. Install Required Libraries

Create a requirements.txt file with the following content:

streamlit
tensorflow
numpy
pillow


Then, install them using pip:

pip install -r requirements.txt


4. Run the Streamlit App

Make sure your pre-trained model file (e.g., plant_disease_model.keras) is in the same directory as your Streamlit script.

streamlit run app.py


Open your web browser and go to http://localhost:8501 to use the application!

🧠 Model Details

The core of this application is a Convolutional Neural Network (CNN) trained on the PlantVillage dataset.

Model Format: The trained model is saved in the .keras format.

Classes: The model is trained to classify 38 different classes, including healthy leaves and various diseases across several plant species.

This README was generated to help you get started. Feel free to update it with more details about your project!
=======
# Plant-Disease-Detection-System
The Plant Disease Detection System uses CNN-based deep learning to identify crop diseases from leaf images with high accuracy. It enables early detection, saves time, reduces human error, and helps farmers take preventive measures. With a user-friendly interface and future IoT/mobile integration, it supports sustainable farming.
>>>>>>> 624512d7d2a4c71fc7e45f206bd006be00ee6bb7
