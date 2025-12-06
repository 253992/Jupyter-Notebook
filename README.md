# Philippine Scholarship Eligibility Dataset

## Overview

This is a synthetic dataset designed for machine learning classification tasks, specifically for predicting scholarship eligibility using Random Forest algorithms. The dataset reflects Philippine scholarship criteria and contains balanced classes to optimize model performance.

**Dataset Type:** Synthetic  
**Task:** Binary Classification  
**Target Variable:** Eligible (Yes/No)  
**Class Distribution:** 50-50 Balanced  
**Format:** CSV  
**Use Case:** Scholarship eligibility prediction for Philippine students

---

## Dataset Statistics

- **Total Records:** Configurable (50 - 10,000)
- **Features:** 20
- **Target Variable:** 1
- **Total Columns:** 21
- **Missing Values:** None
- **Eligible Students:** ~50%
- **Not Eligible Students:** ~50%

---

## Features Description

### 1. Student Demographics (5 features)

| Feature | Data Type | Description | Values/Range |
|---------|-----------|-------------|--------------|
| **StudentID** | String | Unique student identifier | STU00001 - STU99999 |
| **Age** | Integer | Student age | 17 - 24 years |
| **Gender** | Categorical | Student gender | Male, Female |
| **Region** | Categorical | Philippine region | NCR, CAR, Region I-XIII, BARMM |
| **UrbanRural** | Categorical | Location type | Yes (Urban), No (Rural) |

### 2. Academic Information (7 features)

| Feature | Data Type | Description | Values/Range |
|---------|-----------|-------------|--------------|
| **SchoolType** | Categorical | Type of school attended | Public, Private |
| **Course** | Categorical | Enrolled program | 13 courses (see Course List) |
| **YearLevel** | Integer | Current year in college | 1 - 4 |
| **GWA** | Float | General Weighted Average (5-point scale) | 1.0 - 3.5 (1.0 = highest) |
| **StudyHoursPerDay** | Integer | Average daily study hours | 1 - 8 hours |
| **AttendanceRate** | Float | Class attendance percentage | 85.0 - 100.0% |
| **ExtracurricularActivities** | Integer | Number of extracurricular activities | 0 - 3 |

### 3. Financial Background (4 features)

| Feature | Data Type | Description | Values/Range |
|---------|-----------|-------------|--------------|
| **FamilyIncome** | Integer | Annual family income in PHP | ₱50,000 - ₱650,000 |
| **NumSiblings** | Integer | Number of siblings | 0 - 5 |
| **ParentEducation** | Categorical | Highest parent education level | Elementary, High School, College, Graduate |
| **HasPartTimeJob** | Categorical | Student has part-time work | Yes, No |

### 4. Special Categories (3 features)

| Feature | Data Type | Description | Values/Range |
|---------|-----------|-------------|--------------|
| **IsPWD** | Categorical | Person with Disability status | Yes, No |
| **IsIndigenous** | Categorical | Indigenous People status | Yes, No |
| **IsSoloParentDependent** | Categorical | Dependent of solo parent | Yes, No |

### 5. Assessment Scores (2 features)

| Feature | Data Type | Description | Values/Range |
|---------|-----------|-------------|--------------|
| **EssayScore** | Integer | Application essay score | 80 - 100 |
| **InterviewScore** | Integer | Interview performance score | 80 - 100 |

### 6. Target Variable (1 feature)

| Feature | Data Type | Description | Values |
|---------|-----------|-------------|--------|
| **Eligible** | Categorical | Scholarship eligibility status | Yes, No |

---

## Course List

**Priority Courses (STEM/Education):**
- BS Computer Science
- BS Information Technology
- BS Engineering
- BS Education
- BS Agriculture
- BS Mathematics

**Other Courses:**
- BS Biology
- BS Nursing
- BS Accountancy
- BS Business Administration
- BS Psychology
- BS Social Work
- BS Architecture

---

## Philippine Regions

NCR, CAR, Region I, Region II, Region III, Region IV-A, Region IV-B, Region V, Region VI, Region VII, Region VIII, Region IX, Region X, Region XI, Region XII, Region XIII, BARMM

---

## Eligibility Criteria

### Scoring System (Total: 100 points)

#### 1. Academic Performance - GWA (30 points max)

| GWA Range | Grade Equivalent | Points |
|-----------|-----------------|--------|
| 1.00 - 1.25 | 97-100% (Outstanding) | 30 |
| 1.26 - 1.75 | 91-96% (Excellent) | 28 |
| 1.76 - 2.25 | 85-90% (Very Good) | 10 |
| 2.26 - 2.75 | 79-84% (Good) | 5 |
| 2.76 - 3.00 | 75-78% (Satisfactory) | 2 |
| 3.01+ | Below 75% | 0 |

#### 2. Family Income (25 points max)

| Annual Income (PHP) | Points |
|---------------------|--------|
| Below ₱150,000 | 25 |
| ₱150,000 - ₱249,999 | 20 |
| ₱250,000 - ₱349,999 | 15 |
| ₱350,000 - ₱449,999 | 10 |
| ₱450,000+ | 0 |

#### 3. Priority Groups (15 points max)
*Only highest applicable status counts*

| Status | Points |
|--------|--------|
| Person with Disability (PWD) | 15 |
| Indigenous People (IP) | 15 |
| Solo Parent Dependent | 12 |
| None | 0 |

#### 4. School Type (5 points max)

| Type | Points |
|------|--------|
| Public School | 5 |
| Private School | 0 |

#### 5. Priority Courses (10 points max)

| Course Type | Points |
|-------------|--------|
| STEM/Education (CS, IT, Engineering, Education, Agriculture, Mathematics) | 10 |
| Other Courses | 0 |

#### 6. Extracurricular Activities (5 points max)

| Number of Activities | Points |
|---------------------|--------|
| 3+ activities | 5 |
| 2 activities | 4 |
| 1 activity | 2 |
| 0 activities | 0 |

#### 7. Essay Score (5 points max)

**Formula:** `((EssayScore - 80) / 20) × 5`

| Essay Score | Points |
|------------|--------|
| 100 | 5.0 |
| 90 | 2.5 |
| 80 | 0.0 |

#### 8. Interview Score (5 points max)

**Formula:** `((InterviewScore - 80) / 20) × 5`

| Interview Score | Points |
|----------------|--------|
| 100 | 5.0 |
| 90 | 2.5 |
| 80 | 0.0 |

### Eligibility Threshold

- **Total Score ≥ 75 points:** **Eligible (Yes)** - Qualifies for 75-100% scholarship
- **Total Score < 75 points:** **Not Eligible (No)** - Does not qualify for substantial scholarship
