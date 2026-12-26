# Mesothelioma claims site

A React frontend and Express/MySQL backend for a legal claims website. The frontend is in [`frontend/`](frontend/) and the API is in [`backend/`](backend/); a database setup script is in [`backend/database/`](backend/database/).

## Local setup

Set up a local MySQL database with the supplied SQL script and configure the backend connection. Install and start each part in a separate terminal:

```sh
cd backend
npm install
npm run dev
```

```sh
cd frontend
npm install
npm start
```

The backend's `npm test` script checks the database connection. Review the configuration and handling of submitted personal information before deploying.
