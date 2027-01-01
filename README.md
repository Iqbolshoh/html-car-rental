# 🚗 DriveNow · Car Rental

A one-page **car rental landing site**. 🏁 DriveNow greets visitors with a full-screen photo slideshow, shows the popular cars with their daily price in söm (UZS), explains why to choose the company, lists its services and client reviews, and ends with a contact block and a footer.

Plain **HTML** styled with **Tailwind CSS** (CDN) and a few lines of vanilla JavaScript. No build step and nothing to install. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [💰 Prices](#-prices)
- [🧭 Page Sections](#-page-sections)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🎞 **Hero slideshow:** four car photos cross-fade every 5 seconds, with ❮ ❯ arrows and clickable dots (phones get the dots only, so the arrows never cover the text).
- 🚘 **Popular cars:** BMW 3 Series, Audi Q5 and Mercedes C-Class cards with seats, bags, transmission and the price per day in söm; cards lift on hover.
- 🔑 **Rent Now** jumps to the contact form and fills the message with the chosen car.
- 🛡 **Why choose us:** fully insured, no hidden fees, premium fleet.
- 🧰 **Services:** wide range, 24/7 support, easy booking, free delivery.
- 💬 **Client reviews** with star ratings and avatars.
- 📞 **Contact block** with a clickable phone and email, the Tashkent address and a message form.
- ✅ **Form checks:** name, email and message are validated in the browser, with a red error or a green thank-you message (demo only, nothing is sent).
- 📌 **Sticky blurred header** with smooth scrolling to each section.
- 📱 **Mobile menu:** a burger button opens the menu and closes it after a link is tapped.

## 📸 Screenshots

### 🏠 Hero slideshow

| First slide | After a click on the ❯ arrow |
| :---: | :---: |
| ![Hero, first slide](./screenshots/hero.webp) | ![Hero, second slide](./screenshots/hero-slide-2.webp) |

### 🚘 Popular cars

| Cards | Mouse over the first card |
| :---: | :---: |
| ![Popular cars](./screenshots/cars.webp) | ![Card hover](./screenshots/cars-hover.webp) |

### 🛡 About and services

![Why choose DriveNow](./screenshots/about.webp)

![Our services](./screenshots/services.webp)

### 💬 Reviews

![What clients say](./screenshots/testimonials.webp)

### 📞 Contact form

| Empty form | Sent empty: error | Filled in and sent: thank-you |
| :---: | :---: | :---: |
| ![Contact us](./screenshots/contact.webp) | ![Form error](./screenshots/contact-error.webp) | ![Form success](./screenshots/contact-success.webp) |

### 🦶 Footer

![Footer](./screenshots/footer.webp)

### 📱 Mobile (390 px)

| Hero | Menu open | Cars | Contact |
| :---: | :---: | :---: | :---: |
| ![Mobile hero](./screenshots/mobile-hero.webp) | ![Mobile menu](./screenshots/mobile-menu.webp) | ![Mobile cars](./screenshots/mobile-cars.webp) | ![Mobile contact](./screenshots/mobile-contact.webp) |

## 💰 Prices

Daily prices are shown in Uzbek söm (UZS). They were converted from the old dollar prices at 12 800 söm per dollar and rounded to the nearest 10 000:

| Car | Seats | Bags | Price per day |
| --- | :---: | :---: | ---: |
| 🚙 BMW 3 Series | 5 | 2 | 1 090 000 UZS |
| 🚙 Audi Q5 | 5 | 3 | 1 220 000 UZS |
| 🚙 Mercedes C-Class | 4 | 2 | 1 270 000 UZS |

## 🧭 Page Sections

| Anchor | Section |
| --- | --- |
| `#home` | 🎞 Hero slideshow with two call-to-action buttons |
| `#cars` | 🚘 Popular cars |
| `#about` | 🛡 Why choose DriveNow |
| `#services` | 🧰 Our services |
| – | 💬 What clients say |
| `#contact` | 📞 Contact details and message form |

## 🚀 Getting Started

```bash
git clone https://github.com/Iqbolshoh/html-car-rental.git
cd html-car-rental
python3 -m http.server 8000
```

Then open <http://localhost:8000>. You can also open `index.html` directly in a browser. 🌐 An internet connection is needed: Tailwind CSS, Remix Icon, the Inter font and all photos load from CDNs.

## 🗂 Structure

```text
html-car-rental/
├── index.html      # 🏠 The whole site: markup, Tailwind classes, custom CSS and JS
└── screenshots/    # 📸 Images used in this README
```

## 🛠 Tech Stack

- 🧱 **HTML5** for the single page
- 🎨 **Tailwind CSS** from the Play CDN plus a small `<style>` block
- ⚙️ **Vanilla JavaScript** for the slideshow, the mobile menu and the contact form checks
- 🔣 **Remix Icon** for the icons and the **Inter** font from Google Fonts
- 🖼 Photos from **Unsplash**, **Pexels** and **randomuser.me**

## 🤝 Contributing

Ideas and pull requests are welcome. 💡 Some directions:

- 📅 A real booking form with pick-up and return dates
- 🔎 A full fleet page with filters by class and price
- 🌐 A language switcher (Uzbek / Russian / English)
- 🏗 A Tailwind build instead of the Play CDN

Fork the repo, create a branch, commit your change and open a pull request.

## 📄 License

Released under the [MIT License](./LICENSE).

## 📬 Connect with Me

💬 I love meeting new people and talking about tech, business and creative ideas. You can reach me on any of these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
