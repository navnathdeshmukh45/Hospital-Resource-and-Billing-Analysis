# Hospital Resource and Billing Analysis

An end-to-end healthcare data analysis project that explores patient demographics, medical conditions, hospital billing, resource utilization, and length of stay. The project combines exploratory analysis in a Jupyter Notebook with an interactive Streamlit dashboard for non-technical users.

This repository demonstrates practical skills in **data cleaning, exploratory data analysis, visualization, dashboard development, and health-data decision support**.

---

## Business Objective

Hospitals need clear visibility into patient demand, billing patterns, and resource utilization to improve operational planning and financial decision-making.

This project answers questions such as:

- How are patients distributed by age, gender, and blood type?
- Which medical conditions create the highest patient volume?
- How long do patients typically remain hospitalized?
- Which hospitals generate the most billing revenue?
- How does average billing differ by insurance provider?
- Which doctors handle the largest number of patients?
- Which medications and test results are most common?

The result is a reusable analysis workflow that helps managers, analysts, and recruiters evaluate hospital performance and patient patterns.

---

## Project Screenshots

> Add screenshots of the Streamlit dashboard and key notebook visualizations here before publishing the project.

Suggested screenshots:

- Hospital dashboard overview
- Billing by hospital
- Length-of-stay distribution
- Top medical conditions
- Doctor patient volume

---

## Key Features

### Jupyter Notebook Analysis

The notebook provides a structured exploratory analysis:

- Loads and validates the hospital dataset
- Converts admission and discharge dates to datetime format
- Calculates length of stay for each patient
- Removes currency symbols and converts billing values to numeric data
- Handles missing test-result and medical-condition values
- Creates demographic, clinical, billing, and operational visualizations
- Exports the cleaned and enriched dataset

### Interactive Streamlit Dashboard

The dashboard allows users to upload a hospital CSV and view:

- Patient gender distribution
- Blood-type distribution
- Total billing amount by hospital
- Top 10 medical conditions
- Length-of-stay distribution
- Top 10 doctors by patient count

The dashboard validates and transforms uploaded data at runtime, so the analysis can be repeated with a compatible hospital dataset.

---

## Dataset Overview

**Source file:** `healthcare_dataset.csv`

The dataset contains 55,500 patient records and 15 original fields:

| Field | Description |
|---|---|
| Name | Patient name |
| Age | Patient age |
| Gender | Patient gender |
| Blood Type | Patient blood type |
| Medical Condition | Primary medical condition |
| Date of Admission | Admission date |
| Doctor | Responsible doctor |
| Hospital | Hospital or healthcare facility |
| Insurance Provider | Insurance organization |
| Billing Amount | Billing value for the patient visit |
| Room Number | Assigned room number |
| Admission Type | Urgent, emergency, or elective |
| Discharge Date | Patient discharge date |
| Medication | Prescribed medication |
| Test Results | Normal, abnormal, or inconclusive |

**Cleaned output:** `cleaned_hospital_data.csv`

The cleaned file retains the original fields and adds:

| New Field | Description |
|---|---|
| Length of Stay | Number of days between admission and discharge |

---

## Dataset Summary

The verified source dataset contains:

- **55,500** patient records
- **39,876** unique hospitals
- **40,341** unique doctors
- **5** insurance providers
- **$1,417,432,043.39** total recorded billing
- **$25,539.32** average billing per record
- **15.51 days** average length of stay
- **No missing values** in the source dataset

The most frequent condition categories are Arthritis, Diabetes, Hypertension, Obesity, Cancer, and Asthma.

> These figures describe the current dataset and should be refreshed when the source data changes.

---

## Data Preparation and Analysis

The main transformations are:

1. Read the CSV using pandas.
2. Convert admission and discharge dates to datetime objects.
3. Calculate `Length of Stay = Discharge Date - Date of Admission`.
4. Remove optional currency symbols from billing values.
5. Convert billing values to a numeric type.
6. Replace negative billing values with zero in the dashboard.
7. Fill missing test-result values with `Pending` in the notebook.
8. Remove records with a missing medical condition.
9. Group and aggregate data for charts and summaries.
10. Export the cleaned data for reuse.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| pandas | Data loading, cleaning, transformation, and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Statistical and chart visualization |
| seaborn | Distribution and category visualizations |
| Jupyter Notebook | Exploratory analysis and documentation |
| Streamlit | Interactive browser-based dashboard |

---

## Project Structure

```text
Hospital-Resource-and-Billing-Analysis/
├── Patient Health.ipynb          # Exploratory data analysis notebook
├── app.py                        # Streamlit dashboard application
├── healthcare_dataset.csv        # Original hospital dataset
├── cleaned_hospital_data.csv     # Cleaned data with length of stay
└── README.md                     # Project documentation
```

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd Hospital-Resource-and-Billing-Analysis
```

### 2. Create and activate a virtual environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install required packages

```bash
python -m pip install pandas numpy matplotlib seaborn streamlit jupyter
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Patient Health.ipynb` and run all cells.

### 5. Run the Streamlit dashboard

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

Upload `healthcare_dataset.csv` or another compatible CSV file in the dashboard.

---

## Dashboard Workflow

1. Launch the Streamlit application.
2. Upload a CSV file containing the required hospital fields.
3. Review patient demographics.
4. Compare billing by hospital.
5. Identify high-volume medical conditions.
6. Analyze length of stay.
7. Review doctor patient volume.

---

## Business Insights

This project is designed to support decisions in four areas:

### Resource Planning

Length-of-stay and admission-type analysis can help managers forecast bed demand and staffing requirements.

### Financial Analysis

Billing totals and insurance averages support revenue review and contract discussion.

### Capacity Management

Hospital, doctor, and condition counts can highlight high-demand areas and workload concentration.

### Operational Monitoring

Medication and test-result distributions provide a repeatable baseline for operational reporting.

---

## Interview Talking Points

### What problem did you solve?

The project turns a large hospital dataset into a reusable analysis of patient demand, resource use, and billing patterns.

### What was your analytical approach?

I performed data inspection and cleaning, created derived fields, grouped operational categories, and built both static visualizations and an interactive dashboard.

### How did you ensure the data was usable?

I converted date fields to datetime format, calculated length of stay, normalized billing values, handled missing values, and exported a cleaned dataset.

### How could this help a hospital manager?

The analysis can support staffing, bed utilization, billing review, insurance comparison, and resource planning.

### What would you improve next?

- Add a requirements file for reproducible package versions
- Add unit tests for transformation logic
- Include data validation and clear error messages
- Add year, region, and hospital filters
- Add KPIs such as average billing and average length of stay
- Add comparison and trend views over time
- Move repeated transformation logic into reusable Python functions
- Add data privacy controls for identifiable patient information

---

## Limitations

- The current dashboard requires uploaded data to follow the expected CSV schema.
- The repository does not include a reproducible package-lock or requirements file.
- The dataset contains patient names and should be anonymized before use in a real production system.
- Individual rows should not be interpreted as proof of real-patient behavior unless the dataset is verified as representative.
- Aggregated results may be affected by duplicate hospitals, doctors, or repeated patient records.
- The project is descriptive and does not use machine-learning forecasting or causal analysis.

---

## Future Enhancements

- Predict patient length of stay
- Forecast hospital admissions and billing
- Compare hospital performance by time period
- Build role-based views for HR, operations, finance, and clinical managers
- Add downloadable filtered reports
- Integrate a database or data warehouse
- Create automated data-quality checks
- Add unit tests and CI/CD automation
- Deploy the Streamlit application to a cloud environment

---

## Privacy and Responsible Use

Do not upload real patient-identifiable records without organizational approval and appropriate privacy controls. Before real-world use, apply anonymization, access controls, audit logging, encryption, and compliance checks relevant to the applicable healthcare regulations.

---


