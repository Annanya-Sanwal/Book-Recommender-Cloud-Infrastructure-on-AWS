# 📚 Book Recommender — Cloud Infrastructure on AWS

A machine learning-powered book recommendation system, fully containerized and deployed on AWS cloud infrastructure. Built to demonstrate end-to-end cloud engineering skills including Infrastructure as Code, CI/CD automation, and cloud monitoring.

---

## 🏗️ Architecture

```
User Request
     │
     ▼
GitHub Actions (CI/CD)
     │
     ▼
Docker Container (Flask + ML Model)
     │
     ▼
AWS EC2 (t2.micro) ──── AWS S3 (model storage)
     │
     ▼
AWS CloudWatch (monitoring + alerts)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Application | Python, Flask |
| Machine Learning | Scikit-Learn, Pandas, NumPy, TensorFlow |
| Containerization | Docker |
| Infrastructure (IaC) | Terraform |
| Cloud Platform | AWS (EC2, S3, CloudWatch, IAM, Security Groups) |
| CI/CD | GitHub Actions |
| OS | Ubuntu (Linux) |

---

## ✅ What This Project Demonstrates

- **Infrastructure as Code** — all AWS resources provisioned with Terraform, no manual clicking in console
- **Containerization** — app packaged in Docker for consistent, reproducible deployments
- **CI/CD Pipeline** — every push to `main` automatically builds and deploys via GitHub Actions
- **Cloud Security** — IAM roles, least-privilege access, security groups configured in Terraform
- **Monitoring** — CloudWatch alarms for CPU, memory, and application health
- **Cloud Networking** — VPC, security groups, inbound/outbound rules managed as code

---

## 📁 Project Structure

```
book-recommender/
├── app.py                  # Flask web application
├── model/
│   └── recommender.py      # Collaborative filtering ML model
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container configuration
├── terraform/
│   └── main.tf             # AWS infrastructure definition
└── .github/
    └── workflows/
        └── deploy.yml      # CI/CD pipeline
```

---

## 🚀 How to Run Locally

**Prerequisites:** Docker installed on your machine

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/book-recommender.git
cd book-recommender

# 2. Build the Docker image
docker build -t book-recommender .

# 3. Run the container
docker run -p 5000:5000 book-recommender

# 4. Open in browser
# http://localhost:5000
```

---

## ☁️ How to Deploy to AWS

**Prerequisites:** AWS CLI configured, Terraform installed

```bash
# 1. Configure AWS credentials
aws configure

# 2. Initialize Terraform
cd terraform
terraform init

# 3. Preview what will be created
terraform plan

# 4. Deploy to AWS
terraform apply

# 5. When done, destroy to avoid charges
terraform destroy
```

---

## 🔁 CI/CD Pipeline

Every push to the `main` branch automatically:

1. Checks out the latest code
2. Configures AWS credentials from GitHub Secrets
3. Builds a fresh Docker image
4. Deploys to the EC2 instance

GitHub Secrets required:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

---

## 📊 Monitoring

AWS CloudWatch is configured to:
- Alert when EC2 CPU usage exceeds **80%**
- Monitor application logs for errors
- Send email notifications via SNS on alarm trigger

---

## 💡 ML Model Details

The recommendation system uses **Collaborative Filtering**:

- **Algorithm:** User-based collaborative filtering
- **Libraries:** Scikit-Learn, Pandas, NumPy
- **Evaluation Metrics:** Precision, Recall, MAE
- **Data Processing:** EDA, feature engineering, data cleaning

---

## 💰 AWS Cost

This project runs on the **AWS Free Tier**:
- EC2 `t2.micro` — free for 12 months
- S3 — first 5GB free
- CloudWatch — basic monitoring free

> Always run `terraform destroy` when not actively using the infrastructure.

---

---

## 📄 License

MIT License — free to use and modify.
