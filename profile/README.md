<div align="center">

# 🐸 StoryNestly

**AI-Powered Interactive Storytelling Platform for Kids**

[![Java](https://img.shields.io/badge/Java-17+-orange?style=flat-square&logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen?style=flat-square&logo=springboot)](https://spring.io/projects/spring-boot)
[![Flutter](https://img.shields.io/badge/Flutter-Mobile-blue?style=flat-square&logo=flutter)](https://flutter.dev/)
[![Kubernetes](https://img.shields.io/badge/GKE-Kubernetes-326CE5?style=flat-square&logo=kubernetes)](https://cloud.google.com/kubernetes-engine)
[![License](https://img.shields.io/badge/License-Private-red?style=flat-square)](LICENSE)

*Every child is the hero of their own story.*

</div>

---

## 📖 About

**StoryNestly** is an AI-powered interactive storytelling platform designed to spark children's love of reading, nurture their creativity, and make learning a joyful adventure. Parents can create personalized stories for their kids, listen to audio narrations, and reinforce knowledge through engaging quizzes — all in one place.

---

## ✨ Key Features

- 🤖 **AI Story Generation** — Unique, personalized stories powered by Gemini 2.5 Pro
- 🎙️ **Audio Stories** — High-quality narration via Google Cloud TTS
- 🖼️ **AI Illustrations** — Story-matched artwork generated with Vertex AI Imagen
- 📝 **Interactive Quizzes** — 8 question types to reinforce learning
- 👨‍👩‍👧 **Family Profiles** — One account, multiple child profiles
- 🔔 **Push Notifications** — Real-time alerts via Firebase Cloud Messaging
- 📱 **Cross-Platform** — Flutter app for both iOS and Android

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                 Flutter Mobile App               │
│          (iOS / Android — flutter_appauth)       │
└────────────────────┬────────────────────────────┘
                     │ REST / JWT
┌────────────────────▼────────────────────────────┐
│            Spring Boot Backend (Java 17)         │
│         Hexagonal Architecture (DDD)             │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │  Domain  │  │  Ports   │  │  Adapters    │  │
│  │  Layer   │  │  Layer   │  │  Layer       │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
└──────┬──────────┬──────────┬──────────┬─────────┘
       │          │          │          │
  ┌────▼───┐ ┌───▼───┐ ┌────▼───┐ ┌───▼──────┐
  │Keycloak│ │Postgre│ │  GCS   │ │Vertex AI │
  │  SSO   │ │  SQL  │ │Storage │ │Gemini/TTS│
  └────────┘ └───────┘ └────────┘ └──────────┘
```

The backend is built on **Hexagonal (Ports & Adapters) Architecture** with **Domain-Driven Design** principles, ensuring clean separation of concerns and long-term maintainability.

---

## 🛠️ Tech Stack

### Backend
| Layer | Technology |
|-------|------------|
| Framework | Spring Boot 3.x |
| Language | Java 17+ |
| Auth | Keycloak (Custom SPI) |
| Database | PostgreSQL + Liquibase |
| Cache | Redis |
| File Storage | Google Cloud Storage |
| AI Services | Vertex AI (Gemini, Imagen, TTS) |
| Workflow Automation | n8n |
| Push Notifications | Firebase Cloud Messaging |

### Infrastructure
| Component | Technology |
|-----------|------------|
| Containerization | Docker |
| Orchestration | GKE (Google Kubernetes Engine) |
| CI/CD | GitHub Actions + ArgoCD |
| Package Management | Helm Charts |
| Monitoring | Prometheus + Grafana |
| SSL | cert-manager + Let's Encrypt |

### Frontend
| Component | Technology |
|-----------|------------|
| Mobile Framework | Flutter |
| Authentication | flutter_appauth (SSO/OAuth) |
| Admin Panel | TypeScript (Storynestly-Admin) |

---

## 📦 Repositories

| Repository | Language | Description |
|------------|----------|-------------|
| [`be-storynestly`](https://github.com/StoryNestly/be-storynestly) | Java | Spring Boot Backend |
| [`Storynestly-Admin`](https://github.com/StoryNestly/Storynestly-Admin) | TypeScript | Admin Management Panel |
| [`k8s-config`](https://github.com/StoryNestly/k8s-config) | YAML | Kubernetes & Helm Configuration |

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- Docker & Docker Compose
- Node.js 18+ (for Admin Panel)
- Google Cloud account (for AI services)

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/StoryNestly/be-storynestly.git
cd be-storynestly

# 2. Start infrastructure (Keycloak, PostgreSQL, Redis)
docker-compose up -d

# 3. Configure environment
cp src/main/resources/application.example.yml src/main/resources/application.yml
# Fill in your values in application.yml

# 4. Run the application
./mvnw spring-boot:run
```

### Keycloak Setup

```bash
# Import realm configuration via Keycloak Admin Console
# URL: http://localhost:8080/admin
# Deploy the custom SPI jar for authentication flows
```

---

## 🚢 Deployment

Deployments are fully automated through a **GitHub Actions → ArgoCD → GKE** pipeline:

```
Git Push → GitHub Actions (Build & Push Image)
        → GCP Artifact Registry
        → ArgoCD Sync
        → Helm Chart → GKE Deployment
```

---

## 📬 Contact

- 🌐 [storynestly.com](https://storynestly.com)

---

<div align="center">

**StoryNestly** — Where every story is an adventure 🌟

</div>
