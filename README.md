# Blog Platform

A full-featured blogging platform built with TypeScript, Express, and PostgreSQL.

## Features

- User authentication and authorization
- Create, edit, delete blog posts
- Comment system
- Tagging and categorization
- Search functionality
- User profiles
- Admin dashboard
- Responsive design

## Installation

```bash
git clone git@github.com:elojorge/blog-platform.git
cd blog-platform
npm install
```

## Environment Setup

```bash
cp .env.example .env
```

Configure:
- DATABASE_URL
- JWT_SECRET
- NODE_ENV

## Running

```bash
# Development
npm run dev

# Production
npm run build
npm start
```

## API Routes

- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login
- `GET /api/posts` - Get all posts
- `POST /api/posts` - Create post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post

## Tech Stack

- TypeScript
- Express.js
- PostgreSQL
- JWT Authentication
- Bcrypt

## License

MIT License
