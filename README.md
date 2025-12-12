# Manga/Manhwa/Manhua Reading Platform

This project aims to present a modern, sleek, dark mode-focused manga, manhwa, and manhua reading platform with extensive features for users, moderators, and administrators.

## Key Features

- **Dark Mode UI/UX**
- **Responsive Layout (SPA)**
- **User Roles and Leveling System (Gamification)**
- **Series Management and Advanced Scraping Tools**
- **Comment Sections and Notifications**
- **Support and Request Ticketing System**

## Technology Stack

- **Frontend:** Next.js, TailwindCSS
- **Backend:** Node.js (Express) or Python (Django)
- **Database:** PostgreSQL (using Prisma ORM or Sequelize)

## Setup Instructions

1. Clone the repository: `git clone https://github.com/xeisys/trees.git`
2. Navigate to the project directory: `cd trees`
3. Install dependencies: `npm install` or `yarn install`
4. Set up your environment variables in a `.env` file:
   ```env
   DATABASE_URL=postgresql://username:password@localhost:5432/trees
   JWT_SECRET=your_jwt_secret
   ```
5. Run the development server: `npm run dev` or `yarn dev`.