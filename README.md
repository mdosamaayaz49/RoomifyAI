# Roomify

Transform your room designs with AI-powered visualization. Upload a photo of your space and get instant AI-rendered visualizations to help you plan your interior design.

## Features

- **Image Upload & Processing** - Upload room photos with an intuitive drag-and-drop interface
- **AI-Powered Rendering** - Leverage advanced AI to transform and visualize room designs
- **Project Management** - Create, save, and manage multiple design projects
- **Before/After Comparison** - Compare original and AI-rendered images side-by-side
- **User Authentication** - Secure sign-in via Puter for personalized project storage
- **Responsive Design** - Beautiful UI built with Tailwind CSS and Lucide icons

## Tech Stack

<div>
<img src="https://img.shields.io/badge/-React-61DAFB?style=for-the-badge&logo=React&logoColor=black" />
<img src="https://img.shields.io/badge/-Typescript-3178C6?style=for-the-badge&logo=Typescript&logoColor=white" />
<img src="https://img.shields.io/badge/-Tailwind-06B6D4?style=for-the-badge&logo=Tailwind-CSS&logoColor=white" />
<img src="https://img.shields.io/badge/-Puter-A855F7?style=for-the-badge&logo=Puter&logoColor=white" /><br/>
<img src="https://img.shields.io/badge/-Claude-D97757?style=for-the-badge&logo=Anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/-Gemini-4285F4?style=for-the-badge&logo=Google-Gemini&logoColor=white" />

</div>

- **Frontend Framework**: React 19 with React Router 7
- **Language**: TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS 4
- **AI Integration**: Puter.js
- **UI Components**: Custom components with Lucide React icons
- **Backend**: Node.js with React Router

## Project Structure

```text
roomify/
├── app/
│   ├── root.tsx              # Root layout component
│   ├── routes.ts             # Route configuration
│   ├── routes/
│   │   ├── home.tsx          # Home page with project list
│   │   └── visualizer.$id.tsx # Visualization page
│   └── app.css
├── components/
│   ├── Navbar.tsx            # Navigation component
│   ├── Upload.tsx            # File upload component
│   └── ui/
│       └── Button.tsx        # Reusable button component
├── lib/
│   ├── ai.action.ts          # AI/rendering logic
│   ├── puter.action.ts       # Puter authentication & storage
│   ├── puter.hosting.ts      # Puter hosting utilities
│   ├── constants.ts          # App constants
│   └── utils.ts              # Utility functions
├── public/
│   └── readme/               # Static assets
├── Dockerfile                # Docker configuration
├── vite.config.ts            # Vite configuration
├── tsconfig.json             # TypeScript configuration
└── package.json              # Dependencies and scripts
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

- Clone the repository:

```bash
git clone <repository-url>
cd roomify
```

- Install dependencies:

```bash
npm install
```

- Set up environment variables (if needed for Puter integration)

### Development

Run the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (default Vite port)

### Production Build

Build the application:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

### Type Checking

Generate types and check for TypeScript errors:

```bash
npm run typecheck
```

## How It Works

1. **Upload a Photo** - Users can upload a photo of their room via the home page
2. **AI Processing** - The uploaded image is processed using AI rendering
3. **View Results** - Navigate to the visualizer page to see before/after comparisons
4. **Save Projects** - All projects are automatically saved to the user's Puter account
5. **Manage Designs** - Users can access all their saved room designs from the home page

## Key Components

### Upload Component

Handles file upload with drag-and-drop functionality and progress tracking.

### Navbar Component

Navigation bar with authentication status and user management.

### Visualizer

Side-by-side comparison view of original and AI-rendered room images.

## Dependencies

### Core Dependencies

- `react`: ^19.2.4 - React library
- `react-router`: 7.12.0 - Routing and data loading
- `@react-router/node`: 7.12.0 - Node.js adapter for React Router
- `@heyputer/puter.js`: ^2.2.10 - Puter API integration

### UI & Utilities

- `tailwindcss`: ^4.1.13 - CSS framework
- `lucide-react`: ^0.563.0 - Icon library
- `react-compare-slider`: ^3.1.0 - Image comparison slider

### Development Dependencies

- `typescript`: ^5.9.2 - TypeScript compiler
- `vite`: ^7.1.7 - Build tool
- `@tailwindcss/vite`: ^4.1.13 - Tailwind CSS Vite plugin

## Deployment

The project includes a `Dockerfile` for containerized deployment. To build and run with Docker:

```bash
docker build -t roomify .
docker run -p 3000:3000 roomify
```

## Environment Setup

Make sure to configure Puter authentication credentials for the application to work properly. Refer to the [Puter documentation](https://docs.puter.com/) for setup instructions.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is private. For licensing information, contact the project maintainers.

## Support

For issues or questions, please open an issue in the repository or contact the development team.

---

Built with ❤️ using React, TypeScript, and Tailwind CSS
