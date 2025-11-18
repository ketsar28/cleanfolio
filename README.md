<div align="center">

# 🎨 Cleanfolio

### A Clean and Minimal Portfolio Template

[![React](https://img.shields.io/badge/React-17.0.2-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactjs.org/)
[![Material-UI](https://img.shields.io/badge/Material--UI-4.12.3-0081CB?style=for-the-badge&logo=material-ui&logoColor=white)](https://material-ui.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

<img src="https://i2.wp.com/allhtaccess.info/wp-content/uploads/2018/03/programming.gif?fit=1281%2C716&ssl=1" alt="Portfolio Preview" width="600"/>

[Live Demo](https://github.com/ketsar28) • [Report Bug](https://github.com/ketsar28/cleanfolio/issues) • [Request Feature](https://github.com/ketsar28/cleanfolio/issues)

</div>

---

## 📋 Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Usage](#usage)
- [Customization](#customization)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Connect With Me](#connect-with-me)
- [License & Copyright](#license--copyright)

---

## 🎯 About The Project

**Cleanfolio** is a modern, clean, and minimal portfolio website template built with React. It's designed to help developers, designers, and professionals showcase their work, skills, and experience in an elegant and responsive manner.

This portfolio template is perfect for:
- ✨ Developers looking to showcase their projects
- 💼 Professionals needing a clean online presence
- 🎨 Anyone who wants a modern and responsive portfolio
- 🚀 Quick deployment with easy customization

---

## ✨ Features

- 📱 **Fully Responsive** - Works seamlessly on all devices (mobile, tablet, desktop)
- 🌓 **Dark/Light Mode** - Toggle between dark and light themes
- ⚡ **Fast Performance** - Optimized for speed and performance
- 🎨 **Clean Design** - Minimal and professional UI/UX
- 🔧 **Easy Customization** - Simple configuration through `portfolio.js`
- 📊 **Project Showcase** - Display your best work with descriptions
- 🛠️ **Skills Section** - Highlight your technical skills
- 📧 **Contact Section** - Easy way for visitors to reach you
- 🔄 **Smooth Animations** - Engaging user experience
- ♿ **Accessible** - Built with accessibility in mind

---

## 🛠️ Tech Stack

This project is built using modern web technologies:

**Frontend:**
- [React](https://reactjs.org/) - JavaScript library for building user interfaces
- [Material-UI](https://material-ui.com/) - React UI framework
- [Material-UI Icons](https://material-ui.com/components/icons/) - Material Design icons

**Development Tools:**
- [ESLint](https://eslint.org/) - Code linting and quality
- [Prettier](https://prettier.io/) - Code formatting
- [React Scripts](https://create-react-app.dev/) - Build and development scripts

**Testing:**
- [Jest](https://jestjs.io/) - JavaScript testing framework
- [React Testing Library](https://testing-library.com/react) - React component testing

---

## 🚀 Getting Started

Follow these steps to get a local copy up and running.

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.0 or higher)
  ```bash
  node --version
  ```

- **npm** or **yarn**
  ```bash
  npm --version
  # or
  yarn --version
  ```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ketsar28/cleanfolio.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd cleanfolio
   ```

3. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

### Running the Application

**Development Mode:**
```bash
npm start
# or
yarn start
```
The application will open at [http://localhost:3000](http://localhost:3000)

**Production Build:**
```bash
npm run build
# or
yarn build
```

**Run Tests:**
```bash
npm test
# or
yarn test
```

**Code Linting:**
```bash
npm run lint
# or
yarn lint
```

**Code Formatting:**
```bash
npm run format
# or
yarn format
```

---

## 💡 Usage

This portfolio template is designed to be easy to customize without diving deep into the code.

### Quick Start Customization

1. Open `src/portfolio.js`
2. Update the following sections with your information:

```javascript
const about = {
  name: 'Your Name',
  role: 'Your Role/Title',
  description: 'Your bio/description',
  resume: 'Your resume link',
  social: {
    linkedin: 'Your LinkedIn URL',
    github: 'Your GitHub URL',
  },
}
```

3. Add your projects, skills, and contact information in the same file

---

## 🎨 Customization

### Modify Personal Information

Edit `src/portfolio.js` to update:
- **Header** - Your homepage and title
- **About** - Name, role, description, resume link, social links
- **Projects** - Add/remove projects with name, description, tech stack, links
- **Skills** - List your technical skills
- **Contact** - Your email address

### Styling

- Global styles: `src/index.css`
- Component styles: Individual CSS files in `src/components/`
- Theme settings: `src/contexts/theme.js`

### Adding New Sections

1. Create a new component in `src/components/`
2. Import and add it to `src/App.js`
3. Style it with a corresponding CSS file

---

## 🌐 Deployment

### Deploy to GitHub Pages

1. Update the `homepage` field in `package.json`:
   ```json
   "homepage": "https://yourusername.github.io/cleanfolio"
   ```

2. Deploy:
   ```bash
   npm run deploy
   # or
   yarn deploy
   ```

### Deploy to Netlify

1. Push your code to GitHub
2. Connect your repository to [Netlify](https://netlify.com)
3. Set build command: `npm run build`
4. Set publish directory: `build`

### Deploy to Vercel

1. Push your code to GitHub
2. Import project to [Vercel](https://vercel.com)
3. Vercel will auto-detect React and configure deployment

---

## 📁 Project Structure

```
cleanfolio/
├── public/
│   ├── index.html          # HTML template
│   └── ...
├── src/
│   ├── components/         # React components
│   │   ├── About/
│   │   ├── Contact/
│   │   ├── Footer/
│   │   ├── Header/
│   │   ├── Navbar/
│   │   ├── Projects/
│   │   ├── ProjectContainer/
│   │   ├── Skills/
│   │   └── ScrollToTop/
│   ├── contexts/           # React contexts
│   │   └── theme.js
│   ├── App.js              # Main App component
│   ├── App.css             # App styles
│   ├── index.js            # Entry point
│   ├── index.css           # Global styles
│   └── portfolio.js        # Portfolio configuration
├── package.json            # Dependencies and scripts
├── README.md              # Project documentation
└── LICENSE                # License file
```

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🌐 Connect With Me

<div align="center">

### Muhammad Ketsar Ali Abi Wahid
**Full Stack Developer**

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ketsarali-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ketsar.aaw/)

[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact_Me-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello%20Ketsar!)

📧 Email: [muhammadketsar1@gmail.com](mailto:muhammadketsar1@gmail.com)

</div>

---

## 📄 License & Copyright

<div align="center">

### MIT License

Copyright © 2025 **Muhammad Ketsar Ali Abi Wahid**

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

**Made with ❤️ by [Muhammad Ketsar Ali Abi Wahid](https://github.com/ketsar28)**

**© 2025 Muhammad Ketsar Ali Abi Wahid. All Rights Reserved.**

</div>
