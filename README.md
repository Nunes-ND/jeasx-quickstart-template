# Jeasx Quickstart

This project is a quickstart template for the [Jeasx framework](https://www.jeasx.dev). It serves as a standard starting point provided in the official documentation to help you get up and running with Jeasx quickly.

This sample application demonstrates a simple recipe website, showcasing key features of the framework.

## Features

*   **Server-Side Rendering (SSR):** Renders JSX components on the server for fast initial page loads, using an asynchronous JSX runtime.
*   **File-Based Routing:** Routes are automatically created based on the file structure within the `src/routes` directory.
*   **Asynchronous Components:** Components can be `async` functions, allowing for data fetching directly within them (as seen in `[index].jsx` and `[...path].jsx`).
*   **Static Asset Handling:** Simple way to serve static files like CSS and client-side JavaScript from the `public` directory.
*   **Layout System:** A shared `Layout.jsx` component is used to maintain a consistent structure across pages.

## Project Structure

The project follows a simple and intuitive folder structure:

```
.
├── dist/                # Compiled output files (do not edit directly)
├── public/              # Static assets (CSS, client-side JS, images)
│   ├── index.css
│   └── index.js
├── src/                 # Application source code
│   └── routes/          # Page components and routes
│       ├── [404].jsx
│       ├── [...path].jsx
│       ├── [index].jsx
│       └── Layout.jsx
├── .dockerignore
├── package.json
└── ...
```

-   **`src/routes/`**: This is the core of your application. Each `.jsx` file inside this directory becomes a route.
    -   `Layout.jsx`: The main layout component that wraps all pages. It's responsible for the `<html>`, `<head>`, and `<body>` tags.
    -   `[index].jsx`: The component for the homepage (`/`).
    -   `[...path].jsx`: A dynamic catch-all route. In this template, it's used to display individual recipe details (e.g., `/1-classic-pancakes`).
    -   `[404].jsx`: A custom component for handling 404 "Not Found" errors.
-   **`public/`**: Contains static files that are served directly. In `Layout.jsx`, you can see them being referenced (e.g., `/index.css`).
-   **`dist/`**: This directory holds the compiled JavaScript files generated from the source in `src/`. You should not modify files in this directory manually, as they are overwritten during the build process.

## Getting Started

To run this project locally, you'll need to have Node.js installed.

1.  **Install dependencies:**
    ```bash
    npm install
    ```

2.  **Run the development server:**
    ```bash
    npm start
    ```

    The application will be available at `http://localhost:3000`.

## Learn More

To learn more about the Jeasx framework, visit the official website and documentation.