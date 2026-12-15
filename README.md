# VR Movie Theater

A full virtual reality movie theater experience built with [A-Frame](https://aframe.io/).

Explore the lobby, get tickets at the booth, grab popcorn and snacks at the concession stand, then walk into the auditorium to watch a movie on the big screen. Works in a browser and supports VR headsets via WebXR.

## What's Included

- **Lobby** with lighting and atmosphere
- **Ticket booth** where you buy tickets
- **Concession stand** with popcorn machine, popcorn buckets, snacks, and drinks
- **Auditorium** with rows of seats, curtains, and a big movie screen
- Sample movie: *Big Buck Bunny*

## How to Use

1. Open `index.html` in a modern browser (Chrome or Firefox recommended).
2. Click the **Enter VR** button (bottom right) to enter VR mode if you have a headset.
3. Use WASD keys or your VR controller joystick to walk around.
4. Start in the lobby — check out the ticket booth and concessions, then walk through the doorway into the theater.

## Hosting on GitHub Pages

1. Go to your repository **Settings → Pages**.
2. Under **Source**, select `main` branch and `/ (root)`.
3. Save. After a minute or two you'll get a link like:  
   `https://ryker960.github.io/VR-Movie-Theater/`

## Customizing

- **Change the movie**: In `index.html`, find the `<a-video>` tag and replace the `src` with your own video URL (must be publicly accessible, preferably MP4).
- **Add more details**: Edit the boxes, cylinders, and text in the scene to add more snacks, posters, or decorations.
- **Better models**: You can import 3D models (glTF) for nicer chairs, popcorn machines, etc.

## Notes

- The sample video is *Big Buck Bunny* (Creative Commons licensed).
- For the best VR experience, use a headset that supports WebXR.
- Keep videos reasonable in size and resolution for smoother playback.

Have fun at the virtual cinema!
