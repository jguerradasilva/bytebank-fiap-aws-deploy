<div align="center">

# 🏦 ByteBank

### A modern digital-banking simulation built with React

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Material UI](https://img.shields.io/badge/Material%20UI-7-007FFF?style=flat-square&logo=mui&logoColor=white)](https://mui.com/)

*A FIAP Front-end Engineering project that simulates essential banking workflows.*

[About](#-about) • [Features](#-features) • [Installation](#-installation-and-setup) • [Development](#-development) • [Technology](#-technology-stack)

</div>

---

## 📖 About

ByteBank is a digital-banking application created for the FIAP postgraduate program in Front-end Engineering. It demonstrates modern React architecture, protected navigation, client and server-state patterns, responsive UI, form validation, charts, and a local mock API.

### Architecture

```mermaid
flowchart LR
    User --> UI[React application]
    UI --> Auth[DummyJSON authentication API]
    UI --> Mock[Local json-server mock API]
```

### Trade-offs & next steps

- This is an academic simulation, not a production banking system. Authentication and banking data rely on demo services.
- The mock API makes local development straightforward, but it does not demonstrate production persistence or authorization.
- A production-oriented extension would require a secure backend, server-side authorization, persistent storage, and automated integration tests.
- The repository name references AWS deployment; deployment infrastructure and an active deployment should be verified separately before making claims about them.

## ✨ Features

- 💰 Checking and savings account views
- 📊 Transaction history, filtering, editing, and deletion
- 💵 Deposits, transfers, and bill-payment workflows
- 📈 Financial charts
- 🔐 Protected routes with DummyJSON authentication
- ⚡ Route-based lazy loading, caching, and loading states
- 📱 Responsive Material UI interface
- 📚 Storybook component documentation

## 🚀 Installation and Setup

### ✅ Prerequisites

- Node.js 18+
- npm
- A terminal for the mock API and another for the front-end application

### ⚙️ Initial Setup

```bash
git clone https://github.com/jguerradasilva/bytebank-fiap-aws-deploy.git
cd bytebank-fiap-aws-deploy
npm install
```

Start the mock API:

```bash
npx json-server --watch json-server/db.json --port 3001
```

In another terminal, start the application:

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

### Demo Credentials

| Field | Value |
|---|---|
| Username | `emilys` |
| Password | `emilyspass` |

Authentication uses the [DummyJSON API](https://dummyjson.com/docs/auth).

## 📁 Project Structure

```text
bytebank-fiap-aws-deploy/
├── src/                # React application
├── json-server/        # Local mock API database
├── .storybook/         # Storybook configuration
├── public/             # Static assets
├── package.json
└── README.md
```

## 💻 Development

```bash
npm run dev               # Start Vite
npm run build             # Type-check and build
npm run lint              # Run ESLint
npm run preview           # Preview the production build
npm run storybook         # Start Storybook on port 6006
npm run build-storybook   # Build static Storybook
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React 19 and TypeScript | Application UI and type safety |
| Vite | Development server and build |
| Material UI | Design system and components |
| Redux Toolkit | Global state |
| TanStack React Query | Server-state caching |
| React Router | Navigation and protected routes |
| Formik and Yup | Forms and validation |
| Recharts | Financial data visualization |
| Storybook and Vitest | Component documentation and testing |
| json-server | Local REST API simulation |

## 📚 Documentation and Resources

- [React Documentation](https://react.dev/)
- [Material UI Documentation](https://mui.com/material-ui/)
- [TanStack Query Documentation](https://tanstack.com/query/latest)
- [Storybook Documentation](https://storybook.js.org/)

## 🤝 Contributing

This is an academic project. Contributions should preserve the documented development workflow and run linting and build checks before opening a pull request.

## 📄 License

No license has been specified yet. All rights are reserved unless the repository owner adds a license file.

## 👤 Authors

- Diego Minelli
- Jackson dos Santos
- Jerfeson Guerra
- Raul Ferreira
- Thomas Aguiar

*FIAP Postgraduate Program in Front-end Engineering — Class 3FRNT*

## 📊 Project Status

![Status](https://img.shields.io/badge/Status-Academic-blue?style=flat-square)
![UI](https://img.shields.io/badge/UI-Material%20UI-007FFF?style=flat-square)

<div align="center">

### ⭐ If this project was useful, consider giving it a star!

**Version:** Current | **Last Update:** December 2026

</div>
