# Developer Portfolio
A static portfolio built with semantic HTML, CSS and vanilla JavaScript. Open index.html or run `python -m http.server 8000` and visit localhost:8000.

## Features
Responsive layout at 768px, keyboard navigation, descriptive image alternatives, project filters, native dialog lightbox, reduced-motion support and local contact validation. Project illustrations are original SVG placeholders. The form does not send messages.

## Deployment
Upload all files to a public GitHub repository. In Settings > Pages select Deploy from a branch, main, /(root).

## Manual test checklist (not yet executed in browsers)
- Chrome, Edge, Firefox: check layout at 375, 768 and 1440px.
- Tab through navigation, filters, image buttons and form; verify visible focus.
- Toggle mobile menu and close with Escape; navigate to sections.
- Select each project filter; verify count and visible cards.
- Open image preview, close with Escape and verify focus returns.
- Submit empty fields, malformed email and valid values; verify feedback.
- Check console for errors and verify contrast using an accessibility checker.
