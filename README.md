## 🎓 GenAI School ERP — AI Query Agent

An AI-powered backend system that converts **natural language queries into MongoDB operations** and returns **human-readable responses**.

The system uses an LLM-driven pipeline to:
- Understand user intent from plain English queries
- Generate structured MongoDB query plans (JSON format)
- Validate queries using guardrails (operation + schema checks)
- Execute queries on MongoDB using PyMongo
- Format results into clean, conversational responses

It supports **dynamic schema detection**, **multi-collection queries**, and **analytical operations** without hardcoding database fields.

---

## ⚙️ Tech Stack

- **LLM:** LLaMA 3 (via Ollama)  
- **Backend:** FastAPI, Uvicorn  
- **Database:** MongoDB  
- **Frontend (Optional):** Streamlit  
- **Language:** Python  
- **DB Driver:** PyMongo  

---

## 💡 Example Query


You: List all students in Class 5

Generated Mongo Query (hidden from user):
{
  "collection": "students",
  "operation": "find",
  "filter": {
    "class_name": "Class 5"
  },
  "projection": {},
  "pipeline": [],
  "description": "List all students in Class 5"
}

Agent: Here is the list of students in Class 5:

1.  Aryan Sharma    (Roll No. 1,  Section A, Attendance: 80.0%)
2.  Saanvi Patel    (Roll No. 2,  Section B, Attendance: 73.33%)
3.  Aarav Mehta     (Roll No. 6,  Section A, Attendance: 80.0%)
4.  Dhruv Kumar     (Roll No. 7,  Section B, Attendance: 80.0%)
5.  Rohan Sharma    (Roll No. 11, Section A, Attendance: 90.0%)
6.  Ishaan Mehta    (Roll No. 12, Section B, Attendance: 90.0%)
7.  Ishita Singh    (Roll No. 16, Section A, Attendance: 90.0%)
8.  Aditi Reddy     (Roll No. 17, Section B, Attendance: 90.0%)
9.  Vivaan Chopra   (Roll No. 21, Section A, Attendance: 93.33%)
10. Krishna Iyer    (Roll No. 22, Section B, Attendance: 86.67%)
...



The agent generates the MongoDB query, executes it, and formats a clean natural language response — all from a single English question.

---



