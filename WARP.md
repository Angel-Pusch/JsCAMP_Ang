# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a JavaScript Camp course repository focused on Fullstack web development. The project is currently in its initial setup phase with minimal content.

## Project Status

**Current State**: Early initialization phase
- Repository contains only basic README.md
- No package.json or build configuration yet
- No source code structure established

## Expected Development Commands

Based on the Fullstack JavaScript nature of this course project, the following commands will likely be needed once the project structure is established:

### Package Management
```powershell
# Install dependencies (once package.json exists)
npm install
# or
yarn install

# Add new dependencies
npm install <package-name>
yarn add <package-name>
```

### Development
```powershell
# Start development server (typical for fullstack projects)
npm run dev
# or
npm start

# Build the project
npm run build

# Run tests
npm test
npm run test:watch
```

### Linting and Formatting
```powershell
# Run linter (once configured)
npm run lint
npm run lint:fix

# Format code (once configured)
npm run format
```

## Expected Architecture

As a Fullstack JavaScript course project, this repository will likely evolve to include:

**Frontend Structure**: 
- Modern JavaScript framework (React, Vue, or vanilla JS)
- Build tools (Webpack, Vite, or similar)
- CSS/styling approach (CSS modules, styled-components, or Tailwind)

**Backend Structure**:
- Node.js server (Express, Fastify, or similar)
- Database integration (MongoDB, PostgreSQL, or similar)
- API routes and middleware

**Shared Structure**:
- Common utilities and types
- Configuration files
- Environment variable management

## Development Environment

**Platform**: Windows with PowerShell
**Package Manager**: To be determined (npm/yarn/pnpm)
**Node.js**: Version to be specified in project setup

## Next Steps for Repository Setup

When developing this project, consider establishing:
1. `package.json` with appropriate scripts and dependencies
2. Source code directory structure (`src/`, `client/`, `server/`)
3. Build and development tooling configuration
4. Testing framework setup
5. Code quality tools (ESLint, Prettier)
6. Environment configuration (`.env` files)

## Course Context

This repository is part of JavaScript Camp with a focus on Fullstack web development. Future implementations should align with educational objectives and progressive skill building typical of coding bootcamp curricula.