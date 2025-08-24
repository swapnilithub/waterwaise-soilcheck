# 🚀 Water Wise - Quick Start Guide

## ⚡ Get Running in 5 Minutes

### Step 1: Install Dependencies
```bash
# Navigate to project directory
cd Water-Foot-Print-main

# Install all required packages
pip install -r requirements.txt
```

### Step 2: Run the Application
```bash
# Start the application
python -m streamlit run main15.py
```

### Step 3: Access the App
- **Automatic**: Browser opens at `http://localhost:8501`
- **Manual**: Navigate to `http://localhost:8501`

---

## 🎯 What You Can Do

### 1. **Create Account & Login**
- Sign up with username, password, and email
- Secure login with password hashing

### 2. **Tabular Analysis** 📊
- Input farm parameters (soil moisture, rainfall, temperature, etc.)
- Get water category predictions (Blue/Green/Grey)
- View probability charts and water calculations

### 3. **Image Analysis** 🖼️
- Upload farm images (JPG, PNG)
- Get instant water category classification
- View confidence scores

### 4. **Farm Recommendations** 🌱
- Enter location (latitude/longitude)
- Select soil type
- Get crop recommendations and water management tips

---

## 🔧 Troubleshooting

### If "streamlit command not found":
```bash
python -m streamlit run main15.py
```

### If packages fail to install:
```bash
pip install --upgrade pip
pip install streamlit pandas numpy scikit-learn tensorflow
```

### If browser doesn't open:
- Manually go to `http://localhost:8501`

---

## 📱 Sample Usage

1. **Sign up** with your details
2. **Login** to access features
3. **Try Tabular Analysis**:
   - Set soil moisture: 0.6
   - Set rainfall: 750 mm
   - Set temperature: 28°C
   - Select crop: wheat
   - Click "Analyze"
4. **View results** and water category predictions

---

## 🆘 Need Help?

- Check the full `DOCUMENTATION.md` for detailed explanations
- Review the `README.md` for project overview
- Ensure all dependencies are installed correctly

---

**Ready to optimize your farm's water usage? Start the application now!** 💧🌾
