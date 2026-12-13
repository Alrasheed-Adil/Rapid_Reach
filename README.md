# Rapid Reach

**Live demo:** https://rapid-reach-eight.vercel.app · **API:** [Rapid_Reach-Api](https://github.com/Alrasheed-Adil/Rapid_Reach-Api)

A bulk email tool for small marketing campaigns. Describe the email you want and AI writes it, import your contacts from a CSV file, and send through your own SMTP server.

## Features

- **AI email writing:** generates a professional email from a short prompt (Cohere `command-r-plus`)
- **CSV contact import:** upload a contact list with Papa Parse
- **Your own SMTP server:** save SMTP settings and send single or bulk emails
- **Dashboard:** sending analytics charts (Recharts), settings and password change
- Sign up and log in with JWT

## Tech stack

React, React Router, Bootstrap, Axios, Recharts, Papa Parse. The back end is a separate Express, MongoDB and Nodemailer API.

## Run locally

Create a `.env` file:

```
REACT_APP_BACKEND_API_BASE_URL=http://localhost:5000/api
REACT_APP_AI_API_BASE_URL=https://api.cohere.com/v2/chat
REACT_APP_AI_API_KEY=your-cohere-key
```

```bash
npm install
npm start
```

> Note: the AI key is read in the browser, so use a restricted key for demos. In production the AI call belongs on the API.
