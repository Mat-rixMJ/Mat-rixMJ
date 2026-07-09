# Hi there, I'm Manoj Kumar 👋

<p align="left">
  <a href="https://linkedin.com/in/matrix-mj"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:manojkr85079@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/Mat-rixMJ"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

### 💫 About Me
I am a B.Sc. Computer Science student at **RCC Institute of Information Technology** (Expected 2027) based in Kolkata, India. I specialize in building **low-latency data systems, quantitative trading engines, and autonomous AI agent orchestrations**.

* 🏆 **TCS CodeVita Global Rank 674**
* 🚀 Passionate about high-throughput event-driven architectures and production-grade LLM workflows.
* 🎓 Actively seeking **Data Engineering, Full-Stack, or Software Development Internships**.

---

### 🔥 Featured Projects

#### 🤖 [CrowdWisdomTrading Marketing Agents](https://github.com/Mat-rixMJ/Agent-collector)
*An autonomous 4-agent marketing pipeline executing competitor research, ad scraping & creation, influencer outreach, and content distribution. Runs end-to-end with a single command.*

```
┌─────────────────────────────────────────────────────────────┐
│                     main.py (Orchestrator)                  │
│         Poll-and-dispatch loop + Kanban board mgmt          │
├──────────┬──────────┬─────────────────┬─────────────────────┤
│ Marketing│   Ads    │   Influencer    │     Content          │
│ Manager  │ Manager  │   Outreach      │    Repurposer        │
├──────────┴──────────┴─────────────────┴─────────────────────┤
│                    Shared Tool Layer                          │
│  apify_client │ llm_client │ kanban │ memory │ telegram_bot  │
└─────────────────────────────────────────────────────────────┘
```

##### **Agent Architecture & Pipeline Roles**
| Agent | Core Objective & Deliverables |
| :--- | :--- |
| **🤖 Marketing Manager** | Competitor intelligence (5 briefs), positioning gap extraction, and strategic audience segmentation. |
| **✍️ Ads Manager** | Scrapes Meta Ads Library, extracts concepts, generates 3 psychological variants, and auto-revises via A/B scoring. |
| **📧 Influencer Outreach** | Discovers 70+ channels, extracts recent video titles, and drafts highly personalized outreach campaigns. |
| **♻️ Content Repurposer**| Fetches YouTube transcripts, extracts key insights, and generates X threads, LinkedIn posts, and video scripts. |

##### **Key Features & Capabilities**
*   ⚡ **Hermes-Native Workflows**: Built following the open agentic specification, allowing swappable LLM execution across OpenRouter, NVIDIA build, and local Ollama.
*   🧠 **State & Deduplication Memory**: Remembers processed videos, competitors, and influencers to cut repeat execution times by 50%.
*   🎯 **Feedback-Driven Optimization**: Closes the creative loop by grading ad scripts and automatically revising those scoring under 40/50.
*   📲 **Interactive Telegram Hub**: Supports conversational queries for stats (`/status`), scorecards (`/score`), and on-demand influencer campaigns.

*   [👉 View Repository](https://github.com/Mat-rixMJ/Agent-collector)

---

#### 📈 [Algodhan PropFirm Trading System](https://github.com/Mat-rixMJ/Smart-Trade)
*A systematic Gold (XAUUSD) scalping engine built to pass and sustain prop-firm challenges. Validated across 10 years of out-of-sample data, stress-tested across 5 dimensions, and deployed live with sub-second execution.*

##### **Strategy & Execution Performance**
| Metric | 10-Year OOS Walk-Forward (2016-2026) | 2-Year Walk-Forward (2024-2026) | Live IC Markets Demo (July 5-9) |
| :--- | :---: | :---: | :---: |
| **Total Trades** | 5,471 | 854 | 16 |
| **Net Profit** | **+$119,133 (+1,986%)** | **+$13,543 (+226%)** | **+$325.74** |
| **Profit Factor** | **2.68** | **2.42** | **2.28** |
| **Win Rate** | **64.6%** | **62.9%** | **56.3%** |
| **Max Drawdown** | **2.58%** | **2.89%** | *N/A (No major drawdowns)* |

##### **Key Features & Safety Protocols**
*   ⏱️ **Sub-Second Execution**: Achieved sub-second tick processing and placement via the MetaTrader 5 API hosted on AWS EC2.
*   🛡️ **FundedNext Compliance**: SQLite-persisted risk engine enforcing 4% daily loss / 8% max loss circuit breakers, weekend auto-flattening, and leverage/margin ceilings.
*   📊 **Intrabar Ratcheting Stop**: Multi-stage trailing stop updates on every tick to lock in profits at 0.5R and trailing jumps, preventing trend-reversal bleed.
*   🧪 **Adversarial Stress Testing**: Passed 5-dimensional testing including cost stress (3x costs), parameter robustness, and 10,000-run Monte Carlo simulations.

*   [👉 View Repository](https://github.com/Mat-rixMJ/Smart-Trade)

---

### 🛠️ More Projects

*   **🇮🇳 [Algodhan NSE Bot](https://github.com/Mat-rixMJ/Algodhan) — *Multi-Strategy Algorithmic Trading Platform***
    *   An automated trading platform executing 3 parallel strategy bots on Indian equities (NSE). Solved REST API rate limits by building a centralized caching candle daemon (`candle_service.py`), implemented pessimistic NSE transaction costs (brokerage, STT, exchange fees), and collects microstructure feature data into SQLite for offline ML training.
*   **🛠️ [DevTracker](https://github.com/Mat-rixMJ/DevTracker) — *AI-Powered Sprint & DevOps Tracker***
    *   A Next.js serverless sprint metrics dashboard utilizing OpenRouter to route developer updates across Qwen, Gemini, and Llama. Syncs real-time GitHub commits, branches, and deployments via REST APIs onto an interactive Kanban board.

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
      <img src="https://img.shields.io/badge/Backtesting-FF6F00?style=flat-square" alt="Backtesting"/>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h4>🤖 AI & Agentic Orchestration</h4>
      <img src="https://img.shields.io/badge/Hermes_Agent-000000?style=flat-square" alt="Hermes Agent"/>
      <img src="https://img.shields.io/badge/OpenRouter-000000?style=flat-square" alt="OpenRouter"/>
      <img src="https://img.shields.io/badge/Gemini-8E75C2?style=flat-square&logo=google-gemini&logoColor=white" alt="Gemini"/>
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
