# Architecture

AssetVault uses a layered architecture so the user interface, backend API, and spreadsheet database stay separate.

## Layers

```text
Frontend
React + TypeScript screens and components

Backend
Express routes for authentication, assets, users, settings, inventory, and reports

Integration
Google Apps Script web app used as a bridge to Google Sheets

Database
Google Sheets tables used for assets, users, employees, locations, plants, inventory, and records
```

## Request Flow

```text
User action
    |
    v
React component
    |
    v
fetch('/api/...')
    |
    v
Express route
    |
    v
Google Apps Script action
    |
    v
Google Sheet update or read
```

## Example: OTP Login

```text
User enters registered email
    |
    v
Frontend sends request to /api/auth/request-otp
    |
    v
Backend forwards request to Google Apps Script
    |
    v
Apps Script checks the Users sheet
    |
    v
OTP is sent to the registered email
```

## Example: Asset Creation

```text
User fills asset form
    |
    v
Frontend sends asset payload to /api/assets
    |
    v
Backend validates and prepares data
    |
    v
Google Apps Script writes the asset row
    |
    v
Dashboard refreshes with the new asset
```

## Deployment Options

- Cloud deployment through Vercel
- Local office server using Node.js
- Local background process using PM2

The production code supports both cloud deployment and local office network usage.
