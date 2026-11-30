<div align="center">

  <h1>⚡ WEBCODE — Minecraft Server Website & Live Admin Customizer</h1>
  <p>
    A sleek, lightweight, database-free PHP web template and real-time visual customizer built specifically for Minecraft servers.
  </p>

  <p>
    <img src="https://img.shields.io/badge/PHP-8.1%2B-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP 8.1+" />
    <img src="https://img.shields.io/badge/Database-None%20(JSON)-10B981?style=for-the-badge&logo=json&logoColor=white" alt="JSON Storage" />
    <img src="https://img.shields.io/badge/Pterodactyl-Ready-00B4D8?style=for-the-badge" alt="Pterodactyl Ready" />
    <img src="https://img.shields.io/badge/Mobile%20%26%20PC-Preview-A3E635?style=for-the-badge" alt="Responsive Preview" />
  </p>

  <img src="docs/screenshots/theme-desktop.png" alt="WEBCODE Admin Customizer" width="90%" />

</div>

---

## ✨ Features

* **🎨 Live Visual Customizer (`/admin/`):** Change primary colors, background tones, fonts, and logo sizes with an instant side-by-side live preview before saving.
* **📱🖥️ Mobile & PC View Switcher:** Built-in responsive preview toggle inside the Admin Panel so you can inspect both mobile and 1280px desktop layouts in real time.
* **🚀 Zero Database Required:** All configurations, texts, rules, and staff profiles are stored cleanly in `data/settings.json` — no MySQL setup needed.
* **👥 Interactive Staff Roster & Profile GUI:** Manage staff ranks, custom 3D Minecraft skins, profile banners, Discord handles, and bios directly from the panel.
* **📜 Dynamic Rules & Vote Pages:** Add unlimited rule sections with custom icons and color highlights (`[[text]]` & `**bold**`), plus customizable vote links.
* **🌐 Live Server & Discord Status:** Real-time player count and Discord online member counter with automatic proxy fallbacks.
* **✨ Interactive Particle Backgrounds & Effects:** Customizable `tsParticles` background network, announcement banner bar, and one-click maintenance mode.

---

## 📸 Screenshots

### 🔐 Admin Login
<div align="center">
  <img src="docs/screenshots/login.png" alt="Admin Login" width="85%" />
</div>

### 🎨 Theme Customizer (Desktop View)
<div align="center">
  <img src="docs/screenshots/theme-desktop.png" alt="Theme Customizer Desktop" width="85%" />
</div>

### 📱 One-Click Website Preview (Mobile View)
Tap Preview 1 or Preview 2 and the whole website changes at once — name, logo, colors, banner and particles.

<div align="center">
  <img src="docs/screenshots/theme-preview.png" alt="Preview 1 - BrutMC" width="48%" />
  <img src="docs/screenshots/theme-preview-2.png" alt="Preview 2 - FumbleMC" width="48%" />
</div>

### 🧩 Website Layouts
Default, Blocks, Glass and Neon Arena — 4 ready-made layouts.

<div align="center">
  <img src="docs/screenshots/layout.png" alt="Layouts" width="85%" />
</div>

### 🖼️ Images & Branding
Logo, tab icon, header background, share image and banners — upload anything, or use "Restore original" to go back.

<div align="center">
  <img src="docs/screenshots/images.png" alt="Images" width="85%" />
</div>

### 👥 Staff & Vote
<div align="center">
  <img src="docs/screenshots/staff.png" alt="Staff and Vote" width="85%" />
</div>

### 🌙 Admin Panel Theme
19 admin themes, including a Light mode.

<div align="center">
  <img src="docs/screenshots/admin-theme.png" alt="Admin Theme" width="85%" />
</div>

### 🔑 Admin Password
<div align="center">
  <img src="docs/screenshots/admin-password.png" alt="Admin Password" width="85%" />
</div>

---

## 📂 Project Structure

```text
www/
├── admin/              # Admin dashboard, live preview, themes & auth config
├── core/               # Vendor libraries (FontAwesome, jQuery, Prism)
├── custom/templates/   # Cobalt-inspired dark UI stylesheets & particle scripts
├── data/               # JSON configuration files (defaults.json & settings.json)
├── inc/                # Core PHP helpers, content renderers & editable fields
├── rules/              # Clean URL routing for /rules/
├── staff/              # Clean URL routing for /staff/
├── vote/               # Clean URL routing for /vote/
├── uploads/            # Logos, banners, favicons & custom admin uploads
└── index.php           # Main landing & news page
```
