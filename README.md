# Deepak Chahar | Personal résumé

My résumé website for the CSS midterm. It includes my two BBA programmes, school education, skills, a QR menu project and activities.

## Open the site

Keep the six files together and open `index.html` in a browser. The fonts, portrait, downloadable CV and project sample work offline.

| File | Purpose |
| --- | --- |
| `index.html` | Page content, section links and inline icons |
| `style.css` | Typography, colours, layout, mobile rules and print styles |
| `profile.jpeg` | Portrait from my original résumé |
| `Deepak-Chahar.pdf` | One-page CV for the download button |
| `SaiSodaShop_Menu.pdf` | Sample of my work for a local shop |
| `README.md` | Project notes |

## CSS choices

- I used Georgia for the headings and a system sans-serif font for the text. CSS custom properties keep the colours consistent.
- Element selectors style headings and links. Classes such as `.wrap` and `.tags` control spacing and alignment. IDs such as `#about` and `#project` style individual sections.
- Flexbox aligns the navigation links. The sticky header stays visible while the page scrolls. Scroll padding leaves space above each section.
- CSS Grid places education beside skills and project work. Below 841 pixels the sections stack vertically.
- The `:focus-visible` selector highlights keyboard navigation. Print rules hide the navigation and fit the résumé onto A4 paper.

## Repository

[Source code on GitHub](https://github.com/chahardeepak987-create/deepakwebsite)

The site uses relative paths and can be served from the root of the main branch using GitHub Pages.
