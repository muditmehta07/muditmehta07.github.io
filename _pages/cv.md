---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my resume](/files/Mudit%20Mehta%20Resume.pdf)

Education
=====
* **M.Eng, Electrical and Computer Engineering (Applied AI concentration)**, University of Ottawa, Ottawa, ON, Sep 2026 - Expected May 2028
  * Relevant coursework: Applied Machine Learning; Professional Skills and Responsibility
* **B.Tech, Computer Science & Engineering**, Amity University Rajasthan, Jaipur, India, Sep 2022 - Jun 2026
  * Relevant coursework: Data Structures using C; Analysis and Design of Algorithms; Object-Oriented Programming in C++; Database Management Systems; Cloud Computing; Artificial Intelligence

Experience
=====
* **Graduate Teaching Assistant**, University of Ottawa, Ottawa, ON, Jan 2027 - Present
  * Teaching Assistant and Lab Demonstrator for CSI2120 - Programming Paradigms
* **Robotics Engineer Intern**, Addverb, Noida, India, Jun 2025 - Aug 2025
  * Built backend APIs and MongoDB pipelines for a production fleet management system, plus a TypeScript/AngularJS monitoring dashboard and RabbitMQ ROS telemetry integration.
  * Implemented a C++ Extended Kalman Filter in a ROS navigation stack with Eigen, reducing cumulative localization drift by approximately 95%.
* **AI Engineer Intern**, Wipro, Bengaluru, India, Jun 2024 - Aug 2024
  * Built a Python LangChain ReAct agent within a RAG architecture with more than five custom retrieval tools and REST API validation.
  * Integrated Azure AI Search with vector embeddings and deployed the agent on Azure Container Apps.
* **Intern**, HP, Gurgaon, India, Jul 2023 - Aug 2023
  * Evaluated AI technology partners for retail analytics across more than 700 HP World stores.

Skills
=====
* **Programming & DBMS:** Python, C++, TypeScript, SQL, MongoDB, Redis
* **Data Science & ML:** TensorFlow, PyTorch, XGBoost, Scikit-learn, Keras, NumPy, Pandas, Matplotlib, Seaborn
* **Software & Tools:** Git, Docker, LangChain, FastAPI, Postman, Flask, Hugging Face, Ollama
* **Robotics:** ROS2, Nav2, SLAM, Gazebo, RViz2

Projects
=====
* [UR3 Fault Detection](/projects/ur3-fault-detection/)
* [Autonomous Shopper Assistance System](/projects/autonomous-shopper-assistance/)

Publications
=====
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
