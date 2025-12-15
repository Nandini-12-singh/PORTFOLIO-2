# Nandani Kumari - Portfolio Website

A modern, responsive portfolio website showcasing my skills as a Software Engineer with expertise in Machine Learning and API Development. Built with React and Tailwind CSS featuring a dark mode design, smooth animations, and modern UI components.

## Features

- **Responsive Design**: Fully responsive across mobile, tablet, and desktop
- **Dark Mode**: Modern dark theme with blue accent colors
- **Smooth Animations**: Subtle hover effects and scroll animations
- **Sticky Navigation**: Fixed header with smooth scrolling to sections
- **Interactive Contact Form**: Functional contact form with validation
- **Project Showcase**: Featured projects with technology badges
- **Social Links**: LinkedIn and GitHub integration

## Sections

1. **Header/Navigation**: Sticky nav with smooth scroll links
2. **Hero Section**: Compelling headline with CTA button
3. **About Me**: Professional bio and technical skills
4. **Projects**: 4 featured project cards with live demo and GitHub links
5. **Contact**: Contact form and social media links

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd portfolio-website
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Customization

### Personal Information

Update the following files with your personal information:

1. **src/components/Header.js**: Update your name in the logo
2. **src/components/Hero.js**: Update headline and bio
3. **src/components/About.js**: Update bio, skills, and experience
4. **src/components/Projects.js**: Replace with your actual projects
5. **src/components/Contact.js**: Update email and social links
6. **public/index.html**: Update title and meta description

### Styling

- Colors and animations are defined in `src/index.css`
- Tailwind configuration is in `tailwind.config.js`
- Custom component classes use the `@layer components` directive

### Adding Projects

In `src/components/Projects.js`, update the `projects` array with your actual projects:

```javascript
{
  id: 1,
  title: "Your Project Title",
  description: "Brief description of your project",
  technologies: ["React", "Node.js", "MongoDB"],
  liveDemo: "https://your-live-demo.com",
  github: "https://github.com/yourusername/project",
  image: "🚀" // Emoji or you can replace with actual images
}
```

## Build for Production

```bash
npm run build
```

This creates a `build` folder with optimized production files.

## Deployment

The build folder can be deployed to any static hosting service:

- **Netlify**: Drag and drop the build folder
- **Vercel**: Connect your GitHub repository
- **GitHub Pages**: Use the build folder contents

## Technologies Used

- **React 18**: Frontend framework
- **Tailwind CSS**: Utility-first CSS framework
- **Custom CSS**: Animations and component styles
- **Responsive Design**: Mobile-first approach

## License

This project is open source and available under the [MIT License](LICENSE).

---

**Note**: Remember to replace placeholder content with your actual information before deploying!