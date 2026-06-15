# Theremin

A browser-based theremin controlled by hand movements, using your webcam and
[MediaPipe](https://developers.google.com/mediapipe) hand tracking.

Move your hand in front of the camera:

- Horizontal position controls the oscillator's **pitch**.
- Vertical position controls the **volume**.

## Running locally

1. Start a local web server in this directory:

   ```bash
   python3 -m http.server 8181
   ```

2. Open your browser and go to:

   ```
   http://127.0.0.1:8181
   ```

3. Click **Enable Webcam**, allow camera access, and move your hand to play.

## Files

- `index.html` - page layout and script/style includes
- `app.js` - hand tracking (MediaPipe `HandLandmarker`) and Web Audio synthesis
- `app.css` - styling

## Credits

Based on [s-ocheng/theremin](https://github.com/s-ocheng/theremin).
