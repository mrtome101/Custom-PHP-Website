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

</div>

---

## ✨ Features

* **🎨 Live Visual Customizer (`/admin/`):** Change primary colors, background tones, fonts, and logo sizes with an instant side-by-side live preview before saving[cite: 28, 49].
* **📱🖥️ Mobile & PC View Switcher:** Built-in responsive preview toggle inside the Admin Panel so you can inspect both mobile and 1280px desktop layouts in real time[cite: 49].
* **🚀 Zero Database Required:** All configurations, texts, rules, and staff profiles are stored cleanly in `data/settings.json`—no MySQL setup needed[cite: 22, 23].
* **👥 Interactive Staff Roster & Profile GUI:** Manage staff ranks, custom 3D Minecraft skins, profile banners, Discord handles, and bios directly from the panel[cite: 21, 28].
* **📜 Dynamic Rules & Vote Pages:** Add unlimited rule sections with custom icons and color highlights (`[[text]]` & `**bold**`), plus customizable vote links[cite: 20, 21, 28].
* **🌐 Live Server & Discord Status:** Real-time player count and Discord online member counter with automatic proxy fallbacks[cite: 8, 43].
* **✨ Interactive Particle Backgrounds & Effects:** Customizable `tsParticles` background network, announcement banner bar, and one-click maintenance mode[cite: 21, 28, 35].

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
<img src="https://cdn.discordapp.com/attachments/1347989528216080394/1576920069798105149/Screenshot_2026-11-30_15-37-53.png?ex=6b0eacc2&is=6b0d5b42&hm=77257f5b5c927f4428cb6c7ff18ec8824f832a015c8ff4ed5d2d2dcc2311b3ed&" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920384752717914/Screenshot_2026-11-30_15-38-29.png?ex=6b0ead0d&is=6b0d5b8d&hm=1302d9117a4c89988c45a2eed766a3f16a6117c64d6756e5fbfc989c6fe46ff2&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920385587519498/Screenshot_2026-11-30_15-38-43.png?ex=6b0ead0d&is=6b0d5b8d&hm=55edd9f019063174bca9b3deae49f3297558bac4cd56d7118119c95005045085&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920386082316289/Screenshot_2026-11-30_15-39-08.png?ex=6b0ead0d&is=6b0d5b8d&hm=a977618b256517465ececf2ec6a719c2ea58ca455f0d1d8c80e615b1e1b28701&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920386505937006/Screenshot_2026-11-30_15-39-22.png?ex=6b0ead0d&is=6b0d5b8d&hm=91c457ab98260d51450561e0648193a5d4d39af92f395e8e74b1b334ab9b38f2&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920387030089768/Screenshot_2026-11-30_15-39-40.png?ex=6b0ead0e&is=6b0d5b8e&hm=91fefa04fa696b29a8c006aadee69c9e0683110559b8de8738dd8347925156fd&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920387609043025/Screenshot_2026-11-30_15-41-28.png?ex=6b0ead0e&is=6b0d5b8e&hm=fd7e9144d92d58856cf6356a07cfc4822b15a84e0db0adfc24cf5bc2efcdbed3&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920388263346236/Screenshot_2026-11-30_15-41-45.png?ex=6b0ead0e&is=6b0d5b8e&hm=deb7a463e930979a74ff9af9f469395c67fce98fe84acacc85260794e309beb0&format=webp&quality=lossless" width="85%" />
<img src="https://media.discordapp.net/attachments/1572604059284676709/1576920388812931155/Screenshot_2026-11-30_15-43-22.png?ex=6b0ead0e&is=6b0d5b8e&hm=681891797a3725744517bbfd5170a108d3f54b07535ef269faec263fb5a84f4f&format=webp&quality=lossless" width="85%" />
