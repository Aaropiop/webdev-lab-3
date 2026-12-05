# Lab 3 — Responsive Portfolio Website

This is a first-semester web development lab project by Aaryan Mahto. It is a personal portfolio built with HTML and CSS. The page includes a navigation bar, an introduction with a profile image, and sections for About Me, Skills, Projects, and Contact.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page content, navigation links, and contact form |
| `style.css` | Colors, spacing, layout, and responsive styles |
| `profile.png` | Profile illustration shown in the introduction |

## How to Open the Project

1. Keep `index.html`, `style.css`, and `profile.png` in the same folder.
2. Double-click `index.html` to open it in a browser.
3. Click the navigation links to jump to each section. Use **Back to Top** at the bottom to return to the header.

## HTML and CSS Concepts Used

- HTML sections, headings, links, an image, and form fields
- CSS Flexbox for the navigation bar and introduction
- CSS Grid for the skill boxes
- Hover styles for links, buttons, and project cards
- A simple color animation for the developer title
- A media query that adjusts the layout for smaller screens

## How to Check the Responsive Layout

Open your browser's developer tools and turn on the device toolbar. Set the viewport width to each value below and compare the result.

| Width to try | Expected layout |
| --- | --- |
| 1024 px | The profile image is to the right of the introduction. The skill boxes are in three columns. |
| 651 px | The wide layout still applies. |
| 650 px | The profile image moves below the introduction. The skill boxes stack in one column. |
| 375 px | The stacked layout fits a narrow phone screen. |

The CSS breakpoint is **650 px**. The mobile styles apply at **650 px and below**.

## Contact Form

The contact form is a practice layout. You can type in the fields, but the Send button does not send a message.
