# 🎨📖 DoodleTales

Welcome to DoodleTales! This repository serves as the home for our full-stack application and the shared standards, conventions, and resources that support it.

<p align="center">
<img src="https://github.com/DoodleTales/.github/raw/main/DoodleTalesLogo.png" alt="DoodleTales Logo" width="300">
</p>

_This organization hosts the codebase and supporting materials for a modern full-stack application. Our goal is to create a scalable, maintainable, and collaborative environment for development across backend, frontend, infrastructure, and documentation._

## 🚀 Overview

DoodleTales is a creative AI platform that transforms hand-drawn sketches into complete, narrative-driven stories. Users draw on an interactive canvas, the system interprets the sketch using vision models, and an AI storyteller generates a unique story based on the drawing’s elements and style.

The result: a playful, immersive experience where art inspires narrative.

## 📁 Repository Structure

This organization contains the project as a monorepo that comprises the frontend and backend code.

## 🧰 Tech Stack

While individual repositories specify their exact stack, the baseline technologies include:

- Frontend: React, React Sketch Canvas, Tailwind CSS, shadCN, Next.js, Vercel AI SDK
- Sketch Interpretation: Google Gemini
- Story Generation: Google Gemini
- Backend: Node.js / Express, REST APIs, JWT, Swagger
- Database: PostgreSQL
- Infrastructure: GitHub Actions, Containerization (optional), CI/CD tooling

## 📨 Data Flow

Canvas[User Sketch] -->|Upload / Serialize| Backend
Backend --> Vision
Vision --> StoryEngine
StoryEngine --> DB
StoryEngine --> Frontend
Frontend --> Display Results to the User

## ✨ Development Standards

To maintain consistency across the organization, we follow these baseline guidelines:

### Code

- Use consistent code formatting (Prettier, ESLint)
- Favor clarity over cleverness
- Use TypeScript where possible

### :octocat: Git

- Use clear, conventional commit messages (commitizen recommended)
- Prefer feature-branch workflow and pull requests

### Documentation

- Maintain an up-to-date README
- Include setup steps, environment variables, and common workflows

## 🛠 Getting Started

Instructions vary by repository, but generally you can:

1. Clone the required repositories
2. Install dependencies
3. Configure environment variables as documented
4. Run local development for frontend and backend services

## 🤝 Contribution Guidelines

Contributions are welcomed! Please:

- Open an issue before major changes
- Follow repository-specific guidelines
- Keep discussions respectful and collaborative

## 👥 Initial Contributors

This project was initially developed with contributions from:

- Alfredo Chavez Romero
- Miguel Angel Torrubia Moya

## 📄 Licensing

Each repository may specify its own license. If none is specified, please open an issue for clarification.

## 📬 Contact

For questions, ideas, or suggestions, open a discussion or issue in the appropriate repository.

Welcome aboard! 🎉
