# 🏥 HASTURE — HOSPITAL MANAGEMENT & RESOURCE INTELLIGENCE

### **Django-Based Hospital Management Platform with Inventory Analytics, Demand Forecasting & Data Mining**

<p align="center">

**🏥 Hospital Operations** &nbsp; | &nbsp;
**📦 Inventory Management** &nbsp; | &nbsp;
**🤖 GRU Forecasting** &nbsp; | &nbsp;
**🔎 Pattern Mining** &nbsp; | &nbsp;
**📊 Operational Analytics**

</p>

---

## ⭐ PROJECT HIGHLIGHTS

**HASTURE** combines hospital management workflows with data-driven inventory and operational analytics.

| Area | Key Capability |
|---|---|
| 🏥 Hospital Management | Wards, rooms, doctors & patients |
| 📦 Inventory | Categories, requests, approvals & allocations |
| 🤖 Forecasting | GRU-based inventory demand forecasting |
| 🔎 Pattern Mining | Apriori frequent-itemset discovery |
| 💰 Utility Analysis | Quantity × Profit-based inventory analysis |
| 👥 Patient Analytics | Patient activity and doctor-level analysis |
| 🛏️ Capacity Monitoring | Ward room availability & occupancy |
| 👨‍⚕️ Role-Based Workflows | Hospital, Doctor, Incharge & Inventory Manager |

---

# 📌 PROJECT OVERVIEW

**HASTURE** is a Django-based hospital management and analytics application that connects day-to-day hospital operations with data-driven resource intelligence.

The system brings together:

```text
Patients
   ↓
Doctors
   ↓
Wards & Rooms
   ↓
Inventory
   ↓
Requests & Approvals
   ↓
Patient-Level Allocations
   ↓
Historical Usage
   ↓
Forecasting & Pattern Mining
```

The project demonstrates the integration of **web application development, data analysis, machine learning, and data mining** within a hospital-management use case.

---

# 🎯 BUSINESS OBJECTIVE

Hospitals need visibility into both **operational capacity** and **resource demand**.

HASTURE focuses on questions such as:

- 📦 Which inventory items are being requested or used most?
- 📈 How can historical inventory demand be used for future forecasting?
- 🔎 Which inventory items frequently occur together?
- 💰 Which inventory items have higher utility based on quantity and profit?
- 🏥 How many rooms are available or occupied in each ward?
- 👥 How does patient activity change over time?
- 👨‍⚕️ What inventory patterns can be observed across patients associated with a doctor?

The goal is to transform operational records into **useful hospital resource insights**.

---

# 🏥 HOSPITAL OPERATIONS DASHBOARD

The main dashboard combines inventory activity, inventory forecasting, and ward availability in a single operational interface.

![Hospital Operations Dashboard](<./admin dashboard.png>)

### Dashboard includes

- **Inventory Overview**
- **Inventory Forecasting**
- **Ward Availability**
- **Available vs. Occupied Rooms**
- **Total Room Capacity**

This provides a direct connection between the **hospital-management layer and analytical layer**.

---

# 📦 INVENTORY MANAGEMENT & ANALYTICS

HASTURE supports an inventory workflow covering:

```text
Inventory
    ↓
Category Management
    ↓
Inventory Requests
    ↓
Approval Workflow
    ↓
Inventory Allocation
    ↓
Patient Usage
    ↓
Historical Analysis
```

The application can aggregate accepted inventory requests over time and use those quantities as input to the forecasting workflow.

### 📊 Inventory Usage

![Inventory Usage](<./utility scores.png>)

The analytical views help surface inventory activity and resource-related patterns for operational review.

---

# 🤖 GRU-BASED INVENTORY DEMAND FORECASTING

HASTURE includes a **Gated Recurrent Unit (GRU)** neural network for sequential inventory-demand forecasting.

## Forecasting Workflow

```text
Historical Inventory Requests
            ↓
      Monthly Aggregation
            ↓
       Min-Max Scaling
            ↓
      Sequence Creation
            ↓
    Chronological Split
            ↓
        GRU Network
            ↓
       Prediction
            ↓
   Inverse Transformation
            ↓
    Future Demand Forecast
```

## Model Configuration

| Parameter | Configuration |
|---|---|
| Model | GRU Neural Network |
| GRU Units | 50 |
| Output | Dense |
| Optimizer | Adam |
| Loss | Mean Squared Error |
| Epochs | 50 |
| Batch Size | 1 |
| Sequence Length | 1 |
| Forecast Horizon | 12 months |

### 📈 Forecasting Result

![GRU-Based Inventory Forecasting](<./gru based forcasting.png>)

The standalone forecasting implementation reports a **test MSE of approximately 9.7** on its demonstrated dataset.

> **Important:** the standalone forecasting scripts contain demonstration monthly values, while the Django application supplies aggregated inventory-request quantities to the forecasting workflow. The reported MSE should therefore be interpreted as a demonstrated implementation result rather than a universal production accuracy claim.

---

# 🔎 INVENTORY PATTERN MINING

HASTURE uses **Apriori frequent-itemset mining** to discover recurring inventory usage patterns from patient-level inventory allocations.

## Pattern-Mining Workflow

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
Frequent Itemsets
   ↓
Support-Based Patterns
```

### 📊 Pattern Results

![Inventory Pattern Results](<./confidence score.png>)

The application surfaces inventory-related scores to help identify recurring usage patterns.

> **Technical note:** the reviewed implementation performs **frequent-itemset mining using Apriori and support**. Although `association_rules` is imported in the code, the reviewed function does not generate association rules.

---

# 💰 UTILITY-ORIENTED INVENTORY ANALYSIS

The project also includes utility-oriented inventory analysis based on:

```text
Utility = Quantity × Profit
```

This provides a value-oriented perspective in addition to simple inventory frequency.

Utility analysis can help highlight:

- frequently used inventory,
- higher-value inventory,
- meaningful usage patterns,
- and resources that may deserve additional operational attention.

![Inventory Utility Analysis](<./utility scores.png>)

---

# 👥 PATIENT & DOCTOR ANALYTICS

HASTURE maintains relationships between doctors and patients and uses patient activity for operational analysis.

The application works with information related to:

- patient admission,
- discharge activity,
- doctor assignments,
- patient activity over time,
- inventory allocated to patients,
- doctor-specific inventory usage patterns.

### 📊 Patient Activity Trend

![Patient Doctor Consulting Trend](<./patient doctor consulting trend.png>)

This visualization provides a view of patient activity across the monitored period.

---

# 🛏️ WARD & ROOM INTELLIGENCE

The hospital dashboard provides ward-level room availability.

```text
Total Rooms
     ↓
Occupied Rooms
     ↓
Available Rooms
     ↓
Availability / Occupancy
```

### Ward Availability

![Ward Availability](<./ward availability.png>)

This allows hospital users to quickly understand capacity across different wards.

---

# 🧩 SYSTEM MODULES

| Module | Functionality |
|---|---|
| 🏥 Hospital | Dashboard, wards, rooms & operational overview |
| 👨‍⚕️ Doctor | Patient workflows and inventory analysis |
| 👤 Incharge | Hospital operational workflows |
| 📦 Inventory Manager | Inventory, categories, requests & allocations |
| 👥 Patients | Admission, discharge & doctor association |
| 📦 Inventory | Product/category and stock workflows |
| 📈 Forecasting | Monthly inventory-demand forecasting |
| 🔎 Pattern Mining | Frequent inventory-itemset discovery |
| 💰 Utility Analysis | Inventory utility analysis |

---

# 🗂️ DATA MODEL

The main operational relationships can be represented as:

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

This structure allows operational transactions to feed the analytical components.

---

# 🧠 DATA SCIENCE WORKFLOW

### 1️⃣ DATA COLLECTION
Hospital, patient, inventory request, and allocation records.

### 2️⃣ DATA PREPARATION
Filtering, aggregation, transformation, and transaction construction.

### 3️⃣ EXPLORATORY ANALYSIS
Inventory activity, patient trends, ward availability, and resource patterns.

### 4️⃣ MACHINE LEARNING
GRU-based sequential forecasting for inventory demand.

### 5️⃣ DATA MINING
Apriori frequent-itemset discovery and utility-oriented analysis.

### 6️⃣ VISUALIZATION
Analytical outputs are surfaced through the Django application.

### 7️⃣ OPERATIONAL INTERPRETATION
The outputs provide a practical view of hospital resources and inventory activity.

---

# 🔐 ROLE-BASED ACCESS

HASTURE supports different application workflows according to user role:

```text
                 HASTURE LOGIN
                      │
        ┌─────────────┼─────────────┐
        ↓             ↓             ↓
    HOSPITAL       DOCTOR       INVENTORY
                                  MANAGER
        │             │             │
        └─────────────┴─────────────┘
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
┌────────────────────────────────────────────┐
│               HASTURE WEB APP              │
├────────────────────────────────────────────┤
│             Django Templates               │
├────────────────────────────────────────────┤
│               Django Views                 │
├────────────────────────────────────────────┤
│               Django Models                │
├────────────────────────────────────────────┤
│          Hospital Operational Data         │
├────────────────────────┬───────────────────┤
│                        │                   │
│    GRU Forecasting     │  Pattern Mining  │
│                        │                   │
│    Demand Prediction   │  Apriori         │
│                        │  Utility Analysis│
└────────────────────────┴───────────────────┘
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
- Dashboard charts
- Inventory analytics
- Forecasting views
- Ward availability views
- Patient activity reporting

---

# 📁 PROJECT STRUCTURE

Based on the current repository layout:

```text
HASTURE/
│
├── .idea/
├── Hospital_Project/
├── MyApp/
├── media/
├── static/
├── templates/
│
├── .gitignore
├── README (2).md
├── admin dashboard.png
├── confidence score.png
├── gru based forcasting.png
├── manage.py
├── patient doctor consulting trend.png
├── utility scores.png
└── ward availability.png
```

> The image files are kept in the repository root in the current project structure, so the README references them using their actual filenames.

---

# ▶️ HOW TO RUN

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

### 6. Start the Django server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

# 📊 BUSINESS VALUE

HASTURE demonstrates how operational hospital data can support several analytical use cases.

### 📦 INVENTORY PLANNING
Understand inventory activity and historical request patterns.

### 🤖 DEMAND FORECASTING
Use sequential modeling to estimate future inventory demand.

### 🔎 PATTERN DISCOVERY
Identify recurring combinations of inventory items.

### 💰 UTILITY ANALYSIS
Consider quantity and profit when evaluating inventory usage.

### 🏥 CAPACITY MONITORING
Track room availability and occupancy by ward.

### 👥 PATIENT ANALYTICS
Monitor patient activity and connect patient-level records with resource usage.

---

# 💡 WHY THIS PROJECT STANDS OUT

A traditional management application may focus on:

> **Login → CRUD → Database → Dashboard**

HASTURE extends that workflow into:

> **Hospital Management → Historical Data → ML Forecasting → Pattern Mining → Operational Intelligence**

This demonstrates experience across both:

**Software Engineering + Data Science / Machine Learning**

---

# 🚀 FUTURE IMPROVEMENTS

The current implementation provides a strong portfolio foundation. Potential improvements include:

- Use longer historical sequences for GRU forecasting.
- Compare GRU against seasonal-naive, ARIMA/ETS, and tree-based forecasting baselines.
- Apply rolling or expanding time-series validation.
- Report MAE, RMSE, MAPE/SMAPE alongside MSE.
- Train the forecasting model strictly on the training period before holdout evaluation.
- Tune forecasting hyperparameters systematically.
- Add prediction intervals.
- Generate association rules using support, confidence, and lift where appropriate.
- Add automated inventory alerts based on forecasted demand and current stock.
- Add model monitoring and forecast-error tracking.

---

# 🏆 KEY TAKEAWAY

> **HASTURE demonstrates how a Django hospital management application can be extended into a data-driven resource intelligence platform using demand forecasting, frequent-itemset mining, utility analysis, patient analytics, inventory management, and ward-level monitoring.**

The strongest portfolio aspect is the combination of:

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
