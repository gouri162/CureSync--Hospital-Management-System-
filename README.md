# CureSync — React + Express + MongoDB

CureSync is a multi-page React/Vite hospital management frontend with a separate Express API and MongoDB persistence layer.

## 1. Configure MongoDB

1. Create a MongoDB Atlas database and database user.
2. Copy `backend/.env.example` to `backend/.env`.
3. Put your Atlas connection string in `MONGO_URI`. Keep the real `.env` file private; never paste its password into chat or commit it to Git.
4. In Atlas Network Access, allow the IP address of the computer running the backend.

Example `backend/.env`:

```env
PORT=3000
MONGO_URI=mongodb+srv://YOUR_USER:YOUR_PASSWORD@YOUR_CLUSTER/
DB_NAME=CureSync
```

## 2. Install dependencies

Open two terminals in the project root.

Terminal 1 — backend:

```powershell
cd backend
npm install
npm start
```

The API should report that it connected to MongoDB at `http://localhost:3000`. You can check `http://localhost:3000/api/health`.

Terminal 2 — frontend:

```powershell
npm install
npm run dev
```

Open the Vite URL shown in the terminal, usually `http://localhost:5173`. Vite forwards `/api` and `/uploads` requests to the backend.

## 3. Data storage

The existing frontend uses `CureSyncDB`, a shared key/value bridge. The backend stores each key as a MongoDB document in the `curesync_records` collection. This preserves existing page workflows while the data model is migrated incrementally.

## Important limitations

- The uploaded source archive did not include the original backend or its authentication implementation. The included API restores the MongoDB persistence bridge used by the existing frontend; it does **not** turn the current demo login into secure production authentication.
- Do not use this demo with real patient records or deploy it publicly until server-side authentication, role-based authorization, audit logging, input validation, backups, and privacy/security controls have been implemented and tested.
- The frontend has existing legacy modules. Features should be tested with test data after connecting a real MongoDB Atlas database.
