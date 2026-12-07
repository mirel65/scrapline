# Scrapline

The offline phone build of Scrapline, a walker-and-squads tactics game.

Play: open this site's GitHub Pages link in Safari on an iPhone, tap Share, then **Add to Home Screen**. After the first load the game runs from the home-screen icon with no internet.

Files: `index.html` is the whole game (fonts included), `sw.js` keeps it on the phone for offline play, `manifest.webmanifest` and the PNGs make it an installable app. To ship a new build, replace `index.html` and bump `VERSION` in `sw.js`.
