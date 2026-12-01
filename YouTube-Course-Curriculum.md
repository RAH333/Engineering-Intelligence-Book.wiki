# Companion YouTube Video Course & Build Guide

This book powers the free 9-lecture YouTube series ***Engineering Intelligence: Building, Training, and Verifying AI Agents for Physical Simulation & Mechanical Design*** by **Rahul Saini**.

## 9-Lecture Curriculum Mapping
1. **Lecture 1:** From Text Chatbots to Tool-Using Engineering Agents *(Chapter 1)*
2. **Lecture 2:** The Five-Stage Lifecycle of Training Engineering Models *(Chapter 2)*
3. **Lecture 3:** Designing "Model-Breaking" Engineering Specifications *(Chapter 3)*
4. **Lecture 4:** The Open-Source CAD, Meshing & FEA Pipeline *(Chapter 4)*
5. **Lecture 5:** Writing Deterministic Python Graders & Acceptance Rubrics *(Chapter 5)*
6. **Lecture 6:** Data Generation Pipelines & Surrogate Modeling *(Chapter 6)*
7. **Lecture 7:** Reinforcement Learning — PRM, GRPO & `pass@k` *(Chapter 7)*
8. **Lecture 8:** Trajectory Auditing & Failure Mode Taxonomy (`E, I, C, S`) *(Chapter 8)*
9. **Lecture 9:** Capstone Walkthrough & The Future of Engineering AI *(Chapter 9)*

## Building Local `.docx` and `.pdf` Editions
To generate formatted Word and 6" × 9" KDP PDF editions directly from the Markdown manuscript in this repository:

```bash
pip install python-docx fpdf2
python scripts/build_editions.py
```
