# Odoo Web & ERP Simulator

An interactive, full-stack Odoo Web Client and ERP Engine simulator built with React, TypeScript, Vite, Express, and Gemini AI. Explore core ERP modules, inspect relational data models, generate custom Odoo Python/XML modules with AI, and manage an AI-augmented Agency HQ & Website Builder in a sandboxed web environment.

## Features

- **Core ERP Modules**:
  - **CRM** (`CrmApp`): Pipeline and lead management (`crm_lead`).
  - **Sales & Invoicing** (`SalesApp`, `InvoicesApp`): Quotations, sales orders (`sale_order`), and customer invoices.
  - **Inventory** (`InventoryApp`): Stock moves (`stock_move`) and product catalog (`product_product`) tracking.
  - **HR, Marketing, Productivity & BI** (`HrApp`, `MarketingApp`, `ProductivityApp`, `BiApp`): Operations, campaigns, and analytics dashboards.
- **Odoo Studio & Custom App Engine**:
  - **Odoo Apps Store** (`OdooAppsStore`) and **Studio** (`StudioApp`) for installing and customizing modules.
  - **AI Module Generator** (`POST /api/ai` with `action: "generate_module"`): Uses `gemini-3.5-flash` with structured JSON output to generate Python `models.Model` definitions and XML `<tree>` views, rendered dynamically by `CustomAppRenderer`.
  - **Database Explorer** (`DbExplorer`): Inspect simulated `res_partner`, `crm_lead`, `sale_order`, and custom model records persisted in `localStorage`.
- **Website Builder, DevOps & AI Suites**:
  - **Website Builder** (`WebsiteBuilderApp`) with sub-tools: `AiAgentsCabinet`, `DockerValidator`, `ExportManager`, `FirecrawlStudio`, `GoogleDocsHub`, and `LogoMaker` / `LogoVariations`.
  - **AI Agency HQ** (`AiAgencyHqApp`), **AI Brand Agent** (`AiBrandAgentApp`), and **Odoo DevOps** (`OdooDevOpsApp`).
  - **OpenAI Cookbook Integration** (`OpenaiCookbookApp` via `/api/cookbook/*`): Configure, clone, browse, and read cookbook recipes locally.
- **Docker Compose Reference** (`docker-compose.yml`): Includes a PostgreSQL 15 + Odoo container definition mounting `./custom_addons` for local Odoo addon testing.

## Media & Demo Previews

> No local image or `.mp4` preview files were bundled in this project directory yet. Add screenshots or `.mp4` walkthrough recordings under `docs/media/` (for example `docs/media/dashboard.png` and `docs/media/demo.mp4`) and reference them below.

<!--
### Screenshots
![Odoo Web & ERP Simulator Overview](docs/media/dashboard.png)

### Video Walkthrough
<video src="docs/media/demo.mp4" controls width="100%"></video>
-->

## Tech Stack

- **Frontend**: React 19, TypeScript 5.8, Vite 6, Tailwind CSS v4 (`@tailwindcss/vite`), `lucide-react`, `motion`, `@emotion/react`
- **Backend**: Node.js, Express 4, `tsx`, `@google/genai`, `dotenv`, `esbuild`

## Getting Started

**Prerequisites:** Node.js (v20+ recommended)

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env.local` (or `.env`) and set your Gemini API key:
   ```bash
   GEMINI_API_KEY="your-gemini-api-key"
   ```
3. Run the development server (Express + Vite middleware on port `3000`):
   ```bash
   npm run dev
   ```
4. Build and run for production:
   ```bash
   npm run build
   npm start
   ```
5. Optional type-check:
   ```bash
   npm run lint
   ```
