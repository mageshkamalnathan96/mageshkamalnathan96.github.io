# Magesh Kamalanathan · Portfolio

Personal portfolio website: https://mageshkamalnathan96.github.io

A single-page site (plain HTML, CSS and JavaScript, no build step) covering:
About, Technical and Soft Skills, Experience timeline, Key Achievements, Education, Certifications,
Featured Projects (with GitHub links and case studies), More Work, and Contact.

## Publish on GitHub Pages
1. Create a **public** repository named exactly `mageshkamalnathan96.github.io`.
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of the repository.
3. Go to **Settings → Pages**, set **Source: Deploy from a branch**, **Branch: main / (root)**, and save.
4. After a minute or two the site is live at https://mageshkamalnathan96.github.io

## Updating content
All text is in `index.html`:
- Experience timeline: the `roles` list in the `<script>` section
- Featured projects: the `projects` list
- More work: the `more` list
- Skills, education and certifications: the HTML sections with the same names

The contact form opens the visitor's email app with the message filled in, so no server or third-party
form service is needed.
