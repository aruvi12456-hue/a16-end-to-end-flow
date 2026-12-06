# A16 – Student Register

**Author:** Anparuvy Vijayatheepan  
**School:** UKI Technical School, Kilinochchi

## Project purpose

This app saves a student's name, email, and course in MongoDB Atlas. It shows how data travels from a browser form to an Express server and back to the screen.

## How to run the project

1. Install Node.js version 22 or later.
2. Open a terminal in the `a16-project` folder and run:

   ```sh
   cd backend
   npm install
   ```

   On Windows PowerShell, use `npm.cmd install` if PowerShell blocks `npm`.

3. Inside `backend`, make a copy of `.env.example` and name the copy `.env`. Set `MONGO_URI` in `.env` to your own Atlas connection string for the `a16db` database. In Atlas, allow your current IP address to connect.
4. Start the server from the `backend` folder:

   ```sh
   node --env-file=.env server.js
   ```

5. Wait for `MongoDB connected`. Keep the terminal open and open `frontend/index.html` in your browser.
6. Enter a made-up student's name, email, and course. Click **Save**. The new student appears at the top of the list.

## API addresses

| Method | Address | What it does |
|---|---|---|
| GET | `http://localhost:5000/api/status` | Shows whether the server is running and the database is connected. |
| POST | `http://localhost:5000/api/students` | Saves a student. Returns `201` and the saved record, or `400` if a required field is missing. |
| GET | `http://localhost:5000/api/students` | Returns the saved students, newest first. |

## Data flow
![Student Register flow diagram](./student-flow.png)