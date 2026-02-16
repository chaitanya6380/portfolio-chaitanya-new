# Fawaz V - Personal Portfolio

A premium, interactive personal portfolio website built with modern web technologies to showcase my projects, technical skills, and professional journey.

## 🚀 Features

- **Immersive Design:** Dark-themed, high-contrast aesthetic with ambient lighting and glassmorphism effects.
- **Scrolly-telling Experience:** Smooth scroll animations and transition effects guided by user interaction.
- **Interactive Projects Grid:** Bento-style grid layout with video previews and detailed modal views for each project.
- **Dynamic Timeline:** Visual representation of my professional career and educational background.
- **Testimonial Marquee:** Infinite scrolling marquee for client and colleague testimonials.
- **Responsive Layout:** Fully optimized for desktops, tablets, and mobile devices.
- **Contact Integration:** Functional contact form integrated with Nodemailer for direct email communication.

## 🛠️ Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router)
- **Language:** TypeScript
- **Styling:** [Tailwind CSS 4](https://tailwindcss.com/)
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **3D Elements:** [Three.js](https://threejs.org/) & [React Three Fiber](https://docs.pmnd.rs/react-three-fiber)
- **Icons:** Custom SVG & Lucide React
- **Video:** [FFmpeg](https://ffmpeg.org/) (for optimization) & HTML5 Video

## 📂 Project Structure

```
├── src/
│   ├── app/             # Application routes (Next.js App Router)
│   ├── components/      # Reusable UI components (Hero, Projects, Skills, etc.)
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utility functions and shared logic
│   └── styles/          # Global styles and Tailwind configuration
├── public/              # Static assets (images, videos, fonts)
├── .env.local           # Environment variables (not committed)
└── package.json         # Project dependencies and scripts
```

## 🏁 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/fawazv/personal_porfolio.git
   cd personal_porfolio
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Set up environment variables:
   Copy `.env.example` to `.env.local` and fill in your Gmail credentials (see [Gmail App Passwords](https://support.google.com/accounts/answer/185833) if needed). Required only for the contact and testimonial forms.

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) to view the portfolio.

## 🚀 Deploy on Vercel

The project is configured to run on [Vercel](https://vercel.com) with zero extra setup.

1. **Push your code** to GitHub (or GitLab/Bitbucket).

2. **Import the project** on [vercel.com](https://vercel.com):
   - Sign in → **Add New** → **Project** → Import your repo.
   - Vercel will detect Next.js and use the default build settings.

3. **Set environment variables** (for the contact form and testimonial emails):
   - In the project dashboard: **Settings** → **Environment Variables**.
   - Add:
     - `EMAIL_USER` = your Gmail address
     - `EMAIL_PASS` = your [Gmail App Password](https://support.google.com/accounts/answer/185833)
   - Redeploy after adding variables so they take effect.

4. **Deploy** — Vercel will run `npm run build` and deploy. Your site will be live at `https://your-project.vercel.app`.

Without `EMAIL_USER` and `EMAIL_PASS`, the site still deploys; the contact and testimonial forms will return a friendly error until you add them.

## 📜 Scripts

- `npm run dev`: Starts the development server.
- `npm run build`: Builds the application for production.
- `npm start`: Runs the built production application.
- `npm run lint`: Runs ESLint for code quality checks.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/fawazv/personal_porfolio/issues).

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
