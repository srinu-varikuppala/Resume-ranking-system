<<<<<<< HEAD
# Resume Screening System using Machine Learning

## Overview

The Resume Screening System is a Machine Learning and Natural Language Processing (NLP) project designed to automate the candidate shortlisting process. The system compares candidate resumes with a given job description and ranks candidates based on their relevance to the job requirements.

This project helps recruiters reduce manual screening effort and identify the most suitable candidates efficiently.

---

## Problem Statement

Recruiters often receive hundreds of resumes for a single job opening. Manually reviewing each resume is time-consuming and inefficient.

This project automates the process by:

- Extracting resume information
- Processing textual data
- Comparing resumes with job descriptions
- Ranking candidates according to their suitability

---

## Dataset

- Resume dataset in JSONL format
- Job Description (JD) document
- Candidate information including skills, experience, education, and work history

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- NLP Techniques
- TF-IDF Vectorization
- Cosine Similarity

---

## Project Workflow

1. Load Resume Dataset
2. Load Job Description
3. Text Cleaning and Preprocessing
4. Feature Extraction using TF-IDF
5. Calculate Similarity Scores
6. Rank Candidates
7. Display Top Matching Candidates and store in csv file 

---

## Machine Learning Concepts Used

- Natural Language Processing (NLP)
- Text Vectorization
- TF-IDF (Term Frequency–Inverse Document Frequency)
- Cosine Similarity
- Feature Engineering

---

## Project Structure

Resume-Screening-System/
│
├── Resume_Screening.ipynb
├── README.md
├── requirements.txt
├── data/
│   ├── resumes.jsonl
│   └── job_description.docx
└── outputs/

## Installation

pip install -r requirements.txt

Running the Project

1. Open Jupyter Notebook.
2. Open "Resume_Screening.ipynb".
3. Run all cells sequentially.
4. Provide the Job Description.
5. View ranked candidate results.

---

## Sample Output
<img width="1171" height="139" alt="output demo" src="https://github.com/user-attachments/assets/17303123-fcca-4f8f-a998-01e871fadb19" />


---

## Future Improvements

- Web Application using Streamlit
- Deep Learning-based Resume Matching
- Skill Gap Analysis
- Resume Parsing Automation
- Real-Time Recruitment Dashboard

---

## Author

Srinu Varikuppala

=======
# Resume-ranking
A Python-based resume ranking tool that ranks top 100  against job descriptions using TF-IDF vectorization and Cosine Similarity mapping.
>>>>>>> 09f629357abaa71c49e63ef1c66a87454fca282a
