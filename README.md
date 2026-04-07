# AI Manager

A collection of custom GitHub Copilot agents and skills designed to enhance AI-assisted development with specialized expertise in backend architecture, frontend development, and comprehensive development practices.

## Overview

AI Manager provides reusable, production-ready custom agents and skills that extend GitHub Copilot's capabilities. These tools are designed for development teams looking to standardize AI assistance patterns across their projects.

## 📦 What's Included

### Custom Agents

#### **Backend Architect**

A senior-level backend architect agent specializing in:

- System architecture and microservices design
- Database architecture and optimization
- REST/GraphQL API design patterns
- Infrastructure as Code (Bicep/Terraform)
- Cloud platform expertise (Azure)
- Security and performance optimization
- Enterprise system design and mentoring

**Use when:**

- Designing backend systems and architectures
- Architecting microservices
- Planning data models and database strategies
- Designing API strategies
- Optimizing database performance
- Building secure server-side applications
- Designing cloud infrastructure
- Creating IaC with Bicep/Terraform

#### **Frontend Developer**

An expert frontend developer agent focusing on:

- Modern web technologies and frameworks (React, Vue, Angular)
- UI component development
- Design systems and responsive layouts
- State management and TypeScript integration
- Accessibility and testing strategies

**Use when:**

- Building UI components
- Optimizing frontend performance
- Designing design systems
- Implementing responsive layouts
- Managing application state
- Integrating TypeScript

### Custom Skills

#### **Code Review Skill**

Comprehensive code review with mentoring-style feedback:

- Accuracy and correctness validation
- Maintainability assessment
- Security and performance analysis
- Best practices and learning opportunities
- Inline comments with actionable suggestions

**Use when:**

- Reviewing pull requests before merge
- Performing code quality assessments
- Conducting security-sensitive code review
- Optimizing performance-critical sections
- Providing architectural feedback
- Onboarding team members

#### **Fullstack Development Skill**

Complete workflow for production-ready fullstack applications:

- Backend architecture and service layer design
- REST/GraphQL API integration
- Authentication and authorization flows
- Realtime features (WebSocket/SSE)
- Frontend-backend integration
- Production hardening

**Supported tech stacks:**

- **Frontend:** React, Vue.js, Angular, Next.js, Nuxt, Svelte
- **Backend:** Node.js (Express, Next.js, NestJS), Python (FastAPI, Flask, Django), Go (Gin, Echo), .NET/C#
- **Databases:** PostgreSQL, MySQL, MongoDB, Cosmos DB, SQLite, Redis

**Use when:**

- Building new fullstack applications
- Designing REST or GraphQL API architecture
- Setting up backend services
- Creating CRUD/realtime/chat applications
- Implementing authentication flows
- Preparing applications for production

## 🚀 Getting Started

### Installation

1. Clone this repository:

```bash
git clone https://github.com/yourusername/ai-manager.git
cd ai-manager
```

2. Copy agents and skills to your GitHub Copilot configuration:

**On Windows (PowerShell):**

```powershell
# Copy agents
Copy-Item -Path ".\.github\agents\*" -Destination "$env:APPDATA\Code\User\prompts\" -Recurse

# Copy skills
Copy-Item -Path ".\.github\skills\*" -Destination "$env:APPDATA\Code\User\prompts\" -Recurse
```

**On macOS/Linux:**

```bash
# Copy agents
cp -r .github/agents/* ~/.config/Code/User/globalStorage/github.copilot/user_prompts/

# Copy skills
cp -r .github/skills/* ~/.config/Code/User/globalStorage/github.copilot/user_prompts/
```

### Usage

Once installed, use these agents and skills through GitHub Copilot Chat:

1. **For agents:** Type `@backend-architect` or `@frontend-developer` in Copilot Chat
2. **For skills:** Reference skill functionality in your prompts (e.g., "Review this code for security issues")

## 📋 Project Structure

```
ai-manager/
├── .github/
│   ├── agents/
│   │   ├── backend-architect.agent.md
│   │   └── frontend-developer.agent.md
│   └── skills/
│       ├── code-review/
│       │   └── SKILL.md
│       └── fullstack-development/
│           └── SKILL.md
├── LICENSE
└── README.md
```

## 💡 Best Practices

- **Backend Architect:** Use for architectural reviews, system design, and cloud infrastructure planning
- **Frontend Developer:** Use for component design, UI optimization, and design system work
- **Code Review:** Run on PRs before merging and for learning team standards
- **Fullstack Development:** Use at the start of new projects for comprehensive architecture

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

Copyright (c) 2026 Simon-Zbc

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to improve agents, skills, or documentation.

## 📚 Additional Resources

- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- [Custom Agents Guide](https://github.blog/changelog/2024-10-15-github-copilot-chat-now-supports-custom-agents/)
- [Skills for Copilot](https://github.blog/changelog/2024-11-04-github-copilot-chat-skills-are-now-available/)
