# VR IMAX Theater

An immersive IMAX-style virtual reality movie theater built with [A-Frame](https://aframe.io/).

Explore the lobby, get tickets at the booth, grab popcorn and snacks at the concession stand, then enter the massive IMAX auditorium. The screen is huge and fills your view, with stadium seating that rises toward the back for the best seats.

Works in a browser and supports VR headsets via WebXR.

## What's Included

- **Lobby** with IMAX branding and lighting
- **Ticket booth**
- **Concession stand** with popcorn machine, buckets, snacks, and drinks
- **IMAX auditorium** with:
  - Massive screen that fills your field of view
  - Stadium seating (higher rows toward the back)
  - Dark immersive environment
- Sample movie: *Big Buck Bunny*

## How to Use

1. Open `index.html` in a modern browser (Chrome or Firefox recommended).
2. Click the **Enter VR** button (bottom right) to enter VR mode if you have a headset.
3. Use WASD keys or your VR controller joystick to walk around.
4. Start in the lobby — check out the ticket booth and concessions, then walk through the IMAX doorway.
5. Sit in the **back rows** for the best immersive view of the giant screen.

## Hosting on GitHub Pages

1. Go to your repository **Settings → Pages**.
2. Under **Source**, select `main` branch and `/ (root)`.
3. Save. After a minute or two you'll get a link like:  
   `https://ryker960.github.io/VR-Movie-Theater/`

## Customizing

- **Change the movie**: In `index.html`, find the `<a-video>` tag and replace the `src` with your own video URL (must be publicly accessible, preferably MP4).
- **Add more details**: Edit the geometry to add more seats, posters, or decorations.
- **Better models**: Import glTF models for higher-quality chairs, machines, etc.

## Notes

- The sample video is *Big Buck Bunny* (Creative Commons licensed).
- For the best VR experience, use a headset that supports WebXR.
- Keep videos reasonable in size and resolution for smoother playback.

Enjoy the ultimate movie experience!
