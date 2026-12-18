# Login & Sign Up Page

A clean, modern Login and Sign Up UI built with **HTML5** and **CSS3**, featuring a frosted-glass (glassmorphism) card layout over a full-screen background image.

## Features

- **Login Page (`login.html`)**: Username and password fields, "Remember" checkbox, "Forgot password?" link, and direct navigation to the Sign Up page.
- **Sign Up Page (`sign.html`)**: Email and password fields, "Remember" checkbox, and navigation back to the Login page.
- **Glassmorphism UI**: Centered Flexbox card with `backdrop-filter: blur(10px)`, rounded borders, and purple-toned drop shadows.
- **Interactive Styling (`login.css`)**: Subtle keyframe background animation on input fields, focus zoom/shadow effects, and smooth button hover transitions.

## Project Structure

```text
├── login.html     # Login page markup
├── login.css      # Styles, animations, and hover/focus effects for login.html
├── sign.html      # Sign up page markup
├── sign.css       # Styles for sign.html
└── image3.avif    # Full-screen background image
```

## Tech Stack

- **HTML5**
- **CSS3** (Flexbox, `backdrop-filter`, `@keyframes` animations, transitions)

## Getting Started

No build tools or dependencies are required.

1. Clone or download this repository:
   ```bash
   git clone <your-repository-url>
   ```
2. Navigate into the project folder and open `login.html` in your web browser (or launch it with an extension like **VS Code Live Server**).

## Note

This is a static frontend UI project. Form submission, password recovery, and authentication logic are not implemented.
