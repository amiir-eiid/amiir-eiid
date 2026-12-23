<p align="center">
  <a href="https://ai-portfolio-lab-84ca.sunshinyboar10.chatgpt.site/">
    <img src="assets/profile-banner.png" width="100%" alt="Amir Eid — AI &amp; Machine Learning Engineer | IBM Certified | Generative AI &amp; NLP">
  </a>
</p>

<h2 align="center">I build AI systems from the model up.</h2>

<p align="center">
  From understanding the mathematics and architecture behind language models<br>
  to building ML applications and AI agents that solve practical problems.
</p>

<p align="center">
  <a href="https://ai-portfolio-lab-84ca.sunshinyboar10.chatgpt.site/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-087F8C?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/amir-eid-808530263/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"></a>
  <a href="mailto:amiir.mansourr@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-334155?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="#about-me">About me</a> &nbsp;·&nbsp;
  <a href="#flagship-project">Flagship project</a> &nbsp;·&nbsp;
  <a href="#selected-projects">Selected projects</a> &nbsp;·&nbsp;
  <a href="#technical-stack">Technical stack</a>
</p>

---

## About me

I'm **Amir Eid**, an IBM-certified Data Science and Machine Learning professional and a Computer Science and Statistics graduate from Helwan University, Egypt.

My interest in Generative AI grew during my internship at ISYS and my graduation project, where I worked on AI agents. I wanted to understand the models that power these systems, so I started exploring their internals and implementing them piece by piece.

Today, I build projects across **machine learning, deep learning, NLP, and Generative AI**. I enjoy turning complex concepts into working code, testing the results, and documenting what I learn so others can follow the same journey.

<p align="center">
  <strong>Data Analysis &nbsp; → &nbsp; Machine Learning &nbsp; → &nbsp; Deep Learning &nbsp; → &nbsp; NLP &nbsp; → &nbsp; Generative AI</strong>
</p>

## Flagship project

### Tiny GPT · Building a language model from scratch

<p>
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white">
  <img alt="Decoder-only Transformer" src="https://img.shields.io/badge/Decoder--only_Transformer-334155?style=flat-square">
  <img alt="Research prototype" src="https://img.shields.io/badge/Research_prototype-087F8C?style=flat-square">
</p>

A compact GPT-style Transformer implemented directly using PyTorch primitives, with custom causal attention, learned positional embeddings, weight tying, generation strategies, and automated validation tests.

<p align="center">
  <a href="https://github.com/amiir-eiid/Generative-AI-Engineering-From-Scratch/tree/main/02%20-%20transformer/Tiny-GPT%20Language%20Model">
    <img src="assets/tiny-gpt-architecture.png" alt="Tiny GPT architecture showing the decoder-only Transformer and final-token inference path" width="100%">
  </a>
</p>

<table>
  <tr>
    <td align="center"><strong>5.31M</strong><br><sub>Trainable parameters</sub></td>
    <td align="center"><strong>4</strong><br><sub>Decoder blocks</sub></td>
    <td align="center"><strong>4</strong><br><sub>Attention heads / layer</sub></td>
    <td align="center"><strong>256</strong><br><sub>Context tokens</sub></td>
  </tr>
</table>

My experiments investigate correctness, autoregressive decoding, and efficient output projection. I am extending the same learning journey into language model training and evaluation.

<sub>Architecture figures refer to the documented default configuration of my educational model, not a pretrained GPT-2 checkpoint.</sub>

<p>
  <a href="https://github.com/amiir-eiid/Generative-AI-Engineering-From-Scratch/tree/main/02%20-%20transformer/Tiny-GPT%20Language%20Model"><img alt="Explore Tiny GPT" src="https://img.shields.io/badge/Explore_Tiny_GPT-087F8C?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://github.com/amiir-eiid/Generative-AI-Engineering-From-Scratch"><img alt="Full GenAI Journey" src="https://img.shields.io/badge/Full_GenAI_Journey-334155?style=for-the-badge&amp;logo=github&amp;logoColor=white"></a>
</p>

## Selected projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <sub><strong>LLM IMPLEMENTATIONS</strong></sub>
      <h3>Generative AI Engineering from Scratch</h3>
      <p>A hands-on engineering roadmap with custom tokenization, embeddings, attention, decoder blocks, generation, and training experiments. Each component is documented and tested.</p>
      <p><code>Python · PyTorch · NumPy</code></p>
      <p><a href="https://github.com/amiir-eiid/Generative-AI-Engineering-From-Scratch"><strong>Repository ↗</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <sub><strong>MULTI-AGENT AI</strong></sub>
      <h3>Investment Banking Assistant</h3>
      <p>A multi-agent assistant designed to coordinate specialized agents for equity research, company valuation, market monitoring, and financial analysis.</p>
      <p><code>IBM watsonx Orchestrate · AI Agents</code></p>
      <p><a href="https://github.com/amiir-eiid/Investment-Banking-Assistant"><strong>Repository ↗</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><strong>DEEP LEARNING · LIVE APP</strong></sub>
      <h3>Handwritten Digit Recognition</h3>
      <p>An interactive drawing lab for digit classification, autoencoder reconstruction, and latent-space interpolation. Explore model behavior directly in the browser.</p>
      <p><code>PyTorch · Streamlit · Autoencoders</code></p>
      <p><a href="https://github.com/amiir-eiid/handwritten-digit-recognition"><strong>Repository ↗</strong></a> &nbsp;·&nbsp; <a href="https://handwritten-digit-recognition-cfkue8euxhdfhntwl9dygs.streamlit.app/"><strong>Live demo ↗</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <sub><strong>MACHINE LEARNING · LIVE APP</strong></sub>
      <h3>VaultIQ — Loan Intelligence</h3>
      <p>An end-to-end loan approval prediction system using an optimized CatBoost classifier, interactive probability charts, and feature-importance analysis.</p>
      <p><code>CatBoost · Streamlit · Plotly</code></p>
      <p><a href="https://github.com/amiir-eiid/Loan-Approval-Classification"><strong>Repository ↗</strong></a> &nbsp;·&nbsp; <a href="https://loan-approval-classification-bbgqhxe3bryevcs978wsjj.streamlit.app/"><strong>Live demo ↗</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><strong>MACHINE LEARNING · WEB APPLICATION</strong></sub>
      <h3>AI Car Price Prediction</h3>
      <p>A regression system for used-car price estimation that combines feature engineering, ensemble learning, model selection, a REST API, and a web interface.</p>
      <p><code>Python · Ensemble Learning · REST API</code></p>
      <p><a href="https://github.com/amiir-eiid/Car-Price-Prediction"><strong>Repository ↗</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <sub><strong>APPLIED MACHINE LEARNING</strong></sub>
      <h3>Health Insurance Claim Prediction</h3>
      <p>An end-to-end regression workflow for estimating claim costs, including feature engineering, cross-validation, model evaluation, and an interactive app.</p>
      <p><code>scikit-learn · XGBoost · Streamlit</code></p>
      <p><a href="https://github.com/amiir-eiid/Health-Insurance-Claim-Prediction-System"><strong>Repository ↗</strong></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub><strong>DATA ENGINEERING</strong></sub>
      <h3>Modern Data Warehouse</h3>
      <p>A SQL Server warehouse integrating source data through Bronze, Silver, and Gold layers, with ETL pipelines and a dimensional model built for analytics.</p>
      <p><code>SQL Server · ETL · Star Schema</code></p>
      <p><a href="https://github.com/amiir-eiid/Data-Warehouse-Project"><strong>Repository ↗</strong></a></p>
    </td>
    <td width="50%" valign="top">
      <sub><strong>DATA ANALYTICS</strong></sub>
      <h3>Medical Conditions Dashboard</h3>
      <p>Interactive clinical and demographic data visualizations across six medical conditions, with patient, billing, and hospital-level views.</p>
      <p><code>Python · pandas · Plotly</code></p>
      <p><a href="https://github.com/amiir-eiid/Healthcare-Project"><strong>Repository ↗</strong></a></p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/amiir-eiid?tab=repositories"><strong>Explore all repositories →</strong></a>
  &nbsp;&nbsp; | &nbsp;&nbsp;
  <a href="https://ai-portfolio-lab-84ca.sunshinyboar10.chatgpt.site/"><strong>Visit my portfolio →</strong></a>
</p>

## Technical stack

**AI / Deep Learning**

<img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white"> <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-E85D04?style=flat-square&amp;logo=tensorflow&amp;logoColor=white"> <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&amp;logo=scikitlearn&amp;logoColor=white"> <img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-374151?style=flat-square"> <img alt="CatBoost" src="https://img.shields.io/badge/CatBoost-374151?style=flat-square">

**Generative AI / NLP**

<img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-B88A00?style=flat-square&amp;logo=huggingface&amp;logoColor=white"> <img alt="IBM watsonx" src="https://img.shields.io/badge/IBM_watsonx-0F62FE?style=flat-square"> <img alt="Transformers" src="https://img.shields.io/badge/Transformers-334155?style=flat-square"> <img alt="Tokenization" src="https://img.shields.io/badge/Tokenization-334155?style=flat-square">

**Programming / Data**

<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white"> <img alt="SQL" src="https://img.shields.io/badge/SQL-334155?style=flat-square"> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&amp;logo=numpy&amp;logoColor=white"> <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&amp;logo=pandas&amp;logoColor=white">

**Applications / Analytics**

<img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&amp;logo=streamlit&amp;logoColor=white"> <img alt="Plotly" src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&amp;logo=plotly&amp;logoColor=white"> <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-B68A02?style=flat-square"> <img alt="Tableau" src="https://img.shields.io/badge/Tableau-C95E17?style=flat-square&amp;logo=tableau&amp;logoColor=white">

**Engineering / Tools**

<img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&amp;logo=git&amp;logoColor=white"> <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white"> <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&amp;logo=jupyter&amp;logoColor=white"> <img alt="VS Code" src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square">

## Professional background

| Organization | Background |
| :--- | :--- |
| **IBM** | Data Science & Machine Learning certification |
| **Helwan University** | Computer Science and Statistics |
| **ISYS** | Internship experience involving AI agents |

## What I'm building now

I'm following a **112-day Generative AI Engineering roadmap**, with practical implementations, experiments, tests, and documentation.

- **LLM internals:** Tokenization, embeddings, causal attention, Transformer decoders, and text generation.
- **Current focus:** Language model training, validation, and performance evaluation.
- **Next areas:** Retrieval-augmented generation, fine-tuning, inference optimization, and agentic AI systems.

Explore the roadmap and follow my progress in [Generative AI Engineering from Scratch](https://github.com/amiir-eiid/Generative-AI-Engineering-From-Scratch).

---

<h2 align="center">Let's connect.</h2>

<p align="center">
  I'm interested in AI engineering, research-driven projects, and collaboration.<br>
  If you're building something interesting in AI, I'd love to hear about it.
</p>

<p align="center">
  <a href="https://ai-portfolio-lab-84ca.sunshinyboar10.chatgpt.site/"><img alt="Website" src="https://img.shields.io/badge/Website-087F8C?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white"></a>
  <a href="https://www.linkedin.com/in/amir-eid-808530263/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white"></a>
  <a href="mailto:amiir.mansourr@gmail.com"><img alt="Get in touch" src="https://img.shields.io/badge/Get_in_touch-334155?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"></a>
</p>
