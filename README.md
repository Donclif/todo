# Imperial Studio CMS

A professional business management platform for photography and media services. This full-stack application enables seamless booking management, client communication, employee coordination, project tracking, and financial management for creative studios.

## 🎯 Features

### Client Management
- **Client Profiles**: Comprehensive client information with contact details and communication history
- **Project History**: Track all past and current projects for each client
- **Booking Management**: Clients can view and manage their bookings and project status

### Booking System
- **Service Catalog**: Manage photography, videography, editing, and other services
- **Booking Calendar**: Schedule and manage client bookings with availability tracking
- **Status Tracking**: Monitor booking progress from pending to completion
- **Deposit Management**: Track deposits and payment status for each booking

### Project Management
- **Project Creation**: Create and assign projects to employees
- **Timeline Tracking**: Set milestones and track project progress
- **Team Collaboration**: Comments and updates for team coordination
- **Client Visibility**: Clients can track project progress in real-time

### Employee Management
- **Employee Profiles**: Manage employee information, specialties, and rates
- **Project Assignment**: Assign employees to projects with specific roles
- **Availability Calendar**: Track employee availability and workload
- **Performance Metrics**: Monitor employee productivity and project history

### Portfolio & Gallery
- **Portfolio Management**: Showcase completed work with images and videos
- **Category Organization**: Organize portfolio items by service type
- **Featured Items**: Highlight best work on the public-facing site
- **Before/After Gallery**: Display transformation work with before/after comparisons

### Blog System
- **Post Management**: Create, edit, and publish blog posts
- **Categories & Tags**: Organize content for easy discovery
- **Publishing Control**: Draft, schedule, and publish posts
- **Comments**: Enable client engagement through comments

### Financial Management
- **Invoice Generation**: Create and manage invoices for projects and bookings
- **Payment Tracking**: Record and track payments from clients
- **Payment Methods**: Support multiple payment methods including Stripe
- **Financial Reports**: Track revenue and outstanding payments

### Role-Based Access Control
- **Admin Dashboard**: Full system management and analytics
- **Employee Portal**: Task management and project tracking
- **Client Portal**: Booking management and project visibility
- **Notifications**: In-app notifications for all user types

## 🏗️ Architecture

### Tech Stack

**Frontend:**
- React 19 with TypeScript
- Tailwind CSS 4 for styling
- Wouter for routing
- shadcn/ui components
- tRPC for type-safe API calls

**Backend:**
- Express 4 server
- tRPC 11 for API
- Drizzle ORM for database
- MySQL/TiDB for data storage
- Manus OAuth for authentication

**Database:**
- 16 interconnected tables
- Support for clients, employees, bookings, projects, portfolio, blog, invoices, and payments
- Automatic timestamps and audit trails

## 📋 Database Schema

The application includes 16 core tables:

| Table | Purpose |
|-------|---------|
| `users` | Core user authentication and roles |
| `clients` | Client profile information |
| `employees` | Employee profiles and specialties |
| `services` | Service catalog (photography, videography, etc.) |
| `bookings` | Client booking requests and status |
| `projects` | Project management and tracking |
| `projectAssignments` | Employee-to-project assignments |
| `milestones` | Project milestones and deadlines |
| `projectComments` | Team collaboration comments |
| `portfolioItems` | Portfolio gallery items |
| `blogPosts` | Blog post content |
| `blogComments` | Blog post comments |
| `invoices` | Invoice records |
| `payments` | Payment transaction records |
| `employeeAvailability` | Employee availability calendar |
| `notifications` | System notifications |

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and pnpm
- MySQL 8.0+ or TiDB
- Environment variables configured

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/imperial-studio-cms.git
cd imperial-studio-cms
```

2. Install dependencies:
```bash
pnpm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
# Edit .env.local with your configuration
```

4. Initialize the database:
```bash
pnpm db:push
```

5. Start the development server:
```bash
pnpm dev
```

The application will be available at `http://localhost:3000`

## 📚 Project Structure

```
imperial-studio-cms/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── pages/         # Page components
│   │   ├── components/    # Reusable UI components
│   │   ├── contexts/      # React contexts
│   │   ├── hooks/         # Custom hooks
│   │   ├── lib/           # Utilities and helpers
│   │   └── App.tsx        # Main app component
│   ├── public/            # Static assets
│   └── index.html         # HTML entry point
├── server/                # Backend Express server
│   ├── routers.ts         # tRPC procedure definitions
│   ├── db.ts              # Database query helpers
│   ├── _core/             # Core server infrastructure
│   └── storage.ts         # S3 storage helpers
├── drizzle/               # Database schema and migrations
│   ├── schema.ts          # Table definitions
│   └── migrations/        # Database migrations
├── shared/                # Shared types and constants
└── package.json           # Dependencies and scripts
```

## 🔑 API Overview

The application uses tRPC for type-safe API calls. Key procedure groups:

### Authentication
- `auth.me` - Get current user
- `auth.logout` - Logout user

### User Management
- `user.getProfile` - Get user profile
- `user.updateProfile` - Update profile information

### Client Management
- `clientProfile.list` - List all clients (admin only)
- `clientProfile.get` - Get client details
- `clientProfile.create` - Create new client
- `clientProfile.update` - Update client information

### Bookings
- `booking.list` - List all bookings (admin only)
- `booking.getClientBookings` - Get client's bookings
- `booking.create` - Create new booking
- `booking.updateStatus` - Update booking status

### Projects
- `project.list` - List all projects (admin only)
- `project.getClientProjects` - Get client's projects
- `project.create` - Create new project
- `project.assignEmployee` - Assign employee to project

### Portfolio
- `portfolio.list` - Get published portfolio items
- `portfolio.getFeatured` - Get featured items
- `portfolio.create` - Create portfolio item (admin only)

### Blog
- `blog.list` - Get published blog posts
- `blog.getBySlug` - Get specific blog post
- `blog.create` - Create blog post (admin only)

### Invoices & Payments
- `invoice.create` - Create invoice
- `invoice.getClientInvoices` - Get client invoices
- `payment.create` - Record payment

## 🔐 Authentication & Authorization

The system uses Manus OAuth for authentication with three user roles:

- **Admin**: Full system access, management dashboards, financial reports
- **Employee**: Project assignments, task management, availability calendar
- **Client**: Booking management, project visibility, invoice tracking

Role-based access control is enforced at both API and UI levels.

## 🎨 Customization

### Branding
Update the logo and title in `client/src/const.ts`:
```typescript
export const APP_LOGO = "/logo.svg";
export const APP_TITLE = "Imperial Studio";
```

### Styling
Global styles and theme configuration in `client/src/index.css`:
- Customize colors, fonts, and spacing
- Tailwind CSS 4 configuration
- CSS variables for theming

### Adding New Features
1. Update database schema in `drizzle/schema.ts`
2. Run `pnpm db:push` to migrate
3. Add database helpers in `server/db.ts`
4. Create tRPC procedures in `server/routers.ts`
5. Build UI components in `client/src/pages/`

## 📦 Available Scripts

```bash
# Development
pnpm dev              # Start development server
pnpm build            # Build for production
pnpm preview          # Preview production build

# Database
pnpm db:push          # Push schema changes to database
pnpm db:studio        # Open Drizzle Studio

# Code Quality
pnpm lint             # Run ESLint
pnpm type-check       # Run TypeScript check
```

## 🌐 Deployment

The application is ready for deployment on platforms like:
- Vercel (recommended for Next.js-like setup)
- Netlify
- Railway
- Fly.io
- Traditional VPS with Node.js

### Environment Variables Required

```
DATABASE_URL=mysql://user:password@host:port/database
JWT_SECRET=your-secret-key
VITE_APP_ID=your-oauth-app-id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://oauth.manus.im
```

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support, please:
1. Check the [documentation](docs/)
2. Search existing [issues](https://github.com/yourusername/imperial-studio-cms/issues)
3. Create a new issue with detailed information

## 🗺️ Roadmap

- [ ] Stripe payment integration
- [ ] Email notifications system
- [ ] Advanced analytics dashboard
- [ ] Mobile app (React Native)
- [ ] Calendar integration (Google Calendar, Outlook)
- [ ] Automated invoice generation
- [ ] Client portal mobile app
- [ ] Multi-language support
- [ ] API documentation (OpenAPI/Swagger)

## 👥 Team

Imperial Studio CMS is maintained by the Imperial Studio development team.

## 🙏 Acknowledgments

- Built with [React](https://react.dev), [Express](https://expressjs.com), and [tRPC](https://trpc.io)
- UI components from [shadcn/ui](https://ui.shadcn.com)
- Styling with [Tailwind CSS](https://tailwindcss.com)
- Database ORM by [Drizzle](https://orm.drizzle.team)
