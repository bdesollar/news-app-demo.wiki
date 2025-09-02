# News App Demo Wiki

Welcome to the wiki for the **News App Demo**, a React-based prototype web application created for the Pendo Demo Engineer interview. This project showcases a modular, scalable app with Pendo integration for guides and analytics.

## Overview
This project is a news website prototype with three pages:
- **Home Page**: Displays a 3-column grid of article cards (one large center card).
- **Article Page**: Shows detailed article content with comments.
- **Category Page**: Lists articles by category with a 4-column grid.

Built with:
- **React** (Vite)
- **Tailwind CSS v4**
- **Framer Motion** (for animations)
- **React Router** (for navigation)
- **Pendo** (for guides and analytics)
- **Firebase** (for potential future integration)

The app is deployed and integrated with Pendo to demonstrate frontend skills and analytics capabilities.

## Setup Instructions
### Prerequisites
- Node.js >= 24.0.0 (use `nvm` to install: `nvm install 24 && nvm use 24`)
- npm >= 11.3.0
- Git

### Installation
1. Clone the repository:
   `git clone https://github.com/your-username/news-app-demo.git`
   `cd news-app-demo`
2. Install dependencies:
   `npm install`
3. Start the development server:
   `npm run dev`
   Open http://localhost:5173/ in your browser.

### Deployment
- Deploy to Vercel or Netlify:
  - Push to GitHub.
  - Connect repo to Vercel/Netlify, set build command (npm run build), and output directory (dist).
- Deployed URL: https://news-app-demo-abd52.vercel.app/ (update with your URL).

## Project Structure
```
news-app-demo/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── ArticleCard.jsx
│   │   ├── Comment.jsx
│   │   ├── Footer.jsx
│   │   ├── Header.jsx
│   │   ├── Nav.jsx
│   ├── pages/
│   │   ├── ArticlePage.jsx
│   │   ├── CategoryPage.jsx
│   │   ├── HomePage.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
├── package.json
├── vite.config.js
```
## Contributing
- Fork the repository.
- Create a feature branch (git checkout -b feature-name).
- Commit changes (git commit -m "Add feature").
- Push and open a pull request.

## License
This project is for demo purposes only and is not licensed for public use.

## Contact
- Email: ben.desollar01@gmail.com
- GitHub: [bdesollar](https://github.com/bdesollar)