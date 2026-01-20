# Strategic Patient Risk Stratification & Predictive Modeling

**Vitality Health Network (VHN) - Diabetic Readmission Analysis**

## 📌 Project Overview
This project aims to reduce 30-day hospital readmissions for diabetic patients at Vitality Health Network (VHN). By analyzing over 100,000 patient encounters, we developed a data-driven risk stratification tool called the **Vitality Complexity Index (VCI)**. This tool helps identify high-risk patients before discharge, mitigating financial penalties under the CMS Hospital Readmissions Reduction Program (HRRP).

## 📂 Project Structure
* **`diabetic_readmission_vci_final.ipynb`**: The main Jupyter Notebook containing the full end-to-end analysis (Data Cleaning, Web Scraping, EDA, and VCI Risk Scoring).
* **`Diabetic Readmission VCI Analysis Report.pdf`**: The strategic executive report summarizing clinical insights and business recommendations.
* **`requirements.txt`**: List of Python libraries required to run the project.
* **`diabetic_data.csv`**: (Ensure this is in your directory) The raw dataset from UCI Machine Learning Repository.

## 🛠️ Tech Stack
* **Language:** Python 3.13.7
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Web Scraping:** BeautifulSoup4, Requests (Used to fetch ICD-9 diagnosis descriptions)
* **Environment:** Jupyter Notebook / Anaconda

## 🚀 How to Run the Project

1.  **Clone or Download the Repository**
2.  **Install Dependencies**
    Open your terminal/command prompt and run:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Run the Notebook**
    Launch Jupyter Notebook and open `diabetic_readmission_vci_final.ipynb`.
    ```bash
    jupyter notebook
    ```
4.  **Execute Cells**
    Run all cells sequentially to reproduce the data cleaning, web scraping, and VCI validation.

## 📊 Key Methodology
The project follows a 4-Phase Data Science Pipeline:

### Phase 1: Data Engineering
* Handling missing values (e.g., 'Weight' had 97% nulls).
* Removing deceased patients (discharge IDs 11, 19, 20) to ensure logical consistency.

### Phase 2: Data Enrichment (Web Scraping)
* Used `BeautifulSoup` to scrape ICD-9 diagnosis codes from external medical dictionaries.
* Mapped numeric codes (e.g., '428') to readable descriptions (e.g., 'Heart Failure').

### Phase 3: Exploratory Data Analysis (EDA)
* Identified that **Insulin users** have a significantly higher readmission rate (12.4%).
* Discovered that patients discharged to **Skilled Nursing Facilities (SNF)** have the highest failure rate (14.7%).

### Phase 4: Risk Stratification (The VCI Model)
* Developed the **Vitality Complexity Index (VCI)** based on the LACE index framework using `df.apply()`.
* **Validation:** High-Risk patients (VCI > 10) were found to be nearly **2x more likely** to be readmitted than Low-Risk patients.

## 📈 Strategic Recommendations
Based on the analysis, we recommend:
1.  **VCI-Targeted Care:** Mandatory 48-hour follow-up for patients with VCI > 10.
2.  **SNF Audit:** Review partnerships with nursing facilities showing high readmission rates.
3.  **Bridge Program:** Pre-booked appointments for "Super-Utilizers" (>4 emergency visits).

## 👥 Authors
**Team Code Pandas**
* ITS 2122: Python for Data Science & AI
* Semester 3 - 2026

---
*Disclaimer: This project uses the "Diabetes 130-US Hospitals" dataset for educational purposes.*