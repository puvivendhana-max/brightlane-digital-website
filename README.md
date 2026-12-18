# Brightlane Digital: Responsive Landing Page

Task 01 (Level 1, Warm-up) of the UpStartInterns Full Stack Development track. A one-page website for a fictional web development studio in Chennai that looks right on a phone and on a laptop.

## How to run
1. Download or clone this repository.
2. Open `index.html` in any browser. No build step or install is needed.

## What it includes
- **Mobile and desktop layouts:** mobile-first CSS. Cards and steps become multi-column at 640px, and the hero and contact sections become two columns at 900px.
- **Real content:** services, projects, process, address, hours and an enquiry form. No lorem ipsum.
- **Images that do not overflow:** the hero graphic is an inline SVG with `max-width: 100%` and `height: auto`.
- **No horizontal scrolling at 375px:** checked in browser dev tools in responsive mode at 375px width.
- **Accessibility:** semantic HTML, skip link, visible keyboard focus, labelled form fields, reduced-motion support.

## Decisions I made
- Plain HTML and CSS only, as the brief asks.
- The hero is an SVG so the page works offline and has no image files that could overflow.
- All widths are fluid and `box-sizing: border-box` is set globally, with `overflow-x: hidden` on `body` as a safety net.
- The studio, projects and contact details are fictional sample content.
- The enquiry form is front-end only: it shows a confirmation message and does not send data.

## Files
- `index.html`: page structure and content
- `style.css`: styles and responsive rules
