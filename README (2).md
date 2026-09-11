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

**HASTURE connects hospital operations with data-driven inventory planning, demand forecasting, patient analytics, and resource utilization.**

| Capability | Implementation |
|---|---|
| 🏥 Hospital Management | Django |
| 📦 Inventory Management | Requests, approvals, allocations & stock workflows |
| 🤖 Demand Forecasting | GRU Neural Network |
| 🔎 Inventory Pattern Mining | Apriori frequent-itemset mining |
| 💰 Utility Analysis | Quantity × Profit-oriented analysis |
| 👥 Patient Analytics | Admission, discharge & consulting trends |
| 🛏️ Ward Intelligence | Room availability & occupancy monitoring |
| 👨‍⚕️ Role-Based Access | Hospital, Doctor, Incharge & Inventory Manager |

---

# 📌 PROJECT OVERVIEW

**HASTURE** is a hospital management and analytics platform designed to combine day-to-day hospital workflows with data-driven resource intelligence.

The system connects:

**Patients → Doctors → Wards → Inventory → Requests → Allocations → Historical Usage → Forecasting → Pattern Mining**

The result is a single platform for managing hospital operations while turning historical records into analytical insights.

---

# 🎯 BUSINESS OBJECTIVE

Hospital resources must be available when needed while avoiding inefficient inventory planning and limited visibility into operational demand.

HASTURE addresses questions such as:

- 📦 Which inventory items are used or requested most frequently?
- 📈 What could future inventory demand look like?
- 🔎 Which inventory items frequently occur together for patients?
- 💰 Which inventory items have higher utility based on quantity and profit?
- 🏥 How many rooms are available or occupied by ward?
- 👥 How does patient activity change over time?
- 👨‍⚕️ What inventory patterns can be observed across patients associated with a doctor?

The objective is to turn operational data into **actionable hospital-management intelligence**.

---

# 🏥 HOSPITAL OPERATIONS DASHBOARD

The main hospital dashboard combines inventory activity, demand forecasting, and ward availability into one operational view.

![Hospital Operations Dashboard](images/admin_dashboard.png)

### Dashboard capabilities

- **Inventory Overview** — visualizes historical inventory/request activity
- **Inventory Forecasting** — displays the forecasting output/trend
- **Ward Availability** — shows available, occupied, and total rooms
- **Operational Monitoring** — presents hospital information through visual dashboards

This interface demonstrates the integration of the **Django application layer with the analytics layer**.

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

The project therefore combines **inventory management** with **analytical decision support**.

### 📊 Inventory Usage

![Inventory Usage](images/inventory_usage.png)

This visualization provides a quick view of inventory-level activity and helps surface items requiring operational attention.

---

# 🤖 GRU-BASED INVENTORY DEMAND FORECASTING

HASTURE includes a **Gated Recurrent Unit (GRU)** neural network for modeling historical inventory-demand sequences and producing future demand estimates.

## Forecasting Pipeline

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
| Loss | Mean Squared Error |
| Epochs | 50 |
| Batch Size | 1 |
| Sequence Length | 1 |
| Forecast Horizon | 12 months |

### 📈 Forecasting Output

![GRU Inventory Forecasting](images/gru_forecasting.png)

The standalone forecasting implementation reports a **test MSE of approximately 9.7** for its demonstrated dataset.

> **Interpretation note:** the standalone forecasting scripts contain demonstration monthly values, while the Django application supplies aggregated inventory-request quantities to the forecasting workflow. The reported MSE should therefore be treated as a result of the demonstrated implementation, not as a universal production accuracy claim.

---

# 🔎 INVENTORY PATTERN DISCOVERY

HASTURE applies **Apriori frequent-itemset mining** to inventory allocations associated with patients under a doctor.

### Pattern-Mining Workflow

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

### 📊 Pattern Results

![Inventory Pattern Confidence](images/inventory_confidence.png)

The application presents inventory-related scores that help surface recurring inventory usage patterns.

> **Technical accuracy:** the reviewed implementation uses **Apriori frequent-itemset mining and support**. Although `association_rules` is imported in the project, the reviewed function does not generate association rules.

---

# 💰 UTILITY-ORIENTED INVENTORY ANALYSIS

The project also contains utility-based inventory analysis.

The core utility concept is:

```text
Utility = Quantity × Profit
```

This helps move beyond simple frequency counts by considering the potential value associated with inventory usage.

Utility-oriented analysis can help identify:

- frequently used inventory,
- higher-value inventory,
- meaningful usage patterns,
- and inventory requiring additional operational attention.

---

# 👥 PATIENT & DOCTOR ANALYTICS

HASTURE works with patient and doctor relationships to support operational analysis.

The application includes information related to:

- patient admission,
- discharge activity,
- doctor assignments,
- patient activity trends,
- patient-level inventory allocations,
- doctor-specific inventory patterns.

This creates a link between **patient activity and resource usage**.

---

# 🛏️ WARD & ROOM INTELLIGENCE

The hospital dashboard monitors room availability at ward level.

```text
Total Rooms
     ↓
Occupied Rooms
     ↓
Available Rooms
     ↓
Availability / Occupancy %
```

This provides hospital staff with a quick view of capacity across wards and helps connect hospital occupancy with resource planning.

---

# 🧩 SYSTEM CAPABILITIES

| Module | Key Functionality |
|---|---|
| 🏥 Hospital | Dashboard, wards, rooms & operational overview |
| 👨‍⚕️ Doctor | Patient management and inventory analysis |
| 👤 Incharge | Hospital operational workflows |
| 📦 Inventory Manager | Inventory, categories, requests and allocations |
| 👥 Patients | Admission, discharge and doctor association |
| 📦 Inventory | Product/category and stock workflows |
| 📈 Forecasting | Monthly inventory-demand forecasting |
| 🔎 Pattern Mining | Frequent inventory-itemset discovery |
| 💰 Utility Analysis | Inventory utility analysis |

---

# 🗂️ DATA MODEL

The application connects operational entities through relationships such as:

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

This structure allows hospital transactions to feed the analytical components.

---

# 🧠 DATA SCIENCE WORKFLOW

### 1️⃣ DATA COLLECTION
Hospital transactions, patient records, inventory requests, and allocations.

### 2️⃣ DATA PREPARATION
Aggregation, filtering, transformation, and transaction construction.

### 3️⃣ EXPLORATORY ANALYSIS
Inventory activity, patient trends, ward availability, and usage patterns.

### 4️⃣ MACHINE LEARNING
GRU-based sequential forecasting for inventory demand.

### 5️⃣ PATTERN MINING
Apriori frequent-itemset discovery and utility-oriented inventory analysis.

### 6️⃣ VISUALIZATION
Analytical results are surfaced through the Django web interface.

### 7️⃣ OPERATIONAL INTERPRETATION
The results are presented in a form that supports hospital resource understanding and planning.

---

# 🔐 ROLE-BASED ACCESS

HASTURE supports different application workflows based on user role:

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

Supported roles include:

- **Hospital**
- **Doctor**
- **Incharge**
- **Inventory Manager**

---

# 🏗️ APPLICATION ARCHITECTURE

```text
┌──────────────────────────────────────────┐
│              HASTURE WEB APP             │
├──────────────────────────────────────────┤
│           Django Templates / UI          │
├──────────────────────────────────────────┤
│              Django Views                │
├──────────────────────────────────────────┤
│              Django Models               │
├──────────────────────────────────────────┤
│         Hospital Operational Data        │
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

### DATABASE
- Django ORM-based relational data model

### VISUALIZATION
- Dashboard-based operational charts
- Inventory and ward monitoring views
- Forecasting and analytical result visualizations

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
│   ├── admin_dashboard.png
│   ├── inventory_usage.png
│   ├── inventory_confidence.png
│   └── gru_forecasting.png
│
├── README.md
└── requirements.txt
```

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

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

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

### 6. Start the server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

# 📊 BUSINESS VALUE

HASTURE demonstrates how hospital-management data can be transformed into practical analytical capabilities.

### 📦 Inventory Planning
Understand historical inventory activity and support future planning.

### 🤖 Demand Forecasting
Use sequential modeling to estimate future inventory demand.

### 🔎 Pattern Discovery
Identify recurring inventory-item combinations.

### 💰 Utility Analysis
Consider inventory value rather than frequency alone.

### 🏥 Capacity Awareness
Monitor ward-level room availability.

### 👥 Patient Analytics
Understand patient activity and connect it with resource usage.

---

# 💡 WHY THIS PROJECT STANDS OUT

A conventional hospital application may focus primarily on:

> **Login → CRUD → Database → Dashboard**

HASTURE extends that workflow into:

> **Hospital Management → Historical Data → ML Forecasting → Pattern Mining → Operational Intelligence**

This demonstrates experience across both:

**Software Engineering + Data Science / Machine Learning**

---

# 🚀 FUTURE IMPROVEMENTS

The current implementation provides a strong foundation. Potential improvements include:

- Use longer historical sequences for GRU forecasting.
- Compare GRU against seasonal-naive, ARIMA/ETS, and tree-based forecasting baselines.
- Apply rolling or expanding time-series validation.
- Report MAE, RMSE, MAPE/SMAPE alongside MSE.
- Train the forecasting model strictly on the training period before holdout evaluation.
- Tune forecasting hyperparameters systematically.
- Add prediction intervals.
- Generate association rules using support, confidence, and lift where appropriate.
- Add automated inventory alerts based on forecasted demand and stock levels.
- Add model monitoring and forecast-error tracking.

---

# 🏆 KEY TAKEAWAY

> **HASTURE demonstrates how a Django hospital management platform can be extended into a data-driven resource intelligence system using demand forecasting, frequent-itemset mining, utility analysis, patient analytics, and ward-level operational monitoring.**

The project's strongest portfolio value is the integration of:

```text
          HASTURE
             │
   ┌─────────┴─────────┐
   ↓                   ↓
Hospital Operations  Data Intelligence
   │                   │
   ↓                   ↓
Patients            Forecasting
Doctors             Pattern Mining
Wards               Utility Analysis
Inventory            Trend Analytics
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
