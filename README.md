<div align="center">

# Hi, I'm Mohd Saud 👋

**B.Tech CSE graduate · aspiring Cloud & DevOps engineer · Lucknow, India**

I learn by building real things and taking them apart: a DevSecOps pipeline, a masjid display that runs on my
family's TV every day, and an electric scooter's dashboard I opened up to see how it works.

[**Portfolio**](https://mohdsaud888.github.io/Personal_Portfolio/) &nbsp;·&nbsp;
[**LinkedIn**](https://www.linkedin.com/in/mohdsaud1/) &nbsp;·&nbsp;
Open to entry-level Cloud / DevOps roles and internships

</div>

---

## 🚀 Projects

### 🔐 [SecureOps: a DevSecOps pipeline](https://github.com/MOHDSAUD888/Secure-cloud-devsecops)

A small Flask app wrapped in a CI pipeline that runs on every push: it installs the app, runs the unit tests,
builds a Docker image tagged with the commit, and scans it with Trivy for HIGH and CRITICAL vulnerabilities.
Secrets, Terraform state and keys stay out of Git from the first commit.

**Next:** fail the build on serious findings, GitHub OIDC to AWS, push to Amazon ECR, and deploy to EC2 with
Terraform and CloudWatch alarms.

`Python` `Flask` `Docker` `GitHub Actions` `Trivy` `Terraform` `AWS`

### 🕌 [Islamic TV Launcher](https://github.com/MOHDSAUD888/islamic-tv-launcher)

<a href="https://github.com/MOHDSAUD888/islamic-tv-launcher"><img src="https://raw.githubusercontent.com/MOHDSAUD888/islamic-tv-launcher/main/docs/screenshots/masjid-board.jpg" width="720" alt="The masjid board screensaver running on a Sony Bravia: a large clock, the next prayer in a mihrab arch with its countdown, a month calendar, and a card for each prayer"></a>

An Android TV home screen that turns the family TV into a masjid display. It shows the prayer times, uses a
masjid prayer board as the screensaver, and plays the azan full screen at every prayer, even waking the TV from
standby, with each Arabic word lit as it is called. It runs daily on a Sony Bravia at home.

The hard part was making it reliable. The TV has no clock battery, so after a power cut it thinks it is 2018. I
debugged a missed Fajr azan from the TV's own logs over ADB, then gave the launcher its own clock with the
internet as a backup. Now no azan plays at a wrong hour.

`Java` `Android TV` `ADB` `Python` `Whisper` · built on [cleanyourtv](https://github.com/Gathin23/cleanyourtv)

### ⚡ [Ola S1 Air / S1 Pro: head unit reverse engineering](https://github.com/MOHDSAUD888/OLA-S1Air-S1Pro-YouTube)

The dashboard of my own Ola S1 scooter is an Android computer. I found that a root service on it was hidden by
an IPv4-only firewall but open over IPv6. That led to a root shell, live CAN bus reading, battery data for all 14
cells, and YouTube playing full screen on the dashboard. Nothing is flashed and every step can be undone. The
repo has no keys or secrets. It also includes an Android companion app.

`Android` `Java` `Python` `ADB` `IPv6` `gRPC` `CAN bus` `Security research`

### 🌐 [Personal Portfolio](https://github.com/MOHDSAUD888/Personal_Portfolio) · [live site](https://mohdsaud888.github.io/Personal_Portfolio/)

My portfolio site on GitHub Pages. Its content is loaded from a spreadsheet, so I can update it without
touching the code.

`HTML` `CSS` `JavaScript` `GitHub Pages`

---

## 🧰 Skills

**Hands-on, used in the repositories above**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Learning and practising, in labs and coursework**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

EC2 · S3 · VPC · IAM · ECR · networking (TCP/IP, DNS, subnetting, security groups)

---

## 🧭 About me

- 🎓 B.Tech in Computer Science & Engineering, AKTU Lucknow (2026)
- 💼 Nearly 4 years as a Service Advisor at an authorised Maruti Suzuki dealership: customers, escalations,
  technicians and billing in a busy workshop
- 📚 Preparing for **AWS Solutions Architect – Associate** (not certified yet)
- 🔜 Next: Terraform resources on AWS for SecureOps
