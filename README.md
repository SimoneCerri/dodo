# DODO

Landing page for DODO, an Italian door-to-door consulting service for home buying and interior design. Built for a real client, together with a project lead and a designer.

**[Open the live site](https://animated-toffee-20b9db.netlify.app/)** (in Italian)

![Scrolling through the DODO landing page](docs/preview.webp)

## What it does

- One page with five sections: call to action, services, about us, mission and contacts.
- Team carousel written from scratch: the current person in the centre, the previous and next ones at the sides.
- DODO, the mascot, runs in when the page loads.
- Cookie banner that remembers the visitor's choice in `localStorage`.
- Page title, description and Open Graph tags set with `@vueuse/head`.

## Performance

- The hero image comes in five WebP sizes through `srcset`, so smaller screens download a smaller file. It loads first, with `fetchpriority="high"`; images further down are lazy-loaded.
- The production build is minified with Terser, removes `console` calls, splits the libraries into their own file and creates gzip copies.

## Stack

Vue 3, Vite 6, Bootstrap 5, Font Awesome, CSS. Hosted on Netlify.

## Run it locally

You need Node.js 18, 20 or 22+.

```bash
git clone https://github.com/SimoneCerri/dodo.git
cd dodo
npm ci
npm run dev
```

`npm run build` creates the production files in `dist/`.

## Where things are

| Path | Content |
| --- | --- |
| `src/components/Main.vue` | The five sections and the carousel |
| `src/components/Menu.vue` | Navigation, with the mobile menu |
| `src/components/Cookies.vue` | Cookie banner |
| `public/` | Images, fonts and the main stylesheet |
| `vite.config.js` | Build settings |

## Design

| Colour | Hex |
| --- | --- |
| Primary | `#E4A068` |
| Secondary | `#F9EBD2` |
| Tertiary | `#F5BF40` |
| Soft | `#BBD9D4` |
| Strong | `#4A2811` |
| Warning | `#D31C19` |

Fonts: Rock Salt and Nunito.

## Team

- Project direction: [Wolly](https://www.instagram.com/wolly_makeup.art.magic)
- Design: [PeachDesign](https://behance.net/peach_design)
- Development: [Simone Cerri](https://github.com/SimoneCerri)

## Still to do

- Write the privacy and cookie policy pages; the footer links are empty for now.
- Split `Main.vue` into one component per section.

---

Built by [Simone Cerri](https://github.com/SimoneCerri), full stack developer. See this project on [my portfolio](https://personal-portfolio-nine-phi-49.vercel.app/projects/dodo).
