# Canva Clone

This project is a static clone of the hero section of the Canva.com website, created using HTML and CSS. The goal of this project was to replicate the visual design and layout of the Canva homepage's main content area as closely as possible.

## How this Project Was Built with Gemini CLI

This project was built interactively using the Gemini CLI, an AI-powered command-line interface. The development process involved a series of prompts and responses, where the Gemini CLI interpreted requirements and applied changes to the codebase. Key steps included:

-   **Initial Setup:** The basic HTML and CSS structure was laid out.
-   **Logo Implementation:** The logo was initially attempted with custom fonts but was ultimately implemented using an external SVG image provided through prompting, to achieve an exact visual match with the reference.
-   **Heading Styling:** The main heading's font and styling were iteratively adjusted through prompting, eventually settling on Google Fonts for a close visual resemblance to the original design.
-   **Continuous Refinement:** Throughout the development, the Gemini CLI read existing code, suggested modifications, and applied them based on the user's feedback and visual comparison with the `canva_ss.png` asset.

## Features

- A responsive navigation bar with a logo, navigation links, and authentication buttons.
- A prominent hero section with a large heading, a descriptive paragraph, and call-to-action buttons.
- A gradient background that mimics the Canva brand aesthetic.
- Use of Google Fonts to match the typography of the original website.
- An SVG logo for a crisp and scalable look.

## Technologies Used

- HTML5
- CSS3
- Google Fonts

## How to Run

To run this project locally, you can use a simple Python HTTP server.

1.  Make sure you have Python installed on your system.
2.  Open a terminal or command prompt in the project's root directory.
3.  Run the following command:

    ```bash
    python -m http.server
    ```

4.  Open your web browser and navigate to `http://localhost:8000`.

## Folder Structure

```
.
├── assets/
│   └── canva_ss.png  // Screenshot of the original Canva website
├── index.html        // The main HTML file
└── style.css         // The main CSS file
```
