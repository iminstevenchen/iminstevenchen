# Hi, I'm Steven 👋

I'm studying data science at Vanderbilt and intern at Agentis Longevity. I work on machine-learning approaches and patient data systems, alongside research in fNIRS and audiology LLMs.

**Specialized in:** AI engineering · App building · Machine learning

[LinkedIn](https://www.linkedin.com/in/i-min-chen/) · [Email](mailto:i-min.chen@vanderbilt.edu)

## Languages and tools

<p align="left">
<img src="https://cdn.simpleicons.org/python" alt="Python" title="Python" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/r" alt="R" title="R" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/javascript" alt="JavaScript" title="JavaScript" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/swift" alt="SwiftUI" title="SwiftUI" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/html5" alt="HTML5" title="HTML5" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/mysql" alt="MySQL" title="MySQL" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/mongodb" alt="MongoDB" title="MongoDB" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/redis" alt="Redis" title="Redis" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/apachecassandra" alt="Cassandra" title="Cassandra" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/neo4j" alt="Neo4j" title="Neo4j" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/jupyter" alt="Jupyter" title="Jupyter" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/databricks" alt="Databricks" title="Databricks" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/scikitlearn" alt="scikit-learn" title="scikit-learn" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/langchain/1C3C3C/white" alt="LangChain" title="LangChain" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/googlegemini" alt="Gemini" title="Gemini" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/flask/000000/white" alt="Flask" title="Flask" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/supabase" alt="Supabase" title="Supabase" width="40" height="40"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/oracle/oracle-original.svg" alt="Oracle Cloud" title="Oracle Cloud" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/docker" alt="Docker" title="Docker" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/line" alt="LINE API" title="LINE API" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/threedotjs/000000/white" alt="Three.js" title="Three.js" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/blender" alt="Blender" title="Blender" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/vercel/000000/white" alt="Vercel" title="Vercel" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/git" alt="Git" title="Git" width="40" height="40"/>&nbsp;
<img src="https://cdn.simpleicons.org/github/181717/white" alt="GitHub" title="GitHub" width="40" height="40"/>
</p>

## Selected projects

### [Brain lab](https://brain-lab-rust.vercel.app)

[![A color-coded 3D brain turning and pulling apart](assets/brain-lab.gif)](https://brain-lab-rust.vercel.app)

I turned an MRI scan into an interactive 3D brain with 21 named areas, then added quizzes that chart your strengths across nine skills. The scan's slices were about 6 mm apart, so the pipeline aligns and fuses three scan directions, labels the regions with a brain atlas, and builds the parts in Blender. The site scores answers with a probit model and shows a range, not just a number. I directed the design and tested it as a player; Claude wrote much of the code. It's for learning, not diagnosis, and the code is in a private repository.

**Skills:** medical image processing in Python (SimpleITK, PyTorch, ANTs) · 3D modeling with Blender · Three.js · psychometric scoring · UX design · Vercel

[Live demo](https://brain-lab-rust.vercel.app)

### [CareLoop](https://github.com/iminstevenchen/careloop)

I built the care-team app for an AI voice agent that calls patients in their language after hospital discharge and hands anything that needs a person to the care team: a review queue with each patient's own quote and transcript, patient pages with a 30-day call plan, and a call-outcomes view. Four of us built it at HackTN26 (Oracle × Hackathons International) on OCI Speech and Cohere Command A on OCI Generative AI. The demo uses synthetic patients only and isn't intended for clinical decisions.

[Slides](https://lnkd.in/edHzPF7b) · [Live demo](https://147-224-146-119.sslip.io/dashboard/provider/) (hackathon VM, may be offline)

### [CRC-ORACLE](https://github.com/iminstevenchen/crc-oracle)

I built the bilingual interface for a research demo that combines similar-patient cohort search with survival and postoperative outcome visualizations. I worked with clinical and data science teammates who developed the modeling methods. The demo uses 12,196 synthetic records for research exploration; it isn't intended for individual diagnosis or treatment decisions.

[Live demo](https://crc-oracle.vercel.app)

### [One-shot on-policy distillation](https://github.com/cvnnix/genai-one-shot-on-policy-distillation)

With Connie Kang, I presented *Rethinking On-Policy Distillation of LLMs II: One Training Example* (arXiv:2609.04172) for Vanderbilt's DS 6340 Generative AI course. I checked every number against the paper, mapped the method onto RLHF and the course's transformer material, and redesigned the demo site: a step-by-step animation of one training step, a predict-then-run playground with a step scrubber, and a course-link quiz. Connie built the simulation engine; the toy model illustrates the paper's ideas and doesn't reproduce its experiments.

[Live demo](https://cvnnix.github.io/genai-one-shot-on-policy-distillation/) · [Repository](https://github.com/cvnnix/genai-one-shot-on-policy-distillation)

### [Cz landmark estimation for fNIRS](https://github.com/hpphearscode/fNIRS-emotion-VandyBH26/pull/14)

I designed a C7-referenced protocol for new participants and outlined a residual-correction approach for existing data using head-shape and cap-fit features. Only four participants had confirmed Cz markers, so the work remains a descriptive pilot; we did not claim a fitted model.

### Parent Navigator

I managed a LINE and web assistant for families in Taiwan with children ages 0–3. I built the LINE service and helped integrate retrieval-based guidance on parenting benefits and health information. The project uses Flask, Gemini, LangChain, and Supabase. [Code](https://github.com/iminstevenchen/LineBot) · [Project repository](https://github.com/iminstevenchen/Parent-Navigator) · [Demo](https://parent-navigator.vercel.app/)

### [Nurse Resiliency](https://github.com/iminstevenchen/nurse-resiliency)

A methods project on burnout-risk modeling across 6,000+ medical providers, using sentence-transformers, clustering, and XGBoost. The data can't be shared, so the repository contains methods and no participant records.

## More work

[Packmon](https://github.com/iminstevenchen/packmon), a SwiftUI travel app built at an iOS AI build camp; our team received the Audience Choice Award · [Probability and Statistical Inference](https://github.com/iminstevenchen/probability-and-inference-portfolio-Chen-IMin), coursework in R · [Post Fare Calculation](https://github.com/iminstevenchen/Post-Fare-Calculation), a JavaScript web app

## Experience

- **Agentis Longevity:** Research machine-learning approaches for longevity scores and estimated physical age; help model and validate longitudinal patient data in Databricks.
- **Vanderbilt University:** Research assistant in the HAPI Lab, reviewing audiology LLM research for an early-stage pediatric project. Also a teaching assistant for CS/DS 1100 and AI 1010, and a NEURDY Lab member learning fMRI and EEG methods.
- **Stanford Code in Place:** Section leader for an introductory Python course, leading live coding sessions and helping learners debug.
- **Wealth By Health Foundation:** Built SQL and Python pipelines for 100+ clinic events a year. Forecasting work helped increase patient throughput by 25%.
- **Fubon Financial Holding:** Analyzed trading strategies with regression, time-series models, and Optuna.
- **Western Michigan University:** Supported bank evaluation and time-series forecasting as a research assistant.

## Education and tools

M.S. Data Science, Vanderbilt University (2027; current GPA 3.80/4.00) · B.B.A. Finance, Western Michigan University · B.A. Economics, National Chung Cheng University

Python · R · SQL · JavaScript · SwiftUI · Databricks · scikit-learn · XGBoost · LangChain · Supabase · fMRI/fNIRS
