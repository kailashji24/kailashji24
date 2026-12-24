<div align="center">
  <img src="assets/banner.svg" alt="Kailash Choudhary — DevOps, Cloud, Backend and Applied AI" width="100%"/>
  
  [![Portfolio](https://img.shields.io/badge/Portfolio-0369A1?style=for-the-badge&logo=vercel&logoColor=white)](https://kailash-portfolio-eight.vercel.app)
  [![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kailashji24)
</div>

## About me

Data Specialist at Velza Global, working across DevOps, cloud infrastructure, backend development and applied AI. Based in Pune, India.

I build Python backends for AI applications and automate how they ship. My focus is reliable infrastructure, secure delivery, automated testing and maintainable systems.

## Technical toolkit

**Cloud & infrastructure**

![AWS](https://img.shields.io/badge/AWS-173B57?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-173B57?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-173B57?style=flat-square) ![Nginx](https://img.shields.io/badge/Nginx-173B57?style=flat-square)

**DevOps & delivery**

![Docker](https://img.shields.io/badge/Docker-173B57?style=flat-square) ![Kubernetes](https://img.shields.io/badge/Kubernetes-173B57?style=flat-square) ![Helm](https://img.shields.io/badge/Helm-173B57?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-173B57?style=flat-square) ![Jenkins](https://img.shields.io/badge/Jenkins-173B57?style=flat-square)

**Backend & data**

![Python](https://img.shields.io/badge/Python-173B57?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-173B57?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-173B57?style=flat-square) ![Flask](https://img.shields.io/badge/Flask-173B57?style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-173B57?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-173B57?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-173B57?style=flat-square)

**Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-173B57?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-173B57?style=flat-square) ![CloudWatch](https://img.shields.io/badge/CloudWatch-173B57?style=flat-square)

**Applied AI**

![LangChain](https://img.shields.io/badge/LangChain-173B57?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-173B57?style=flat-square) ![TensorFlow](https://img.shields.io/badge/TensorFlow-173B57?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-173B57?style=flat-square)

## Infrastructure & delivery

- **[AWS infrastructure with Terraform](https://github.com/kailashji24/tech_eazy_devops/blob/main/main.tf)** — Infrastructure as code for AWS EC2.
- **[Flask deployment pipeline](https://github.com/kailashji24/flask-student-registration-devops/blob/main/Jenkinsfile)** — Jenkins validates Docker Compose configuration, builds and deploys services, then checks their status.

## Selected projects

### [Shopping agent](https://github.com/kailashji24/llm-shopping-agent)
What happens if the cart changes after a shopper confirms an order? The checkout service checks the cart again before placing the order. It uses a row lock on PostgreSQL and a process lock on SQLite.

[Order transaction](https://github.com/kailashji24/llm-shopping-agent/blob/main/app/services/orders.py) · [Service tests](https://github.com/kailashji24/llm-shopping-agent/blob/main/tests/test_services.py) · [CI workflow](https://github.com/kailashji24/llm-shopping-agent/blob/main/.github/workflows/ci.yml)

### [Document Q&A API](https://github.com/kailashji24/llm-document-qa-rag)
The API retrieves relevant PDF passages and returns sources alongside the answer. Follow a question from the FastAPI route to the retriever, or inspect the Kubernetes deployment.

[API routes](https://github.com/kailashji24/llm-document-qa-rag/blob/main/api/routes.py) · [Retrieval](https://github.com/kailashji24/llm-document-qa-rag/blob/main/retrieval/retriever.py) · [Kubernetes manifests](https://github.com/kailashji24/llm-document-qa-rag/tree/main/k8s)

### [Project health reporting](https://github.com/kailashji24/project-health-reporting-agent)
I keep the score calculation separate from the LLM summary. Python applies configurable thresholds and weights to schedule, milestone and risk data, so reviewers can trace a score back to the rules.

[Scoring engine](https://github.com/kailashji24/project-health-reporting-agent/blob/main/src/health_scoring_engine.py) · [Scoring tests](https://github.com/kailashji24/project-health-reporting-agent/blob/main/tests/test_health_scoring_engine.py) · [Methodology](https://github.com/kailashji24/project-health-reporting-agent/blob/main/docs/Project_Health_Assessment_Methodology.md)

### Computer vision

- **[Video activity recognition](https://github.com/kailashji24/Suspicious-Activity-Detection/blob/main/src/suspicious_activity/prediction.py)** — A TensorFlow model classifies sequences of video frames. The [Streamlit app](https://github.com/kailashji24/Suspicious-Activity-Detection/blob/main/app/streamlit_app.py) exposes the prediction workflow.

## Engineering approach

Infrastructure as code → Automated testing → Continuous delivery → Monitoring and improvement

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kailashji24/kailashji24/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kailashji24/kailashji24/output/snake.svg"/>
  <img alt="Contribution activity snake (generated by GitHub Actions)" src="https://raw.githubusercontent.com/kailashji24/kailashji24/output/snake.svg"/>
</picture>

[View repositories and contribution history](https://github.com/kailashji24?tab=repositories)

## Education & professional development

- B.E. in Computer Science & Engineering
- Cloud Computing & DevOps — iHUB DivyaSampark, IIT Roorkee

---

<div align="center">Engineering reliable systems, one commit at a time.</div>
