# BrainBook - Dictionary Web Application

A modern, responsive dictionary web application built with React that provides word definitions, pronunciations, synonyms, and more using the Free Dictionary API.

## Features

- 🔍 **Word Search**: Search for any English word and get detailed definitions
- 🔊 **Audio Pronunciation**: Listen to the correct pronunciation of words
- 📚 **Comprehensive Information**: Get part of speech, definitions, examples, synonyms, and antonyms
- 🎨 **Theme Toggle**: Switch between light and dark themes
- ✍️ **Font Selection**: Choose from Serif, Sans-Serif, or Monospace fonts
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- ⚡ **Fast & Lightweight**: Optimized bundle size for quick loading

## Tech Stack

- **React 18.2.0** - UI framework
- **Create React App** - Build tooling
- **Free Dictionary API** - Word data source
- **CSS3** - Styling with custom properties

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd brainbook
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The app will open at [http://localhost:3000](http://localhost:3000)

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run eject` - Ejects from Create React App (one-way operation)

## Building for Production

Create an optimized production build:

```bash
npm run build
```

The build folder will contain the production-ready files.

## Deployment

This application is configured for easy deployment to multiple platforms:

### Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

1. Push your code to GitHub
2. Import your repository on Vercel
3. Vercel will automatically detect the React app and deploy

Or using Vercel CLI:
```bash
npm install -g vercel
vercel
```

### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

1. Push your code to GitHub
2. Connect your repository on Netlify
3. Netlify will use the `netlify.toml` configuration for deployment

Or drag and drop the `build` folder to Netlify's web interface.

### GitHub Pages

1. Add to `package.json`:
```json
"homepage": "https://yourusername.github.io/brainbook"
```

2. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

3. Add deploy scripts to `package.json`:
```json
"predeploy": "npm run build",
"deploy": "gh-pages -d build"
```

4. Deploy:
```bash
npm run deploy
```

### Other Platforms

The built static files in the `build` folder can be deployed to:
- AWS S3 + CloudFront
- Google Firebase Hosting
- Heroku
- Render
- Any static hosting service

## Project Structure

```
brainbook/
├── public/              # Static files
│   ├── index.html      # HTML entry point
│   └── manifest.json   # PWA manifest
├── src/
│   ├── App.js          # Main application component
│   ├── index.js        # React entry point
│   ├── variables.js    # API configuration
│   ├── icons/          # SVG icon components
│   ├── styles/         # CSS stylesheets
│   └── assets/         # Images and fonts
├── vercel.json         # Vercel configuration
├── netlify.toml        # Netlify configuration
└── package.json        # Project dependencies
```

## How It Works

1. User enters a word in the search box
2. App fetches data from the Free Dictionary API
3. Results are parsed and displayed with:
   - Word and phonetic pronunciation
   - Audio pronunciation (when available)
   - Definitions grouped by part of speech
   - Example sentences
   - Synonyms and antonyms
   - Source references

## API

This app uses the [Free Dictionary API](https://dictionaryapi.dev/):
- Endpoint: `https://api.dictionaryapi.dev/api/v2/entries/en/{word}`
- No API key required
- Free to use

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- [Free Dictionary API](https://dictionaryapi.dev/) for providing the word data
- [Create React App](https://create-react-app.dev/) for the build setup
- Font families: Inconsolata, Inter, and Lora
