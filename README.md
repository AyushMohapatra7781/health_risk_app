# 🏥 HealthGuard AI — Predictive Health Risk Analysis

A full-stack web application that predicts a user's risk for **5 major health conditions** using machine learning models trained on 17 clinical parameters. Built with Python, Flask, and MySQL.

---

## 🔍 Features

- Predicts risk for **Diabetes, Heart Disease, Hypertension, Stroke, and Obesity**
- Uses **Gradient Boosting** and **Random Forest** models achieving **83%–91% accuracy**
- **8 RESTful API endpoints** for patient management, risk scoring, and analytics
- Responsive **Single Page Application (SPA)** dashboard with risk visualizations
- Automated **clinical alerts** and personalized health recommendations
- Sub-500 ms inference time per assessment

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, REST API |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| ML Models | Scikit-learn, Gradient Boosting, Random Forest |
| Version Control | Git |

---

## 📁 Project Structure

```
health_risk_app/
├── main.py              # Flask app entry point & API routes
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variable template
└── .gitignore
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/AyushMohapatra7781/health_risk_app.git
cd health_risk_app
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
```bash
cp .env.example .env
```
Edit `.env` and fill in your database credentials and secret key:
```
DB_HOST=localhost
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=healthguard_db
SECRET_KEY=your_secret_key
```

### 5. Set up the MySQL database
```bash
mysql -u root -p
CREATE DATABASE healthguard_db;
```

### 6. Run the application
```bash
python main.py
```
Visit `http://localhost:5000` in your browser.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/patient/register` | Register a new patient |
| `GET` | `/api/patient/<id>` | Get patient details |
| `POST` | `/api/risk/assess` | Run health risk assessment |
| `GET` | `/api/risk/history/<id>` | Get past assessments |
| `GET` | `/api/analytics/summary` | Dashboard analytics |
| `PUT` | `/api/patient/update/<id>` | Update patient info |
| `DELETE` | `/api/patient/delete/<id>` | Delete patient record |
| `GET` | `/api/health` | API health check |

---

## 🤖 ML Model Details

| Condition | Model | Accuracy |
|---|---|---|
| Diabetes | Gradient Boosting | ~88% |
| Heart Disease | Random Forest | ~91% |
| Hypertension | Gradient Boosting | ~85% |
| Stroke | Random Forest | ~83% |
| Obesity | Gradient Boosting | ~87% |

**Input Parameters (17 total):** Age, Gender, BMI, Blood Pressure (Systolic/Diastolic), Glucose Level, Cholesterol, Smoking Status, Physical Activity, Family History, HbA1c, Heart Rate, Waist Circumference, Alcohol Consumption, Diet Score, Sleep Hours, Stress Level.

---

## 📊 Dashboard

The SPA dashboard provides:
- **Risk Score Visualization** — color-coded risk levels per condition
- **Clinical Alerts** — automated flags for high-risk assessments
- **Health Recommendations** — personalized advice based on risk profile
- **Patient History** — track risk changes over time

---

## 🚀 Future Improvements

- [ ] Add JWT-based authentication
- [ ] Deploy on AWS / Render
- [ ] Add more disease classifiers (CKD, PCOS)
- [ ] Mobile-responsive UI improvements
- [ ] Export reports as PDF

---

## 👨‍💻 Author

**Ayush Mohapatra**
- GitHub: [@AyushMohapatra7781](https://github.com/AyushMohapatra7781)
- LinkedIn: [linkedin.com/in/ayushmohapatra7781](https://www.linkedin.com/in/ayushmohapatra7781/)
- Email: ayushmohapatra77813@gmail.com

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
