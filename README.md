# Smart Grade AI

**An AI-powered Learning Management System that automates the assessment lifecycle, from submission to grading, feedback and personalised mentoring.**

![Imagine Cup 2025](https://img.shields.io/badge/Imagine%20Cup%202025-Global%20Semifinalist-0078D4)
![Microsoft for Startups](https://img.shields.io/badge/Microsoft%20for%20Startups-%2425K%20Azure%20credits-5E5E5E)
![UMT](https://img.shields.io/badge/UMT%20LMS-integration%20agreement-2E7D32)

> This repository is a project showcase. It documents the product, architecture and engineering work.

## Recognition and adoption

- **Microsoft Imagine Cup 2025 Global Semifinalist**, the only South Asian team to qualify from 20,000+ submissions
- **$25,000 in Azure credits** awarded through Microsoft for Startups
- **Signed agreement with the Provost of the University of Management and Technology (UMT)** to integrate Smart Grade AI into the university LMS

## The problem

Manual grading is slow, inconsistent across markers and often produces shallow feedback. Teachers also lack tools to spot class-wide weaknesses or guide each student through their actual gaps.

## The solution

Teachers create classes, assessments and rubrics. Students submit answers as PDFs or images. The system grades them against the rubric, produces question-wise feedback, and generates a PDF report per student and an Excel report per class.

## Key features

| Feature | What it does |
|---|---|
| **Rubric-based AI grading** | Grades text, code and diagram-heavy papers, returning question-wise marks, detailed feedback and structured JSON |
| **AI Mentor (per student)** | RAG chatbot over the student's own graded work that surfaces weak areas and recommends study plans |
| **AI Teacher Assistant** | Class-wide insights, struggling-student detection, weekly reports and remedial practice suggestions |
| **Automated reports** | PDF per student, Excel per class |
| **Role-based dashboards** | Separate teacher, student and admin experiences |

## How it works

```mermaid
flowchart LR
    A[Student submission<br/>PDF or image] --> B[Mistral OCR]
    B --> C[LangGraph<br/>grading workflow]
    R[Teacher rubric] --> C
    C --> D[Azure OpenAI<br/>evaluation]
    D --> E[PDF and Excel reports]
    E --> F[(Per-student<br/>vector store)]
    F --> G[AI Mentor]
    D --> H[AI Teacher Assistant]
```

## Engineering highlights

- **Structured grading output:** one JSON result per assessment feeds both analytics and retrieval, not just a score on screen.
- **Student-scoped retrieval:** each student has a separate vector store, so mentor answers are grounded in that student's own performance.
- **Separated services:** a Node.js/Express LMS core and a FastAPI/LangGraph AI service.
- **Multimodal input:** handles scanned and image-based answers, including diagrams.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Framer Motion, Recharts |
| Auth | Clerk (role-based access) |
| Backend | Node.js, Express |
| AI service | FastAPI, LangGraph, Azure OpenAI (GPT-4 class), Mistral OCR |
| Data and storage | MongoDB / Cosmos DB, Cloudinary |
| Deployment | Docker, Azure Container Apps |
