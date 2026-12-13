<div align="center">

<a href="https://saitharunreddy.me">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=500&size=30&duration=3200&pause=900&color=7CF0B4&center=true&vCenter=true&width=760&lines=Hi%2C+I'm+Sai+Tharun+Reddy+Koppula+%F0%9F%91%8B;Backend+Developer+%C2%B7+Java+%26+Spring+Boot;I+built+writecode.in+%E2%80%94+code+in+16+languages;Final-year+CSE+%C2%B7+CGPA+9.30" alt="Typing intro" />
</a>

<p>
  <a href="https://saitharunreddy.me"><img src="https://img.shields.io/badge/Portfolio-saitharunreddy.me-7cf0b4?style=for-the-badge&logo=googlechrome&logoColor=04110d&labelColor=dff3ec" alt="Portfolio"/></a>
  <a href="https://www.saitharunreddy.me/resume"><img src="https://img.shields.io/badge/Resume-View-dff3ec?style=for-the-badge&logo=readdotcv&logoColor=04110d&labelColor=7cf0b4" alt="Resume"/></a>
  <a href="https://www.linkedin.com/in/koppulasaitharunreddy/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://leetcode.com/u/koppulasaitharunreddy/"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
  <a href="mailto:koppulasaitharunreddy7@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hi-04110d?style=for-the-badge&logo=gmail&logoColor=7cf0b4" alt="Email"/></a>
</p>

<a href="https://saitharunreddy.me">
  <img src="https://saitharunreddy.me/opengraph-image" width="760" alt="saitharunreddy.me — portfolio preview" />
</a>
<br/>
<sub>👆 Click to open my portfolio, <b>saitharunreddy.me</b>: projects, certifications and resume in one place.</sub>

</div>

---

### 👨‍💻 About me

I'm a final-year **Computer Science** student at Malla Reddy University, Hyderabad (**CGPA 9.30**), and an aspiring **backend developer** who likes building software that real people use.

My main project, **[writecode.in](https://writecode.in)**, is a live online IDE where students write, run and debug code in **16 languages** right in the browser. Building it taught me most of what I know about backend work: job queues, sandboxing untrusted code, streaming over WebSockets, and keeping a server alive when someone submits a fork bomb.

- 🎯 Looking for **entry-level Software Engineer / Java Backend** roles
- ☕ Most at home in **Java, Spring Boot, SQL and REST APIs**, also exploring **AI/ML and Cloud**
- 💼 Completed the **Deloitte Technology Job Simulation** (2025)
- 🧩 I enjoy debugging more than writing code. It feels like solving a puzzle.

---

### 🚀 Featured projects

#### 🖥️ [WriteCode – Online Coding Platform](https://writecode.in) &nbsp;·&nbsp; `React` `Redis` `PostgreSQL` `Docker` `WebSockets`

<a href="https://writecode.in"><img src="https://www.saitharunreddy.me/_next/image?url=%2Fimages%2Fwritecode.webp&w=1200&q=75" width="100%" alt="WriteCode screenshot"/></a>

A live browser IDE for 16 languages (Java, Python, C++ and more), with coding interviews and auto-graded online tests.

```mermaid
flowchart LR
    A[Browser IDE] -->|submit code| B[REST API]
    B -->|enqueue job| C[(Redis queue)]
    C --> D[Worker]
    D -->|run in sandbox| E[Isolated Docker container]
    E -->|stdout / stderr| D
    D -->|live output via WebSockets| A
```

- **Safe by design:** untrusted code runs with no network access, a read-only file system, and time, memory and process limits, so infinite loops and fork bombs can't touch the server
- **Fast:** caching repeated checks cut Docker CPU usage from **58% → 7%**
- **Shipped properly:** CI/CD with GitHub Actions and automatic rollback on failed deployments

#### 🧠 [Elevate – AI Job Match & Interview Prep](https://github.com/saitharun1903/BrowserExtention) &nbsp;·&nbsp; `Browser Extension` `REST APIs` `Database` `AI`

<a href="https://github.com/saitharun1903/BrowserExtention"><img src="https://www.saitharunreddy.me/_next/image?url=%2Fimages%2Felevate.webp&w=1200&q=75" width="100%" alt="Elevate screenshot"/></a>

A Chrome/Edge extension and web dashboard that saves a job posting in one click and shows how well your resume matches each requirement.

- AI extracts required and preferred skills, then marks each one **covered, missing or unclear** against your resume
- Generates a learning roadmap, practice interview questions with feedback, and resume suggestions
- Built-in application tracker with status, notes and reminders
- **Honest and private:** every skill is quoted from the real posting, a fallback analysis works when the AI is down, and user data is isolated at the database level

#### More on my portfolio

| Project | What it is | Stack |
|---|---|---|
| **Mentivox** | Placement preparation platform with mock interviews | React · Node.js · MongoDB · JWT |
| **Gym Nexus** | Gym management desktop app | Java · Swing · JDBC · MySQL |

<sub>👉 See every project with screenshots at <a href="https://saitharunreddy.me">saitharunreddy.me</a></sub>

---

### 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=java,python,spring,postgres,mysql,mongodb,redis,docker,react,nodejs,aws,githubactions,postman,git,vscode&perline=15" alt="Tech stack"/>
</p>

| Area | Skills |
|---|---|
| **Languages** | Java, Python, SQL |
| **Core Java** | OOP, Collections, Exception Handling, Generics, Multithreading |
| **Backend & Web** | Spring Boot, REST APIs, JDBC, WebSockets |
| **Databases** | MySQL, PostgreSQL, MongoDB, Redis |
| **DevOps & Cloud** | Docker, GitHub Actions (CI/CD), AWS fundamentals |
| **Tools** | Git, Postman, VS Code |
| **CS Fundamentals** | Data Structures & Algorithms, DBMS |

---

### 🏆 Achievements & certifications

**Achievements**
- 🥉 **Third Place** – College-Level Hackathon 2025
- 🥇 **Winner** – Technovanza Technical Quiz 2024
- 🇮🇳 **Participant** – Smart India Hackathon 2024

**Certifications** (11 in total, all on [my portfolio](https://saitharunreddy.me))
- 📜 NPTEL – Software Project Management (**83%, Top 2%**)
- ☁️ AWS Academy – Cloud Foundations & Cloud Security Foundations
- 📜 Data Structures and Algorithms using Java – *Infosys Springboard*
- 📜 Database Management Systems – *Scaler Topics*
- 🤖 ML Ops Fundamentals – *Scaler*

---

### 📈 GitHub activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=saitharun1903&show_icons=true&hide_border=true&include_all_commits=true&bg_color=04110d&title_color=7cf0b4&icon_color=7cf0b4&text_color=dff3ec" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=saitharun1903&layout=compact&hide_border=true&bg_color=04110d&title_color=7cf0b4&text_color=dff3ec" alt="Top languages"/>
  <br/>
  <img src="https://streak-stats.demolab.com?user=saitharun1903&hide_border=true&background=04110d&ring=7cf0b4&fire=7cf0b4&currStreakLabel=7cf0b4&sideLabels=dff3ec&dates=8fb5a8&currStreakNum=dff3ec&sideNums=dff3ec" alt="GitHub streak"/>
</div>

---

<div align="center">

### 🤝 Let's talk

**Open to Software Engineer / Java Backend roles and internships.**<br/>
Ask me about Java, Spring Boot, DSA or how writecode.in runs code safely.

<a href="https://saitharunreddy.me"><img src="https://img.shields.io/badge/Visit%20my%20portfolio-saitharunreddy.me-7cf0b4?style=for-the-badge&labelColor=04110d" alt="Visit portfolio"/></a>

📫 [koppulasaitharunreddy7@gmail.com](mailto:koppulasaitharunreddy7@gmail.com) &nbsp;·&nbsp; 💼 [LinkedIn](https://www.linkedin.com/in/koppulasaitharunreddy/) &nbsp;·&nbsp; 🧮 [LeetCode](https://leetcode.com/u/koppulasaitharunreddy/)

<img src="https://komarev.com/ghpvc/?username=saitharun1903&color=7cf0b4&style=flat-square&label=Profile+views" alt="Profile views"/>

</div>
