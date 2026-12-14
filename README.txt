FLOW Medical Planner - website package
=======================================

This folder is the complete FLOW Medical Planner as a stand-alone website.
It has no server code: any ordinary web hosting can serve it.

How to publish it
-----------------
1. Upload everything in this folder (index.html and the "assets" folder,
   keeping the folder structure) to your web host, for example:
     - your company web server or hosting control panel (cPanel, Plesk)
     - Netlify, Vercel, Cloudflare Pages or GitHub Pages
     - Azure Static Web Apps or an AWS S3 bucket with static hosting
2. Point a domain or sub-domain at it, for example planner.flowmedical.sa.
3. Open https://<your domain>/ in a browser.

Important
- Open it through a web address (https://...). Double-clicking index.html
  on a computer will not load the 3D models and lighting.
- Use HTTPS so that phones and tablets allow motion and full-screen features.
- Each browser keeps its own copy of the project. Use "Project file" in the
  top bar to move a project between people or devices.
- The AI architect tab needs an AI service connection, which this package
  does not include. Every other feature works on its own.

Third-party content
- 3D equipment models from Sketchfab, credited by name and licence in the
  Help (?) window (Creative Commons Attribution: keep these credits visible).
- Plants, furniture, artwork, sky and material textures from Poly Haven (CC0).
