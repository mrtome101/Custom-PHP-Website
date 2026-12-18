<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:911AEE,100:1a0a2e&height=220&section=header&text=TOME%20SITE&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Customizable%20Minecraft%20Server%20Website%20%2B%20Admin%20Panel&descAlignY=60&descSize=18" alt="Tome Site banner" width="100%"/>

<a href="https://github.com/YOUR-USERNAME/YOUR-REPO">
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=22&duration=3000&pause=800&color=B66DFF&center=true&vCenter=true&width=640&lines=Plug+%26+play+server+website;Full+admin+panel+%E2%80%94+no+coding+needed;Built-in+security%3A+2FA%2C+bot+check%2C+lockouts;Made+for+Pterodactyl+(Nginx+%2B+PHP)" alt="Typing animation"/>
</a>

<br/>

![PHP](https://img.shields.io/badge/PHP-8.4%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.6-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Pterodactyl](https://img.shields.io/badge/Pterodactyl-Ready-0E4C92?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-2FA%20%2B%20Bot%20Check-2ea44f?style=for-the-badge&logo=letsencrypt&logoColor=white)
![No Database](https://img.shields.io/badge/Database-Not%20Needed-ff9800?style=for-the-badge)

**[Live Demo](https://your-site.com)** &nbsp;•&nbsp; **[Report Bug](https://github.com/YOUR-USERNAME/YOUR-REPO/issues)** &nbsp;•&nbsp; **[Request Feature](https://github.com/YOUR-USERNAME/YOUR-REPO/issues)**

</div>

---

## ✨ What is this?

**Tome Site** is a sleek, dark-themed website for your Minecraft server. Upload it, restart, and you're live. Everything (colors, text, rules, staff, vote links, animations) is editable from a clean **admin panel**, so you never have to touch the code.

> 🧱 No database. No composer. No headaches. Just PHP and flat files.

<div align="center">

<!-- Replace with your own screenshots -->
<img src="uploads/hero-bg.jpg" alt="Preview" width="85%"/>

</div>

---

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top">

### 🎨 Look & Feel
- Dark theme with custom **primary color**
- Animated **particles**, moving lines & rising dots
- Button effects & page animations
- Custom logo, favicon & banners
- Fully **responsive** (phone, tablet, PC)

</td>
<td width="50%" valign="top">

### 📄 Pages
- 🏠 **Home** with server IP & news
- 🗳️ **Vote** page with vote buttons
- 📜 **Rules** with editable sections
- 👥 **Staff** team showcase
- 📢 **Announcement bar**
- 🚧 **Maintenance mode**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛠️ Admin Panel
- Live **website preview**
- Site customizer (theme, layout, text)
- Show / hide any part of the site
- One-click **reset website**
- Admin theme & effects
- Built-in **Helpline** → bug reports go to Discord

</td>
<td width="50%" valign="top">

### 🔐 Security
- **2-step login** (authenticator app + backup codes)
- Self-hosted **bot check** (One tap / Slide / Pick the block)
- Brute-force **lockout** + login history
- **Secret admin URL** & IP allow-list / block list
- Hashed passwords, sign-out-everywhere
- **Discord alerts** for security events
- Security score with one-tap **Fix** buttons

</td>
</tr>
</table>

---

## 📦 Installation (Pterodactyl)

> Made for the **"Nginx + PHP"** egg.

```text
1. Panel → Files → open your webroot (usually "webroot" or "www") and delete old files
2. Upload the zip and click "Unarchive"
   (index.php and the admin folder must sit side by side)
3. Restart the server
4. Site   →  http://YOUR-IP:PORT/
   Admin  →  http://YOUR-IP:PORT/admin/
```

If saving fails, make the `data/` and `uploads/` folders writable (`755` or `775`).

---

## 🔑 First Login

| | |
|---|---|
| **Username** | `admin` |
| **Password** | `admin` |

> ⚠️ **Change this immediately:** Admin panel → **Security → Login**.
> Your new login is stored hashed and survives updates.

<details>
<summary><b>🆘 Forgot your password?</b></summary>

1. Open `admin/password.php` in the File Manager
2. Type a new user + password and sign in
3. Last resort: delete `data/security.php` (login, secret URL and 2-step go back to defaults)

</details>

---

## 🛡️ Security Tab

| Tab | What it does |
|---|---|
| **Overview** | Security score, Fix buttons, protection level (Normal / Strong / Maximum) |
| **Login** | Change user/password, password generator, 2-step login with QR, backup codes |
| **Access** | Secret admin address, IP allow-list, block list, Cloudflare/proxy switch |
| **Activity** | Signed-in devices, Discord alerts, login history, block an IP in one tap |

| Level | Tries | Lock time | Auto sign-out |
|---|---|---|---|
| 🟢 Normal | 8 | 5 min | 4 hours |
| 🟡 Strong | 5 | 15 min | 2 hours |
| 🔴 Maximum | 3 | 1 hour | 30 min |

---

## 📁 Project Structure

```text
www/
├── index.php          # Home page
├── vote.php           # Vote page
├── rules.php          # Rules page
├── staff.php          # Staff page
├── admin/             # Admin panel (security, bot check, theme, effects)
├── inc/               # Core: config, security, layouts, content
├── custom/templates/  # Cobalt template (CSS, JS, particles)
├── core/assets/       # jQuery, FontAwesome, Prism
├── uploads/           # Images, banners, favicons
└── data/              # Settings & security data (kept private)
```

---

## 🔄 Updating

Upload and **Unarchive** over the old files. Your settings (`data/settings.json`) and uploaded images (`uploads/custom`) are not in the zip, so they stay safe.

> `admin/password.php` **is** in the zip, so back up your edited copy first.

---

## 🧰 Built With

![PHP](https://img.shields.io/badge/-PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/-Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![FontAwesome](https://img.shields.io/badge/-FontAwesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white)
![Discord](https://img.shields.io/badge/-Discord%20Webhooks-5865F2?style=flat-square&logo=discord&logoColor=white)

---

## 🤝 Contributing

Ideas and pull requests are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feature/cool-thing`
3. Commit: `git commit -m "Add cool thing"`
4. Push and open a Pull Request

---

## 📜 License

Add your license here (e.g. [MIT](LICENSE)).

---

<div align="center">

**Made with 💜 by [MrTome](https://github.com/YOUR-USERNAME)**

⭐ **Star this repo if you like it!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0a2e,100:911AEE&height=120&section=footer" width="100%" alt="footer"/>

</div>
