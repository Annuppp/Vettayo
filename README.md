# Lost and Found

A web application for reporting and browsing lost and found items. Users can post item details and photos, search listings, and submit evidence for an item. The project has a React/Vite frontend and a separate Express/MongoDB API.

## Features

- Browse lost and found item listings
- Report lost or found items with photos
- View item details and submit evidence
- Dashboard for managing listings
- Email notifications for submitted evidence (when email credentials are configured)

## Project structure

```text
client/   React frontend (Vite)
server/   Express API, MongoDB models, and file uploads
```

## Run locally

Requirements: Node.js and npm, plus a MongoDB database.

1. Create `server/.env` with the configuration below.
2. Install and start the backend:

   ```bash
   cd server
   npm install
   npm run dev
   ```

   The API runs on `http://localhost:5000` by default.

3. In another terminal, install and start the frontend:

   ```bash
   cd client
   npm install
   npm run dev
   ```

   Open the local URL printed by Vite in your terminal.

## Environment variables

Create `server/.env` for the backend:

```dotenv
MONGODB_URI=your_mongodb_connection_string
EMAIL_USER=your_gmail_address
EMAIL_PASS=your_gmail_app_password
```

`MONGODB_URI` is required for the API to connect to the database. `EMAIL_USER` and `EMAIL_PASS` enable evidence notification emails; use a Gmail app password rather than your account password. Keep these values private and do not commit `.env` files.

## Build the frontend

From the `client` directory:

```bash
npm run build
```

The production files are generated in `client/dist`.

## Deploy

The frontend can be deployed to Vercel by setting the project **Root Directory** to `client` and choosing the **Vite** framework preset. The default build command is `npm run build` and the output directory is `dist`.

The backend is a separate Express service and needs to be deployed to a host that supports it. Configure `MONGODB_URI` and, if needed, `EMAIL_USER` and `EMAIL_PASS` in that host's environment settings.

**Production note:** The frontend currently sends API requests to `http://localhost:5000`. After deploying the backend, update those frontend API and image URLs to use the deployed backend URL before relying on production listing, upload, or evidence features. The backend currently saves uploaded files on its local filesystem; use persistent/object storage for uploads on hosting platforms with ephemeral filesystems.
