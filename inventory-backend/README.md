# Inventory App

Simple inventory tracking app built with React Native, Expo, Node.js, Express, and MySQL.

This project demonstrates my ability to build a mobile interface, serve data through an API, and connect everything to a structured database in a straightforward way.

## Why This Project Matters

- Built a complete CRUD-style foundation with mobile + API + database layers
- Created a clean API endpoint for inventory records
- Connected React Native UI to live backend data
- Focused on readable code and quick setup

## Project Structure

- `../inventory-frontend` - Expo React Native mobile UI
- `./` - Express and MySQL API layer
- `../../db/schema.sql` - shared MySQL schema and seed data

## What It Does

- Reads inventory items from MySQL
- Exposes them through `GET /inventory`
- Displays item names and stock quantities in the mobile app

## API

- Port: `4001`
- Endpoint: `GET /inventory`

## Tech Stack

- Frontend: React Native, Expo
- Backend: Node.js, Express
- Database: MySQL
- Connection layer: `mysql2`

## Run It

1. Import `../../db/schema.sql` into MySQL
2. Add database values in `.env`
3. Start backend:

```bash
npm install
npm start
```

4. Start frontend from `../inventory-frontend`:

```bash
npm install
npm start
```

## Recruiter Note

This project shows practical full-stack skills: database design, API development, and mobile UI integration. I build systems that are simple to understand and easy to extend.
