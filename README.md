# Food-order-web 🍽️

**FIVE STAR** — a simple, static food-ordering landing page showcasing a restaurant's menu with a "Contact Us" section.

🔗 **Live demo:** [food-order-web-kappa.vercel.app](https://food-order-web-kappa.vercel.app)

## ✨ Features

- **Navigation bar** with the brand name and Home / Order / Contact links
- **Menu section** displaying featured dishes, each with an image, name, and an "Order Now" button:
  - Tangy Spicy Pasta
  - Parotta Kurma
  - Mysore Masala Dosa
  - Sweets
- **Contact section** with a simple name/email form
- Clean, minimal styling with a centered layout

## 🛠️ Tech Stack

- **HTML5** — page structure and content
- **CSS3** (`style.css`) — styling and layout
- No frameworks, build tools, or JavaScript — a purely static site

## 📂 Project Structure

```
Food-order-web/
├── index.html        # Main page markup
├── style.css          # Styling
├── logo.png           # Site favicon/logo
├── pasta.jpg           # Dish image – Tangy Spicy Pasta
├── parotta.jpg         # Dish image – Parotta Kurma
├── Masala-Dosa.jpg     # Dish image – Mysore Masala Dosa
└── sweets.jpg          # Dish image – Sweets
```

## 🚀 Getting Started

No build step is required — it's a static site.

1. Clone the repository:
   ```bash
   git clone https://github.com/hemarukesh/Food-order-web.git
   cd Food-order-web
   ```
2. Open `index.html` directly in your browser to preview it locally.

## ☁️ Deployment

This project is deployed on **[Vercel](https://vercel.com)** at [food-order-web-kappa.vercel.app](https://food-order-web-kappa.vercel.app).

To deploy your own copy:
1. Import the GitHub repo into Vercel.
2. Since it's a static site with no framework, Vercel auto-detects it — no build command or output directory configuration is needed.
3. Deploy, and Vercel will serve `index.html` at the root.

## 📝 Notes

- The "Order Now" buttons and contact form are currently static/non-functional placeholders — wire them up to a backend, cart logic, or a form service (e.g. Formspree, EmailJS) to make them work.
- Menu items and images are placeholder content — swap in your own dishes, photos, and branding as needed.

## 📄 License

No license specified yet. Add a `LICENSE` file if you'd like to open-source this project under a specific license.
