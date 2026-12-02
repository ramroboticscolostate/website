# Ram Robotics website

The website for Ram Robotics, a student robotics club at Colorado State University.

The whole site is one page, `index.html`, plus its pictures. Every file sits in the same place, right next to `index.html`. There are no folders and nothing to install.

## Putting it online (GitHub Pages)

1. Open the repository on GitHub and choose **Add file**, then **Upload files**.
2. Drag in every file from this folder and commit. Files with the same name are replaced.
3. If the repository is named `ramroboticscolostate.github.io`, the site is at https://ramroboticscolostate.github.io after a minute or two.
4. With any other repository name, open Settings, then Pages, and set the source to the `main` branch. The site is then at `https://ramroboticscolostate.github.io/` followed by the repository name.

## Editing the site

Open `index.html` on GitHub and click the pencil icon. Each part you're likely to change is marked with a comment. Search for these:

| To change | Search for |
|---|---|
| The Teams invite link | `TEAMS_LINK` (near the bottom). Paste the link between the quotes. |
| Meeting days, times, rooms | `MEETING TIMES` |
| Officers | `OFFICERS` |
| Subteams and leads | `SUBTEAMS` |
| Robot photos | `ALPHA PHOTOS` |
| CAD images | `CAD IMAGES` |
| Lunabotics dates | `CHALLENGE TIMELINE` |
| Past projects | `PAST PROJECTS` |

### Meeting times

Each meeting is one `<li class="slot" ...>` block. If you change a time, change it in two places: the text people read, and the `data-day` / `data-start` / `data-end` values on the same block (24-hour time; day 0 is Sunday, 6 is Saturday). The site uses those values to put the "Next up" label on the right meeting. That label moves by itself: the page works it out from the clock every time someone opens it, so nobody has to update it.

### Adding a photo

1. Upload the picture next to `index.html` (not in a folder). Use a simple lowercase name with no spaces, like `alpha-test-day.jpg`, and keep it under about 500 KB.
2. Copy one of the `<li><figure>...</figure></li>` blocks in the gallery and change the file name (it appears twice), the caption and the `alt` description.

### Adding a past project

Copy one whole `<li class="row">...</li>` block inside the `PAST PROJECTS` list, paste it at the top of the list, and change the semester, title and description.

## What the picture files are

| File | Used for |
|---|---|
| `logo.png`, `favicon.png` | Club logo and browser tab icon |
| `rail.jpg`, `banner.jpg` | The green and gold strip from the college flyer template (side strip on computers, top strip on phones) |
| `csu-engineering.png` | College logo, shown at the bottom on phones |
| `qr-instagram.png` | QR code that opens the club Instagram |
| `alpha-*.jpg` | Photos of Alpha |
| `subteam-*.jpg` | Square photo for each subteam |
| `cad-*.png` | CAD screenshots |

## Tabs

The tabs are sections of the same page. Each has its own address you can share by adding `#home`, `#team`, `#lunabotics`, `#past-projects` or `#sponsor` to the end of the site address.

## Contact

ramrobotics.colostate@gmail.com
