<a href="https://parvachhatrola.me"><img src="/assets/banner-light.svg" width="100%" alt="Parva Chhatrola, AI/ML Developer and Full Stack Engineer. 3rd-year B.Tech CSE at CSPIT, CHARUSAT, Gujarat, India. IEEE CS Chair 2025–26. Available for thoughtful work. I build intelligent systems that make complicated things simple."></a>

<p align="center">
  <a href="https://parvachhatrola.me"><img src="/assets/btn-portfolio.svg" height="56" alt="Portfolio: parvachhatrola.me"></a>
  <a href="https://www.linkedin.com/in/parva-chhatrola-0272a8346/"><img src="/assets/btn-linkedin.svg" height="56" alt="LinkedIn: Parva Chhatrola"></a>
  <a href="mailto:parva@ieee.org"><img src="/assets/btn-email.svg" height="56" alt="Email: parva@ieee.org"></a>
</p>

I build LLM apps, AI voice pipelines and the full stack products around them. I'm drawn to AI that holds up outside a demo: tool calling, structured outputs and guardrails, tuned for real-world reliability.

I'm open to internships and project work in AI/ML and full stack.

## Highlights

<picture>
  <img src="/assets/highlights.svg" width="100%" alt="First Runner-Up out of 550+ teams at the IBM Bob AI Hackathon × CHARUSAT, winning ₹25,000 with YieldGuard as part of Team DuckDuckGo. Built a full-scale Laboratory Information Management System as an intern at Gujarat State Fertilizers & Chemicals Ltd. (GSFC). Top 7 out of 45 teams at the Chaos2Commit hackathon by Futurrizon × CHARUSAT with KHOJ.AI. Chairperson of the IEEE Computer Society chapter at CHARUSAT Student Branch for the 2025–26 term.">
</picture>

## Projects

### [EkaYantra](https://github.com/Parva-28/EkaYantra)

**A visual task factory that tests whether AI vision models really read an image or just guess.** I built it for the Innodata AI Hackathon on Hack2skill (Track 2: Visual Task Factory). · [Live demo](https://ekayantra.onrender.com)

<p align="center">
  <img src="/assets/ekayantra-workspace.webp" width="49%" alt="EkaYantra workspace asking 'Can AI read the route?', showing a network diagram where one link has failed, with buttons for four versions of the network and a Reveal proof button, above stats for 715 saved visual tasks, 25 image families and 16 of 16 benchmark answers confirmed twice">
  <img src="/assets/ekayantra-understanding.webp" width="49%" alt="EkaYantra Method page asking 'Does a right answer mean the model understood the image?', comparing accuracy and understanding bars with 95% intervals for five vision models, from Mistral Large 4 at 100% to SmolVLM 500M at 35% accuracy but 13% understanding">
</p>

- **Makes its own questions and proves the answers:** 25 image families, from network diagrams and circuit schematics to ECG strips and flood maps. Every answer is checked without any AI model; network answers are solved twice, by NetworkX and by a separate solver.
- **Main study:** a frozen 16-diagram benchmark that asks whether one failed link really cuts off a server. One small model scored 12/16 yet caught none of the 4 real outages.
- **Right answer or real understanding?** 256 verified redraws test whether a correct answer survives when the same task is redrawn. SmolVLM falls from 35% to 13%, while Mistral Large 4 kept every task it finished.
- **Five vision models from 0.5B to about 1T parameters**, run offline with llama.cpp and through free API tiers. Every score links back to its image, raw reply and proof. 288 tests, mutation-tested checkers, and the whole project cost $0.

`Next.js` `React` `TypeScript` `FastAPI` `Python` `NetworkX` `Pillow` `SQLite` `llama.cpp` `OpenRouter` `Docker`

### KHOJ.AI (खोज.AI)

**AI that finds real work for companies and people, calls to qualify it, and books the meeting.** *Khoj* means "search" in Hindi. I was team leader, building it with Jenil Bhisra and Mahaan Thakkar for the Chaos2Commit hackathon by Futurrizon × CHARUSAT, where we reached the Top 7 out of 45 teams.

<p align="center">
  <img src="/assets/khoj-call-analysis.webp" width="49%" alt="KHOJ.AI call page with an AI summary, interest score of 82 out of 100, qualification details, key moments and a follow-up email draft, using demo data">
  <img src="/assets/khoj-lead-discovery.webp" width="49%" alt="KHOJ.AI Lead Discovery page with suggested search phrases, target industries, locations and public sources such as EU, UK and US tenders, using demo data">
</p>

- **For companies:** finds matching public tenders, projects and job posts, scores each one from 0 to 100 with quoted evidence, links it to the original post, and looks up missing contacts on the company's own website.
- **For freelancers and job seekers:** turns a CV into a profile and finds matching work. If they opt in, companies can talk to their personal AI agent, which answers only from that profile, and propose a meeting.
- **AI voice agent:** asks about need, budget, decision-maker and timing, holds the conversation in English, Hindi or Gujarati, and always says it's an AI. Calls end with a summary, transcript, interest score and follow-up email draft. Tested through browser calls and a live Twilio phone call.
- **Also:** an interface in English, Hindi, Gujarati and Spanish, an in-app helper called Ask KHOJ, an admin console with fraud flags and an audit log, and about 800 backend tests.

`React` `TypeScript` `FastAPI` `PostgreSQL` `Twilio` `Sarvam AI` `Groq` `Gemini` `Capacitor`

### [YieldGuard](https://github.com/Parva-28/bob-ai-hackathon-DuckDuckGo)

AI root-cause assistant for semiconductor wafer yield, built with Team DuckDuckGo. It classifies wafer-map defects with a CNN (macro-F1 of 0.9232 on a held-out split of 9,357 maps), scores sensor anomalies with an Isolation Forest, and uses watsonx.ai to rank root causes, with every hypothesis citing its evidence.

`Python` `PyTorch` `FastAPI` `Next.js` `TypeScript` `IBM Bob` `MCP` `watsonx.ai`

### EmoDiary

Emotion-aware journaling app with a real-time AI voice companion. Llama via Groq extracts multi-label emotion tags and generates sentiment reports for each entry, Groq Whisper handles transcription, and Sarvam AI provides natural speech in Hindi, Hinglish, Gujarati and English.

`Python` `Llama (Groq)` `Groq Whisper` `Sarvam AI` · Repo: [Heet-P/emoDiary](https://github.com/Heet-P/emoDiary)

### Meeting Monitor

AI meeting intelligence with audio capture, real-time transcription, jargon-aware insights, automated summaries and end-of-meeting sentiment.

`Python` `NVIDIA NIMs` · Repo: [Heet-P/MeetingMonitor](https://github.com/Heet-P/MeetingMonitor)

### Portfolio

My personal site, built with React and Vite and deployed to GitHub Pages through GitHub Actions.

`React` `Vite` `JavaScript` · [Live site](https://parvachhatrola.me) · [Source](https://github.com/Parva-28/Portfolio_Parva)

## Experience

**Laboratory Management System Developer (Intern), GSFC** · May – Jun 2026

- Built a full-scale LIMS digitizing the sample lifecycle from raw materials through in-process to finished product testing, with role-based access and audit-friendly history tracking
- Designed modules for sample registration, test requests, results entry, approvals and exportable reporting views, refining requirements and UX with stakeholders
- Developed Power BI dashboards for quality trends, batch-level insights and operational KPIs
- Completed industry training in .NET application development and SAP enterprise systems

**Chairperson, IEEE Computer Society Chapter, CHARUSAT Student Branch** · 2025–26 term

- Organized workshops, hackathon teams and technical events
- Mentored junior members in programming, project development and career preparation

## Hackathons

| Hackathon | Result | Project |
| --- | --- | --- |
| Innodata AI Hackathon on Hack2skill, Track 2 | Called back by the organisers for further evaluation | EkaYantra |
| IBM Bob AI Hackathon × CHARUSAT | First Runner-Up out of 550+ teams, ₹25,000 prize | YieldGuard |
| Chaos2Commit, Futurrizon × CHARUSAT | Top 7 out of 45 teams | KHOJ.AI |
| RECKON 7.0, JIET College, Jodhpur | National finals | EmoDiary |
| MSBC Hackathon | National finals | Meeting Monitor |
| Odoo × CHARUSAT Hackathon | — | Tax-saving web solution for small businesses |
| Google Developers Group 7-Day Hackathon | Competed across 3 progressive rounds, easy to advanced | — |

## Tech stack

<p align="center">
  <img src="/assets/tech-stack.svg" alt="Python, JavaScript, TypeScript, HTML, CSS, React, Next.js, Node.js, Express, Django, Tailwind CSS, Vite, MongoDB, Docker, GitHub Actions, Git, GitHub and Figma">
</p>

<p align="center">
  <b>Also:</b> Machine Learning, LLMs, Prompt Engineering, Groq, Sarvam AI, SQL, Power BI, Requirements Gathering, Documentation
</p>

## Education

**B.Tech in Computer Science & Engineering**, CSPIT, CHARUSAT

Relevant coursework: Machine Learning, Data Structures, Data Science, Computer Systems

## GitHub activity

<p align="center">
  <img src="/github-metrics.svg" alt="GitHub metrics for Parva-28: most used languages and contribution calendar">
</p>
