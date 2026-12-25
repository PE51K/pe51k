<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <img src="./assets/header-light.svg" alt="Gregory Matsnev, Solutions Architect. From business process to AI in production: 5+ years with clients, 30+ client projects, thousands of users, terabytes of data." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://wa.me/19406026989"><img src="./assets/chips/whatsapp.svg" alt="WhatsApp"></a>
  <a href="https://t.me/gregory1m"><img src="./assets/chips/telegram.svg" alt="Telegram"></a>
  <a href="mailto:g.matsnev.ai@gmail.com"><img src="./assets/chips/email.svg" alt="Email"></a>
  <a href="https://www.linkedin.com/in/gregory-matsnev-ai/"><img src="./assets/chips/linkedin.svg" alt="LinkedIn"></a>
</p>

## About

I'm a Solutions Architect at [AllSee](https://en.allsee.team) with 5+ years of client AI delivery. I turn a business process into an AI system in production, from technical discovery and the proposal to solution design, a pilot and rollout. I have owned 30+ client projects this way, and 93% of them reached production. In each one I stay hands-on: I build the prototype and write production code in Python.

## Client systems in production

| System | Result |
|---|---|
| **Multi-agent system on Azure that plans doctor referral routes** | Built with LangGraph and MCP. Live two months after the first call, it serves 2,000+ families with premature babies |
| **RAG on AWS for legal consultations** | Amazon Bedrock and a vector database find the right passage among 2,000,000+ documents. Lawyers who use it close 23.4% more consultations |
| **Data pipeline on Databricks behind that RAG** | Spark jobs take 1.5 TB of legal documents through ETL into the vector database |
| **AI platform on GCP with model serving** | Serves open-weight LLMs through one API, on GPU nodes in Kubernetes provisioned with Terraform |
| **AI agent for furniture selection** | Works with the client's CRM and catalog through REST APIs, with guardrails and handoff to a manager. Closes 81% of incoming requests on its own |
| **Copilot for commercial proposals in Microsoft 365** | Built with Copilot Studio. Used by 17 of the client's 19 sales managers after two training workshops, and deals won with it grew by 12.7% |
| **Workflow automation for incoming sales email** | A fine-tuned open-weight LLM finds requests for commercial proposals and creates a lead in Salesforce for each. Saves the sales team about 5,520 hours a year |
| **AI agent for healthy meal selection** | 6,000+ customers. After A/B tests of OpenAI and Claude models, order conversion rose by 18% and cost per conversation fell by 37.6% |
| **Streaming forecast for a US music investment fund** | Trained in PyTorch on the fund's data in Snowflake. Analysts pick catalogs with it, and the ROI of those catalogs grew by 11.3% |

## How I work

| Step | What I do |
|---|---|
| **Discovery** | I map how a team works today and where AI saves real time or money. |
| **Proposal** | I scope the project with the client and write the technical proposal. I have scoped 50+ projects, and 38% of the proposals became contracts. |
| **Prototype** | I build a working version fast, so people react to something real. |
| **Evals** | I turn "it works" into a score on thousands of real user questions before release. |
| **Rollout** | I take the system to production with the engineers and train the client's staff. |

## Open source

<table>
  <tr>
    <th>Project</th>
    <th>What it is</th>
    <th width="210">&#8199;&#8199;&#8199;&#8199;Links&#8199;&#8199;&#8199;&#8199;</th>
  </tr>
  <tr>
    <td><b>AI agent for company knowledge base Q&amp;A</b></td>
    <td>BotLLM: a RAG agent in Telegram, on LangGraph with tool calling and vector search over Chroma</td>
    <td><a href="https://github.com/allseeteam/allsee-info-bot"><img src="./assets/chips/code.svg" alt="Code"></a></td>
  </tr>
  <tr>
    <td><b>AI assistant for meeting transcription and summarization</b></td>
    <td>AI Secretary: a Telegram assistant on WhisperX and FastAPI that transcribes a meeting, summarizes it and answers questions about the recording</td>
    <td><a href="https://github.com/allseeteam/ai-secretary"><img src="./assets/chips/code.svg" alt="Code"></a></td>
  </tr>
  <tr>
    <td><b>Python SDK for the YandexGPT API</b></td>
    <td>An async Python client with IAM authentication, published on PyPI</td>
    <td><a href="https://github.com/allseeteam/yandexgpt-python"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://pypi.org/project/yandexgpt-python/"><img src="./assets/chips/pypi.svg" alt="PyPI"></a></td>
  </tr>
  <tr>
    <td><b>Personal CRM</b></td>
    <td>A single-user CRM with a Kanban board and a relationship graph, on FastAPI and React</td>
    <td><a href="https://github.com/PE51K/personal-crm"><img src="./assets/chips/code.svg" alt="Code"></a></td>
  </tr>
</table>

## Research

<table>
  <tr>
    <th>Research</th>
    <th>Type</th>
    <th width="210">&#8199;&#8199;&#8199;&#8199;Links&#8199;&#8199;&#8199;&#8199;</th>
  </tr>
  <tr>
    <td><b>Uncertainty Decomposition for Clarification Seeking in LLM Agents</b><br>A prompt-based method and two benchmarks for LLM agents that ask for clarification on an underspecified task instead of guessing</td>
    <td nowrap>Paper, 2026</td>
    <td><a href="https://arxiv.org/abs/2606.19559"><img src="./assets/chips/arxiv.svg" alt="arXiv"></a> <a href="https://github.com/PE51K/udcs-in-llm-agents"><img src="./assets/chips/code.svg" alt="Code"></a></td>
  </tr>
  <tr>
    <td><b>Environment Synthesis and Reinforcement Learning for Interactive and Proactive LLM Agents</b><br>Generated environments and reinforcement learning for evaluating and improving LLM agents that ask questions, hand off tasks and offer help</td>
    <td nowrap>Research project</td>
    <td></td>
  </tr>
  <tr>
    <td><b>Uncertainty Estimation in Vision-Language-Action Models for Robotics</b><br>Controlled tests for comparing uncertainty estimation methods in vision-language-action models by the situations each one detects</td>
    <td nowrap>Research project</td>
    <td></td>
  </tr>
  <tr>
    <td><b>Multimodal Large Language Models with Direct Voice Input and Output</b><br>An end-to-end voice LLM with direct voice input and output, trained for Russian-Chinese conversations</td>
    <td nowrap>Bachelor's thesis, 2025</td>
    <td><a href="https://github.com/PE51K/ru-zh-moshi"><img src="./assets/chips/code.svg" alt="Code"></a></td>
  </tr>
</table>

## Hackathons

9 prizes, 6 of them first places.

<table>
  <tr>
    <th>Hackathon</th>
    <th width="110">Place</th>
    <th>Case</th>
    <th width="210">&#8199;&#8199;&#8199;&#8199;Links&#8199;&#8199;&#8199;&#8199;</th>
  </tr>
  <tr>
    <td><b>"Working Title" Hackathon 2025</b></td>
    <td>3rd</td>
    <td>A generator that shows what working at a company feels like, for HeadHunter</td>
    <td><a href="https://github.com/bukhanka/hruhruhru"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/1P3zbw5J3otgPf4enr0L1IstLkWI2LJkw/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>Digital Transformation Leaders 2025</b></td>
    <td>3rd</td>
    <td>An LLM agent for building data pipelines, for the Moscow Government</td>
    <td><a href="https://github.com/PE51K/lct-hack-2025"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/1pmEuRKfoVlcCeuAwX-DAJsn0ru5dAn3D/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>AI Product Hack 2025</b></td>
    <td>1st</td>
    <td>An AI career coach, for Yandex</td>
    <td><a href="https://github.com/denisalpino/AITHachathon"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/19cAOVOapiwOCh_LU5l_WOXew-tOJexnI/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>LLM Coding Challenge 2025</b></td>
    <td>2nd</td>
    <td>A generator of reports on developers' code quality, for AlfaStrakhovanie</td>
    <td><a href="https://github.com/AGI-in-2024/llm_coding_challenge"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/12yMFQXzp_wukbWQN1I59NB6knd0BkQVs/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>Digital Breakthrough 2024, National Finals</b></td>
    <td>1st</td>
    <td>Automatic tagging of video content, for Gazprom-Media</td>
    <td><a href="https://github.com/AGI-in-2024/AI-Video-Analysis"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/1lBvni3fFfGRgwPtrkvDX31CRQNJIVUuD/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>AI Product Hack 2024</b></td>
    <td>1st</td>
    <td>Generation of online store product cards, for Citilink</td>
    <td><a href="https://github.com/PE51K/ai-product-hack-2024"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/1F20WtVBBl6RCzszugy_UtO-bhDV0XY1k/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>AI Generative Product Hack 2023</b></td>
    <td>1st in&nbsp;case</td>
    <td>LLM analysis of advertising campaigns, for Binnopharm Group</td>
    <td><a href="https://drive.google.com/file/d/1Y6OgeLA4RfYE2LQRlDv9Jttaa8zZj4QV/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>FINOdays 2023</b></td>
    <td>1st in&nbsp;case</td>
    <td>Personalized cashback in a loyalty system, for Center-Invest Bank</td>
    <td><a href="https://github.com/AlexStr94/finodays"><img src="./assets/chips/code.svg" alt="Code"></a> <a href="https://drive.google.com/file/d/1JpEtCO2Jpou1cQzICTJ2cX31l5Irrdzc/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
  <tr>
    <td><b>Digital Breakthrough 2023, Southern Federal District</b></td>
    <td>1st</td>
    <td>Prediction of macro-financial model parameters, for the Central Bank of Russia</td>
    <td><a href="https://drive.google.com/file/d/1CkjEtedA5DT1NeSmxuGtiAhXybYbVfaL/view?usp=sharing"><img src="./assets/chips/certificate.svg" alt="Certificate"></a></td>
  </tr>
</table>

## Tech stack

| Area | Stack |
|---|---|
| **Cloud and deployment** | Azure, AWS, GCP, Kubernetes, Docker, Terraform |
| **LLM platforms** | OpenAI, Claude, Amazon Bedrock, Azure AI Foundry, Vertex AI, Copilot Studio |
| **Agents and RAG** | MCP, LangGraph, LangChain, vector databases, Chroma |
| **Data and integrations** | Databricks, Snowflake, Spark, Salesforce, Microsoft 365, REST APIs |
| **Engineering** | Python, SQL, TypeScript, FastAPI, PostgreSQL |
| **Models** | PyTorch, Transformers, vLLM, LoRA fine-tuning |
| **AI coding** | Claude Code, Cursor, GitHub Copilot |

## Elsewhere

<p>
  <a href="https://scholar.google.com/citations?user=-nwix9gAAAAJ"><img src="./assets/chips/scholar.svg" alt="Google Scholar"></a>
  <a href="https://huggingface.co/PE51K"><img src="./assets/chips/huggingface.svg" alt="Hugging Face"></a>
  <a href="https://www.youtube.com/@pe51k"><img src="./assets/chips/youtube.svg" alt="YouTube"></a>
  <a href="https://t.me/gregory_about_everything"><img src="./assets/chips/telegram-channel.svg" alt="Telegram channel"></a>
</p>
