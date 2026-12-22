# Annual-Party-II
This is version 2 of the online registration platform for our company's annual party

## Local setup

### Backend

1. Create a PostgreSQL database and run `fastapi-checkin/init.sql` in it.
2. Copy `fastapi-checkin/.env.example` to `fastapi-checkin/.env` and set
   `DATABASE_URL`, `REDIS_URL`, and a strong, unique `ADMIN_PASSWORD`.
3. From `fastapi-checkin`, install `requirements.txt` and start the API:

   ```powershell
   python -m pip install -r requirements.txt
   python -m uvicorn main:app --host 0.0.0.0 --port 8000
   ```

### Frontend

From `vue-checkin`, install dependencies and build the static site:

```powershell
npm ci
npm run build
```

The generated `dist/` directory can be deployed to a static web host. Configure
the production web server to proxy `/api` requests to the backend. Do not expose
the development Vite server or the admin endpoints directly to the public
internet.
