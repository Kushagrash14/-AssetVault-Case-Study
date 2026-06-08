# AssetVault

AssetVault is a full-stack asset management system I built for tracking company assets, employee assignments, inventory records, missing items, QR scans, and PDF asset reports.

The production source code is private because the project contains internal workflow details, authentication logic, deployment configuration, and database integration code.

## Overview

The app is designed for an office asset workflow where IT teams need to keep track of laptops, desktops, accessories, assigned employees, stock items, and audit records from one place.

## Features

- Secure OTP login
- Role-based user access
- Asset add, update, delete, search, and filtering
- Employee assignment and history tracking
- Inventory and stock management
- Missing item reporting and recovery tracking
- QR-based asset lookup
- PDF asset record generation
- Google Sheets and Google Apps Script integration
- Cloud deployment and local office server support

## Tech Stack

React, TypeScript, Vite, Express.js, Node.js, Google Apps Script, Google Sheets, Vercel

## System Flow

```text
React frontend -> Express API -> Google Apps Script -> Google Sheets
```

## Work Done

- Built the frontend screens and form workflows
- Built API routes for assets, users, settings, employees, inventory, and missing records
- Connected the app with Google Sheets through Apps Script
- Implemented OTP-based login
- Added QR and PDF flows for asset records
- Fixed deployment, environment, and serverless API issues
- Added support for running the same app on a local office server

## Why The Code Is Private

This repository is public only as a project overview. The actual source code is private to avoid exposing business logic, credentials, spreadsheet structure, Apps Script endpoints, and production data.

Code walkthrough available on request.
