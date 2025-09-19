# Forex Flash Funds

A professional forex trading platform application built with modern web technologies.

## Project Overview

Forex Flash Funds is a sophisticated web application designed for forex trading and investment management. The platform provides users with a seamless interface for managing their trading activities, processing payments, and monitoring account status.

## Features

- **Professional Trading Interface**: Clean, modern UI with card-based layouts
- **Investment Management**: Setup and manage investment details with ease
- **Payment Processing**: Secure payment processing and verification
- **Account Management**: Comprehensive account status monitoring
- **Responsive Design**: Fully responsive across desktop, tablet, and mobile devices
- **Real-time Updates**: Live status updates and notifications

## Technology Stack

This project is built with cutting-edge technologies:

- **Frontend Framework**: React 18 with TypeScript
- **Build Tool**: Vite for fast development and building
- **Styling**: Tailwind CSS with custom design system
- **UI Components**: shadcn/ui component library
- **State Management**: React Query for efficient data fetching
- **Routing**: React Router for navigation
- **Icons**: Lucide React for consistent iconography
- **Form Handling**: React Hook Form with Zod validation

## Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd forex-flash-funds
```

2. Install dependencies
```bash
npm install
```

3. Start the development server
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:8080`

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run build:dev` - Build for development
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.tsx     # Application header
│   ├── SetupScreen.tsx # Investment setup
│   ├── CriticalTaskScreen.tsx # Task management
│   ├── PaymentDetailsScreen.tsx # Payment processing
│   ├── PaymentProcessingScreen.tsx # Payment status
│   ├── PayoutVerificationScreen.tsx # Verification
│   ├── SettlementFeeScreen.tsx # Fee management
│   └── AccountSuspendedScreen.tsx # Account status
├── pages/              # Page components
├── hooks/              # Custom React hooks
├── lib/                # Utility functions
└── styles/             # Global styles
```

## Key Components

### Header Component
- Professional branding with logo
- Responsive navigation menu
- Mobile-friendly hamburger menu
- Sticky positioning for easy access

### Screen Components
Each screen follows a consistent card-based layout:
- **SetupScreen**: Investment configuration
- **CriticalTaskScreen**: Task management interface
- **PaymentDetailsScreen**: Payment processing
- **PaymentProcessingScreen**: Transaction monitoring
- **PayoutVerificationScreen**: Identity verification
- **SettlementFeeScreen**: Fee management
- **AccountSuspendedScreen**: Account status handling

## Design System

The application uses a cohesive design system with:
- **Color Palette**: Professional dark theme with pink and green accents
- **Typography**: Clean, readable fonts with proper hierarchy
- **Spacing**: Consistent padding and margins
- **Components**: Reusable card components with headers, bodies, and footers
- **Responsive**: Mobile-first responsive design

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Optimized build process with Vite
- Lazy loading for better performance
- Efficient state management
- Minimal bundle size
- Fast development server with HMR

## Security

- Input validation with Zod
- Secure form handling
- XSS protection
- CSRF protection
- Secure routing

## Deployment

To deploy the application:

1. Build the project
```bash
npm run build
```

2. Deploy the `dist` folder to your hosting provider

3. Configure environment variables as needed

## Support

For technical support or questions about the application:
- Email: support@forexflashfunds.com
- Phone: +91-1800-XXX-XXXX

## License

This project is proprietary software. All rights reserved.
