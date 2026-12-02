# Anshika Sharma | Portfolio

A single-page personal portfolio for a GenAI developer. It is one self-contained HTML file with no build step and no framework.

## Preview

> Add a screenshot here: save it as `preview.png` in the repo and uncomment the line below.

<!-- ![Portfolio preview](preview.png) -->

## Features

- **Dark purple theme** with a pixel-art cat in the About section
- **Sections:** Home, About, Skills, Experience, Projects, Contact
- **Hero entrance sequence** that plays once on load
- **Animated cat** that blinks at random and hops on hover or tap
- **Scroll-drawn timeline** where the line grows and each dot lights up as you reach it
- **Active nav tracking** with a sliding underline
- **Expandable project cards** with smooth open and close
- **Contact form** that opens the visitor's email app with the message filled in
- **Responsive** layout from phone to desktop
- **Accessible:** visible keyboard focus, labelled form fields, and all animation turns off when the visitor has "reduce motion" enabled

## Tech

| Part | Choice |
|---|---|
| Markup, styling, logic | HTML, CSS and vanilla JavaScript in one file |
| Fonts | Sora and Inter via Google Fonts |
| Art | Pixel cat drawn in SVG by a small script, project banners made with CSS gradients |
| Dependencies | None |

## Project structure

```text
.
├── index.html     # the whole site (rename from anshika-portfolio.html)
├── preview.png    # optional screenshot for this README
└── README.md
```

## Run locally

No install needed.

```bash
git clone https://github.com/anshika27092003/<repo-name>.git
cd <repo-name>
open index.html        # macOS
xdg-open index.html    # Linux
```

You can also double-click `index.html` to open it in your browser. An internet connection is needed once for the Google Fonts.

## Customise

All content lives in `index.html`.

| To change | Look for |
|---|---|
| Name, tagline, intro | the `<header class="hero">` block |
| About text | the `<section id="about">` block |
| Skills | the three `.card` blocks under "Skills and technologies" |
| Jobs | the `.job` cards inside `<div class="tl">` |
| Projects | the `<article class="card proj">` blocks. Edit the title, text, tags, and the gradient on `.art` |
| Email and social links | the `#contact` section and the `mailto:` address in the script at the bottom |
| Colours | the CSS variables at the top of the `<style>` tag (`--accent`, `--bg`, `--surface`, and so on) |

To link a project to its repo, wrap the card title in an `<a href="...">` tag.

## Deploy with GitHub Pages

1. Rename the file to `index.html` and push it to a public repo.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. After a minute or two the site is live at `https://anshika27092003.github.io/<repo-name>/`.

Name the repo `anshika27092003.github.io` to get the shorter address `https://anshika27092003.github.io/`.

## Notes

- The contact form has no backend. It uses a `mailto:` link, so it depends on the visitor having an email app set up. For direct submissions, swap it for a form service such as Formspree.
- Check the project descriptions before publishing. Some of the work may be client work that you should keep generic.

## Contact

- LinkedIn: [anshika-sharma](https://www.linkedin.com/in/anshika-sharma-4247282b7)
- GitHub: [@anshika27092003](https://github.com/anshika27092003)
- Email: anshika.270903@gmail.com
