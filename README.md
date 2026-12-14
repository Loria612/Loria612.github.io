# Suyi Liu · Product and Interaction Design

[Visit the portfolio](https://loria612.github.io/) · [Browse all five projects](https://loria612.github.io/projects.html)

I’m Suyi, a product and interaction designer based in Montréal. My projects span games, AI tools and accessible transit. Each case study shows what I contributed and how I made design decisions. If you’re hiring a designer or looking for a creative partner, [get in touch](https://loria612.github.io/contact.html).

## Run locally

Download and extract the repository, then open [index.html](index.html) in a modern browser. Keep the `assets` folder and `style.css` beside the HTML files. The site uses plain HTML and CSS, so it runs without JavaScript, a package manager or a build step.

## Find your way around the source

| File | What it contains |
| --- | --- |
| [index.html](index.html) | Introduction, featured projects and links to the rest of the site |
| [about.html](about.html) | Experience, education, skills and a downloadable CV |
| [projects.html](projects.html) | The project gallery with filters for AI, Games and UI&UX |
| [summon-shapes.html](summon-shapes.html) | Summon Shapes, a game about when to move and when to stand still |
| [black-flag-resynced.html](black-flag-resynced.html) | Black Flag Resynced, the China publishing campaign and Bilibili World recap |
| [work-space.html](work-space.html) | Work Space, a game about working and living in a single room |
| [ai-product.html](ai-product.html) | Signal Atlas, a dashboard for tracing changes in social media activity to individual posts |
| [ux.html](ux.html) | Chrono Access, a transit prototype for planning accessible routes and reporting barriers |
| [contact.html](contact.html) | Email, social links and an interactive envelope |

The [assets](assets/) folder groups images, videos and documents by page and project. Each project’s `cover.webp` appears in the gallery, its case study and related project links. Shared artwork lives in `assets/shared/`. The two local fonts and their licences are in `assets/fonts/`.

## How the interactions work

All nine pages use [style.css](style.css). Its numbered sections connect the HTML components to the rules that control them.

- **Typography · Section 01.** Page titles, section headings, chapter headings and cards each use a shared size that scales with the screen. Text starts at 16px and respects larger browser settings.
- **Project filters · Section 08.** Selecting a category changes the checked radio button. CSS uses `:has()` and `:checked` to show matching projects with their descriptions.
- **Case studies · Sections 13 and 14.** Each project has a separate HTML file with a unique page title. The five case studies share a layout and use different accent colours.
- **Envelope and menu · Sections 07 and 12.** Native `<details>` and `<summary>` elements handle opening and closing with a tap, click or keyboard.
- **Motion · Sections 02 and 20.** On desktop, cards animate on hover or keyboard focus. Phones and devices set to reduce motion use still artwork, including a transparent SVG envelope. The event recap loads when the reader presses play.
- **Event video · Section 17.** On desktop the recap starts muted. Use the speaker control to hear the original song. English captions are included in the HTML so they also work when the page is opened offline.
