# Hi there, I'm Manoj Kumar 👋

<p align="left">
  <a href="https://linkedin.com/in/matrix-mj"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:manojkr85079@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Mat-rixMJ"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

### 💫 About Me
I am a B.Sc. Computer Science student at **RCC Institute of Information Technology** (Expected 2027) based in Kolkata, India. I specialize in building **low-latency data systems, quantitative trading engines, and full-stack AI SaaS platforms**.

* 🏆 **TCS CodeVita Global Rank 674**
* 🚀 Passionate about high-throughput event-driven systems and LLM orchestration.
* 🎓 Actively seeking **Data Engineering, Full-Stack, or Software Development Internships**.

---

### 🚀 Highlighted Projects

#### 📈 **Algodhan / Smart-Trade** — *Quant ETL Pipeline & Algorithmic Execution Engine*
*Production-grade automated quantitative trading platform executing high-probability breakout strategies on NSE equities.*
*   **Live Demo**: [smtrade.space](http://smtrade.space) (Interactive Streamlit Dashboard)
*   **Core Systems**: Asynchronous WebSocket ingestion (Fyers API) with sub-100ms processing latency, vectorized technical indicator pipelines (Pandas/NumPy), and SQLite WAL concurrency.
*   **Infrastructure**: Hosted 24/7 on AWS EC2, managed via `systemd` service daemons behind an Nginx reverse proxy.
*   [👉 View Repository](https://github.com/Mat-rixMJ/Smart-Trade)
*   **Multi-Regime Backtesting & Out-of-Sample Performance Comparison**:
    *Optimized setups (v8 and v15 Pro) utilize an ML-based confidence filter to bypass high-fee/flat-market noise (zero-slippage benchmark with exact Dhan transaction costs):*
    
    | Regime (Period) | Baseline Return (DD) | v8 Exp Return (DD) | v15 Pro Return (DD) | v15 Pro Status |
    | :--- | :---: | :---: | :---: | :---: |
    | **Crash 2020** | -83.3% (69.3%) | **+195.7% (11.1%)** | **+196.8% (4.1%)** | 🟢 PASS |
    | **Bull 2021** | -93.0% (94.6%) | **+153.7% (20.3%)** | **+95.1% (7.0%)** | 🟢 PASS |
    | **Bear 2022** | -60.1% (57.6%) | **+231.9% (13.6%)** | **+114.4% (6.6%)** | 🟢 PASS |
    | **Sideways 2023** | -82.3% (95.2%) | **+124.4% (30.4%)** | **+78.8% (5.5%)** | 🟢 PASS |
    | **Paper Trade (OOS)** | -3.4% (8.8%) | **+10.7% (16.8%)** | **+17.6% (4.6%)** | 🟢 PASS |

#### 🛠️ **DevTracker** — *AI-Powered Developer Operations Platform*
*Full-stack serverless developer metrics and sprint tracking dashboard.*
*   **Core Systems**: Next.js serverless app, JWT authentication, and OpenRouter API integration routing across Qwen3, Gemini 2.5 Flash, and Llama.
*   **Features**: Real-time GitHub sync (commits, branches, deployment) and interactive Kanban board via REST APIs.
*   [👉 View Repository](https://github.com/Mat-rixMJ/DevTracker)

---

### 🛠️ Technical Stack & Skills

<table>
  <tr>
    <td valign="top" width="50%">
      <h4>💻 Languages & Core</h4>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
      <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
      <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"/>
    </td>
    <td valign="top" width="50%">
      <h4>📊 Data & Quant Engineering</h4>
      <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>
      <img src="https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socket.io&logoColor=white" alt="WebSockets"/>
      <img src="https://img.shields.io/badge/ETL_Pipelines-FF6F00?style=flat-square" alt="ETL"/>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h4>🤖 AI & LLM Orchestration</h4>
      <img src="https://img.shields.io/badge/OpenRouter-000000?style=flat-square" alt="OpenRouter"/>
      <img src="https://img.shields.io/badge/Gemini_2.5_Flash-8E75C2?style=flat-square&logo=google-gemini&logoColor=white" alt="Gemini"/>
      <img src="https://img.shields.io/badge/Llama_&_Qwen-0052CC?style=flat-square" alt="Llama/Qwen"/>
      <img src="https://img.shields.io/badge/Prompt_Engineering-FFCA28?style=flat-square&logoColor=black" alt="Prompt Engineering"/>
    </td>
    <td valign="top" width="50%">
      <h4>🌐 Frontend & Dashboards</h4>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js"/>
      <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
      <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
      <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white" alt="Plotly"/>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h4>☁️ DevOps & Infrastructure</h4>
      <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazon-ec2&logoColor=white" alt="EC2"/>
      <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/>
      <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx"/>
      <img src="https://img.shields.io/badge/Systemd-0078D4?style=flat-square" alt="systemd"/>
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
    </td>
    <td valign="top" width="50%">
      <h4>📈 Business Intelligence</h4>
      <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white" alt="Tableau"/>
      <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=power-bi&logoColor=black" alt="Power BI"/>
    </td>
  </tr>
</table>

---

### 📊 GitHub Stats & Metrics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Mat-rixMJ&show_icons=true&theme=tokyonight&count_private=true&hide_border=true" alt="Manoj's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mat-rixMJ&layout=compact&theme=tokyonight&hide_border=true" alt="Manoj's Top Languages" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Mat-rixMJ&theme=tokyonight&hide_border=true" alt="Manoj's Git Streak" />
</p>

---

### 📬 Contact & Connect
*   **Email**: [manojkr85079@gmail.com](mailto:manojkr85079@gmail.com)
*   **LinkedIn**: [/in/matrix-mj](https://linkedin.com/in/matrix-mj)
*   **Portfolio**: [smtrade.space](http://smtrade.space)
