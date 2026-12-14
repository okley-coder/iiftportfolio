# IIFT Subhash Nagar — Sketchbook Portfolio

A single-page, vertically scrolling sketchbook. No framework, no build step.

## Folder structure

```
iift-portfolio/
├── index.html
├── vercel.json
├── README.md
└── images/
    ├── director.jpg
    ├── hero.jpg
    ├── about-1.jpg  about-2.jpg  about-3.jpg
    ├── illustration-1.jpg ... illustration-6.jpg
    ├── construction-1.jpg ... construction-6.jpg
    ├── collection-1.jpg ... collection-6.jpg
    ├── shoot-1.jpg ... shoot-6.jpg
    ├── interior-1.jpg ... interior-6.jpg
    ├── campus-1.jpg ... campus-6.jpg
    └── event-1.jpg ... event-6.jpg
```

Missing images show a sketch placeholder, so you can add them gradually.
To show fewer photos, delete lines from the `GALLERIES` list in `index.html`.

## Step 1 — Fill in the real details

Open `index.html`, find `const CONFIG = {` near the top of the script and replace:
address, landmark, phone, email, timings, Instagram/Facebook/YouTube links, mapQuery.
Then check `STATS`, `COURSES`, `FACILITIES` and `ADMISSION` match what the Subhash Nagar centre really offers.

## Step 2 — Add images

1. Download free photos (Pixabay, Pexels, Unsplash) or, better, take real photos of student work.
2. Rename each to match the file names above, drop them into the `images/` folder.
3. Keep each file under ~300 KB (compress at squoosh.app or tinypng.com) so the page loads fast on phones.

## Step 3 — Preview in VS Code

Install the "Live Server" extension, right-click `index.html` → "Open with Live Server".

## Step 4 — Deploy on Vercel from VS Code

Open the terminal in VS Code (Ctrl + `) inside the project folder:

```
npm install -g vercel
vercel login
vercel
```

Answer the prompts: set up and deploy? **Y** → link to existing project? **N** →
project name: **iift-subhash-nagar** → code directory: **./** → keep default settings (no build command).

Then publish to the live URL:

```
vercel --prod
```

To update later: change the files, run `vercel --prod` again.

### Alternative: GitHub + Vercel dashboard
Push the folder to a GitHub repo → vercel.com → Add New Project → import the repo →
Framework Preset "Other" → Deploy. Every push then redeploys automatically.
