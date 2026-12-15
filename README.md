# VR Movie Theater

A simple virtual reality movie theater built with [A-Frame](https://aframe.io/).

Sit in a virtual theater, look around, and watch a movie on the big screen. Works in a browser and supports VR headsets via WebXR.

## How to Use

1. Open `index.html` in a modern browser (Chrome or Firefox recommended).
2. Click the **Enter VR** button (bottom right) to enter VR mode if you have a headset.
3. Use WASD keys or your VR controller joystick to move around the theater.
4. The movie (Big Buck Bunny sample) plays on the screen.

## Hosting on GitHub Pages

1. Go to your repository **Settings → Pages**.
2. Under **Source**, select `main` branch and `/ (root)`.
3. Save. After a minute or two you'll get a link like:  
   `https://ryker960.github.io/VR-Movie-Theater/`

## Customizing

- **Change the movie**: In `index.html`, find the `<a-video>` tag and replace the `src` with your own video URL (must be publicly accessible, preferably MP4).
- **Add more seats or decorations**: Edit the boxes and planes in the scene.
- **Better models**: You can import 3D models (glTF) for nicer chairs, curtains, etc.

## Notes

- The sample video is *Big Buck Bunny* (Creative Commons licensed).
- For the best VR experience, use a headset that supports WebXR.
- Keep videos reasonable in size and resolution for smoother playback.

Have fun building your virtual cinema!
