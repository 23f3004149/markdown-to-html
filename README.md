# Markdown Viewer

This project provides a simple, single-page web application to render Markdown files into styled HTML using Tailwind CSS and Marked.js. It's designed to easily display `input.md` from the same directory as an attractive, readable web page.

## Features

*   **Markdown to HTML Conversion**: Automatically converts `input.md` into clean HTML.
*   **Responsive Design**: Utilizes Tailwind CSS for a fully responsive layout that looks great on any device.
*   **Single File**: All logic (HTML, CSS, JavaScript) is contained within `index.html` for easy deployment.
*   **GitHub Flavored Markdown (GFM)**: Supports common GFM features through Marked.js.

## Getting Started

To view the Markdown content, simply follow these steps:

1.  **Save the files**: Ensure `index.html` and your Markdown file (`input.md`) are located in the same directory.
2.  **Open `index.html`**: Double-click `index.html` in your web browser.

The application will automatically fetch `input.md` and render its content on the page.

## Project Structure

```
.
├── index.html       # The main application file
└── input.md         # Your Markdown content (must be present in the same directory)
└── README.md        # This file
└── LICENSE          # Project license
```

## Technologies Used

*   **HTML5**: Structure of the web page.
*   **Tailwind CSS**: For utility-first styling and responsive design (via CDN).
*   **Marked.js**: A powerful Markdown parser and compiler (via CDN).

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.
