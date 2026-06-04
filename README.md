# 🚀 Machine Learning & Architecture Handbook

Welcome to the definitive reference manual for core Machine Learning algorithms, statistical foundations, deep learning frameworks, and containerized MLOps workflows.

## 🛠️ Repository Architecture
* **01_Mathematical_Foundations**: Theoretical deep dives into analytical statistical properties and validation mechanics.
* **02_Classical_Machine_Learning**: Mathematical derivations from scratch alongside production `scikit-learn` and `XGBoost` pipelines.
* **03_Unsupervised_Learning**: Finding hidden structures in unlabelled datasets.
* **04_Neural_Networks_Deep_Learning**: Structural overviews of deep neural modeling.
* **05_Containerization_MLOps**: Packaging inference pipelines cleanly using Docker and Docker Compose.

## 🖥️ How to Run the Deployment Server Locally
1. Ensure you have Docker and Docker Compose installed.
2. Spin up the containerized FastAPI inference engine:
   ```bash
   docker compose up --build
3. Test the server endpoints at http://localhost:8080/.

---