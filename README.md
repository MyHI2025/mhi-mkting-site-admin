# My Health Integral - Admin Dashboard

Content management system and admin dashboard for the My Health Integral healthcare platform.

## Overview

Comprehensive admin panel for managing:
- **Content Management**: Pages, articles, videos
- **Media Library**: Upload and organize media assets
- **Media Positions**: Manage website-wide image positions
- **Team Management**: Add/edit team member profiles
- **Navigation**: Configure site navigation structure
- **User Management**: Manage admin users and roles
- **Career Postings**: Create and manage job listings
- **Contact Management**: View and manage contact submissions
- **Analytics Dashboard**: View content statistics
- **Audit Logs**: Track admin actions
- **Settings**: Configure Google Analytics and other settings

## Tech Stack

- **Framework**: React 18 + TypeScript
- **Routing**: Wouter
- **Styling**: Tailwind CSS + ShadCN/UI
- **Build**: Vite
- **State**: TanStack Query for server state
- **Forms**: React Hook Form + Zod validation
- **Rich Text**: React Quill editor
- **Charts**: Recharts

## Setup

1. Install dependencies:
```bash
npm install
```

2. Configure environment variables (`.env.local`):
```env
VITE_API_URL=http://localhost:5000
```

3. Start development server:
```bash
npm run dev
```

## Default Credentials

- **Username**: `admin`
- **Password**: Set via `ADMIN_DEFAULT_PASSWORD` environment variable on backend

⚠️ **Change password after first login**

## Features

### Content Management
- Rich text editor with formatting
- Multi-tagging system for articles
- Video content management
- Page version history

### Media Management
- Drag-and-drop uploads
- Media library with search/filter
- Global media position management
- Image optimization

### Security
- Role-based access control (RBAC)
- Password hashing with bcrypt
- XSS protection with DOMPurify
- Audit logging

### Analytics
- Content statistics dashboard
- Quick stats widgets
- Activity monitoring

## Building for Production

```bash
npm run build
```

The build output will be in the `dist/` folder.

## Project Structure

```
src/
├── modules/admin/     # Admin pages and components
├── components/
│   ├── admin/        # Admin-specific components
│   ├── cms/          # CMS components
│   ├── editing/      # Inline editing
│   └── ui/           # ShadCN components
├── contexts/         # React contexts
├── hooks/            # Custom hooks
└── lib/              # Utilities
```
