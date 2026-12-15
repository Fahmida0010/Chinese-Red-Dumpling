# RED DUMPLING — L'Art du Ravioli & Wonton Chinois

**Live Demo:** [https://chinese-red-dumpling-0010.web.app](https://chinese-red-dumpling-0010.web.app)  
**Repository:** [https://github.com/Fahmida0010/Chinese-Red-Dumpling](https://github.com/Fahmida0010/Chinese-Red-Dumpling)

> **Language / Langue:** **English** | [Français (Website Language)](#français--langue-du-site)

---

## English

**RED DUMPLING** is a restaurant landing page and web showcase inspired by handmade Chinese dumplings, ravioli, wontons, and the street ambiance of Chengdu set in Saint-Germain-des-Prés, Paris (`50 Rue Dauphine, 75006 Paris`).

### Key Highlights
* **Brand & Atmosphere:** Showcases handcrafted Chinese dumplings and wontons inspired by regional Chinese recipes and Chengdu alleyways.
* **Navigation & Sections:** Includes sections for Home (`Accueil`), Story (`Notre Histoire`), Menu (`La Carte`), Craftsmanship (`Savoir-Faire`), Gallery (`Galerie`), Location (`Nous Trouver`), Contact, and Menu CTA (`Voir la Carte`).
* **Structured Data & SEO:** Includes `<meta>` tags, Open Graph tags, canonical link, and Schema.org `Restaurant` JSON-LD metadata.
* **Deployed on Firebase Hosting:** Served as a static web application from the `public/` directory.

### Project Structure
* `public/index.html` — Main HTML document containing layout, styling, structured data, and content.
* `firebase.json` — Firebase Hosting configuration (`public` directory).
* `.firebaserc` — Linked Firebase project alias configuration (`chinese-red-dumpling-0010`).

### Local Preview & Deployment
1. Open `public/index.html` in your browser or run a local static server from the project root.
2. To deploy updates to Firebase Hosting:
   ```bash
   firebase deploy --only hosting
