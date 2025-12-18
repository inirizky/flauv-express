# Flauv Express - Plant Care AI Backend

**Flauv Express** is a Node.js-based backend application designed to help plant enthusiasts identify and monitor their plants using artificial intelligence (Google Gemini AI).

## Project Description

This application allows users to upload photos of plants, which are then analyzed by AI to retrieve detailed information such as scientific names, watering frequency, sunlight requirements, and soil types. Users can also track daily plant progress, receiving AI-driven feedback on health status and growth stages.

---

## Key Features

* **Plant Identification (AI):** Identify plants from uploaded images using the Google Gemini Flash 2.5.
* **User Plant Management:** Users can save, view, edit, and delete their own personal plant collection (CRUD).
* **Growth Tracking:** Monitor plant progress with automated AI analysis of health conditions (e.g., healthy, wilted) and growth stages (e.g., seedling, flowering).
* **User Authentication:** Secure access using JWT (JSON Web Token) and password hashing with Bcrypt.
* **Automated Care Guides:** Receive concise care instructions generated directly by AI based on the plant species.

---

## Tech Stack

* **Framework:** Express.js
* **Database & ORM:** MySQL with Prisma ORM
* **AI Engine:** Google Generative AI (Gemini SDK)
* **File Upload:** Multer
* **Authentication:** JSON Web Token (JWT) & Bcrypt
* **Runtime:** Node.js (ES Modules)

---

## Important Folder Structure

* `controller/`: Business logic for Users, Plants, AI, and Progress.
* `routes/`: API endpoint definitions.
* `services/`: External integrations, including Gemini AI and upload utilities.
* `prisma/`: Database schema and migration files.
* `middleware/`: Authentication protection for routes.
* `assets/`: Storage for uploaded plant and progress images.

---

## API Endpoints

### 1. Authentication (`/api/users`)

* `POST /register` - Register a new account.
* `POST /login` - Login to receive a JWT token.
* `GET /me` - Retrieve current user profile (Protected).

### 2. Plant Management (`/api/plant`)

* `POST /generate` - Upload an image for AI identification (Protected).
* `POST /new` - Add a plant to the user's collection (Protected).
* `GET /` - Retrieve all plants owned by the user (Protected).
* `GET /:id` - Get details for a specific plant (Protected).
* `DELETE /:id` - Remove a plant from the collection (Protected).

### 3. Plant Progress (`/api/plant-progress`)

* `POST /generate` - Analyze growth progress via photo (Protected).
* `GET /:id` - View history of progress for a specific plant (Protected).

---

## Installation & Setup

1. **Clone the Repository:**
```bash
git clone https://github.com/inirizky/flauv-express.git
cd flauv-express

```


2. **Install Dependencies:**
```bash
npm install

```


3. **Environment Configuration:**
Create a `.env` file in the root directory and add the following variables:
```env
DATABASE_URL="mysql://username:password@localhost:3306/db_name"
JWT_SECRET="your_secret_key"
GEMINI_API="your_google_gemini_api_key"

```


4. **Database Migration:**
```bash
npx prisma migrate dev

```


5. **Run the Application:**
```bash
npm start

```


The server will start on `http://localhost:3000`.

---

## Author

* **M. Rizki Reza Pahlevi**
