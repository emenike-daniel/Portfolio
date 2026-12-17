# Emenike Daniel — Portfolio Website

A responsive personal portfolio built with plain HTML, CSS and JavaScript.

## Open the website
1. Extract this ZIP file.
2. Open the `emenike-daniel-portfolio` folder in Visual Studio Code.
3. Open `index.html` in your browser, or use the Live Server extension.

## Folder contents
- `index.html` — page content and sections
- `style.css` — colours, layout, typography and responsive design
- `script.js` — mobile navigation and automatic footer year

## Add your photograph
1. Create a folder named `images` inside this project folder.
2. Put your photo inside it and name it `daniel.jpg`.
3. In `index.html`, find the comment `Replace profile-placeholder with your own photo`.
4. Replace the `<div class="profile-placeholder"> ... </div>` block with:

   `<img class="profile-photo" src="images/daniel.jpg" alt="Portrait of Emenike Daniel">`

## Add your real project links
In `index.html`, find the `project-card` blocks.
- Replace `Project One`, `Project Two`, and `Project Three` with your project names.
- Replace each `href="#"` with the full URL, for example `https://example.com`.
- You can duplicate a complete `project-card` block to add more projects.

## Update your WhatsApp number
Find `https://wa.me/2348129932872` in `index.html` and replace the digits with your country code and phone number, without the `+`, spaces or brackets.

## Personalise your bio and skills
Edit the text in the About section and Skills section so it accurately represents your experience. The sample copy is a starting point, not a claim about qualifications or work history.

## Change the colours
At the top of `style.css`, edit the colour values under `:root`.
