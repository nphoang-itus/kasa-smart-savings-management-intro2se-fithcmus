# KASA Smart Savings Management

A course project for a savings branch. Tellers open savings books, record deposits and withdrawals, and look up accounts. Accountants view daily and monthly reports. Administrators manage access and savings regulations.

![KASA teller dashboard with sample balances and quick actions](docs/images/dashboard.jpg)

[Open-account screen](docs/images/open-account.jpg) · [Login screen](docs/images/login.jpg) · [API reference](API_DOCUMENTATION.md) · [License](LICENSE)

Screenshots were captured from the running frontend with bundled mock data.

## Tech Stack

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&amp;logo=vite&amp;logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0B4F6C?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=38BDF8">
  <br>
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-417E38?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-222222?style=for-the-badge&amp;logo=express&amp;logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-153E35?style=for-the-badge&amp;logo=supabase&amp;logoColor=3ECF8E">
  <img alt="JSON Web Tokens" src="https://img.shields.io/badge/JSON%20Web%20Tokens-343447?style=for-the-badge&amp;logo=jsonwebtokens&amp;logoColor=white">
  <br>
  <img alt="Jest" src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&amp;logo=jest&amp;logoColor=white">
  <img alt="Testing Library" src="https://img.shields.io/badge/Testing%20Library-E33332?style=for-the-badge&amp;logo=testinglibrary&amp;logoColor=white">
</p>

## Run the local demo

Install Node.js and npm, then start the frontend in mock mode:

~~~sh
cd frontend
npm ci
VITE_DEV_MODE=true npm run dev
~~~

Open the URL printed by Vite. Sign in with a mock teller, accountant, or administrator from the [demo fixtures](frontend/src/mocks/data/users.js). Mock mode uses bundled data and runs without the Express server or Supabase.

## Connect the backend

The Express server requires a configured Supabase project with the application schema. Configure `SUPABASE_URL`, `SUPABASE_KEY` and `JWT_SECRET` in the backend environment, then run `npm ci` and `npm run dev` from `backend/`. Run the frontend with `VITE_DEV_MODE=false` and set `VITE_API_URL` if the backend uses a URL other than `http://localhost:3000`. See the [API reference](API_DOCUMENTATION.md) for endpoints.

~~~mermaid
flowchart LR
    U["User"] --> F["React frontend"]
    F --> M["Mock adapters and seed data"]
    F --> A["Express API and role checks"]
    A --> S["Supabase"]
~~~

[Frontend mock data guide](frontend/src/mocks/README.md) · [Backend source](backend/) · [Frontend source](frontend/)
