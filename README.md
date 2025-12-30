# aws-s3-portfolio
# 🌐 Portfolio Website Deployment on AWS S3

This project demonstrates the deployment of a **static personal portfolio website** using **AWS S3 Static Website Hosting**.  
The portfolio is built using **HTML and CSS** and hosted in a secure, scalable, and cost-effective way on AWS.

---

## 🚀 Project Overview

- Developed a static portfolio website
- Hosted the website using **Amazon S3**
- Configured **Static Website Hosting**
- Applied **bucket policies** for public access
- Learned cloud deployment fundamentals

---

## 🛠️ Technologies Used

- **AWS S3**
- **HTML5**
- **CSS3**
- **AWS Management Console**

---
## 📂 Project Structure

portfolio-s3/
│
├── index.html
├── style.css
├── images/
│ └── (project images/assets)

## ⚙️ Deployment Steps

1. Created an **S3 bucket** with a globally unique name  
2. Disabled **Block Public Access**
3. Uploaded website files (`index.html`, `style.css`, assets)
4. Enabled **Static Website Hosting**
   - Index document: `index.html`
5. Added a **Bucket Policy** to allow public read access
6. Accessed the website using the **S3 Website Endpoint**

## 📚 Key Learnings

- Understanding AWS S3 as a static hosting service
- Static website deployment workflow on AWS
- Importance of correct file structure
- Basics of cloud storage, permissions, and access policies
