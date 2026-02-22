# VC Intelligence

A modern web application built with Next.js, TypeScript, and Tailwind CSS for analyzing and exploring company data with AI-powered insights.

## Features

- 🚀 **Next.js 16** - Latest React framework with App Router
- 💡 **AI Integration** - OpenAI integration for intelligent data analysis
- 📊 **Web Scraping** - Cheerio for data extraction
- 📈 **Data Processing** - CSV parsing with PapaParse
- 🎨 **Modern UI** - Tailwind CSS with dark mode support
- 📱 **Responsive Design** - Mobile-first approach
- 🔤 **Custom Fonts** - Geist font family optimization
- ✨ **TypeScript** - Full type safety

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 18.17 or later
- **npm** 9+ or **yarn** (or **pnpm**/**bun**)

## Installation

1. **Clone the repository** (if applicable):
```bash
git clone <repository-url>
cd vc-intelligence
```

2. **Install dependencies**:
```bash
npm install
# or
yarn install
# or
pnpm install
```

## Getting Started

### Development Server

Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

The page auto-reloads when you edit files in `app/` directory.

### Production Build

Build the application for production:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

### Lint Code

Run the linter:

```bash
npm run lint
```

## Project Structure

```
vc-intelligence/
├── app/
│   ├── layout.tsx          # Root layout with metadata and fonts
│   ├── page.tsx            # Home page component
│   ├── globals.css         # Global styles
│   └── companies/          # Company-related pages (future)
├── public/                 # Static assets
├── package.json            # Project dependencies
├── tsconfig.json           # TypeScript configuration
├── next.config.ts          # Next.js configuration
├── postcss.config.mjs      # PostCSS configuration
├── eslint.config.mjs       # ESLint configuration
└── README.md               # This file
```

## Technologies Used

### Core Framework
- **Next.js 16.1.6** - React framework with SSR and SSG
- **React 19.2.3** - UI library
- **TypeScript 5** - Type-safe JavaScript

### Styling & UI
- **Tailwind CSS 4** - Utility-first CSS framework
- **PostCSS 4** - CSS transformation tool

### Data & API
- **OpenAI 6.22.0** - AI API integration
- **Axios 1.13.5** - HTTP client
- **Cheerio 1.2.0** - Web scraping library
- **PapaParse 5.5.3** - CSV parser

### Development Tools
- **ESLint 9** - Code linting
- **TypeScript** - Type checking

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server on port 3000 |
| `npm run build` | Create optimized production build |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint to check code quality |

## Environment Variables

Create a `.env.local` file in the root directory for environment variables:

```
OPENAI_API_KEY=your_api_key_here
```

## Key Dependencies

### Production
- **axios**: Promise-based HTTP client for API requests
- **cheerio**: jQuery-like syntax for server-side DOM manipulation
- **openai**: Official OpenAI API client
- **papaparse**: Robust CSV parser

### Development
- **@types/node, @types/react, @types/react-dom**: TypeScript types
- **@tailwindcss/postcss**: Tailwind CSS plugin
- **eslint-config-next**: Next.js ESLint rules

## Configuration Files

### `tsconfig.json`
TypeScript compiler configuration with path aliases:
- `@/*` - Root directory alias

### `next.config.ts`
Next.js configuration for custom behavior and optimizations.

### `postcss.config.mjs`
PostCSS and Tailwind CSS configuration.

### `eslint.config.mjs`
ESLint rules for code consistency.

## Customization

### Modify Homepage
Edit `app/page.tsx` to customize the home page content and styling.

### Add New Pages
Create new files in the `app/` directory following Next.js conventions:
- `app/about/page.tsx` → `/about` route
- `app/companies/page.tsx` → `/companies` route

### Add API Routes
Create files in `app/api/` directory for backend endpoints:
- `app/api/companies/route.ts` → `GET/POST /api/companies`

### Style Customization
Edit `app/globals.css` or add Tailwind classes directly in components.

## Fonts

The project uses **Geist** font family from Google Fonts:
- **Geist Sans** - Regular text
- **Geist Mono** - Code/monospaced text

This is automatically optimized by Next.js.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- **Turbopack** - Fast incremental bundler in development
- **Image Optimization** - Next.js automatic image optimization
- **Code Splitting** - Automatic route-based code splitting
- **Dynamic Imports** - On-demand component loading

## Best Practices

1. ✅ Use TypeScript for type safety
2. ✅ Follow component-based architecture
3. ✅ Optimize images with Next.js Image component
4. ✅ Use Tailwind CSS utility classes
5. ✅ Keep components small and focused
6. ✅ Utilize Next.js file-based routing

## Deployment

### Deploy to Vercel

The easiest way to deploy is using [Vercel](https://vercel.com):

1. Push your code to GitHub/GitLab
2. Connect your repository to Vercel
3. Vercel automatically detects Next.js and deploys

### Deploy to Other Platforms

This Next.js app can be deployed to any Node.js hosting platform:
- AWS
- Google Cloud
- Azure
- DigitalOcean
- Heroku
- Railway
- Netlify (with adapters)

## Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [OpenAI API Documentation](https://platform.openai.com/docs)

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions, please open an issue on the repository.

## Authors

- **AI Enrichment Project** - Initial setup and configuration

---

**Last Updated**: February 22, 2026
