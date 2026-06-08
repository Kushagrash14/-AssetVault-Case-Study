# AssetVault - Asset Management System Case Study

AssetVault is a full-stack asset management system built for tracking company assets, employee assignments, inventory, missing components, QR-based lookup, and PDF asset records.

> Source code is private due to security, production data, and internal workflow concerns. A demo or code walkthrough is available on request.

## What This Project Solves

Many organizations track laptops, desktops, accessories, inventory, and assignments manually across spreadsheets. This creates problems such as duplicate records, unclear ownership, missing components, and slow asset audits.

AssetVault centralizes asset records, employee assignments, inventory status, QR lookup, and audit-friendly documentation in one workflow.

## Key Features

- OTP-based secure login
- Role-based access for admins and users
- Asset creation, update, delete, and filtering
- Employee assignment tracking
- Inventory and stock tracking
- Missing item reporting and recovery tracking
- QR code generation for asset lookup
- PDF generation for asset records
- Google Sheets based database integration
- Google Apps Script backend bridge
- Local server and cloud deployment support

## Tech Stack

- React
- TypeScript
- Vite
- Express.js
- Google Apps Script
- Google Sheets
- Vercel
- Node.js

## Architecture

```text
User Browser
    |
    | React UI
    v
Express API Server
    |
    | Secure API calls
    v
Google Apps Script Web App
    |
    | Read / write
    v
Google Sheets Database
```

## My Role

I worked on the end-to-end product flow:

- Frontend dashboard and forms
- Backend API routes
- Google Sheets sync
- OTP login flow
- QR and PDF workflow
- Vercel deployment setup
- Local server setup
- Debugging deployment and API errors

## Engineering Highlights

- Built a single app flow where frontend and backend can run from one local server.
- Added Sheet-backed data sync for assets, users, settings, employees, inventory, missing items, and damaged items.
- Improved serverless behavior for cold starts and production deployments.
- Added safer JSON/error handling for login and API calls.
- Kept environment secrets out of the repository.

## Security Notes

The production source code is intentionally private because it can include:

- Internal workflow details
- Authentication logic
- Google Apps Script integration logic
- Spreadsheet/database structure
- Deployment configuration
- Environment variable requirements

No secrets, private URLs, user emails, or production data are included in this public case study.

## Demo

A live demo, screenshots, or code walkthrough can be shared on request after sensitive data is removed.

## Repository Status

This repository is a public case study. It is designed to explain the project professionally without exposing private production code.
