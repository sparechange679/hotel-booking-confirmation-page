# Frontend Mentor - Hotel booking confirmation page solution

A responsive booking confirmation page for Maison Soleil, a fictional boutique hotel in Cassis. This project was created
as a solution to
the [Hotel booking confirmation page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/hotel-booking-confirmation-page).

## Table of contents

- [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
- [Running locally](#running-locally)
- [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
    - [AI collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

The page presents a guest's booking details in a hotel-branded confirmation, welcome note, receipt, and information
cards. It is designed to adapt from a mobile layout to a desktop layout.

Implemented interactions and details include:

- Responsive layouts, hover effects, and visible keyboard focus styles.
- A CSS-only mobile navigation drawer controlled by a single labeled checkbox with open/close icons.
- The closed mobile navigation is hidden from keyboard navigation, and the checkbox exposes its checked state to
  assistive technology.
- Semantic descriptions for stay dates, payment total, and weather data.

The Wi-Fi copy control, print receipt, add-to-calendar, and guest navigation destinations are visual placeholders and
are not wired to actions yet.

Use the menu toggle to close the drawer; Escape and the backdrop do not close it. Its checked state persists when
resizing between mobile and desktop.

### Screenshot

![Maison Soleil booking confirmation page](screenshot/preview.png)

### Links

- Solution repository: [GitHub](https://github.com/sparechange679/hotel-booking-confirmation-page)
- Live preview: [View the deployed page](https://sparechange679.github.io/hotel-booking-confirmation-page/)

The hosted preview may not yet include the latest mobile-menu accessibility updates in the repository.

## Running locally

This is a static site and does not require a package manager or build step.

1. Clone the repository:

   ```sh
   git clone https://github.com/sparechange679/hotel-booking-confirmation-page.git
   cd hotel-booking-confirmation-page
   ```

2. Start a local web server from the project directory, for example:

   ```sh
   python3 -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in a browser.

## My process

### Built with

- Semantic HTML5
- CSS custom properties
- Flexbox and CSS Grid
- Responsive, mobile-first styling
- HTML and CSS only; no JavaScript
- Locally bundled Fraunces, DM Sans, and DM Mono fonts

### What I learned

Description lists work well for values that belong to a label, such as check-in dates and a paid total. Using `dt` and
`dd` communicates those relationships without treating the values as page headings.

For the mobile menu, a single labeled checkbox provides a no-JavaScript toggle. CSS uses its checked state to reveal the
drawer and backdrop, while `visibility: hidden` keeps closed navigation links out of keyboard navigation.

### Continued development

- Connect the Wi-Fi copy button to the Clipboard API and provide feedback after copying.
- Make the print receipt and add-to-calendar buttons perform their advertised actions.
- Replace placeholder navigation links with working destinations.
- Deploy the latest menu accessibility improvements to the live preview.

### Useful resources

- [Frontend Mentor challenge](https://www.frontendmentor.io/challenges/hotel-booking-confirmation-page) - The brief for
  the layout and responsive behavior.
- [MDN: The description list element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl) - Reference for
  grouping terms and their descriptions.
- [MDN: Checkbox input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/checkbox) - Reference for the
  native checked state used by the CSS-only menu.

### AI collaboration

AI assistance was used to review accessibility semantics and the CSS-only mobile navigation behavior. The resulting
changes were checked with syntax and whitespace validation and by exercising the menu at mobile and desktop viewport
sizes.

## Author

- GitHub: [@sparechange679](https://github.com/sparechange679)
- Frontend Mentor: [@sparechange679](https://www.frontendmentor.io/profile/sparechange679)
- Coded by: Blessings Kishindo Sabuni

## Acknowledgments

Thanks to [Frontend Mentor](https://www.frontendmentor.io/) for the challenge brief and project inspiration.