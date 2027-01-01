# OceanLife Institution website

A static one-page website for OceanLife Institution, a fictional marine biology and ocean conservation organization.

## What it does

- Responsive navigation bar that collapses into a menu on small screens, with links to each section of the page.
- Sections: Home, Featured Programs, Meet Our Marine Biologists, Latest News, About us, FAQ, Vision and Mission, Services and Contact.
- Contact form with required Name, Email and Message fields (checked by the browser; the form is not connected to a server).
- Floating chat button that opens a small chat window with a text field.
- Custom styling on top of Bootstrap: gradient background, hover underline on nav links, rounded cards and a fixed footer.

## Built with

- HTML and CSS
- Bootstrap 4.0.0 (CDN)
- jQuery 3.2.1 slim and Popper.js 1.12.9 (CDN, for Bootstrap's menu toggle)
- Vanilla JavaScript for the chat window
- Google Fonts: Luckiest Guy

## How to run it locally

The site is static. Open `main.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/main.html`. An internet connection is needed for Bootstrap, jQuery and the font, which load from CDNs.

## Project structure

```text
main.html          the website
style.css          custom styles
navigations/       copies of main.html named after each section
*.jpeg, *.gif      images used on the page
icon.ico           logo in the navigation bar
images.ico         chat button icon
LICENSE            MIT
```

## Group project

First front-end project by Group 1. Developed by Ferdinand John Dobli, Isiah Gilmore Veneracion and Daniel David Lupase.
