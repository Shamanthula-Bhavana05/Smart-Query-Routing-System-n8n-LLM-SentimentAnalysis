# Smart Query Routing System using n8n + LLM + Sentiment Analysis 🤖📩
AI-powered system that analyzes student queries, detects urgency, classifies by department, and automatically routes emails using n8n and LLM.

## Overview
In large organizations like **Innomatics Research Labs**, students from multiple branches often raise queries related to academics, access issues, certifications, or administrative concerns.  

Manually reviewing and routing these queries is time-consuming and inefficient. This project automates the process by:
- Analyzing each query  
- Identifying its sentiment (Urgent or Normal)  
- Categorizing it by department  
- Automatically emailing it to the concerned Head of Department (HOD)  

---

## Objective
Build an AI-driven **Query Routing System** using **n8n workflow automation**, which:
- Collects student queries from a **Google Form**  
- Analyzes sentiment using an AI node  
- Classifies the query into the correct department using an **LLM node**  
- Sends the query automatically to the respective **HOD via email**  

---

## Tools & Nodes Used
- **Google Sheet Node** – Collect form responses  
- **Sentiment Analysis Node** – Detect query urgency  
- **LLM Node (Basic LLM Chain)** – Classify queries into departments  
- **Switch / IF Node** – Route queries to the correct HOD  
- **Email Node** – Send structured query details to department emails  

---

## Available Departments
- Technical Doubt  
- WiFi Issue  
- Certification  
- NASSCOM  
- Batch Change  
- Teaching Methodology  
- LMS Access  
- Discord Access  
- Payment Issue  
- Room Allocation  
- Placement  
- Resume Review  
- Revoke Access  
- Live Class Access  
- Quiz Related  
- Recording Video Access  
- Assignments  
- Tasks  

---

## Department Routing Configuration

| Category           | Department             | Email ID                     |
|------------------|--------------------|------------------------------|
| WiFi Issue         | IT Support           | it_support@innomatics.in     |
| Placement          | Placement Cell       | placement@innomatics.in      |
| Certification      | Admin Department     | admin@innomatics.in          |
| Batch Change       | Academic Coordinator | academic@innomatics.in       |
| Technical Doubt    | Trainer / Mentor    | trainer@innomatics.in        |
| LMS Access         | LMS Technical Support| lms_support@innomatics.in    |
| Payment Issue      | Accounts Department  | accounts@innomatics.in       |
| Assignments/Tasks  | Training Department  | training@innomatics.in       |

> Note: These are dummy emails. Replace with actual emails when deploying the workflow.

---

## Workflow Steps
1. **Query Submission (Google Form)**  
   Fields: Name, Enrollment ID, Batch Number, Branch (HYD_JNTU, HYD_LB_Nagar, Pune, Bangalore), Query  

2. **Google Sheet Trigger**  
   Triggers workflow automatically in n8n when a new query is added  

3. **Sentiment Analysis Node**  
   Detects urgency: **Urgent** or **Normal**  

4. **Basic LLM Chain Node**  
   Classifies the query into the correct department using system and user prompts  

5. **Switch / IF Node**  
   Matches the predicted category to the corresponding department email  

6. **Email Node**  
   Sends an automated email to the respective HOD containing query details  

---

## Example Output Email
**Subject:** Urgent Query - LMS Access (HYD_JNTU)  
**Body:**  
```

Dear [Department Head],

A new student query has been received.

🧍 Name: Vangapandu Lakshmi
🆔 Enrollment ID: DS2456
🏫 Branch: HYD_JNTU
📊 Sentiment: Urgent
📝 Query: “I can’t access my LMS account since yesterday.”

Please look into this issue at the earliest.

Thank You,
Innomatics Query Routing System

````

---

## Example Classification Flow
**Student Query:** "My LMS login is not working since morning."  
**Sentiment Node Output:** Urgent  
**LLM Node Output:**  
```json
{
  "sentiment": "urgent",
  "category": "LMS Access"
}
````

**Routing Result:** Email automatically sent to → **[lms_support@innomatics.in](mailto:lms_support@innomatics.in)**

---

## Workflow Diagram
<img width="1899" height="866" alt="Smart Query Routing System using n8n and LLM and Sentiment Analysis Image" src="https://github.com/user-attachments/assets/495b54b4-2b93-4c3a-8e9c-a7d2ebd710eb" />

---

## Links

* **YouTube Demo:** [Watch Complete Video](https://youtu.be/e-Eqs9Qh8aw)

---

## License

This project is licensed under the MIT License.

---

