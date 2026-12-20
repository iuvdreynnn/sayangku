# My Girl Day (HTML)

Plain HTML/CSS/JS, no build step, no Java or Maven needed.

## Run
Double-click `index.html` (any modern browser). Keep the `assets/` and `audio/` folders next to it.
In VS Code you can also use the Live Server extension.

## Structure
- `index.html`: all 7 screens, styles and scripts (intro, hero, menu, music, letter, reasons, camera roll) + mini player
- `assets/`: the 5 illustrations (bouquet, vinyl, letter, jar, camera)
- `assets/photos/`: the photos shown in the camera roll
- `audio/`: the songs

## Edit the content
Open `index.html` and search for `const CONTENT`. Nickname, anniversary date, letter, reasons,
photo captions and the song list are all there (marked TODO).
- Add a song: put the mp3 in `audio/` and add `{ title, by, album, dur, src: 'audio/yourfile.mp3' }` to `songs`.
- Add a photo: put the image in `assets/photos/` and add `{ caption, img: 'assets/photos/yourfile.webp', pos: '50% 30%' }` to `photos` (`pos` = which part of the photo stays visible).
