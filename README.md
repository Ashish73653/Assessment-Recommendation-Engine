# 🧠 SHL Assessment Recommendation Engine

## 📌 Overview
This project implements a **content-based recommendation system** that suggests the most relevant SHL assessments for a given candidate profile based on role, skills, experience level, and job family.

The goal is to demonstrate practical machine learning thinking, data modeling, and system design using SHL's publicly available product catalog. 

---

## 🎯 Problem Statement
Organizations often struggle to select the right assessments for specific job roles and candidate profiles.   
This system recommends appropriate SHL assessments by matching candidate attributes with assessment characteristics.

---

## 🧩 Solution Approach

### Recommendation Strategy
- **Content-based filtering**
- No historical user data required (cold-start friendly)
- Transparent and explainable recommendations

### Key Matching Signals
- Skill overlap
- Job family similarity
- Experience level alignment
- Assessment test type compatibility

---

## 🗂️ Data Source & Assumptions

SHL does not provide a publicly downloadable dataset of its product catalog.

- A representative subset of assessments was **manually curated** from SHL's public Product Catalog.
- Assessment attributes such as job family and skills were **inferred** based on assessment titles, job categories, and descriptions.
- `assessment_id` values are **internally generated unique identifiers** used for indexing and recommendation purposes only. 

These assumptions are explicitly stated to ensure transparency and reproducibility.

---

## 🧾 Dataset Schema

| Column | Description |
|-----|------------|
| assessment_id | Unique internal identifier |
| assessment_name | SHL assessment name |
| solution_type | Pre-packaged or Individual |
| job_family | Job domain |
| job_level | Entry / Mid / Senior |
| skills | Inferred skill set |
| test_types | Assessment categories (A, K, P, etc.) |
| remote_testing | Supports remote delivery |
| adaptive_irt | Adaptive/IRT enabled |
| assessment_length_minutes | Approximate completion time |

---

## 🏗️ Architecture

```
Candidate Profile
        ↓
Feature Extraction
        ↓
Vectorization (TF-IDF / Embeddings)
        ↓
Similarity Scoring
        ↓
Ranked Assessment Recommendations
```

---

## 🚀 API Usage

### Endpoint
```
POST /recommend
```

### Sample Input
```json
{
  "job_role": "Data Analyst",
  "skills": ["Python", "SQL"],
  "job_level": "Entry",
  "job_family": "IT"
}
```

### Sample Output
```json
[
  {
    "assessment_name":  ".NET MVC",
    "score": 0.81,
    "reason": "Matches backend development skills and mid-level IT roles"
  }
]
```

---

## 🔮 Future Improvements
- Feedback-based learning
- Multilingual support
- Skill taxonomy normalization
- Real-time usage analytics
- Model retraining pipeline

---

## 🧪 How to Run
```bash
pip install -r requirements.txt
python api/app.py
```

---

## 📎 Disclaimer
This project is created solely for evaluation purposes and does not claim ownership of SHL proprietary content.

---

## ✅ FINAL CHECKLIST BEFORE SUBMISSION

✔ CSV schema locked  
✔ Assessment IDs explained  
✔ Assumptions clearly documented  
✔ Dataset size realistic  
✔ README professional  

---

### 🚀 Next Steps

If you want next, I can: 
- Help you **finalize 25 assessments**
- Give **FastAPI recommender code**
- Write **ranking logic**
- Prepare **interview explanation**

Just say the word 🚀
