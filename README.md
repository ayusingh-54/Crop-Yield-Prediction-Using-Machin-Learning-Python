# Crop Yield Prediction Using Machine Learning Python

A comprehensive machine learning project that predicts crop yield based on various environmental and agricultural factors using Python.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Model Performance](#model-performance)
- [Web Application](#web-application)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## 🌾 Overview

This project implements a machine learning solution to predict crop yield per hectare based on multiple factors including:

- Year of cultivation
- Average rainfall (mm per year)
- Pesticides usage (tonnes)
- Average temperature
- Geographic area/country
- Crop type

The model uses various regression algorithms and includes a Flask web application for easy prediction interface.

## ✨ Features

- **Data Analysis & Visualization**: Comprehensive exploratory data analysis with seaborn and matplotlib
- **Data Preprocessing**: Handles missing values, duplicates, and categorical encoding
- **Multiple ML Models**: Comparison of Linear Regression, Lasso, Ridge, and Decision Tree Regressor
- **Model Persistence**: Trained models saved using pickle for deployment
- **Web Interface**: Flask-based web application for real-time predictions
- **Interactive Visualizations**: Country-wise and crop-wise yield analysis

## 📊 Dataset

The dataset (`yield_df.csv`) contains agricultural data with the following features:

- **Year**: Year of cultivation
- **average_rain_fall_mm_per_year**: Annual rainfall in millimeters
- **pesticides_tonnes**: Amount of pesticides used in tonnes
- **avg_temp**: Average temperature
- **Area**: Country/Geographic region
- **Item**: Type of crop
- **hg/ha_yield**: Target variable - Yield per hectare

## 🛠 Technologies Used

- **Python 3.x**
- **Machine Learning**: scikit-learn
- **Data Analysis**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Web Framework**: Flask
- **Frontend**: HTML, CSS, Bootstrap
- **Model Persistence**: pickle

## 🚀 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/ayusingh-54/Crop-Yield-Prediction-Using-Machin-Learning-Python.git
   cd Crop-Yield-Prediction-Using-Machin-Learning-Python
   ```

2. **Install required packages**

   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn flask
   ```

3. **Ensure dataset is available**
   - Make sure `yield_df.csv` is in the project directory

## 💻 Usage

### Running the Jupyter Notebook

1. Open `CropYield-Prediction.ipynb` in Jupyter Notebook or JupyterLab
2. Run all cells to:
   - Perform data analysis
   - Train multiple models
   - Generate visualizations
   - Create pickle files for deployment

### Running the Web Application

1. **Start the Flask server**

   ```bash
   python app.py
   ```

2. **Access the application**
   - Open your browser and go to `http://localhost:5000`
   - Fill in the form with crop parameters
   - Click "Predict" to get yield prediction

### Making Predictions Programmatically

```python
import pickle
import numpy as np

# Load models
dtr = pickle.load(open('dtr.pkl', 'rb'))
preprocessor = pickle.load(open('preprocessor.pkl', 'rb'))

# Example prediction
def predict_yield(year, rainfall, pesticides, temp, area, item):
    features = np.array([[year, rainfall, pesticides, temp, area, item]], dtype=object)
    transformed_features = preprocessor.transform(features)
    prediction = dtr.predict(transformed_features)
    return prediction[0]

# Usage example
result = predict_yield(2020, 1200.0, 150.0, 25.5, 'India', 'Rice')
print(f"Predicted yield: {result} hg/ha")
```

## 📈 Model Performance

The project evaluates multiple regression models:

| Model                       | Mean Absolute Error  | R² Score           |
| --------------------------- | -------------------- | ------------------ |
| Linear Regression           | X.XX                 | X.XX               |
| Lasso Regression            | X.XX                 | X.XX               |
| Ridge Regression            | X.XX                 | X.XX               |
| **Decision Tree Regressor** | **Best Performance** | **Selected Model** |

_Note: Run the notebook to see actual performance metrics_

## 🌐 Web Application

The Flask web application provides:

- **User-friendly interface** with Bootstrap styling
- **Real-time predictions** based on user input
- **Form validation** for all required parameters
- **Responsive design** for various screen sizes

### Input Parameters:

- Year (numeric)
- Average rainfall in mm per year (numeric)
- Pesticides usage in tonnes (numeric)
- Average temperature (numeric)
- Area/Country (text)
- Crop type (text)

## 📁 Project Structure

```
Crop-Yield-Prediction-Using-Machine-Learning-Python/
│
├── CropYield-Prediction.ipynb    # Main analysis notebook
├── app.py                        # Flask web application
├── index.html                    # Frontend template
├── yield_df.csv                  # Dataset
├── dtr.pkl                       # Trained Decision Tree model
├── preprocessor.pkl              # Data preprocessing pipeline
└── README.md                     # Project documentation
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 👨‍💻 Author

**Ayush Singh**

- GitHub: [@ayusingh-54](https://github.com/ayusingh-54)
- Email: ayush.singh@example.com

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Thanks to the agricultural data providers
- Inspiration from real-world farming challenges
- Open source machine learning community

---

⭐ Star this repository if you found it helpful!
