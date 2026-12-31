# New Year 2027 Surprise Website

A romantic, luxury-style, responsive New Year surprise page for GitHub Pages.

## Files
- `index.html` — page content
- `style.css` — styling and responsive layout
- `script.js` — gift reveal, countdown, music controls and fireworks
- `assets/` — add your own photos and song here

## Personalise it
1. Open `index.html` in a text editor.
2. The website is personalised for Jihan and Niva. Edit the names in `index.html` if needed.
3. Edit the letter in the section with `id="letter"` so it sounds like you.
4. Change the photo captions if you want.

## Add your photos
Put four image files in `assets/` with these exact names:
- `photo-1.jpg`
- `photo-2.jpg`
- `photo-3.jpg`
- `photo-4.jpg`

You can use `.png` or `.webp` too, but then update the matching `src` in `index.html`.

## Add background music
Add an MP3 you have permission to use to `assets/` and name it:
`our-song.mp3`

Music starts after the visitor taps **Open your gift**. Some browsers may still require the visitor to tap the music button.

## Publish with GitHub Pages
1. Create a new GitHub repository (or use an existing one).
2. Upload `index.html`, `style.css`, `script.js`, and the complete `assets` folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Open the Pages URL shown there after deployment finishes.

Keep the filenames and folder structure exactly as shown. This is a static site; no server or paid hosting is needed.


## Password surprise screen
The opening screen asks for `10/03/2025` before showing the gift-opening screen.
Important: this is a client-side surprise gate, not real access control. Anyone with technical knowledge can inspect the JavaScript and find/bypass the password. For genuinely private access, use an authenticated hosting service or server-side password protection.
