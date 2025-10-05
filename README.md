# 🚀 AI Planet Explore: NASA Exoplanet Detection System (2025)
**Challenge:** NASA Exoplanet Challenge 2025  
**Date:** October 05, 2025

---

## 🛰️ Overview
AI Planet Explore is an end-to-end AI system for detecting and classifying exoplanet candidates using data from NASA’s Kepler, K2, and TESS missions.  
The project applies PCA-based dimensionality reduction, SARIMAX time-series modeling, and ensemble machine learning for high-accuracy classification.

---

## 📦 Contents
```
/models          → Trained models (.pkl, .h5)
/notebooks       → Preprocessing and training pipeline
/api             → FastAPI backend for predictions
/ui              → Frontend web interface
/docs            → Project report (PDF/Word)
```

---

## ⚙️ Installation
```bash
git clone https://github.com/<YourUsername>/AI-Planet-Explore.git
cd AI-Planet-Explore
pip install -r requirements.txt
```

---

## ▶️ Run the API
```bash
uvicorn api:app --reload
```
Then open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) to test predictions.

---

## 💡 Example Request
```json
{
  "data": [
    {"k2_k2pandc_2025_10_04_00_34_33_1_PCA1": 0.23,
      "tess_toi_2025_10_04_00_34_02_PCA4": 0.58}
  ]
}
```

---

## 🌐 Web Interface
The **AI Planet Explore UI** allows:
- Uploading CSV data  
- Single prediction inputs  
- Real-time classification visualization  

---

## 📊 Results Summary
| Model | Accuracy | AUC | F1-Score |
|-------|-----------|-----|----------|
| Random Forest | 0.94 | 0.96 | 0.93 |
| XGBoost | 0.95 | 0.97 | 0.94 |
| LightGBM | 0.94 | 0.96 | 0.93 |
| ANN | 0.93 | 0.95 | 0.92 |
| **Ensemble** | **0.96+** | **0.98** | **0.95+** |

---

## 📄 Documentation
Full project report:  
📘 [Download AI_Planet_Explore_Report_Final.pdf](https://drive.google.com/drive/folders/YOUR_PUBLIC_LINK)

---

## 🪐 Acknowledgments
NASA, Kepler, K2, and TESS missions for open data access and support to scientific research.
"# nasa_exoplanet_final_clean_" 
