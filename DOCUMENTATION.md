# Water Wise: Comprehensive Documentation
## A Farmer-Centric Classification System for Water Footprint

---

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Installation Guide](#installation-guide)
4. [How to Run](#how-to-run)
5. [Code Walkthrough](#code-walkthrough)
6. [Features & Functionality](#features--functionality)
7. [Data Flow](#data-flow)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Project Overview

**Water Wise** is a comprehensive machine learning-powered web application designed to help farmers optimize their water usage through intelligent analysis and recommendations. The system classifies water footprints into three categories (Blue, Green, Grey) and provides location-based crop recommendations.

### Key Features:
- **Water Classification**: ML-powered prediction of water categories
- **Image Analysis**: Farm image classification for water assessment
- **Crop Recommendations**: Location-based farming suggestions
- **User Authentication**: Secure login/signup system
- **Interactive Dashboard**: Modern Streamlit-based interface

---

## 🏗️ System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   (Streamlit)   │◄──►│   (Python ML)   │◄──►│   (SQLite)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   User Input    │    │   ML Models     │    │   User Data     │
│   - Parameters  │    │   - Random Forest│    │   - Credentials │
│   - Images      │    │   - SVM         │    │   - Predictions │
│   - Location    │    │   - Neural Net  │    │   - History     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 🔧 Installation Guide

### Prerequisites
- Python 3.8 or higher
- Windows/Linux/macOS
- 4GB+ RAM recommended
- Internet connection for package installation

### Step 1: Clone/Download Project
```bash
# Navigate to project directory
cd Water-Foot-Print-main
```

### Step 2: Install Dependencies
```bash
# Install all required packages
pip install -r requirements.txt
```

**Required Packages:**
- `streamlit>=1.28.0` - Web application framework
- `pandas>=1.5.0` - Data manipulation
- `numpy>=1.21.0` - Numerical computing
- `scikit-learn>=1.0.0` - Machine learning
- `tensorflow>=2.10.0` - Deep learning
- `matplotlib>=3.5.0` - Data visualization
- `seaborn>=0.11.0` - Statistical visualization
- `xgboost>=1.5.0` - Gradient boosting
- `lightgbm>=3.3.0` - Light gradient boosting
- `Pillow>=8.0.0` - Image processing

---

## 🚀 How to Run

### Method 1: Using Python Module (Recommended)
```bash
# Navigate to project directory
cd Water-Foot-Print-main

# Run the application
python -m streamlit run main15.py
```

### Method 2: Direct Streamlit Command
```bash
# If streamlit is in PATH
streamlit run main15.py
```

### Access the Application
1. **Automatic**: Browser opens automatically at `http://localhost:8501`
2. **Manual**: Navigate to `http://localhost:8501` in your browser

---

## 📖 Code Walkthrough

### 1. Import Statements (Lines 1-30)
```python
import streamlit as st          # Web framework for creating the UI
import pandas as pd             # Data manipulation and analysis
import numpy as np              # Numerical computing
from sklearn.model_selection import train_test_split, cross_val_score, GridSearchCV
from sklearn.preprocessing import StandardScaler, OneHotEncoder, LabelEncoder
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier, VotingClassifier
from sklearn.svm import SVC
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
import matplotlib.pyplot as plt  # Plotting library
import seaborn as sns           # Statistical visualization
from PIL import Image           # Image processing
import tensorflow as tf         # Deep learning framework
from tensorflow.keras.applications import EfficientNetB0, ResNet50
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Flatten, Dropout, BatchNormalization
import sqlite3                  # Database management
import hashlib                  # Password hashing
import xgboost as xgb           # Gradient boosting
from lightgbm import LGBMClassifier
import joblib                   # Model persistence
```

### 2. Database Configuration (Lines 31-150)
```python
# Enhanced crop database with climate-based categorization
CROP_DATABASE = {
    "tropical": {
        "primary": ["rice", "sugarcane", "banana"],
        "secondary": ["coconut", "coffee", "cassava"],
        "seasonal": ["pineapple", "mango", "papaya"]
    },
    "subtropical": {
        "primary": ["cotton", "citrus", "tobacco"],
        "secondary": ["corn", "soybean", "tea"],
        "seasonal": ["peach", "lychee", "longan"]
    },
    # ... more climate zones
}

# Climate patterns with environmental parameters
CLIMATE_PATTERNS = {
    "tropical": {
        "avg_temp": (25, 35),
        "rainfall": (2000, 3000),
        "humidity": (70, 90),
        "soil_ph": (5.5, 6.5),
        "sunshine_hours": (10, 12),
        "wind_speed": (5, 15)
    },
    # ... more climate patterns
}

# Soil characteristics for recommendations
SOIL_CHARACTERISTICS = {
    "sandy": {
        "water_retention": "low",
        "drainage": "high", 
        "nutrient_retention": "low",
        "aeration": "high",
        "ph_range": (5.5, 7.0),
        "organic_matter": (1, 3),
        "recommended_crops": ["carrots", "potatoes", "peanuts"]
    },
    # ... more soil types
}
```

### 3. Authentication Manager Class (Lines 151-220)
```python
class AuthManager:
    def __init__(self):
        self.init_db()  # Initialize SQLite database
        
    def init_db(self):
        # Create users table if it doesn't exist
        conn = sqlite3.connect('users.db')
        c = conn.cursor()
        c.execute('''CREATE TABLE IF NOT EXISTS users
                     (username TEXT PRIMARY KEY, 
                      password TEXT,
                      email TEXT,
                      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP)''')
        conn.commit()
        conn.close()

    def hash_password(self, password):
        # Secure password hashing using SHA-256
        return hashlib.sha256(password.encode()).hexdigest()

    def add_user(self, username, password, email):
        # Add new user to database
        conn = sqlite3.connect('users.db')
        c = conn.cursor()
        try:
            c.execute("INSERT INTO users (username, password, email) VALUES (?,?,?)", 
                     (username, self.hash_password(password), email))
            conn.commit()
            return True
        except sqlite3.IntegrityError:
            return False  # Username already exists
        finally:
            conn.close()

    def verify_user(self, username, password):
        # Verify user credentials
        conn = sqlite3.connect('users.db')
        c = conn.cursor()
        c.execute("SELECT password FROM users WHERE username=?", (username,))
        result = c.fetchone()
        conn.close()
        if result and result[0] == self.hash_password(password):
            return True
        return False
```

### 4. Water Footprint Analyzer Class (Lines 221-450)
```python
class WaterFootprintAnalyzer:
    def __init__(self, dataset_path):
        self.dataset = pd.read_csv(dataset_path)  # Load training data
        self.X = None  # Features
        self.y = None  # Target variable
        self.model = None  # Trained ML model
        self.preprocessor = None  # Data preprocessor
        self.image_model = None  # Image classification model

    def advanced_preprocessing(self):
        # Define numeric and categorical features
        numeric_features = [
            'soil_moisture', 'rainfall', 'temperature', 
            'irrigation_frequency', 'land_slope', 
            'organic_matter_content'
        ]
        categorical_features = ['crop_type']

        # Create preprocessing pipeline
        self.preprocessor = ColumnTransformer(
            transformers=[
                ('num', Pipeline([
                    ('scaler', StandardScaler())  # Normalize numeric features
                ]), numeric_features),
                ('cat', OneHotEncoder(handle_unknown='ignore'), categorical_features)
            ])

        # Prepare features and target
        self.X = self.dataset.drop('water_category', axis=1)
        self.y = self.dataset['water_category']

        # Split data with stratification
        self.X_train, self.X_test, self.y_train, self.y_test = train_test_split(
            self.X, self.y, 
            test_size=0.2, 
            random_state=42, 
            stratify=self.y
        )

        return self.preprocessor

    def train_multiple_models(self):
        # Define multiple ML models to compare
        models = [
            ('Random Forest', RandomForestClassifier(
                n_estimators=200,
                max_depth=15,
                min_samples_split=5,
                min_samples_leaf=2,
                random_state=42
            )),
            ('Gradient Boosting', GradientBoostingClassifier(
                n_estimators=250,
                learning_rate=0.1,
                max_depth=5,
                random_state=42
            )),
            ('SVM', SVC(
                kernel='rbf', 
                probability=True, 
                C=1.0, 
                random_state=42
            ))
        ]

        best_model = None
        best_accuracy = 0
        results = []

        # Train and evaluate each model
        for name, model in models:
            pipeline = Pipeline([
                ('preprocessor', self.preprocessor),
                ('classifier', model)
            ])

            pipeline.fit(self.X_train, self.y_train)
            accuracy = pipeline.score(self.X_test, self.y_test)
            
            # Store results and track best model
            results.append({
                'Model': name,
                'Accuracy': accuracy,
                'Precision': classification_report(self.y_test, pipeline.predict(self.X_test), output_dict=True)['weighted avg']['precision'],
                'Recall': classification_report(self.y_test, pipeline.predict(self.X_test), output_dict=True)['weighted avg']['recall'],
                'F1-Score': classification_report(self.y_test, pipeline.predict(self.X_test), output_dict=True)['weighted avg']['f1-score']
            })

            if accuracy > best_accuracy:
                best_accuracy = accuracy
                self.model = pipeline

        return pd.DataFrame(results), self.model

    def predict_water_category(self, sample_data):
        # Make predictions on new data
        sample_df = pd.DataFrame([sample_data])
        probabilities = self.model.predict_proba(sample_df)[0]
        predicted_class = np.argmax(probabilities)
        return predicted_class, probabilities

    def load_image_model(self):
        # Load pre-trained ResNet50 for image classification
        base_model = ResNet50(weights='imagenet', include_top=False, input_shape=(224, 224, 3))
        model = Sequential([
            base_model,
            Flatten(),
            Dense(256, activation='relu'),
            Dense(3, activation='softmax')  # 3 water categories
        ])
        model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
        self.image_model = model
        return model

    def predict_image_category(self, uploaded_image):
        # Classify uploaded farm images
        if self.image_model is None:
            st.error("Image model not loaded!")
            return None

        try:
            # Preprocess image
            image = Image.open(uploaded_image)
            image = image.resize((224, 224))
            image = np.array(image) / 255.0
            image = np.expand_dims(image, axis=0)

            # Make prediction
            predictions = self.image_model.predict(preprocess_input(image))
            predicted_class = np.argmax(predictions, axis=1)
            
            categories = ["Blue Water", "Green Water", "Grey Water"]
            predicted_category = categories[predicted_class[0]]

            return predicted_category, predictions[0]

        except Exception as e:
            st.error(f"Error during image prediction: {str(e)}")
            return None, None
```

### 5. Helper Functions (Lines 451-500)
```python
def determine_climate_zone(latitude):
    """Determine climate zone based on latitude"""
    if -23.5 <= latitude <= 23.5:
        return "tropical"
    elif (23.5 < latitude <= 35) or (-35 <= latitude < -23.5):
        return "subtropical"
    elif (35 < latitude <= 50) or (-50 <= latitude < -35):
        return "temperate"
    elif (latitude > 50) or (latitude < -50):
        return "arid"
    else:
        return "mediterranean"

def get_location_based_crops(latitude, longitude):
    """Get suitable crops based on location"""
    climate_zone = determine_climate_zone(latitude)
    return CROP_DATABASE[climate_zone]

def get_weather_data(latitude, longitude):
    """Simulate weather data based on location"""
    climate_zone = determine_climate_zone(latitude)
    patterns = CLIMATE_PATTERNS[climate_zone]
    
    current_temp = np.random.uniform(patterns["avg_temp"][0], patterns["avg_temp"][1])
    current_rainfall = np.random.uniform(patterns["rainfall"][0], patterns["rainfall"][1])
    current_humidity = np.random.uniform(patterns["humidity"][0], patterns["humidity"][1])
    
    return {
        "temperature": round(current_temp, 1),
        "rainfall": round(current_rainfall, 1),
        "humidity": round(current_humidity, 1),
        "climate_zone": climate_zone
    }
```

### 6. Main Application Function (Lines 501-685)
```python
def main():
    # Configure Streamlit page
    st.set_page_config(
        page_title="Water Wise: A Farmer-Centric Classification System for Water Footprint", 
        page_icon="💧", 
        layout="wide"
    )
    
    # Initialize session state
    if 'logged_in' not in st.session_state:
        st.session_state.logged_in = False
    if 'username' not in st.session_state:
        st.session_state.username = None

    auth_manager = AuthManager()

    # Main application logic
    if st.session_state.logged_in:
        # User is logged in - show main interface
        st.title("💧 Water Wise: A Farmer-Centric Classification System for Water Footprint")
        
        # Navigation sidebar
        page = st.sidebar.selectbox("Select Analysis Type", 
                                  ["Tabular Analysis", "Image Analysis", "Farm Recommendations"])
        
        if page == "Tabular Analysis":
            # Tabular data analysis section
            analyzer = WaterFootprintAnalyzer('extended_farmland_water_dataset.csv')
            analyzer.advanced_preprocessing()
            model_results, best_model = analyzer.train_multiple_models()
            
            # Input forms for environmental parameters
            col1, col2 = st.columns(2)
            with col1:
                soil_moisture = st.slider('Soil Moisture', 0.3, 0.9, 0.6, step=0.01)
                rainfall_mm = st.number_input('Rainfall (mm per hectare)', 500, 1500, 750)
                temperature = st.number_input('Temperature (°C)', 20.0, 35.0, 28.5, step=0.1)
            
            with col2:
                crop_type = st.selectbox('Crop Type', ['wheat', 'rice', 'corn', 'soybean', 'cotton'])
                irrigation_frequency = st.number_input('Irrigation Frequency', 1, 5, 3)
                land_slope = st.number_input('Land Slope', 0.0, 0.2, 0.05, step=0.01)
                organic_matter = st.number_input('Organic Matter Content', 1.0, 5.0, 3.2, step=0.1)
            
            hectares = st.number_input('Land Area (Hectares)', min_value=1, max_value=100, value=10)

            if st.button('Analyze'):
                # Make prediction and display results
                sample_data = {
                    'soil_moisture': soil_moisture,
                    'rainfall': rainfall_mm,
                    'temperature': temperature,
                    'crop_type': crop_type,
                    'irrigation_frequency': irrigation_frequency,
                    'land_slope': land_slope,
                    'organic_matter_content': organic_matter
                }

                predicted_class, probabilities = analyzer.predict_water_category(sample_data)
                categories = ["Blue Water", "Green Water", "Grey Water"]

                st.success(f'Predicted Water Category: {categories[predicted_class]}')

                # Create visualization
                fig, ax = plt.subplots(figsize=(8, 5))
                ax.bar(categories, probabilities, color=['blue', 'green', 'grey'])
                ax.set_ylabel('Probability')
                ax.set_title('Water Category Prediction Probabilities')
                st.pyplot(fig)

        elif page == "Image Analysis":
            # Image analysis section
            analyzer = WaterFootprintAnalyzer('extended_farmland_water_dataset.csv')
            analyzer.load_image_model()
            
            uploaded_image = st.file_uploader("Upload Farm Image", type=['jpg', 'jpeg', 'png'])
            
            if uploaded_image:
                predicted_category, probabilities = analyzer.predict_image_category(uploaded_image)
                if predicted_category:
                    st.image(uploaded_image, caption="Analyzed Image", use_container_width=True)
                    st.success(f"Predicted Water Category: {predicted_category}")
                    
                    # Display probability chart
                    categories = ['Blue Water', 'Green Water', 'Grey Water']
                    fig, ax = plt.subplots()
                    ax.bar(categories, probabilities, color=['blue', 'green', 'grey'])
                    ax.set_title('Water Category Probabilities')
                    st.pyplot(fig)

        elif page == "Farm Recommendations":
            # Farm recommendations section
            col1, col2 = st.columns(2)
            with col1:
                latitude = st.number_input("Latitude", -90.0, 90.0, 0.0)
                longitude = st.number_input("Longitude", -180.0, 180.0, 0.0)
            with col2:
                soil_type = st.selectbox("Soil Type", ["sandy", "clay", "loam"])
            
            if st.button("Get Recommendations"):
                weather_data = get_weather_data(latitude, longitude)
                suitable_crops = get_location_based_crops(latitude, longitude)
                
                # Display recommendations
                st.subheader("Climate Analysis")
                col1, col2, col3 = st.columns(3)
                with col1:
                    st.metric("Temperature", f"{weather_data['temperature']}°C")
                with col2:
                    st.metric("Rainfall", f"{weather_data['rainfall']} mm")
                with col3:
                    st.metric("Humidity", f"{weather_data['humidity']}%")
                
                st.subheader("Recommended Crops")
                st.write(suitable_crops)

    else:
        # User is not logged in - show authentication
        auth_manager.render_auth_ui()

if __name__ == "__main__":
    main()
```

---

## 🎨 Features & Functionality

### 1. User Authentication System
- **Secure Login/Signup**: SHA-256 password hashing
- **Session Management**: Persistent login state
- **SQLite Database**: User data storage

### 2. Tabular Analysis
- **Input Parameters**: Soil moisture, rainfall, temperature, crop type, etc.
- **ML Prediction**: Water category classification (Blue/Green/Grey)
- **Visualization**: Probability charts and water distribution graphs
- **Water Calculations**: Total water requirements and irrigation needs

### 3. Image Analysis
- **Image Upload**: Support for JPG, JPEG, PNG formats
- **Deep Learning**: ResNet50-based image classification
- **Real-time Prediction**: Instant water category assessment
- **Confidence Scores**: Probability distribution visualization

### 4. Farm Recommendations
- **Location-based**: Latitude/longitude input
- **Climate Analysis**: Automatic climate zone detection
- **Crop Suggestions**: Suitable crops based on location
- **Soil Management**: Tips for different soil types
- **Water Management**: Irrigation recommendations

---

## 🔄 Data Flow

```
1. User Input → 2. Data Preprocessing → 3. ML Model → 4. Prediction → 5. Visualization
     ↓              ↓                    ↓           ↓              ↓
  Parameters    StandardScaler    Random Forest   Probabilities   Charts
  Images        OneHotEncoder     SVM             Categories      Graphs
  Location      Feature Eng.      Neural Net      Confidence      Metrics
```

### Detailed Flow:
1. **Input Collection**: User provides parameters, images, or location
2. **Data Validation**: Check input ranges and formats
3. **Preprocessing**: Scale numeric features, encode categorical variables
4. **Model Inference**: Apply trained ML models
5. **Post-processing**: Calculate probabilities and confidence scores
6. **Visualization**: Create charts and graphs
7. **Recommendations**: Generate actionable insights

---

## 🛠️ Troubleshooting

### Common Issues:

#### 1. "streamlit command not found"
**Solution:**
```bash
# Use Python module approach
python -m streamlit run main15.py
```

#### 2. Package Installation Errors
**Solution:**
```bash
# Upgrade pip first
pip install --upgrade pip

# Install packages individually
pip install streamlit pandas numpy scikit-learn
pip install tensorflow matplotlib seaborn
```

#### 3. Database Connection Errors
**Solution:**
- Ensure `users.db` file has write permissions
- Check if SQLite is properly installed

#### 4. Memory Issues with Large Images
**Solution:**
- Resize images before upload
- Use smaller image formats (JPEG instead of PNG)

#### 5. Model Loading Errors
**Solution:**
- Ensure all dependencies are installed
- Check internet connection for model downloads

### Performance Optimization:
- **RAM Usage**: Close other applications if using large datasets
- **Processing Speed**: Use smaller image sizes for faster analysis
- **Browser**: Use modern browsers (Chrome, Firefox, Edge)

---

## 📊 Dataset Information

### Training Data:
- **File**: `extended_farmland_water_dataset.csv`
- **Features**: 7 input parameters
- **Target**: Water category (Blue/Green/Grey)
- **Size**: 1000+ samples
- **Format**: CSV with headers

### Features:
- `soil_moisture`: Soil moisture content (0.3-0.9)
- `rainfall`: Rainfall in mm per hectare (500-1500)
- `temperature`: Temperature in Celsius (20-35)
- `crop_type`: Type of crop (categorical)
- `irrigation_frequency`: Irrigation frequency (1-5)
- `land_slope`: Land slope percentage (0-0.2)
- `organic_matter_content`: Organic matter content (1-5)

---

## 🔮 Future Enhancements

1. **Real-time Weather Integration**: API-based weather data
2. **Mobile Application**: React Native or Flutter app
3. **Advanced Analytics**: Time series analysis and trends
4. **Multi-language Support**: Internationalization
5. **Cloud Deployment**: AWS/Azure hosting
6. **API Development**: RESTful API for third-party integration

---

## 📞 Support

For technical support or questions:
1. Check the troubleshooting section above
2. Review the code comments for specific functionality
3. Ensure all dependencies are properly installed
4. Verify system requirements are met

---

**Water Wise** - Empowering farmers with intelligent water management solutions! 💧🌱
