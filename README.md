# Apollo Hospitals: Appointment No-Show & Patient Engagement Analysis

**Author:** Nihal Santosh Godse  
**Tools:** Python, pandas, NumPy, Matplotlib / Seaborn  
**Dataset:** 75,000 Appointment Records & 320 Doctor Profiles (2022–2024)

---

## 📌 Project Overview

Apollo Hospitals operates across 15 major cities in India, offering **in-clinic consultations**, **video consults**, and **home visits** booked via the Apollo App, website, call centre, walk-ins, and partner apps. A significant share of booked appointments end in **no-shows**, leading to underutilised doctor capacity, lost revenue, and delayed patient care.

This repository contains an end-to-end Exploratory Data Analysis (EDA) in Python designed to uncover the key drivers behind appointment dropouts, evaluate reminder and engagement effectiveness, quantify financial leakage, and provide actionable operational recommendations.

---

## 📂 Dataset & Schema

The analysis uses two relational CSV files joined on `doctor_id`:

1. **`apollo_appointments_fact.csv`** (`75,000 rows × 52 columns`)  
   Fact table where each row represents a single booked appointment between 2022 and 2024, capturing booking metadata, patient demographics, reminder channels, attendance status, service quality metrics, and billing details.
2. **`apollo_doctors_dim.csv`** (`320 rows × 15 columns`)  
   Dimension table containing doctor-level attributes such as specialty, years of experience, consultation fee, and ratings.

### ⚠️ Data Cleaning & Methodological Rules
To ensure analytical accuracy, the following domain-specific rules were enforced in the Python pipeline:
* **Preserving `"None"` / `"N/A"` Categories:** String literals `"None"` and `"N/A"` in `chronic_condition`, `membership_type`, `insurance_provider`, and `cancellation_reason` represent valid "Not Applicable" states rather than null values (`keep_default_na=False` used during ingestion).
* **Explicit Date Parsing:** Dates are formatted as `DD-MM-YYYY` and were explicitly parsed and cross-validated against year/month columns.
* **No-Show Rate Formula:** Calculated strictly over resolved appointments, excluding pending `Scheduled` rows:
  $$\text{No-Show Rate} = \frac{\text{No-Show}}{\text{Completed} + \text{No-Show} + \text{Cancelled}}$$
* **Scoped Quality & Revenue Metrics:** Service quality metrics (wait time, satisfaction, consultation duration, utilisation) and realised revenue are null/zero for non-completed appointments and are evaluated exclusively on `Completed` rows.

---

## 🔍 Key Analytical Findings

### 1. Business Overview & Seasonality
* **Overall Outcome Split:** Out of 75,000 appointments, **73.7%** were Completed, **15.4%** resulted in No-Shows (**15.94%** of resolved appointments), **7.7%** were Cancelled, and **3.1%** remain Scheduled.
* **Volume & Seasonality:** Annual volume is steady (~25,000/year; <1% YoY growth), with predictable seasonal peaks in **Q4 and Q1** (~2,400/month in Dec–Jan) and troughs in **Q3** (~1,800/month in August).
* **Channel Dominance:** The **Apollo App** accounts for **~45%** of all bookings, making it the highest-leverage touchpoint for patient interventions.

### 2. No-Show Drivers (Where Dropouts Happen)
* **First-Time vs. Returning Patients:** Patients without a prior completed visit miss **66.8%** of appointments compared to **8.6%** for returning patients. Although first-time visitors represent only **12.6%** of bookings, they generate **53% of all no-shows**.
* **Appointment Type:** **Home visits** have the highest no-show rate (**26.25%**), followed by **video consults** (**21.06%**), while **in-clinic** visits are the safest (**12.18%**).
* **Specialty:** **Psychiatry** (**24.52%**) and **Dermatology** (**21.25%**) experience the highest dropout rates, whereas **Neurology** (**10.69%**) has the lowest. By sheer volume, **General Physician** records the highest count of missed visits (**3,049**).
* **Timing & Lead Time:** Weekend evening slots (**22.04%**) are **~72% more likely** to be missed than weekday morning slots (**12.79%**). Bookings made **8–30 days in advance** see a **19.07%** no-show rate vs. **14.33%** for 1–3 day lead times.
* **Geography:** City-level rates show a narrow spread of 3.9 percentage points, ranging from **Lucknow (17.19%)** and **Mumbai (17.04%)** down to **Pune (13.30%)**.

### 3. Reminder & Engagement Effectiveness
* **Strongest Actionable Lever:** Patients receiving **no reminder** missed **30.16%** of appointments. Introducing reminders cuts dropouts dramatically:
  * **SMS Only:** `16.27%`
  * **SMS + WhatsApp:** `13.51%`
  * **SMS + WhatsApp + Call:** `11.41%` (a **62% relative reduction** compared to no reminder).
* **Prior History & Membership:** Patients with 3+ prior no-shows miss **32.68%** of visits (2.2× baseline), though **82%** of all no-shows come from patients with zero prior misses. Apollo members attend slightly better (**12.66%** no-show) than non-members (**16.89%**).
* **Demographics (Negative Findings):** Gender (~0.2 pt spread), chronic condition (~1.2 pt spread), and visit reason (~2.2 pt spread) have negligible impact on attendance.

### 4. Financial Impact
* **Revenue at Risk:** Across 11,584 missed appointments, Apollo lost an estimated **₹1.55 crore** (based on average realised revenue of ₹1,337/visit) to **₹1.97 crore** (based on listed fees)—representing **17.3% to 21.1%** of potential revenue.
* **High-Value Leakage:** **Psychiatry** (₹2,640 avg. realised revenue) and **Home Visits** (₹1,960 avg.) combine high fees with the highest no-show rates.
* **Insurance Impact:** ~32% of completed visits carry insurance, which covers ~45% of the fee, reducing average patient out-of-pocket spend from **₹1,563** (uninsured) to **₹859** (insured).

### 5. Doctor Utilisation & Service Quality
* **Utilisation & Wait Times:** Doctor utilisation averages **76.6%** across specialties. Median patient wait time is **8 minutes** (mean **11.5 minutes** due to a long tail up to 90 minutes) and remains consistent across specialties and times of day.
* **Satisfaction & Experience:** Patient satisfaction averages **4.07 / 5.0** with virtually zero correlation to consultation duration. Doctor fees increase with tenure—rising ~40% from **₹1,320** (≤5 years) to **₹1,850** (21+ years)—though specialty remains the primary driver of fee differences.

---

## 💡 Strategic Recommendations

1. **Eliminate the Reminder Gap:** Automated SMS + WhatsApp reminders should be enforced by default for all bookings. Reaching the 10,977 unreminded appointments alone could recover **~1,830 visits (~₹24 lakh)** based on observed group differences.
2. **High-Touch Onboarding for New Patients:** Trigger an automated confirmation call upon booking plus a 24-hour multi-channel reminder for patients with no prior completed visit (who drive 53% of no-shows).
3. **Protect High-Risk Slots & High-Value Visits:** Apply stricter confirmation workflows or controlled overbooking buffers for **weekend evenings**, **8+ day lead-time bookings**, **Home Visits**, and **Psychiatry** consultations.
4. **Auto-Escalate Repeat Offenders:** Automatically enroll any patient with $\ge 1$ prior no-show into the full `SMS + WhatsApp + Call` cadence.
5. **Avoid Demographic Rule Complexity:** Do not segment reminder logic by gender, city, or chronic condition, as these add minimal predictive lift.

---

## ⚠️ Limitations & Next Steps

* **Observational & Synthetic Patterns:** Group comparisons highlight strong associations rather than causal proof. Certain distributions (e.g., uniform weekday volume, identical age distributions across Gynaecology and Psychiatry, and flat wait times) indicate synthetic data generation.
* **Predictive Risk Scoring:** The immediate next step is training a **Logistic Regression** or **Gradient Boosted Tree** classifier combining patient history, reminder status, lead time, slot timing, and specialty to assign real-time no-show risk scores at the moment of booking.

---

## 🚀 How to Run the Analysis

1. **Clone the repository and place the datasets in the `data/` directory:**
   ```bash
   git clone <repository-url>
   cd apollo-hospitals-eda
   ```
2. **Install required Python dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Launch the Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```