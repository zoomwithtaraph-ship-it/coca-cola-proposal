# Coca-Cola Studio Proposal

A dynamic HTML5 presentation with custom animations built using the `<deck-stage>` web component.

## Project Structure

```
coca-cola-proposal/
├── index.html          # Main presentation file
├── deck-stage.js       # Web component for slide management
├── assets/             # Images and media files
├── .gitignore          # Git configuration
└── README.md           # This file
```

## Getting Started

### Prerequisites
- Git installed on your machine
- A GitHub account
- Vercel account (for deployment)

### Local Setup

1. Clone the repository:
```bash
git clone <your-repo-url>
cd coca-cola-proposal
```

2. Open the presentation locally:
- Simply open `index.html` in a web browser

### Keyboard Navigation
- **Arrow Keys** or **A/D**: Navigate slides
- **Space**: Next slide
- **Home**: First slide
- **End**: Last slide
- **R**: Reset to first slide
- **Number keys**: Jump to specific slide

## Deployment to Vercel

### Step 1: Initialize Git (if not already done)
```bash
cd coca-cola-proposal
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
git add .
git commit -m "Initial commit: Coca-Cola proposal presentation"
```

### Step 2: Push to GitHub

1. Create a new repository on GitHub (without README, .gitignore, or license)
2. Push your local repository:
```bash
git remote add origin https://github.com/YOUR_USERNAME/coca-cola-proposal.git
git branch -M main
git push -u origin main
```

### Step 3: Deploy to Vercel

1. Visit [vercel.com](https://vercel.com) and sign in with your GitHub account
2. Click "New Project"
3. Select your `coca-cola-proposal` repository
4. Click "Deploy"
5. Vercel will automatically build and deploy your project
6. Share the generated URL with your client

### Step 4: Share with Client

Once deployed, Vercel provides you with a shareable link like:
```
https://coca-cola-proposal.vercel.app
```

Share this link directly with your client - they can view the presentation in any browser without needing to set up anything locally.

## Features

- Responsive HTML5 presentation
- CSS animations on all slides
- Smooth slide transitions
- Custom web component for deck management
- Ready for responsive design
- Easy to customize and extend

## Support

For issues with the `<deck-stage>` component, check the component documentation in `deck-stage.js`.

---

**Ready to deploy?** Follow the deployment steps above to share your presentation with your client!
