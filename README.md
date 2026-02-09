# Mridha Construction and Consultancy

A premium construction and consultancy firm website inspired by modern dark-themed aesthetics. This project showcases a responsive, high-performance landing page built with React and Tailwind CSS, featuring an integrated AI chat consultant.

## 🚀 Features

*   **Modern Aesthetics**: Dark-themed UI with gold accents, utilizing `zinc-950` backgrounds and crisp typography.
*   **Responsive Design**: Fully responsive layout adapting to mobile, tablet, and desktop screens.
*   **AI Consultant**: Integrated Chat Widget powered by **Google Gemini API** (`gemini-3-flash-preview`) to answer visitor queries about construction costs, designs, and services.
*   **Dynamic Components**:
    *   Hero section with video/image overlays.
    *   Interactive Services grid with hover effects.
    *   Project portfolio gallery.
    *   Consultancy information section.
    *   Contact form with location details.

## 🛠 Tech Stack

*   **Framework**: React 19
*   **Styling**: Tailwind CSS (via CDN)
*   **Icons**: Lucide React
*   **AI Integration**: Google GenAI SDK
*   **Fonts**: Manrope (Google Fonts)

## 📦 Project Structure

```bash
├── components/       # UI Components (Navbar, Hero, Services, etc.)
├── services/         # API integrations (Gemini Service)
├── App.tsx           # Main Application Layout
├── index.tsx         # Entry point
├── index.html        # HTML Root
├── constants.tsx     # Global data (Company info, Project lists)
└── types.ts          # TypeScript interfaces
```

## ⚙️ Customization

Most of the website's content can be edited without touching the component logic. Navigate to `constants.tsx` to update:

*   **Company Info**: Name, Tagline, and External Details URL.
*   **Navigation**: Links and menu items.
*   **Services**: Titles, descriptions, and icons for the services section.
*   **Projects**: Images and descriptions for the portfolio section.
*   **Testimonials**: Client reviews and avatars.

## 🤖 AI Configuration

The project uses the `gemini-3-flash-preview` model for the chat widget.
To enable the chat feature:
1.  Obtain an API Key from Google AI Studio.
2.  Ensure the `API_KEY` environment variable is set in your runtime environment.

## 📄 License

© 2025 Mridha Construction and Consultancy. All rights reserved.
