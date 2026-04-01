# Inventory Tracking System

A web-based inventory tracking system built with Node.js, Express, MySQL, and Vanilla JavaScript.

## Prerequisites
- Node.js (v14 or higher)
- MySQL Server

## Setup

1. **Database Setup**:
   - Log in to your MySQL server.
   - Run the commands in `server/schema.sql` to create the database and tables.
   ```bash
   mysql -u root -p < server/schema.sql
   ```

2. **Environment Variables**:
   - The `server/.env` file is pre-configured with default values. Update it if your MySQL credentials differ:
   ```env
   PORT=3000
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=inventory_db
   ```

3. **Install Dependencies**:
   ```bash
   npm install
   ```

4. **Run the Application**:
   ```bash
   node server/index.js
   ```
   The app will be available at `http://localhost:3000`.

## Features
- **Dashboard**: Quick overview of total products and low stock alerts.
- **Products**: CRUD operations for products, including SKU and reorder levels.
- **Categories**: Organize products into categories.
- **Warehouses**: Manage multiple storage locations.
- **Stock Management**: Update stock levels per warehouse with automatic transaction logging.
- **Transactions**: View a history of all stock movements (In, Out, Transfer).

## Project Structure
- `client/`: Frontend application (HTML, CSS, JS).
- `server/`: Backend API (Express, MySQL controllers and routes).
- `package.json`: Project dependencies and scripts.
