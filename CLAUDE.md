#### Project: AI Powered Chatbot

An AI chatbot built with a Laravel backend and a React frontend.
The user sends a message, the backend forwards it to the Gemini API,
and the reply is returned to the frontend.

#### Tech Stack
- Backend: Laravel (see `composer.json` for the version)
- Frontend: React (see `package.json` for the version)
- Database: MySQL
- AI: Google Gemini API (key stored as `GEMINI_API_KEY` in `.env`)

#### Commands
Backend (project root):
- `php artisan serve`: start the Laravel server
- `php artisan migrate`: run database migrations
- `php artisan test`: run tests

Frontend (inside the React folder):
- `npm install`: install dependencies
- `npm run dev`: start the dev server (use `npm start` if Create React App)
- `npm run build`: create a production build

#### How Chat Works
1. The user types a message in the React chat component.
2. React sends the message to the chat route in Laravel (see `routes/api.php`).
3. The Laravel controller calls the Gemini API with the message.
4. The reply is returned as JSON and displayed in the React UI.

#### Rules ####
- Never edit or commit the `.env` file.
- Never hardcode the Gemini API key; read it from `GEMINI_API_KEY` in `.env`.
- Ask before installing any new package.
- Do not edit old migrations; create a new migration instead.
