# Software Engineering Department Website (Redesign)

A redesign of the Software Engineering department website at Samsun University, made as a course project.
I designed the pages first, then built them as one HTML file with plain CSS and JavaScript. The menu switches between pages without reloading.

> This is a student project. It is not the official department website.

![Home page](screenshots/home.png)

## What it does

- **Top bar and menus:** links to the university systems (EBYS, OBS, UZEM, e-mail) and drop-down menus for *About*, *Staff* and *Education*.
- **Quick links:** one row of icons for the most used services: virtual tour, student portal, library and more.
- **Announcements and news:** two side-by-side lists with dates, so students can see what's new at a glance.
- **Events strip:** cards for internships, graduation projects and competitions.
- **Inner pages:** About, Vision and mission, Goals, Management, Divisions, Announcements, News and Events, with a sidebar of the latest announcements and news.
- **Footer:** contact details, partner logos and social links.

## Design

Before coding I designed 11 pages. They are in the [`design/`](design) folder:

| Page | File |
| --- | --- |
| Home | [`01-home.png`](design/01-home.png) |
| About | [`02-about.png`](design/02-about.png) |
| Vision and mission | [`03-vision-mission.png`](design/03-vision-mission.png) |
| Goals | [`04-goals.png`](design/04-goals.png) |
| Management | [`05-management.png`](design/05-management.png) |
| Divisions | [`06-divisions.png`](design/06-divisions.png) |
| Announcements | [`07-announcements.png`](design/07-announcements.png) |
| News | [`08-news.png`](design/08-news.png) |
| Events | [`09-events.png`](design/09-events.png) |
| Virtual tour | [`10-virtual-tour.png`](design/10-virtual-tour.png) |
| Student portal | [`11-student-portal.png`](design/11-student-portal.png) |

## How to run

No build step is needed.

1. Clone the repo:
   ```bash
   git clone https://github.com/tuana0410/department-website.git
   ```
2. Open `index.html` in your browser.

Icons come from Font Awesome (CDN) and some cards use placeholder images from placehold.co, so an internet connection is needed for those parts.

## Built with

HTML5 · CSS3 (Flexbox, Grid, CSS variables) · JavaScript · Font Awesome

## Project structure

```
department-website/
├── index.html          # all pages in one file (HTML + CSS + JS)
├── assets/images/      # banner, logo, news and staff images
├── design/             # page designs made before coding
└── screenshots/        # images used in this README
```

## License

[MIT](LICENSE)
