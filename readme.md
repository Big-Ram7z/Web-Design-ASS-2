# Football Agency Sierra Leone – HTML & CSS Prototype

This project is a simple multi-page website prototype for **Football Agency Sierra Leone**.  
It was created as an assignment for the HTML & CSS module at Limkokwing University.

The goal of the prototype is to turn hand-drawn wireframes into working web pages using only **HTML and CSS** (no JavaScript yet).

---

## 📄 Pages

The site includes the following static pages:

- `index.html` – **Home page**
  - Hero section with banner image and tagline  
  - Featured players section  
  - Upcoming matches list  
  - Email subscribe form  

- `players.html` – **Players page**
  - Search input and filter dropdown (non-functional for now)  
  - Grid of player cards with images and “View” buttons  

- `matches.html` – **Matches & Fixtures page**
  - Tabs placeholder for “Upcoming” and “Past”  
  - Grid of match cards with date, teams and time  
  - “Set Reminder” button with a clock icon  

- `about.html` – **About Us page**
  - Description of the agency, mission, vision and services  
  - Information about the team  
  - Large team/agency photo with caption  

- `contact.html` – **Contact page**
  - Contact information (address, phone, email)  
  - Contact form (name, phone, email, message – not yet functional)  
  - Map image showing location in Freetown (placeholder for future JS map)

All pages share the **same header and footer** for consistency.

---

## ✨ Main Features

- Sticky header with logo and navigation bar  
- Responsive layout using CSS grid and simple media query  
- Reusable cards for players and match fixtures  
- Styled buttons and forms
- Footer with:
  - Contact number  
  - Clickable social media icons (Facebook, Instagram, X/Twitter, YouTube)  
  - Email address  
  - Copyright notice  

Social icons open the official platforms in a **new tab** using `target="_blank"`.

---

## 🗂 Project Structure

```text
project-folder/
│
├── index.html        # Home
├── players.html      # Players listing
├── matches.html      # Matches & fixtures
├── about.html        # About the agency
├── contact.html      # Contact & map
│
├── style.css         # Global styles for all pages
│
└── images/           # All images used in the prototype
    ├── logo.png
    ├── hero.jpg
    ├── player1.png ... player10.png
    ├── agency.png
    ├── map.png
    ├── facebook.png
    ├── instagram.png
    ├── x.png
    └── youtube.png
