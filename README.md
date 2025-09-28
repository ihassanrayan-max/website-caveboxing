# The Cave Boxing - Modern Martial Arts Website

A modern, high-performance website for The Cave Boxing gym, built with Next.js, TypeScript, and Express.

## Features

- 🥊 Interactive class schedule with filtering
- 📱 Responsive design for all devices
- 🎨 Beautiful animations with Framer Motion
- 🔒 Secure authentication with NextAuth.js
- 💳 Stripe integration for payments
- 📧 Email notifications with SendGrid
- 📊 Admin dashboard for class management
- 🌐 Multi-language support
- 🚀 Optimized for performance and SEO

## Tech Stack

### Frontend
- Next.js 14
- TypeScript
- Tailwind CSS
- Framer Motion
- React Query
- NextAuth.js
- i18n

### Backend
- Express.js
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT Authentication
- Stripe API
- SendGrid API

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL
- Docker (optional)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/thecaveboxing.git
cd thecaveboxing
```

2. Install dependencies:
```bash
yarn install
```

3. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Set up the database:
```bash
yarn db:migrate
yarn db:seed
```

5. Start the development servers:
```bash
# Using Docker
yarn dev

# Or manually
yarn dev:frontend
yarn dev:backend
```

## Project Structure

```
/
├── frontend/              # Next.js frontend
│   ├── src/
│   │   ├── app/          # App router pages
│   │   ├── components/   # React components
│   │   ├── lib/          # Utility functions
│   │   └── styles/       # Global styles
│   └── public/           # Static assets
├── backend/              # Express backend
│   ├── src/
│   │   ├── controllers/  # Route controllers
│   │   ├── middleware/   # Express middleware
│   │   ├── models/       # Database models
│   │   ├── routes/       # API routes
│   │   └── schemas/      # Validation schemas
│   └── prisma/          # Database schema
└── docker/              # Docker configuration
```

## Development

### Frontend Development

```bash
cd frontend
yarn dev
```

### Backend Development

```bash
cd backend
yarn dev
```

### Running Tests

```bash
# Frontend tests
cd frontend
yarn test

# Backend tests
cd backend
yarn test
```

## Deployment

The application is configured for deployment on Vercel (frontend) and Heroku/AWS ECS (backend).

### Frontend Deployment

1. Push to main branch
2. Vercel will automatically deploy

### Backend Deployment

1. Configure environment variables
2. Run database migrations
3. Deploy to Heroku/AWS ECS

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Next.js](https://nextjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Framer Motion](https://www.framer.com/motion/)
- [Prisma](https://www.prisma.io/)
- [Stripe](https://stripe.com/) 