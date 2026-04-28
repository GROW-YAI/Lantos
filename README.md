# Lanto's Creative Concept

A modern, responsive website for Lanto's Creative Concept - a creative agency that transforms waste into art and innovation. The site showcases their unique products including the signature Smart Table series and various art installations created from repurposed materials.

## Project Overview

Lanto's Creative Concept is a creative agency website built to showcase their innovative approach to sustainability and design. The website features:

### Purpose
- **Brand Showcase**: Present Lanto's Creative Concept as a leader in sustainable design and innovation
- **Product Display**: Feature their signature Smart Table series and art installations
- **E-commerce Integration**: Direct customers to their Paystack storefront for purchases
- **Contact & Engagement**: Provide multiple ways for potential clients to get in touch

### Main Features
- **Hero Section**: Dynamic landing page with animated text and imagery showcasing their work
- **Features Section**: Highlight key benefits and unique selling propositions
- **About Section**: Interactive accordion-style content explaining their philosophy, expertise, and commitment
- **Innovator Section**: Spotlight on the founder/creative director
- **Art Gallery**: Portfolio of art pieces created from repurposed materials
- **Smart Table Showcase**: Product display with detailed descriptions and direct shop links
- **Contact Section**: Contact form with EmailJS integration for direct communication
- **Accessibility Widget**: Boafo accessibility widget to make the site accessible to all users

### Technologies Used

**Frontend Framework:**
- React 19.0.0
- React Router DOM 7.1.5 for client-side routing
- Framer Motion 12.4.6 for smooth animations

**Styling:**
- Tailwind CSS 4.0.6 for utility-first CSS
- Custom CSS for specific components

**Build Tools:**
- Vite 6.1.0 for fast development and optimized builds
- ESLint for code quality

**Additional Libraries:**
- Lucide React 0.475.0 for icons
- React Icons 5.4.0 for additional icon sets
- React Scroll 1.9.3 for smooth scrolling navigation
- EmailJS Browser 4.4.1 for contact form functionality
- Boafo Accessibility Widget 1.1.8 for accessibility features

## How to Get Your Boafo API Key

To use the Boafo accessibility widget on this site, you'll need to obtain an API key:

1. Visit [boafo.co](https://boafo.co)
2. Register for an account or log in if you already have one
3. Navigate to your dashboard
4. Locate and copy your API key
5. Add the API key to your `.env` file (see Setup Instructions below)

## How to Integrate the Boafo Widget

For detailed integration instructions, refer to the official Boafo integration guide:

[Boafo Widget Integration Guide](https://drive.google.com/file/d/1tvwK-sBZI2a4uldd6z5LD1iLblSl3WbG/view?usp=sharing)

The widget is already integrated into this project through the `BoafoWidgetInitializer` component, which initializes the widget on page load using your API key from the environment variables.

## Setup Instructions

### Prerequisites
- Node.js (version 18 or higher recommended)
- npm or pnpm package manager

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/GROW-YAI/Lantos.git
   cd Lantos
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   pnpm install
   ```

3. **Set up environment variables**
   ```bash
   # Copy the example environment file
   cp .env.example .env
   ```

4. **Add your Boafo API key**
   Open the `.env` file and replace the placeholder with your actual API key:
   ```
   VITE_BOAFO_API_KEY=your_actual_api_key_here
   ```

5. **Start the development server**
   ```bash
   npm run dev
   # or
   pnpm run dev
   ```

6. **Open your browser**
   The application will be available at `http://localhost:5173` (or the port shown in your terminal)

### Building for Production

To create a production build:

```bash
npm run build
# or
pnpm run build
```

The built files will be in the `dist/` directory.

To preview the production build locally:

```bash
npm run preview
# or
pnpm run preview
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_BOAFO_API_KEY` | Your Boafo accessibility widget API key | Yes |

## Project Structure

```
Lantos/
├── app/                    # Next.js app directory (alternative structure)
├── src/
│   ├── assets/            # Images and static assets
│   ├── components/        # Reusable React components
│   ├── layouts/           # Layout components
│   ├── pages/             # Page components and sections
│   ├── types/             # TypeScript type definitions
│   ├── App.jsx            # Main application component
│   ├── App.css            # Global styles
│   ├── index.css          # Entry CSS file
│   └── main.jsx           # Application entry point
├── public/                # Public static files
├── .env                   # Environment variables (not tracked by Git)
├── .env.example           # Example environment variables
├── .gitignore             # Git ignore rules
├── index.html             # HTML entry point
├── package.json           # Project dependencies and scripts
├── tailwind.config.js     # Tailwind CSS configuration
├── tsconfig.json          # TypeScript configuration
└── vite.config.js         # Vite build configuration
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is proprietary to Lanto's Creative Concept.

## Contact

For inquiries about this project or Lanto's Creative Concept services, please use the contact form on the website or reach out through their official channels.