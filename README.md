# VR IMAX Theater

An immersive IMAX-style virtual reality movie theater built with [A-Frame](https://aframe.io/).

Explore the lobby, get tickets at the booth, grab popcorn and snacks at the concession stand, then enter the massive IMAX auditorium. The screen is huge and fills your view, with stadium seating that rises toward the back for the best seats.

**Works on VR headsets, mobile phones, and PC.**

## What's Included

- **Lobby** with IMAX branding and lighting
- **Ticket booth** (solid — you can't walk through it)
- **Concession stand** with popcorn machine, buckets, snacks, and drinks (solid)
- **IMAX auditorium** with:
  - Massive screen that fills your field of view
  - Stadium seating (higher rows toward the back) — all seats have collision
  - Dark immersive environment
- **Physics**: Jumping and collisions with walls, seats, counters, and objects
- Sample movie: *Big Buck Bunny*

## Controls

### PC
- **WASD** or arrow keys to move
- **Space** to jump
- **Mouse** to look around
- Click to lock pointer for smoother looking

### Mobile
- Touch and drag to look around
- On-screen movement controls
- Jump button (if available) or use keyboard if connected

### VR Headset
- **Thumbstick / joystick** on your controller to move
- **A button** (right controller) or **X button** (left controller) to jump
- Look around by turning your head
- Click the **Enter VR** button to enter immersive mode
- Works with Quest, PC VR, and other WebXR-compatible headsets

## Physics & Collisions

- You **cannot** walk through seats, the ticket booth, concession stand, walls, or other solid objects.
- You can **jump** over small obstacles or just to have fun.
- The player has a physics body, so gravity and collisions work properly.

## How to Use

1. Open `index.html` in a modern browser (Chrome or Firefox recommended).
2. On VR: Click the **Enter VR** button (bottom right).
3. On mobile/PC: Just start moving around.
4. Start in the lobby — check out the ticket booth and concessions (you can't walk through them!), then walk through the IMAX doorway.
5. Sit in the **back rows** for the best immersive view of the giant screen.

## Hosting on GitHub Pages

1. Go to your repository **Settings → Pages**.
2. Under **Source**, select `main` branch and `/ (root)`.
3. Save. After a minute or two you'll get a link like:  
   `https://ryker960.github.io/VR-Movie-Theater/`

## Customizing

- **Change the movie**: In `index.html`, find the `<a-video>` tag and replace the `src` with your own video URL (must be publicly accessible, preferably MP4).
- **Add more details**: Edit the geometry to add more seats, posters, or decorations. Add `static-body` to any new solid objects.
- **Better models**: Import glTF models for higher-quality chairs, machines, etc.

## Notes

- The sample video is *Big Buck Bunny* (Creative Commons licensed).
- For the best VR experience, use a headset that supports WebXR.
- Keep videos reasonable in size and resolution for smoother playback.

Enjoy the ultimate movie experience on any device!
