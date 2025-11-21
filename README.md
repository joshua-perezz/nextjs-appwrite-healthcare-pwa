# Healthcare Consultation Platform

> A modern Progressive Web Application (PWA) for accessible online medical consultations and healthcare management.

## 🏥 Overview

This platform provides patients with convenient access to healthcare services and medical consultations directly from their devices. Built with modern web technologies, it offers a seamless experience for booking appointments, virtual consultations, and managing health records.

## ✨ Features

### Core Functionality
- **Appointment Scheduling** - Book medical appointments online without unnecessary physical visits
- **Virtual Consultations** - Connect with healthcare providers via video, audio, or chat
- **Health Records Management** - Securely store and access medical history, prescriptions, and test results
- **QR Code Ticketing** - Generate QR tickets for scheduled in-person hospital visits
- **Medication Reminders** - Set timers and alerts for medication schedules
- **Health Resources** - Access curated health tips and educational materials
- **Progressive Web App** - Install directly from browser, no app store required

### Technical Features
- Responsive design optimized for all devices
- Dark/Light theme support
- Offline capability
- Fast page loads with Next.js optimization
- Secure authentication and data storage

## 🛠️ Technology Stack

### Frontend
- **[Next.js 13](https://nextjs.org/)** - React framework for production
- **[React 18](https://react.dev/)** - UI component library
- **[TailwindCSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[Ant Design](https://ant.design/)** - Enterprise-class UI components
- **[Framer Motion](https://www.framer.com/motion/)** - Animation library
- **[React Hook Form](https://react-hook-form.com/)** - Form validation
- **[React Icons](https://react-icons.github.io/react-icons/)** - Icon library

### Backend & Services
- **[Appwrite](https://appwrite.io/)** - Backend-as-a-Service platform
  - Authentication
  - Database management
  - File storage
  - Real-time capabilities

### State Management
- **[Zustand](https://zustand-demo.pmnd.rs/)** - Lightweight state management

### Development Tools
- **[Jest](https://jestjs.io/)** - JavaScript testing framework
- **[React Testing Library](https://testing-library.com/react)** - Component testing utilities
- **[ESLint](https://eslint.org/)** - Code linting
- **[Babel](https://babeljs.io/)** - JavaScript compiler

### PWA Features
- **[next-pwa](https://www.npmjs.com/package/next-pwa)** - PWA plugin for Next.js
- Service Worker support
- Manifest configuration
- Offline functionality

## 📋 Prerequisites

Before you begin, ensure you have installed:
- [Node.js](https://nodejs.org/) (v14 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Git](https://git-scm.com/)

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   
   Create a `.env.local` file in the root directory:
   ```env
   NEXT_PUBLIC_APPWRITE_ENDPOINT=your_appwrite_endpoint
   NEXT_PUBLIC_APPWRITE_PROJECT_ID=your_project_id
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

### Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm start        # Start production server
npm run lint     # Run ESLint
npm test         # Run Jest tests
```

## 🧪 Testing

This project uses Jest and React Testing Library for testing. Tests are co-located with components where applicable.

**Run all tests:**
```bash
npm test
```

**Run tests in watch mode:**
```bash
npm test -- --watch
```

**Generate coverage report:**
```bash
npm test -- --coverage
```

## 📁 Project Structure

```
├── components/          # React components
│   ├── UI/             # Reusable UI components
│   ├── Hospitals/      # Hospital-related components
│   ├── Ticket/         # Ticketing system components
│   └── Splash-Screen/  # Splash screen components
├── pages/              # Next.js pages and routes
│   ├── specialists/    # Specialist listing pages
│   └── _app.js        # Custom App component
├── public/            # Static assets
├── styles/            # Global styles
├── data/              # Static data and configurations
├── appWrite-client/   # Appwrite configuration
└── ...config files    # Various configuration files
```

## 🔧 Configuration

### Appwrite Setup

1. Create an [Appwrite](https://appwrite.io/) account
2. Create a new project
3. Configure authentication methods
4. Set up database collections
5. Update `appWrite-client/settings.config.js` with your project credentials

### PWA Configuration

The PWA manifest and service worker are configured in:
- `public/manifest.json` - PWA manifest
- `public/sw.js` - Service worker
- `next.config.js` - Next.js PWA configuration

## 🤝 Contributing

We welcome contributions from the community! To contribute:

1. **Fork the repository**

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Write clean, maintainable code
   - Follow existing code style and conventions
   - Add tests for new features
   - Update documentation as needed

4. **Commit your changes**
   ```bash
   git commit -m "Add: brief description of changes"
   ```
   
   Use conventional commit messages:
   - `Add:` for new features
   - `Fix:` for bug fixes
   - `Update:` for updates to existing features
   - `Refactor:` for code refactoring
   - `Docs:` for documentation changes

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**
   - Provide a clear title and description
   - Reference any related issues
   - Ensure all tests pass
   - Wait for review and address feedback

### Development Guidelines

- **Code Quality**: Maintain high code quality and readability
- **Testing**: Write tests for new features and bug fixes
- **Documentation**: Update documentation for significant changes
- **Commits**: Make atomic commits with clear messages
- **Branch Protection**: Never push directly to `main` branch
- **Code Review**: All changes must be reviewed before merging

## 📝 Code Style

This project follows standard JavaScript/React conventions:
- Use functional components with hooks
- Follow ESLint configuration
- Use meaningful variable and function names
- Write self-documenting code with comments for complex logic
- Maintain consistent formatting (use Prettier if available)

## 🔐 Security

- All health data is encrypted and securely stored
- HIPAA-compliant data handling practices
- Secure authentication via Appwrite
- Regular security audits recommended

## 📄 License

This project is licensed under the [GNU General Public License v3.0](COPYING).

## 🔗 Resources

### Framework & Library Documentation
- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [Appwrite Documentation](https://appwrite.io/docs)
- [Zustand Documentation](https://docs.pmnd.rs/zustand/getting-started/introduction)
- [Ant Design Documentation](https://ant.design/docs/react/introduce)
- [TailwindCSS Documentation](https://tailwindcss.com/docs)
- [Jest Documentation](https://jestjs.io/docs/getting-started)

### Learning Resources
- [JavaScript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [React Patterns](https://reactpatterns.com/)
- [Next.js Examples](https://github.com/vercel/next.js/tree/canary/examples)

## 📞 Support

For questions, issues, or feature requests:
- Open an issue in the repository
- Check existing documentation
- Review closed issues for solutions

## 🎯 Roadmap

Future enhancements planned:
- [ ] Integration with pharmacy services
- [ ] Multi-language support
- [ ] AI-powered symptom checker
- [ ] Insurance claim integration
- [ ] Mobile app versions (iOS/Android)
- [ ] Wearable device integration

---

**Note**: This is an open-source project. Contributions and feedback are appreciated!
