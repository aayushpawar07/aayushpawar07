<div align="center">

![Aayush Paradkar · Full Stack Developer and Freelancer · Java, Spring Boot and React](./assets/full-stack.svg)

<br/>

<p align="center">
  <a href="https://www.linkedin.com/in/AayushParadkar/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:ayushparadkar4@gmail.com"><img src="https://img.shields.io/badge/Email-10162c?style=for-the-badge&amp;logo=gmail&amp;logoColor=61edce" alt="Email" /></a>&nbsp;
  <a href="https://new-portfolio-react-delta.vercel.app"><img src="https://img.shields.io/badge/Portfolio-6C63FF?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Portfolio" /></a>&nbsp;
  <a href="https://leetcode.com/u/aayushparadkar99/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&amp;logo=leetcode&amp;logoColor=10162c" alt="LeetCode" /></a>
</p>

<p align="center">
  <a href="#what-i-build">What I Build</a> &nbsp;·&nbsp;
  <a href="#featured-projects">Featured Projects</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#live-snapshot">Live Snapshot</a> &nbsp;·&nbsp;
  <a href="#github-activity">GitHub Activity</a>
</p>

</div>

---

## Hey, I’m Aayush 👋

I’m a **full-stack developer and freelancer** building reliable web applications with **Java, Spring Boot, React, and TypeScript** — from clean REST APIs and database design to polished dashboards and Dockerized deployments.

My favorite part of a project is figuring out **what happens after someone clicks a button**. When a trainee hits **Submit**, should they see their score immediately? In [**AssessHub**](https://github.com/aayushpawar07/CodePlannet), an admin decides when results go live — and that one product decision shapes both the API contract and the screen the trainee sees.

> **Have a project in mind?** [Message me on LinkedIn](https://www.linkedin.com/in/AayushParadkar/) or email [ayushparadkar4@gmail.com](mailto:ayushparadkar4@gmail.com) with what you’re building, who will use it, and where you need help.

---

## What I Build

<table>
  <tr>
    <td width="33%" valign="top">
      <h3 align="center">🏢 Business Apps</h3>
      <p>Multi-role platforms with dedicated admin dashboards, clear permission boundaries, and workflows tailored for real teams.</p>
    </td>
    <td width="33%" valign="top">
      <h3 align="center">⚙️ Backend &amp; APIs</h3>
      <p>Spring Boot services, secure JWT/OTP authentication, third-party integrations, and schema migrations with Flyway or Liquibase.</p>
    </td>
    <td width="33%" valign="top">
      <h3 align="center">🎨 React Interfaces</h3>
      <p>Responsive TypeScript &amp; Tailwind frontends that turn complex operations into clean forms, tables, and obvious next steps.</p>
    </td>
  </tr>
</table>

---

## Featured Projects

| Project | Highlights | Stack |
| --- | --- | --- |
| [**Maa Paint House**](https://github.com/aayushpawar07/PaintHouseweb) | Bilingual (EN / हिंदी) paint catalogue &amp; WhatsApp enquiry platform with an interactive SVG colour visualizer, paint calculator, and JWT-protected admin dashboard. | `Spring Boot` `React` `TypeScript` `Flyway` `MySQL` `Docker` |
| [**AssessHub**](https://github.com/aayushpawar07/CodePlannet) | Internal MCQ assessment platform where teams assign tests, review submissions, and control when trainees can view released scores. | `Spring Security` `JWT + OTP` `React` `MySQL` |
| [**Liquify**](https://github.com/aayushpawar07/Liquify-) | Dynamic schema evolution engine where a REST API request programmatically generates and executes Liquibase migrations at runtime. | `Spring Boot` `Liquibase` `REST API` |
| [**Job Recommendation Portal**](https://github.com/aayushpawar07/JobRecommendationPortal) | Dual-role portal connecting students and recruiters in one system with scoped permissions and role-based workflows. | `Java` `Spring Boot` `MySQL` |

<details>
<summary><strong>🔍 Under the hood · How AssessHub handles results</strong></summary>

<br/>

1. A trainee signs in with a password and an email OTP verification code.
2. After the trainee submits a test, an admin reviews the submissions.
3. The admin releases scores through `POST /api/admin/tests/{id}/release`.
4. Trainees can now retrieve their results through `GET /api/results`.

[Explore the AssessHub API docs →](https://github.com/aayushpawar07/CodePlannet#readme)

</details>

<details>
<summary><strong>🏗️ Under the hood · Maa Paint House architecture</strong></summary>

<br/>

- **Clean modular monolith** — React + Vite + Tailwind frontend paired with a Spring Boot REST API behind Nginx.
- **Zero-friction local setup** — H2 file database with Flyway migrations (`V1` schema + `V2` seed catalogue) out of the box, switching cleanly to **MySQL 8.4** via Docker Compose in production.
- **Practical shop tools** — Interactive SVG room/exterior colour visualizer, paint quantity estimator, English/Hindi switcher, and prefilled WhatsApp enquiries.

[Explore Maa Paint House →](https://github.com/aayushpawar07/PaintHouseweb#readme)

</details>

<p align="right">
  <a href="https://github.com/aayushpawar07?tab=repositories"><strong>Browse all repositories →</strong></a>
</p>

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,hibernate,mysql,react,ts,tailwind,vite,docker,git&amp;theme=dark" alt="Java, Spring, Hibernate, MySQL, React, TypeScript, Tailwind CSS, Vite, Docker and Git" />
</p>

| Layer | Technologies |
| --- | --- |
| **Backend** | Java 21 · Spring Boot · Spring Security · JWT · REST APIs |
| **Frontend** | React · TypeScript · Tailwind CSS · Vite |
| **Data &amp; Migrations** | MySQL · Hibernate / JPA · Flyway · Liquibase · H2 |
| **DevOps &amp; Tooling** | Docker · Nginx · Git · GitHub Actions |

---

## Live Snapshot

<p align="center">
  <a href="https://leetcode.com/u/aayushparadkar99/"><img width="49%" src="./assets/leetcode/stats.svg" alt="Live LeetCode stats for aayushparadkar99" /></a>
  <img width="49%" src="./assets/weather/bhopal.svg" alt="Live weather and local time in Bhopal, India" />
</p>

<p align="center">
  <sub>Auto-updated every 3 hours via GitHub Actions</sub>
</p>

---

## GitHub Activity

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=aayushpawar07&amp;theme=tokyonight" alt="Top languages by repository count" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=aayushpawar07&amp;theme=tokyonight" alt="Top languages by commit count" />
</p>

<p align="center">
  <img width="40%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=aayushpawar07&amp;theme=tokyonight" alt="GitHub stats for Aayush Paradkar" />
  <img width="58.5%" src="https://streak-stats.demolab.com/?user=aayushpawar07&amp;theme=tokyonight&amp;hide_border=true&amp;border_radius=6" alt="Total contributions, current streak and longest streak" />
</p>

<h3 align="center">🐍 Contribution Snake</h3>

<p align="center">
  <img width="100%" src="./assets/snake.svg" alt="Animated snake collecting contributions from my GitHub calendar" />
</p>

<h3 align="center">🏆 GitHub Trophies</h3>

<p align="center">
  <img width="100%" src="https://github-trophies.vercel.app/?username=aayushpawar07&amp;theme=tokyonight&amp;column=6&amp;row=1" alt="Community trophies based on my GitHub activity" />
</p>

---

<p align="center">
  <sub>Open to freelance projects &amp; full-stack opportunities · Let’s build something useful together.</sub><br/>
  <sub><a href="https://www.linkedin.com/in/AayushParadkar/">LinkedIn</a> · <a href="mailto:ayushparadkar4@gmail.com">ayushparadkar4@gmail.com</a> · <a href="https://new-portfolio-react-delta.vercel.app">Portfolio</a></sub>
</p>
