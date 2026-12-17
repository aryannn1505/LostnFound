Lost and Found Portal

A web app where college students can report lost or found items, claim them with proof, and have an admin verify each claim.

Features
Sign up and log in with a college email (@college.edu), using JWT and hashed passwords
Report lost or found items with details and up to 5 images
Browse reported items
Submit a claim with identifying answers and proof images
Admin dashboard to approve or reject claims, manage items and view stats
Tech Stack
Part	Tools
Frontend	React, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Query
Backend	Node.js, Express
Database	MongoDB with Mongoose
Auth and uploads	JSON Web Tokens, bcrypt, Multer
Getting Started
Requirements
Node.js 18 or newer
MongoDB running locally
1. Clone
bash
git clone https://github.com/aryannn1505/LostnFound.git
cd LostnFound
2. Backend
bash
cd server
npm install

Create server/.env:

MONGO_URI=mongodb://127.0.0.1:27017/lostfound
JWT_SECRET=use_a_long_random_string
PORT=5000

Create a server/uploads folder if it does not exist, then run:

bash
npm run dev
3. Frontend (new terminal)
bash
cd frontend
npm install
npm run dev

Open http://localhost:8080. The API runs on http://localhost:5000.

Admin Access (local demo)

Sign up with admin@college.edu to get the admin role.

Limitations
Emails are not verified
Anyone who registers the admin email first becomes admin
Item matching logic exists in server/utils/matchingEngine.js but is not yet connected to the app
Future Improvements
Show suggested matches between lost and found items
Email verification
Deployment with cloud image storage
