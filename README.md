# Synapse Digital Health - Careers Website (Part 1)

Static recruitment website for **Synapse Digital Health** (industry G01: Digital Health & Wellness Provider).
Built for COS10026 Web Technology Project, Applied Web Project - Part 1 (Study Period 3, 2026).

## Links
- Live site: https://106214603ysf.github.io/Synpase-Web-Technology-Project/
- GitHub repository: https://github.com/106214603ysf/Synpase-Web-Technology-Project
- Part 2 repository (PHP and MySQL version): https://github.com/106214603ysf/Synapse-Web-Technology-Part2
- Jira board: https://synapse2026.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog

## Pages
| File | Purpose | Built by |
| --- | --- | --- |
| `index.html` | Home page: company intro, job search box, vacancies table | Abrar Salahuddin |
| `jobs.html` | Short summary of each job at the top, then the full job descriptions (FE001, UX002, DA003) and inclusion statement | Youssof Hussein |
| `apply.html` | Job application form with HTML5 validation | Amani Aly |
| `about.html` | Group details, contributions, quotes, group photo, fun facts | Abdullah Maithalouni |
| `styles/style.css` | Shared external stylesheet, the same file as Part 2 (responsive, accessible) | Whole team |

## Technologies
HTML5 and CSS3, with no Bootstrap. The only script is the Tawk.to live chat widget, a third-party service; every page
works fully without it. Deployed with GitHub Pages. Project managed in Jira (Scrum).

## Project structure
```
index.html
jobs.html
apply.html
about.html
styles/
    style.css
    images/
        waves.svg        (CSS background graphic)
images/
    synapse-logo.png
    hero-photo.jpg
    group-photo.jpeg
README.md
```

## Improvements after Part 1 feedback
- **Innovation:** a live chat assistant (Tawk.to) on every page and a link to our Instagram account
  (@synapsedigitalhealth) in the footer of every page.
- **Jobs page:** a short description of each job at the top, with links to the full details. Each job now also
  shows its closing date (2 February 2027), and a third job was added (DA003 Health Data Analyst).
- **Apply page:** the email is checked with a regular expression (`pattern`), the job reference only accepts our real
  reference numbers (FE001, UX002, DA003) and suggests them as you type, and gender options are Male and Female.
- **CSS:** a background graphic (`styles/images/waves.svg`), and the stylesheet moved into a `styles/` folder.
- **Same design as Part 2:** both versions share one stylesheet, the logo links to the home page, the vacancies
  table groups jobs by work type with links and closing dates, and the About page shows each member's Project 1
  and Project 2 contributions. Only the PHP features (database, search, manager login) are left out of Part 1.
- **Live site:** fixed so it displays correctly on GitHub Pages (the logo file name now matches its link, and
  leftover Git merge text was removed from the home page).

## Application form checks (HTML5, no JavaScript)
- Job reference: required, must be FE001, UX002 or DA003
- First name: letters only, up to 20; last name: letters or spaces, up to 20
- Date of birth: dd/mm/yyyy
- Gender: Male or Female (required)
- Street and suburb: required, up to 40 characters; state: required (8 options); postcode: exactly 4 digits
- Email: required, checked with a regular expression; phone: 8 to 12 digits
- Skills: Accessibility is required because every role lists it as essential; other skills are optional

## Accessibility and inclusion
Semantic HTML, skip link, `aria-current` navigation, alt text on all images, labelled form fields, visible keyboard focus,
responsive layout, and an Acknowledgement of Country with an inclusion statement for Aboriginal and Torres Strait Islander peoples.

## Team (Synapse group)
Amani Aly (106212283), Abdullah Maithalouni (106194323), Youssof Hussein (106214603), Abrar Salahuddin (106716811)

## Credits and acknowledgements
- Hero photo: "Close up of a Doctor Writing" by Gustavo Fring on Pexels (free licence): https://www.pexels.com/photo/close-up-of-a-doctor-writing-6285374/
- Logo: created by Abrar Salahuddin using GIMP.
- Group photo: taken by the team.
- Background wave graphic (`styles/images/waves.svg`): designed by the Synapse group.
- Live chat: Tawk.to (https://www.tawk.to/).
- Font: Inter from Google Fonts.
- ChatGPT was used as a supporting tool for code review and styling. The student team reviewed and tested all work.
