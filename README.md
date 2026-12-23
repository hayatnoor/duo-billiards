# Duo Billiards

Eight-ball pool for the browser, designed to fit iPhone Duo screens: closed, open, and part folded. It also runs in any modern browser.

**Play:** https://hayatnoor.github.io/duo-billiards/ (once GitHub Pages is on)

- Play the computer at three levels, or pass and play with a friend
- Play a friend online by sending a link, with no account needed
- Ball spin: follow, draw and side
- Choose your own table and background colors

## Controls

Drag on the table to aim. Pull the cue down and let go to shoot; slide it back up to cancel. The red dot on the cue ball sets spin.
On a keyboard: left/right aim, up/down set power, space shoots.

When the phone is half folded, choose **Menu > Screen layout > Folded** if the layout doesn't switch by itself.

## Online play

Choose **Menu > Play a friend online > Start a table** and send the link. [PeerJS](https://peerjs.com)'s free public server introduces the two browsers, and the game then travels directly between them, so each side can see the other's IP address. Some strict networks block direct connections. Progress is saved in each browser, so a reload or dropout picks up where it left off.

## Run it locally

Open `index.html` in a browser. There is nothing to build. PeerJS 1.5.5 (MIT) is included as `peerjs-1.5.5.min.js`.

## Publish it

Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
