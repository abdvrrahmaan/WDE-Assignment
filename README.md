# Responsive E-Commerce Frontend

A single-page static e-commerce frontend prototype built with **HTML5**, **CSS3**, and **vanilla JavaScript**. Created as part of a Web Development Engineering assignment (`WDE3.html`) in [WDE-Assignment](https://github.com/abdvrrahmaan/WDE-Assignment), it showcases semantic section layout, smooth anchor navigation, and client-side form validation with zero external dependencies.

## Features

- **Navigation & Layout:** Top navigation bar linking to `#home`, `#products`, `#about`, and `#contact`, paired with card-style content blocks.
- **Storefront Sections:** Product Items, User Registration, Login, My Orders, Wishlist, Comments & Reviews, Customer Care, Report a Problem, About Us, and Contact Us.
- **Client-Side Form Validation:**
  - **Registration:** Validates required fields (`name`, `email`, `password`), enforces a minimum password length of 6 characters, and displays inline status feedback.
  - **Login:** Prevents default submission reload (`e.preventDefault()`), trims email input, checks required fields, and renders inline confirmation or error messages.

## Tech Stack

- **HTML5** — Semantic structure and form controls
- **CSS3** — Inline styling and card layout
- **JavaScript (ES6 / DOM API)** — Client-side validation and inline feedback

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/abdvrrahmaan/WDE-Assignment.git](https://github.com/abdvrrahmaan/WDE-Assignment.git)
