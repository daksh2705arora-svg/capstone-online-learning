# Learnify — Online Learning Platform

## Project theme
Online Learning Platform (Capstone Project — Web Dev I Lab Assignment 5).

## Description
Learnify is a responsive static website for an online learning service. It uses semantic HTML5 and CSS3 to present courses, categories, instructors, testimonials, pricing plans and a contact form.

## Sections implemented
- Header with brand, internal navigation and a skip-to-content link
- Hero banner with calls to action and learner highlights
- Course categories and featured course cards
- Three-step “How it works” section
- Instructor profiles and learner testimonial
- Starter, Plus and Pro pricing cards
- Contact form with labels and required fields
- Footer with navigation and contact links

## Technologies and layout
- HTML5 semantic elements: `header`, `nav`, `main`, `section`, `article`, `aside`-style content grouping, `form` and `footer`
- CSS3 Flexbox for navigation, alignment and footer layout
- CSS Grid for category, course, instructor and pricing cards
- CSS custom properties declared in `:root`
- Hover transitions, focus styles and a keyframe hero text animation
- Local SVG illustrations in the `images/` folder

## Responsive breakpoints
- Desktop: default layout (above 1024px)
- Tablet: `@media (max-width: 1024px)` and `@media (max-width: 768px)`
- Mobile: `@media (max-width: 520px)`

At tablet and mobile sizes, multi-column sections reduce their columns, the navigation wraps, and content stacks for easier reading.

## How to run locally
1. Download or clone this repository.
2. Keep `index.html`, `style.css` and the `images/` folder together.
3. Open `index.html` in any modern web browser.

No installation or build step is required. The contact form is a front-end demonstration and opens the visitor's default email application.

## GitHub Pages (optional)
In the repository, open **Settings → Pages**. Select the `main` branch and `/ (root)` folder, then save. GitHub will provide the published website URL after deployment.
