## Hi there 👋
# Venkatesh Bathula

**Aspiring DevOps Engineer | AWS | Linux | Docker | CI/CD**

Hello, and welcome to my profile. I'm based in Hyderabad, India, and have 6 months of internship experience building React.js components and working with a team on CI/CD, Docker and AWS EC2 deployments.

I'm looking for a Junior DevOps or Cloud Engineer role.

## Technical Skills

- **Cloud:** AWS (EC2, IAM, S3, VPC, ECR, CloudFront), security groups
- **CI/CD and version control:** GitHub Actions, Git, GitHub (branching, pull requests, code review)
- **Containers:** Docker, Dockerfile, Docker Compose, Docker Hub, multi-container apps
- **Linux and networking:** Ubuntu, shell, SSH, TCP/IP, DNS, HTTP/HTTPS
- **Scripting:** Bash, Python
- **Development:** JavaScript, React.js, Redux, Ant Design, HTML5, CSS3

## Projects

### CI/CD Pipeline with GitHub Actions and AWS EC2

A pipeline that builds, tests and deploys an application on every push to the main branch.

- Flow: build, test, build Docker image, push to Docker Hub, then pull and deploy on AWS EC2 over SSH
- Failed tests stop the pipeline, so broken code never reaches deployment
- Docker Hub login and EC2 SSH key are stored as GitHub Secrets
- Failed workflow runs are debugged using GitHub Actions logs

### Three-Tier Application with Docker Compose

A containerized application with separate frontend, backend and database services.

- A Docker image for each tier, with the whole app starting through `docker compose up`
- A shared Docker network, so services communicate by name
- A Docker volume to keep database data across container restarts
- Settings such as database credentials kept in environment variables

### E-Commerce Website

A front-end store built with React.js, Axios, Tailwind CSS and Material UI, featuring product listings from an external API, cart controls and login/registration form validation.

## Experience

**Developer Intern (UI Development and DevOps Exposure)**  
Prasaditya Idea Pvt. Ltd., Hyderabad | Jun 2026 – Dec 2026

- Developed and maintained reusable React.js components and frontend libraries using Redux and Ant Design
- Worked closely with the team on CI/CD pipelines that automate build, test and deployment
- Wrote Dockerfiles and Compose files for consistent development and production environments
- Supported AWS EC2 deployments and troubleshot failures using pipeline and server logs
- Took part in frontend architecture discussions, code reviews and feature planning

## Education

**B.Tech in Information Technology** | 2020 – 2023  
Malla Reddy College of Engineering, Telangana

## Languages

Telugu (native), Hindi (C1), English (C1)

## Connect

Email: [venkateshyadavbathula@gmail.com](mailto:venkateshyadavbathula@gmail.com)
<!--
**venkatesh18-bathula/venkatesh18-bathula** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
