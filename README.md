🔗 URL Shortener Service

Easily generate short links from long URLs
Support for custom aliases
Set expiry duration (default: 30 minutes)
Automatic redirection to original URLs
Monitor clicks and usage analytics
All requests logged via custom middleware
Clear and descriptive error responses


---

📡 API Endpoints

POST → Create a new short URL

GET → Redirect using a shortcode

GET → Retrieve analytics data



---

🧠 Core Features

Unique shortcode generation (globally unique)

Option to define your own shortcode

Link expiration (default: 30 minutes, configurable)

Tracks clicks with timestamp, referrer, and location

No authentication required for usage

Custom-built logging system (no external logging libraries)

Strong error handling & validation



---

🧰 Tech Stack

Backend: Node.js / Firebase Functions

Database: Firestore (or any preferred DB)

Design: RESTful API principles

Extras: Custom middleware for logging



---

📁 Project Structure

functions/ → Core business logic

routes/ → API endpoint definitions

middleware/ → Logging & validation

utils/ → Helper functions

config/ → Database & app configuration



---

🎥 Demo Video

Tutorial walkthrough:
👉 Watch Here


---

👨‍💻 Developer

Created by Vaishnavi

Enthusiastic about AI & backend systems

Believer in clean code and modular design
