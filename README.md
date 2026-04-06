# 🚀 CI/CD Pipeline for Static Website using AWS S3 & GitHub Actions

## 📌 Project Overview

This project demonstrates an end-to-end CI/CD pipeline for deploying a static website using AWS S3 and GitHub Actions.

Whenever code is pushed to the GitHub repository, the pipeline automatically uploads the updated files to an S3 bucket and deploys the website.

---

## 🌐 Live Demo

👉 https://s3-ci-cd-bhargavi.s3.us-east-1.amazonaws.com/index.html

---

## 🧰 Tech Stack

* AWS S3 (Static Website Hosting)
* GitHub Actions (CI/CD Automation)
* AWS IAM (Access Management)
* HTML & CSS (Frontend)

---

## ⚙️ How It Works

1. Developer pushes code to GitHub
2. GitHub Actions workflow is triggered
3. AWS credentials are configured securely using GitHub Secrets
4. Files are uploaded to S3 using `aws s3 sync`
5. Website updates automatically 🚀

---

## 🏗️ Architecture

```
Local Code → GitHub Repo → GitHub Actions → AWS S3 → Live Website
```

---

## 📁 Project Structure

```
s3-ci-cd-project/
│── index.html
│── .github/
│   └── workflows/
│       └── deploy.yml
```

---

## 🔐 Security

* AWS credentials are stored securely using GitHub Secrets
* No sensitive information is exposed in the repository

---

## 📸 Screenshots

(Adding screenshots here)
* S3 Bucket Configuration
  <img width="2239" height="1399" alt="image" src="https://github.com/user-attachments/assets/6e10a16f-f3ab-4002-9220-128ea4afa907" />
* Website Output
  <img width="2238" height="1399" alt="image" src="https://github.com/user-attachments/assets/09edbe06-fe5d-4c80-827b-b0bae17eeb3f" />
* GitHub Actions Success
  <img width="2238" height="1399" alt="Screenshot 2026-04-06 223914" src="https://github.com/user-attachments/assets/204b2de5-c764-49d1-8401-d57c885635e9" />

* Workflow File
* <img width="2237" height="1394" alt="Screenshot 2026-04-06 231814" src="https://github.com/user-attachments/assets/ec0a8a55-e0a9-4700-92dc-991cba2ceba8" />


---

## 🚀 Key Features

* Automated deployment (CI/CD)
* No manual upload required
* Fast and reliable hosting using AWS S3
* Secure integration with AWS IAM

---

## 🧠 Learning Outcomes

* Understanding of CI/CD pipelines
* Hands-on experience with GitHub Actions
* AWS S3 static website hosting
* Secure credential management

---

## 🔮 Future Improvements

* Add custom domain using Route 53
* Improve UI/UX design
* Add multiple pages
* Integrate CloudFront (CDN)

---

## 🙌 Acknowledgement

This project was built as part of my DevOps learning journey to understand real-world deployment workflows.

---

## 📬 Contact

Feel free to connect with me on LinkedIn!
www.linkedin.com/in/bhargavi-habalkar2004
