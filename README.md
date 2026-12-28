# Hi, I'm Mondy (Moon Py) <a href="https://www.moonpyportfolio.com/"><img src="https://img.shields.io/badge/Portfolio-Moon%20Py-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" align="right" /></a>

**AI, cloud, full-stack, and mobile development** from Mexico.

I build practical applications across Google Cloud, Python, JavaScript, TypeScript, Kotlin, and Terraform.

[![GitHub Projects](https://img.shields.io/badge/GitHub-Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/users/moonpy-a11y/projects)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Website-7C3AED?style=for-the-badge&logo=google-chrome&logoColor=white)](https://www.moonpyportfolio.com/)
[![Followers](https://img.shields.io/github/followers/moonpy-a11y?style=for-the-badge&logo=github&logoColor=white&label=Followers&color=2563EB)](https://github.com/moonpy-a11y?tab=followers)

## Featured projects

| Project | About |
| --- | --- |
| [![AI Agent Dev](https://img.shields.io/badge/AI%20Agent%20Dev-Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/moonpy-a11y/agentDev-ai) | Google ADK travel assistant exploring practical AI agent workflows. |
| [![Gemini Chat](https://img.shields.io/badge/Gemini%20Chat-Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](https://github.com/moonpy-a11y/ChatApplication-GeminiAPI) | AI-powered chat application deployed with Google Cloud Run and Gemini. |
| [![Angular Task Manager](https://img.shields.io/badge/Angular%20Task%20Manager-TypeScript-DD0031?style=flat-square&logo=angular&logoColor=white)](https://github.com/moonpy-a11y/angular-task-manager) | Task management application built with Angular and TypeScript. |
| [![Terraform](https://img.shields.io/badge/Terraform-Infrastructure-844FBA?style=flat-square&logo=terraform&logoColor=white)](https://github.com/moonpy-a11y/tfv01-terraform) | Infrastructure-as-code experiments and Terraform practice. |
| [![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Python-F7931E?style=flat-square&logo=jupyter&logoColor=white)](https://github.com/moonpy-a11y/ML) | Practical machine learning exercises using scikit-learn. |
| [![Advent of Code](https://img.shields.io/badge/Advent%20of%20Code-Python-0F0F23?style=flat-square&logo=adventofcode&logoColor=white)](https://github.com/moonpy-a11y/AoC-2025) | Algorithm and puzzle-solving practice from Advent of Code 2025. |

## OCR projects

| Project | About |
| --- | --- |
| [![Card OCR Translator](https://img.shields.io/badge/Card%20OCR%20Translator-Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/moonpy-a11y/card-ocr-translator) | Production-ready CLI for processing, orienting, and translating study cards with Google Cloud OCR and Translation. |
| [![Card OCR Android](https://img.shields.io/badge/Card%20OCR%20Android-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://github.com/moonpy-a11y/card-ocr-translator-android) | Native Android app for digitizing and translating mirrored or incorrectly oriented text using Google Cloud Vision and Translation APIs. |

## Projects and repositories

[![Google I/O Game](https://img.shields.io/badge/Google%20I%2FO%20Game-View%20Repository-F781BF?style=for-the-badge&logo=google&logoColor=white)](https://github.com/moonpy-a11y/hole-in-one-Google-IO-dev-Com)
[![SAP Report](https://img.shields.io/badge/SAP%20Report-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/moonpy-a11y/SAP-Product-Base-Portfolio-Report-QBR)
[![IDE Login Button](https://img.shields.io/badge/IDE%20Login%20Button-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://github.com/moonpy-a11y/IDE-LogButton)
[![Sentiment Analysis](https://img.shields.io/badge/Sentiment%20Analysis-Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://github.com/moonpy-a11y/sentimentAnalysis-with-Python-FlaskApp)
[![All Repositories](https://img.shields.io/badge/All%20Repositories-45%20and%20Growing-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/moonpy-a11y?tab=repositories)

## Infrastructure & application interfaces

This inventory covers the application repositories linked above and the supporting Terraform project. It reflects manifests and deployment instructions on each repository's `main` branch; absence of a manifest here does not rule out external hosting configuration.

| App or project | Application and build interfaces | Infrastructure and delivery interfaces |
| --- | --- | --- |
| [AI Agent Dev](https://github.com/moonpy-a11y/agentDev-ai) | Python agents using Google ADK and Vertex AI Gemini; README documents the ADK Dev UI and `.env` runtime settings. | Python `requirements.txt`; no Dockerfile or deployment manifest found. |
| [Gemini Chat](https://github.com/moonpy-a11y/ChatApplication-GeminiAPI) | Python Flask web UI with Vertex AI/Gemini. | `Dockerfile` (Python 3.8, port 8080) and `requirements.txt`; documented build/push through Cloud Build and Artifact Registry, then deploy to Cloud Run. No Compose file found. |
| [Angular Task Manager](https://github.com/moonpy-a11y/angular-task-manager) | Angular 19 with server-side rendering and an Express/Node.js server; PostgreSQL integration. | `package.json` and `angular.json` define Angular CLI and SSR build; README documents Cloud Run and Cloud SQL. No Dockerfile found. |
| [Card OCR Translator (CLI)](https://github.com/moonpy-a11y/card-ocr-translator) | Python command-line tool using Google Cloud Vision, Translation, and Storage libraries, plus Pillow for image processing. | Python `requirements.txt`; no Dockerfile or deployment manifest found. |
| [Card OCR Translator (Android)](https://github.com/moonpy-a11y/card-ocr-translator-android) | Native Kotlin app with Jetpack Compose and Material 3; Google Cloud Vision and Translation APIs. | Android Gradle Kotlin DSL build (`build.gradle.kts`); minimum Android API 26. No Dockerfile found. |
| [Google I/O Hole in One](https://github.com/moonpy-a11y/hole-in-one-Google-IO-dev-Com) | Browser game: React 19, TypeScript, Vite, Three.js/React Three Fiber, and Gemini. Also contains a native Kotlin/Jetpack Compose Android app. | npm scripts and `vite.config.ts` provide dev/build/preview (Vite dev port 3000); Android module uses Gradle. No Dockerfile or deployment manifest found. |
| [SAP Product Base Portfolio Report](https://github.com/moonpy-a11y/SAP-Product-Base-Portfolio-Report-QBR) | Python report-generation script with JSON configuration/schema and CSV data/report files; no web UI framework detected. | `Scripts/build_report.py` and the JSON/CSV inputs and outputs; no Dockerfile or deployment manifest found. |
| [IDE Login Button](https://github.com/moonpy-a11y/IDE-LogButton) | TypeScript VS Code extension using VS Code commands/status bar and GitHub CLI; Google/Apple linking can use a separately deployed auth broker. | `package.json` extension/build/test configuration; no Vite, React, Dockerfile, or broker deployment manifest found. |
| [Sentiment Analysis](https://github.com/moonpy-a11y/sentimentAnalysis-with-Python-FlaskApp) | Python Flask image-upload web app using Google Cloud Vision, Storage, and Datastore. | App Engine Flexible `app.yaml` (Python 3.12, Gunicorn) and `requirements.txt`; no Dockerfile found. |
| [Terraform GCP Infrastructure](https://github.com/moonpy-a11y/tfv01-terraform) | Infrastructure project, not a user-facing app. | Terraform `.tf` configuration for Compute Engine, Cloud Storage, Cloud Run, VPC networking/serverless access, and service accounts. |

The Machine Learning and Advent of Code repositories are notebook/practice projects rather than deployed applications, so they are not included in the deployment inventory.

## Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## GitHub overview

<a href="https://github.com/moonpy-a11y">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=moonpy-a11y&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=moonpy-a11y&layout=compact&theme=tokyonight&hide_border=true" />
</a>
