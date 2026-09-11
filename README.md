# 🏥 HASTURE — HOSPITAL INVENTORY & DEMAND INTELLIGENCE

### **Django-Based Hospital Management Platform with Inventory Analytics, Demand Forecasting & Patient-Level Resource Intelligence**

<p align="center">

**🏥 Hospital Operations** &nbsp; | &nbsp;
**📦 Inventory Intelligence** &nbsp; | &nbsp;
**🤖 GRU Forecasting** &nbsp; | &nbsp;
**🔎 Pattern Mining** &nbsp; | &nbsp;
**📊 Operational Analytics**

</p>

---

## ⭐ PROJECT HIGHLIGHTS

> **HASTURE connects hospital operations with data-driven inventory planning, demand forecasting, patient analytics, and resource utilization.**

| Capability | Implementation |
|---|---|
| 🏥 Hospital Management | Django |
| 📦 Inventory Management | Requests, approvals, allocations & stock tracking |
| 🤖 Demand Forecasting | GRU Neural Network |
| 🔎 Inventory Pattern Mining | Apriori / frequent-itemset mining |
| 💰 Utility Analysis | Quantity × Profit-based analysis |
| 👥 Patient Analytics | Admission, discharge & consulting trends |
| 🛏️ Ward Intelligence | Room availability & occupancy monitoring |
| 👨‍⚕️ Role-Based Access | Hospital, Doctor, Incharge & Inventory Manager |

---

## 📌 PROJECT OVERVIEW

**HASTURE** is a hospital management and analytics platform designed to bring operational workflows and data-driven decision support into one system.

Rather than treating hospital management as a collection of isolated CRUD operations, the project connects:

**Patients → Doctors → Wards → Inventory → Requests → Allocations → Historical Usage → Forecasting → Inventory Patterns**

This creates a practical workflow for understanding how hospital resources are used and how future inventory demand can be anticipated.

---

## 🎯 BUSINESS OBJECTIVE

Hospitals need to manage limited resources while maintaining appropriate availability for patients and departments.

HASTURE focuses on questions such as:

- 📦 Which inventory items are being requested most frequently?
- 📈 What could future inventory demand look like?
- 🔎 Which inventory items frequently occur together for patients?
- 💰 Which inventory items have higher utility based on quantity and profit?
- 🏥 How many ward rooms are available or occupied?
- 👥 How does patient activity change over time?
- 👨‍⚕️ What inventory patterns can be observed across patients under a doctor?

The goal is to transform operational records into **actionable inventory and hospital-management intelligence**.

---

# 🏥 APPLICATION DASHBOARD

The hospital dashboard brings inventory activity, demand forecasting, and ward availability together in a single operational view.

![Hospital Operations Dashboard](images/hospital_dashboard.png)

### What the dashboard communicates

- **Inventory Overview** — historical inventory/request activity
- **Inventory Forecasting** — future demand trend
- **Ward Availability** — available vs. occupied rooms
- **Operational Monitoring** — hospital resources presented through visual KPIs

This is the central interface connecting the management workflow with the analytics layer.

---

# 📦 INVENTORY INTELLIGENCE

HASTURE supports an end-to-end inventory workflow:

```text
Inventory
    ↓
Category Management
    ↓
Hospital / Ward Requests
    ↓
Request Approval
    ↓
Inventory Allocation
    ↓
Patient-Level Usage
    ↓
Historical Analysis
    ↓
Forecasting & Pattern Mining
```

The system therefore provides both **transactional management** and **analytical visibility**.

---

## 🔎 INVENTORY PATTERN DISCOVERY

HASTURE applies **Apriori frequent-itemset mining** to inventory allocations associated with patients under a doctor.

The workflow:

```text
Doctor
   ↓
Associated Patients
   ↓
Patient Inventory Allocations
   ↓
Transaction Construction
   ↓
Transaction Encoding
   ↓
Apriori
   ↓
Frequent Inventory Itemsets
   ↓
Support-Based Patterns
```

### 📊 Example Output

![Inventory Pattern Confidence](images/inventory_pattern_confidence.png)

The application presents inventory-related pattern scores to help identify frequently occurring inventory combinations and usage relationships.

> **Technical note:** The implemented component performs frequent-itemset mining using **Apriori and support**. Although `association_rules` is imported in the project, the reviewed function does not generate association rules.

---

# 🤖 GRU-BASED INVENTORY DEMAND FORECASTING

A **Gated Recurrent Unit (GRU)** neural network is used to model historical inventory-demand sequences and generate future demand estimates.

### Forecasting Pipeline

```text
Historical Monthly Inventory Requests
                ↓
        Data Preparation
                ↓
        Min-Max Scaling
                ↓
       Sequence Creation
                ↓
      Chronological Split
                ↓
          GRU Network
                ↓
        Demand Prediction
                ↓
       Inverse Transformation
                ↓
      Future Demand Forecast
```

### Model Configuration

| Parameter | Configuration |
|---|---|
| Model | GRU Neural Network |
| GRU Units | 50 |
| Output Layer | Dense |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |
| Training Epochs | 50 |
| Batch Size | 1 |
| Sequence Length | 1 |
| Forecast Horizon | 12 months |

### 📈 Forecast Visualization

![GRU Inventory Forecasting](images/gru_forecasting.png)

The standalone forecasting implementation reports a **test MSE of approximately 9.7** for its demonstrated dataset.

**Important:** The standalone `sample.py` / `ample1.py` scripts contain example monthly values, while the Django application passes aggregated inventory-request quantities into the forecasting workflow at runtime. The reported MSE should therefore be interpreted as a result of the demonstrated implementation rather than as a universal production accuracy claim.

---

# 💰 HIGH-UTILITY & OCCUPANCY PATTERN MINING

The project also includes utility-oriented inventory analysis.

The analysis considers inventory value through:

```text
Utility = Quantity × Profit
```

and combines this with occupancy-related information to identify potentially important inventory usage patterns.

### Why this matters

A simple frequency count does not always identify the most operationally important inventory.

Utility-based analysis can help distinguish between:

- frequently used items,
- high-value items,
- inventory with meaningful usage,
- and patterns that may deserve operational attention.

![Utility Scores](images/utility_scores.png)

---

# 👥 PATIENT & DOCTOR ANALYTICS

HASTURE tracks patient activity over time and supports doctor-specific inventory analysis.

The system can work with:

- patient admissions,
- discharge information,
- doctor assignments,
- patient activity trends,
- inventory allocated to patients,
- doctor-level inventory patterns.

### 📊 Patient / Doctor Consulting Trend

![Patient Doctor Consulting Trend](images/patient_doctor_trend.png)

This provides a visual perspective on changes in patient activity over the monitored period.

---

# 🛏️ WARD & ROOM INTELLIGENCE

The hospital dashboard calculates ward-level room availability using:

```text
Total Rooms
     ↓
Occupied Rooms
     ↓
Available Rooms
     ↓
Availability / Occupancy Percentage
```

### Ward Availability

![Ward Availability](images/ward_availability.png)

This allows hospital staff to quickly understand:

- available rooms,
- occupied rooms,
- total capacity,
- and ward-level utilization.

---

# 🧩 SYSTEM CAPABILITIES

| Module | Key Functionality |
|---|---|
| 🏥 Hospital | Dashboard, wards, rooms & operational overview |
| 👨‍⚕️ Doctor | Patient management and patient-specific inventory analysis |
| 👤 Incharge | Hospital operational workflows |
| 📦 Inventory Manager | Inventory, categories, requests and allocations |
| 👥 Patients | Admission, discharge and doctor association |
| 📦 Inventory | Product/category management and stock workflows |
| 📈 Forecasting | Monthly inventory-demand forecasting |
| 🔎 Pattern Mining | Frequent inventory-itemset discovery |
| 💰 Utility Analysis | Inventory utility and occupancy-oriented analysis |

---

# 🗂️ DATA MODEL

The Django application connects operational entities through relationships such as:

```text
Hospital
   │
   ├── Wards
   │      └── Rooms
   │
   ├── Doctors
   │      └── Patients
   │             └── Inventory Allocations
   │
   └── Inventory
          ├── Categories
          ├── Requests
          └── Allocations
```

This structure allows transactional hospital data to feed the analytical components.

---

# 🧠 DATA SCIENCE WORKFLOW

The analytical workflow can be summarized as:

### 1️⃣ DATA COLLECTION
Hospital transactions, patient records, inventory requests and allocations.

### 2️⃣ DATA PREPARATION
Aggregation, filtering, transformation and transaction construction.

### 3️⃣ EXPLORATORY ANALYSIS
Inventory activity, patient trends, ward availability and usage patterns.

### 4️⃣ MACHINE LEARNING
GRU-based sequential forecasting of inventory demand.

### 5️⃣ PATTERN MINING
Apriori-based frequent-itemset discovery and utility-oriented analysis.

### 6️⃣ VISUALIZATION
Results are surfaced through the Django application dashboards.

### 7️⃣ OPERATIONAL INTERPRETATION
Analytics are presented in a form that hospital users can use to understand resource demand and utilization.

---

# 🔐 ROLE-BASED ACCESS

The application supports different workflows based on user role:

```text
                 HASTURE LOGIN
                      │
       ┌──────────────┼──────────────┐
       ↓              ↓              ↓
   HOSPITAL        DOCTOR        INVENTORY
                                  MANAGER
       │              │              │
       └──────────────┴──────────────┘
                      ↓
                   WORKFLOW
```

Supported application roles include:

- **Hospital**
- **Doctor**
- **Incharge**
- **Inventory Manager**

Each role is routed to its corresponding application workflow.

---

# 🏗️ APPLICATION ARCHITECTURE

```text
┌──────────────────────────────────────────┐
│             HASTURE WEB APP              │
├──────────────────────────────────────────┤
│          Django Templates / UI           │
├──────────────────────────────────────────┤
│             Django Views                 │
├──────────────────────────────────────────┤
│             Django Models                │
├──────────────────────────────────────────┤
│        Hospital Operational Data         │
├───────────────────────┬──────────────────┤
│                       │                  │
│   GRU Forecasting     │  Pattern Mining │
│                       │                  │
│   Demand Prediction   │  Apriori        │
│                       │  Utility Mining │
└───────────────────────┴──────────────────┘
```

---

# 🛠️ TECHNOLOGY STACK

### BACKEND
- **Python**
- **Django**

### DATA SCIENCE / MACHINE LEARNING
- **NumPy**
- **Pandas**
- **Scikit-learn**
- **TensorFlow / Keras**
- **GRU**
- **mlxtend**
- **Apriori**
- **TransactionEncoder**

### DATA & VISUALIZATION
- Data aggregation and transformation with Pandas
- Interactive dashboard visualizations through the web application
- Operational trend and availability reporting

### DATABASE
- Django ORM-based relational data model

---

# 📁 PROJECT STRUCTURE

```text
HASTURE/
│
├── MyApp/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── apps.py
│   ├── sample.py
│   ├── ample1.py
│   ├── huomil.py
│   └── ss.py
│
├── templates/
│   ├── hospital/
│   ├── doctor/
│   ├── Incharge/
│   └── Inventory_Manager/
│
├── media/
│   └── uploaded files / images
│
├── images/
│   ├── hospital_dashboard.png
│   ├── inventory_pattern_confidence.png
│   ├── gru_forecasting.png
│   ├── utility_scores.png
│   ├── patient_doctor_trend.png
│   └── ward_availability.png
│
├── README.md
└── requirements.txt
```

> The exact repository structure may vary slightly depending on the final Django project configuration.

---

# ▶️ RUNNING THE PROJECT

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd HASTURE
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Start the Django server

```bash
python manage.py runserver
```

Then open:

```text
http://127.0.0.1:8000/
```

---

# 📊 BUSINESS VALUE

HASTURE demonstrates how hospital-management data can be transformed into practical analytical capabilities.

### Operational value

**📦 Inventory Planning**  
Understand historical inventory demand and support future planning.

**🤖 Demand Forecasting**  
Use sequential modeling to estimate future inventory requirements.

**🔎 Usage Pattern Discovery**  
Identify frequently occurring inventory combinations.

**💰 Utility Analysis**  
Consider inventory value rather than frequency alone.

**🏥 Capacity Awareness**  
Monitor ward-level room availability and occupancy.

**👥 Patient Analytics**  
Visualize patient activity and support doctor-level resource analysis.

---

# 💡 WHY THIS PROJECT STANDS OUT

Many hospital projects focus primarily on:

> **Login → CRUD → Database → Dashboard**

HASTURE goes further by connecting the operational application with analytical components:

> **Management System → Historical Data → ML Forecasting → Pattern Mining → Operational Intelligence**

This combination demonstrates experience across both:

- **Software Engineering**
- **Data Science / Machine Learning**

---

# 🚀 POSSIBLE FUTURE IMPROVEMENTS

The current implementation provides a strong foundation, while several improvements could make the analytical layer more production-ready:

- Use longer historical sequences for GRU forecasting.
- Compare GRU against seasonal-naive, ARIMA/ETS and tree-based forecasting baselines.
- Apply rolling or expanding time-series validation.
- Report MAE, RMSE, MAPE/SMAPE alongside MSE.
- Train the forecasting model strictly on the training period before evaluating on the holdout period.
- Tune forecasting hyperparameters systematically.
- Add confidence intervals / prediction intervals.
- Generate true association rules using support, confidence and lift where appropriate.
- Add automated inventory alerts based on forecasted demand and stock levels.
- Add model monitoring and forecast-error tracking.

These improvements would strengthen the transition from an academic/portfolio implementation toward a more robust production analytics workflow.

---

# 🏆 KEY TAKEAWAY

> **HASTURE demonstrates how a Django hospital management platform can be extended into a data-driven resource intelligence system using demand forecasting, frequent-itemset mining, utility analysis, patient analytics, and ward-level operational monitoring.**

The strongest aspect of the project is the **integration of application development and data science**:

```text
             HASTURE
                │
      ┌─────────┴─────────┐
      ↓                   ↓
Hospital Operations   Data Intelligence
      │                   │
      ↓                   ↓
Patients              Forecasting
Doctors               Pattern Mining
Wards                 Utility Analysis
Inventory             Trend Analytics
      └─────────┬─────────┘
                ↓
       OPERATIONAL INSIGHT
```

---

## 👨‍💻 AUTHOR

**Shamir Havas**

*Data Science | Machine Learning | Python | Django*

---

### ⭐ If you found this project interesting, consider giving the repository a star!
