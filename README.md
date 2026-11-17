# fresh. 🌿🍳

**fresh.** is a full-stack recipe sharing and cook-list management web application. Built with a lightweight Python/Flask REST API backend, SQLite database, and a clean, single-page vanilla JavaScript frontend, **fresh.** allows users to create accounts, publish recipes, discover random dishes, and organize their favorite meals into custom Cook Lists.

![Application Banner](assets/banner-placeholder.png)
*<!-- TODO: Replace with a banner image or hero screenshot of the application -->*

---

## ✨ Features

* **User Authentication & Session Management:** Secure user registration and login using hashed passwords (`werkzeug.security`) and persistent server-side sessions.
* **Recipe Feed & Discovery:** 
  * View all community-submitted recipes in an interactive feed.
  * Real-time recipe search by name.
  * **"Random Recipe"** generator for quick meal inspiration.
* **Recipe Management:** Create new recipes with titles and detailed instructions, and delete recipes you own.
* **Custom Cook Lists:** 
  * Create personalized Cook Lists (e.g., *Sunday Meal Prep*, *Date Night*) with descriptions.
  * Save any recipe from the feed into your Cook Lists.
  * Slide-out side drawer to search, view, and manage your saved lists and unlink recipes without deleting the original post.
* **Automatic Database Cleanup:** SQLite triggers automatically clean up saved recipe links whenever a recipe or cook list is deleted.

---

## 📸 Screenshots

| Main Recipe Feed | Create Recipe & Modals |
| :---: | :---: |
| ![Main Feed Placeholder](assets/feed-screenshot.png) | ![Create Modal Placeholder](assets/modal-screenshot.png) |

| My Cook Lists Drawer | User Authentication |
| :---: | :---: |
| ![Cook Lists Drawer Placeholder](assets/drawer-screenshot.png) | ![Login Modal Placeholder](assets/auth-screenshot.png) |

*<!-- TODO: Create an `assets/` folder in your repository and add your screenshots using the filenames above (or update the paths). -->*

---

## 🛠️ Tech Stack

* **Backend:** Python 3, Flask, Flask-CORS, Werkzeug
* **Database:** SQLite3 (`fresh.db`)
* **Frontend:** HTML5, CSS3 (Custom Properties / Flexbox), Vanilla JavaScript (Fetch API)

---

## 🚀 Getting Started

### Prerequisites

Make sure you have **Python 3** installed on your system.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Install the required Python dependencies:**
   ```bash
   python3 -m pip install flask flask-cors
   ```

3. *(Optional)* **Set a custom `SECRET_KEY`:**
   By default, the app generates a random secret key on startup. To keep user login sessions active across server restarts, set an environment variable:
   ```bash
   export SECRET_KEY="your-super-secret-key"
   ```

### Running the Application

1. **Start the Flask server:**
   ```bash
   python3 "api2 copy.py"
   ```
   > **Note:** On the first run, the application will automatically initialize `fresh.db` with all required tables and triggers.

2. **Open the application in your browser:**
   Navigate to:
   ```text
   http://localhost:5555
   ```
   *(Note: Ensure your frontend `BASE_URL` matches the host you access, e.g., `http://127.0.0.1:5555` or `http://localhost:5555`, so session cookies are sent properly).*

---

## 🗄️ Database Schema

The SQLite database (`fresh.db`) consists of four core tables:

* **`User`**: Stores `user_id`, unique `username`, hashed `password`, and optional `bio`.
* **`recipe`**: Stores `recipe_id`, `name`, `description`, and author `user_id`.
* **`Cooklist`**: Stores `cooklist_id`, `name` (unique per user), `description`, and owner `user_id`.
* **`saved_recipies`**: Join table linking `recipe_id`, `cooklist_id`, and `user_id`.

---

## 🔌 API Endpoints

All recipe and cook-list endpoints require an active authenticated session (`@login_required`).

### Authentication
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/register` | Register a new user (`username`, `password`, optional `bio`). |
| `POST` | `/login` | Authenticate user and initialize session cookie. |
| `POST` | `/logout` | Clear the current user session. |
| `GET` | `/me` | Check current authentication status and user details. |

### Recipes
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/recipes/search?name=` | Search recipes by name (returns all if query is empty). |
| `GET` | `/randomrecipe` | Fetch a single random recipe from the database. |
| `POST` | `/addrecipe` | Create a new recipe (`name`, `description`). |
| `DELETE` | `/deleterecipe` | Delete a recipe owned by the logged-in user (`recipe_id`). |

### Cook Lists
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/cooklists/search?name=` | Search the current user's cook lists by name. |
| `POST` | `/addCooklist` | Create a new cook list (`name`, `description`). |
| `DELETE` | `/deleteCooklist` | Delete a user's cook list (`Cooklist_id`). |
| `POST` | `/addsavedrecipes` | Save a recipe to a cook list (`recipe_id`, `cooklist_name`). |
| `GET` | `/cooklists/<id>/recipes` | Retrieve all recipes saved inside a specific cook list. |
| `DELETE` | `/cooklists/<id>/recipes/<recipe_id>` | Remove a saved recipe from a specific cook list. |

---

## 📁 Project Structure

```text
├── api2 copy.py        # Flask backend server, REST API routes, and SQLite DB setup
├── ui (2).html         # Single-page frontend UI, styles, and Fetch API logic
├── fresh.db            # SQLite database (auto-generated on first run)
├── assets/             # Directory for README screenshots and media
└── README.md           # Project documentation
```

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
