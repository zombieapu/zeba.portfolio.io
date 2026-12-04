# Labiba Bushra Zeba · Business Analyst Portfolio

A single-page portfolio website for **Labiba Bushra Zeba**, a BBA (Business Analytics) student at United International University, Dhaka. It presents her analytics projects, skills, experience and achievements in a light, technical design.

📧 **Email:** labibabushra18@gmail.com
🔗 **LinkedIn:** [linkedin.com/in/labiba-bushra-zeba-63b9a0389](https://www.linkedin.com/in/labiba-bushra-zeba-63b9a0389/)

---

## Featured projects

| # | Project | Area | Highlights |
|---|---------|------|------------|
| 01 | **Decoupling Blue Growth from Carbon** (Capstone, BSA 4401) | Sustainability research | Panel of 30 economies, 2000–2022 (690 observations). Bayesian hierarchical models in PyMC. A higher renewable energy share raises aquaculture carbon efficiency by about 1.5%. Supervised by Dr. Md. Qamruzzaman. *Paper in preparation, not yet published.* |
| 02 | **Target Corp (TGT) Market Risk Audit** (Team Hemisphere) | Financial risk analytics | 72 ARIMA models compared by AIC, then a GARCH(1,1) model with Student-t errors. Forecasts daily volatility rising from 1.74% to 1.95% over 5 days, with hedging recommendations. |
| 03 | **Taxparency** (Team Chainers, Blockchain Olympiad Bangladesh 2025 Finalist) | Blockchain / GovTech | Hybrid blockchain platform for tax transparency and public procurement. 5 Solidity smart contracts, Laravel backend, 4 user roles. [Project document](https://docs.google.com/document/d/1J12cAMv61Ss7FO9gwknDIPR5n_emB0E89hf_7hTpuTA/edit?usp=sharing) |

## Page sections

1. **Hero:** name, photo, typing role animation and key numbers
2. **About:** profile summary and a code-style profile card
3. **Projects:** three tabs with question, approach, findings, tools used and charts
4. **Skills:** tools, methods, libraries and professional skills
5. **Experience & Education:** timeline of work, volunteering and academics
6. **Achievements:** awards from 2013 to 2025
7. **Languages, interests and target roles**
8. **Contact:** email and LinkedIn

## Built with

- HTML5, CSS3 and plain JavaScript, with no frameworks or build step
- Google Fonts: *Plus Jakarta Sans* and *JetBrains Mono*
- Inline SVG charts
- Images embedded inside the file, so the whole site is **one file**

**Features:** responsive layout for phone, tablet and desktop, scroll animations, a tabbed project viewer, a mobile menu and reduced-motion support.

## How to open it

Double-click `index.html` (or `Labiba_Bushra_Zeba_BA_Portfolio.html`) to open it in any browser. The fonts need an internet connection. Everything else works offline.

## How to publish it online (free)

### Option A: GitHub Pages
1. Create a new public repository on GitHub, for example `portfolio`.
2. Rename the portfolio file to **`index.html`**.
3. Upload `index.html` and this `README.md` to the repository.
4. Go to **Settings → Pages**, set *Source* to `main` branch and `/ (root)`, then click **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/portfolio/`.

### Option B: Netlify Drop
1. Put `index.html` in a folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the folder onto the page.
3. You get a live link right away. You can rename it in the site settings.

## How to edit it

Open the HTML file in any text editor, such as VS Code or Notepad.

| To change | Search the file for |
|-----------|---------------------|
| Email address | `labibabushra18@gmail.com` (appears in several places) |
| LinkedIn link | `linkedin.com/in/labiba-bushra-zeba` |
| Typing roles in the hero | `var roles=` |
| Theme colours | `:root{` at the top of the `<style>` block |
| Project text | `<!-- P1 capstone -->`, `<!-- P2 finance -->` and `<!-- P3 blockchain -->` |

**To change the photo:** the image is stored as text inside `src="data:image/jpeg;base64,..."`. The simplest way to replace it is to put a photo named `photo.jpg` next to `index.html` and change that `src` to `src="photo.jpg"`.

## Privacy

The page intentionally leaves out the phone number, home address and referees' personal contact details. It shows "references available on request" instead.

## Credits

- Background image: Paweł Czerwiński on [Unsplash](https://unsplash.com/), free to use under the Unsplash License
- Design and content © 2026 Labiba Bushra Zeba
