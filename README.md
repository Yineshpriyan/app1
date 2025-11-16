# User Management CRUD App

A simple and elegant one-page web app to perform CRUD (Create, Read, Update, Delete) operations on user details (name and age). This project features a modern, responsive frontend built with React and Tailwind CSS, and a backend powered by Supabase.

## ✨ Features

- **Create:** Add new users to the database.
- **Read:** Fetch and display a list of all users.
- **Update:** Edit the name and age of existing users.
- **Delete:** Remove users from the database.
- **Modern UI:** Clean, responsive, and intuitive user interface with modal forms.
- **Secure:** Uses environment variables to protect backend credentials.
- **Ready to Deploy:** Configured for easy deployment on Vercel.

## 🛠️ Tech Stack

- **Frontend:** React, TypeScript, Tailwind CSS
- **Backend:** [Supabase](https://supabase.com/) (PostgreSQL Database, Authentication, and APIs)
- **Deployment:** [Vercel](https://vercel.com/)

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### 1. Supabase Setup

1.  **Create a Supabase Project:** Go to [supabase.com](https://supabase.com), create an account, and start a new project.
2.  **Create a `users` Table:**
    - In the Supabase dashboard, go to the **Table Editor**.
    - Create a new table named `users`.
    - Add two columns: `name` (type: `text`) and `age` (type: `int8`).
3.  **Set up Row Level Security (RLS) Policies:**
    - Go to **Authentication** > **Policies**.
    - Create policies to allow public `SELECT`, `INSERT`, `UPDATE`, and `DELETE` operations. For development, you can create a policy for each operation with the expression `true`.

### 2. Local Project Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
    cd YOUR_REPOSITORY_NAME
    ```
2.  **Create an environment file:**
    - Make a copy of the `.env.example` file and rename it to `.env`.
    - Open the `.env` file.
3.  **Add your Supabase credentials:**
    - In your Supabase project, go to **Project Settings** > **API**.
    - Find your **Project URL** and `anon` **public key**.
    - Paste these values into your `.env` file:
    ```
    PUBLIC_SUPABASE_URL="YOUR_SUPABASE_PROJECT_URL"
    PUBLIC_SUPABASE_ANON_KEY="YOUR_SUPABASE_ANON_KEY"
    ```
4.  **Run the application:**
    - You can serve the `index.html` file using a simple local server. If you have Node.js installed, you can use a package like `serve`:
    ```bash
    npx serve .
    ```

## 部署到 Vercel

This project is optimized for deployment on Vercel.

1.  **Push to GitHub:** Create a GitHub repository and push your code.
2.  **Import Project in Vercel:**
    - Log in to your Vercel account.
    - Click **"Add New..."** -> **"Project"**.
    - Import your GitHub repository.
3.  **Configure Environment Variables:**
    - In the project settings, go to the **"Environment Variables"** section.
    - Add the following two variables:
      - `PUBLIC_SUPABASE_URL`: Your Supabase Project URL.
      - `PUBLIC_SUPABASE_ANON_KEY`: Your Supabase `anon` public key.
4.  **Deploy:** Click the **"Deploy"** button. Vercel will build and deploy your site, providing you with a live URL.
