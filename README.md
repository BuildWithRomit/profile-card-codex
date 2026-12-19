# Profile Card Codex

A responsive personal profile card and portfolio page with a light/dark theme toggle, an animated Three.js background, and a one-click copy-email feature. Built with the help of **OpenAI Codex**.

**Live demo:** [https://your-project.vercel.app](https://your-project.vercel.app)

## Features

- **Profile card** with name, professional role, tagline and three core skills (Python, AWS, Voice AI)
- **Light/dark mode toggle** with the choice saved in `localStorage` and the system preference used on first visit
- **Three.js animated background** that follows the theme and reacts gently to mouse movement, with a graceful fallback if WebGL is unavailable
- **Copy email button** that copies the contact email to the clipboard and shows a "Copied!" confirmation
- **Social links** to GitHub, portfolio and LinkedIn
- **Responsive layout** that works from small mobile screens to large desktops
- **Accessibility:** semantic HTML, aria-labels, visible focus states, good colour contrast, and reduced-motion support

## Tech Stack

- HTML5
- CSS3 (CSS variables for theming)
- Vanilla JavaScript
- [Three.js](https://threejs.org/) loaded from a CDN

No frameworks or build tools are needed.

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/[your-username]/profile-card-codex.git
   ```
2. Open the `profile-card-codex` folder.
3. Double-click `index.html` to open it in your browser.

An internet connection is needed to load Three.js from the CDN. Without it, the page falls back to a plain gradient background.

## How It Works

- **Theme toggle:** A button switches a `data-theme` attribute on the page. CSS variables restyle the card, and the Three.js scene updates its colours to match. The choice is stored in `localStorage`.
- **Copy email:** The button uses the Clipboard API to copy the email, with a fallback for browsers that don't support it.
- **Three.js scene:** A lightweight animated scene with a rotating wireframe shape and floating particles. It pauses when the tab is hidden and respects `prefers-reduced-motion`.

## Testing

- Toggled light and dark mode and refreshed to confirm the theme persists
- Tested the layout at mobile (375px), tablet and desktop widths using browser DevTools
- Checked the copy-email button and confirmation message
- Verified that all social links open in a new tab
- Confirmed the page still works when the Three.js CDN is unavailable

## Built With Codex

This project was built using OpenAI Codex, which I used to generate the initial page, add features such as the Three.js background and copy-email button, and improve and troubleshoot the code.

## Customisation

Edit the placeholder name, role, tagline, skills, links and email at the top of `index.html`.

## Author

**Romit Pal** · [GitHub](https://github.com/[your-username]) · [Portfolio]([your-portfolio-url]) · [LinkedIn](https://www.linkedin.com/in/[your-username])
