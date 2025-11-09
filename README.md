# Interview Prep

A comprehensive, user-friendly interview preparation app with a modern UI designed to help you ace your interviews.

## Features

- 🎯 **Tell Me About Yourself** - Personalized 2-minute introduction script with copy/listen features
- 💻 **Technical Topics** - Comprehensive coverage of:
  - OOP Concepts (Class, Object, Inheritance, Polymorphism, Encapsulation, Abstraction)
  - Data Structures (Arrays, Linked Lists, Stack, Queue, Hashmap)
  - Algorithms (Quick Sort, Merge Sort, Binary Search, Time Complexity)
  - Web Development (React, Node.js, REST API, CORS, Security)
  - Database Concepts (SQL vs NoSQL, Normalization, Indexing)
  - Aptitude/Logical Reasoning
- 🚀 **Project Questions** - Detailed Q&A for:
  - Left2Right (Food Donation App)
  - Sitaare (Platform for Orphan Girls)
  - Smart Off-Road ADAS
- 💬 **Behavioral & HR** - Common HR questions with sample answers using STAR method
- 🎤 **Mock Interview** - Practice scenarios for Technical and HR rounds
- 📋 **Revision Sheet** - Quick reference guide with checkboxes for last-minute review

## Tech Stack

- React 18
- React Router DOM
- Tailwind CSS
- Vite
- Lucide React (Icons)

## Getting Started

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
src/
├── components/
│   └── Layout.jsx          # Main layout with sidebar navigation
├── pages/
│   ├── Home.jsx            # Landing page with overview
│   ├── TellMeAboutYourself.jsx
│   ├── TechnicalTopics.jsx
│   ├── ProjectQuestions.jsx
│   ├── BehavioralHR.jsx
│   ├── MockInterview.jsx
│   └── RevisionSheet.jsx
├── App.jsx                 # Main app component with routing
├── main.jsx                # Entry point
└── index.css               # Global styles with Tailwind
```

## Usage Tips

1. **Navigation**: Use the sidebar to navigate between different sections
2. **Tell Me About Yourself**: Copy the script or use the listen feature to practice
3. **Technical Topics**: Click on sections to expand and view detailed explanations with code examples
4. **Mock Interview**: Practice with realistic questions and reveal answers when ready
5. **Revision Sheet**: Check off items as you review them for last-minute preparation

## Features Highlights

- ✅ Modern, responsive UI with smooth animations
- ✅ Mobile-friendly design with collapsible sidebar
- ✅ Search functionality in Revision Sheet
- ✅ Expandable sections for better organization
- ✅ Code examples with syntax highlighting
- ✅ Copy-to-clipboard functionality
- ✅ Text-to-speech for practice
- ✅ Interactive checkboxes for tracking progress

## Customization

You can easily customize:
- Colors in `tailwind.config.js`
- Content in respective page components
- Add more topics or questions as needed

## License

This project is for personal use and interview preparation.

---

**Good luck with your interview! 🚀**

