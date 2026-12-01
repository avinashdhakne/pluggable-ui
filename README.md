# Pluggable UI

**Team DORA.** A web app for composing a page from **pluggable content blocks** — text, image, audio, and table — then choosing which blocks to render.

React client · Express · MongoDB · Redux

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

---

## Why this project

Fixed pages make every new content type a code change. Pluggable UI treats each piece of content as a block with its own upload form and a stored config. An editor signs in, picks a data type, uploads the block, then selects blocks to render.

The repository is the first cut of that product: the sign-in screen, the upload switcher, the display shell, and a MongoDB connection. Several API and render paths are still stubs. The README describes both the intended flow and what the code does today.

---

## Highlights for recruiters

| Focus | What this repo shows |
| --- | --- |
| Product idea | Content blocks you plug into a page instead of hard-coded sections |
| Front end | React 18, React Router, Redux auth, type-specific upload forms |
| Back end | Express server that connects to MongoDB with Mongoose |
| Domain models | Separate config models for text, image, table, and video |
| Team context | Built as Team DORA |

---

## Intended flow

```text
Sign in
   │
   ▼
Manage data
   ├── Upload a block  →  text | image | audio | table
   └── Display saved blocks  →  select rows  →  Render
   │
   ▼
Render page
   chosen blocks painted in order
```

Routes in the client:

| Path | Screen |
| --- | --- |
| `/` | Sign in |
| `/manage-data` | Upload + display. Redirects to `/` when Redux says the user is not signed in |
| `/temp-data` | Same manage screen, without the redirect |
| `/render-data` | Render page (component file is still empty) |

---

## What is implemented

### Sign in

`LoginUser` collects an email and password, checks the email format, and requires a password of at least 6 characters. Submit dispatches `loginUser`, which POSTs to `/api/login` and, on success, stores `payload.token` in `localStorage`.

### Upload switcher

`UploadData` lets the user pick a data type and mounts the matching form:

| Type | Form | What the form captures |
| --- | --- | --- |
| Text | `TextUpload` | `.txt` file, title, description |
| Image | `ImageUpload` | image file input |
| Audio | `AudioUpload` | audio file input |
| Table | `TableUpload` | `.csv`, `.xlsx`, or `.json`, and shows the chosen file name |

The **Upload** button currently logs a click. It does not send the form to the server yet.

### Display

`DisplayData` renders a checkbox list from local state and a **Render** button. The fetch and the navigation to the render page are still comments.

### Server

`server/server.js` loads Express, connects Mongoose using `MONGODB_URI`, and listens on port **5050** (or `PORT`). There are no route handlers yet, including `/api/login`. The model files under `server/models/` are placeholders for text, image, table, and video configs.

---

## Repository map

```text
pluggable-ui/
├── client/                      # Create React App
│   └── src/
│       ├── App.jsx              # routes
│       ├── pages/
│       │   ├── LoginUser.jsx
│       │   ├── ManageData.jsx
│       │   └── RenderData.jsx   # empty
│       ├── components/
│       │   ├── UploadData.jsx   # type switcher
│       │   ├── TextUpload.jsx
│       │   ├── ImageUpload.jsx
│       │   ├── AudioUpload.jsx
│       │   ├── TableUpload.jsx
│       │   └── DisplayData.jsx
│       ├── auth/userValidation.js
│       ├── redux/               # auth actions, reducer, store
│       ├── services/authService.js
│       └── styles/
└── server/
    ├── server.js
    ├── config/db.js             # mongoose.connect(process.env.MONGODB_URI)
    └── models/                  # text, image, table, video config placeholders
```

---

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18, Create React App, React Router 6 |
| Client state | Redux, `react-redux`. `redux-thunk` is installed |
| HTTP | Axios (`POST /api/login`) |
| API | Express 4 |
| Database | MongoDB via Mongoose 8 |

---

## Quick start

Use two terminals. Do not commit database credentials.

### 1. Server

```bash
git clone https://github.com/avinashdhakne/pluggable-ui.git
cd pluggable-ui/server
npm install
```

Create `server/.env`:

```bash
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<db>
PORT=5050
```

Start it:

```bash
npx nodemon server.js
```

You should see `MongoDB connected...` and `Server running on port 5050`.

### 2. Client

```bash
cd ../client
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

The login call uses the relative URL `/api/login`. Point the React dev server at the API with a `client/package.json` proxy if you want that request to reach port 5050:

```json
"proxy": "http://localhost:5050"
```

---

## Status

This is an early Team DORA build. Safe to treat these as next steps, not as finished behaviour:

- Express routes for login and for saving each block type
- Wire the Upload button to those routes
- Fill the Mongoose schemas and load saved blocks into `DisplayData`
- Implement `RenderData` from the selected checkboxes
- Apply `redux-thunk` on the store so the async login action runs
- Add a video upload form to match `videoConfigModel.js`

---

## Security

Keep `MONGODB_URI` in `server/.env` only. `server/.env` and `server/config/db-mongo-sample.js` are in this repository and contain a live connection string. Rotate that database password, delete the sample file (or replace the URI with a placeholder), and remove both from Git history before you treat the repo as public.

---

## Author

**Avinash Dhakne** · Team DORA  
GitHub: [@avinashdhakne](https://github.com/avinashdhakne)

---

## License

No license file is currently attached. Add an **MIT** (or similar) `LICENSE` if you want others to reuse the project.
