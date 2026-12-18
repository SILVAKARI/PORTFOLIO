# TAMI portfolio

A static portfolio site: one `index.html` (HTML, CSS and JavaScript in one file) plus an `assets` folder of images and the résumé PDF. No build step and nothing to install.

## Open it in VS Code
1. VS Code > File > Open Folder > choose this folder.
2. Install the **Live Server** extension, right-click `index.html` > Open with Live Server.
   (Or just double-click `index.html` to open it in a browser.)

## Edit your details
Open `index.html` and search for `EDIT HERE`. The block under it holds:
- `SITE`: name, role words, email, social links, form endpoint, about text, experience
- `PROJECTS`: your project cards
- `COLLAGE`: the photos at the top (swap images in `assets/`)
- `TOOLS`: the scrolling tools strip

## Host it (free)
**Vercel:** push this folder to GitHub, then vercel.com > Add New > Project > import the repo > Deploy. Or drag the folder into vercel.com/new.
**Netlify:** app.netlify.com/drop, drag this folder in.

## Make the contact form deliver to your email
**On Netlify (recommended):** the form uses Netlify Forms, nothing to install.
1. Deploy the folder (a fresh deploy is needed after changing the form).
2. In Netlify: your site > Forms. After the first message you will see a form named `contact`.
3. Forms > Form notifications (or Site configuration > Forms) > Add notification > Email notification > enter theetami4real@gmail.com, choose the `contact` form, save.
Every message then arrives in your inbox, and is also stored in the Netlify dashboard.

**On Vercel or another host:** the form falls back to FormSubmit. Send one test message from the live site, then click the confirmation link FormSubmit emails to you (check spam).
