# Kailash Choudhary

I build Python backends for AI applications and automate how they ship. My projects cover **FastAPI, PostgreSQL, machine learning and cloud infrastructure**.

[Portfolio & contact](https://kailash-portfolio-eight.vercel.app) · [AWS EC2 with Terraform](https://github.com/kailashji24/tech_eazy_devops/blob/main/main.tf)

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

## DevOps and computer vision

- **[Flask deployment pipeline](https://github.com/kailashji24/flask-student-registration-devops/blob/main/Jenkinsfile)** — Jenkins validates the Docker Compose configuration, builds and deploys the services, then checks their status.
- **[Video activity recognition](https://github.com/kailashji24/Suspicious-Activity-Detection/blob/main/src/suspicious_activity/prediction.py)** — A TensorFlow model classifies sequences of video frames. The [Streamlit app](https://github.com/kailashji24/Suspicious-Activity-Detection/blob/main/app/streamlit_app.py) exposes the prediction workflow.
