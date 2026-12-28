# Axle

Axle is an AI workspace interface for creating and working with software. This repository contains the web application: the product shell, workspace UI, conversation and output rendering, templates, settings, and client-side integrations.

> This README describes the application in this repository. It does not claim that every provider, tool, or backend workflow is deployed or production-ready.

## Stack

- Next.js 16 App Router
- React 19 and TypeScript
- Tailwind CSS 4
- AI SDK React
- Zustand
- Framer Motion
- Recharts

## Requirements

- Node.js compatible with the installed Next.js version
- pnpm (recommended; use the package manager and lockfile already present in the repository)

## Local development

```bash
git clone https://github.com/thatcreativetayo/Axle.git
cd Axle
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the local development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Serve the production build |
| `pnpm lint` | Run ESLint |

## Application areas

The frontend is organized around the AI workspace experience:

- Workspace and conversation surfaces
- Message and generated-output rendering
- Tool and integration presentation
- Templates and reusable starting points
- Account and application settings
- Supporting dashboard visualizations

The UI uses the AI SDK React package and a Socket.IO client dependency. Configure the corresponding services in the environment where the app is deployed; do not commit API keys or private credentials.

## Configuration

Environment variables depend on the services enabled by the deployment. Before running against live services, inspect the relevant integration/client modules and provide their required values through your local environment. Never put secrets in `NEXT_PUBLIC_*` variables: Next.js exposes those values to the browser.

## Project status

This repository is the Axle web client. Treat server-side execution, provider credentials, persistence, and deployment infrastructure as separate concerns unless they are present and configured in the target environment.

## Contributing

1. Install dependencies.
2. Run `pnpm dev`.
3. Run `pnpm lint` and `pnpm build` before submitting changes.
4. Describe any required external services and environment variables in the pull request.

## License

No license is declared in the current package manifest. Contact the repository owner before reusing or redistributing the code.
