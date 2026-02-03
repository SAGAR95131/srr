# RiskLens - Startup Success Compass

**RiskLens** is an advanced AI-powered risk assessment platform designed for founders, investors, and startup enthusiasts. It leverages state-of-the-art AI models (Gemini 1.5 Flash) to analyze product ideas, identify potential risks, and provide actionable mitigation strategies.

![Hero Image](public/logo.png)

## 🚀 Features

- **AI Risk Analysis**: Get a comprehensive breakdown of product, market, and execution risks.
- **Dynamic Dashboard**: Track your portfolio of startup ideas with ease.
- **Interactive Multi-Step Wizard**: A guided process to capture all critical project details.
- **Risk Mitigation Strategies**: Don't just find risks—learn how to solve them.
- **Premium UI/UX**: Built with modern aesthetics, animations, and high-quality design principles.

## 🛠️ Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS, Framer Motion (Animations), Lucide React (Icons)
- **UI Components**: shadcn/ui
- **Backend & Auth**: Supabase
- **AI Engine**: Google Gemini 1.5 Flash (via Supabase Edge Functions)

## 📦 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd startup-success-compass-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Environment Variables**
   Create a `.env` file in the root directory and add your Supabase credentials (use `.env.example` as a template):
   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

## 🚢 Deployment

### Production Build
To create a production-ready build (standard HTML, CSS, and JS), run:
```bash
npm run build
```
The output will be in the `dist/` folder. This folder contains the minimized and optimized assets that can be hosted on any static hosting provider (Vercel, Netlify, GitHub Pages, etc.).

### Deploying to GitHub Pages / Vercel
1. Push this repository to GitHub.
2. Connect the repository to your hosting provider of choice.
3. Set the build command to `npm run build` and the output directory to `dist`.
4. Add your environment variables in the hosting provider's dashboard.

## 📄 License
This project is licensed under the MIT License.

---
Built with ❤️ by the RiskLens Team
