# AssetVault

AssetVault is a full-stack asset management system I built to make office asset tracking cleaner and more reliable. It handles asset records, employee assignments, inventory, missing items, QR-based lookup, and PDF asset reports from one workflow.

The production codebase is private because it includes authentication logic, deployment configuration, database integration details, and internal workflow rules.

## Problem

IT asset records often end up spread across sheets, manual notes, and informal updates. That makes it hard to know which employee has which asset, what is available in stock, which items are missing, and whether the data is audit-ready.

AssetVault was built to bring those records into a single controlled flow.

## Features

- Secure OTP login
- Role-based user access
- Asset creation, editing, search, filtering, and deletion controls
- Employee assignment and history tracking
- Inventory and stock management
- Missing item reporting and recovery tracking
- QR-based asset lookup
- PDF asset record generation
- Google Sheets and Google Apps Script integration
- Cloud deployment and local office server support

## My Work

I worked across the full stack:

- Built the React screens, forms, tables, filters, and user flows
- Created Express API routes for assets, users, settings, employees, inventory, and missing records
- Connected the backend with Google Sheets through Google Apps Script
- Implemented OTP-based login and user authorization
- Added QR and PDF flows for asset records
- Debugged deployment, environment variable, JSON response, and serverless routing issues
- Added support for running the same app on a local office server

## Tech Stack

React, TypeScript, Vite, Express.js, Node.js, Google Apps Script, Google Sheets, Vercel

## System Design

```text
React frontend -> Express API -> Google Apps Script -> Google Sheets
```

The frontend talks to an Express API. The API validates requests, handles application logic, and forwards database operations to a Google Apps Script web app. Apps Script reads and writes to Google Sheets, which acts as the operational database.

## Notes

This public repository is only a project overview. No source code, credentials, spreadsheet IDs, Apps Script URLs, user emails, or production data are included here.

## Why The Code Is Private

The private repository contains production-specific logic and configuration. I can share a walkthrough of the architecture, selected implementation details, and development decisions on request.
