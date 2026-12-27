# ConnectHub

Publish index.html at your HTTPS website or GitHub Pages root. It includes the logo, animation and responsive styles. Keep logo.webp as the original artwork. The same URL supports desktop and mobile.

The page connects automatically to wss://mrcreatorpro.onrender.com. If replacing that service, deploy server.js and package.json together on a single persistent Node.js 20+ instance with HTTPS and WebSockets. Run npm install then npm start. Update SERVER_URL in index.html to your new wss endpoint. For local testing only, use ws://localhost:3000 and serve the frontend separately on localhost. The server is for signaling and does not serve the webpage.

During connection and reconnection only the looping logo appears. If it continues indefinitely check the server and SERVER_URL. Reduced motion mode shows the completed mark.

In any room choose Share Link and then WhatsApp or Copy Link. Use a published URL for sharing. The recipient enters a display name and selects Join invitation. Private rooms require a separate password. Private room IDs disappear when everyone leaves or the server restarts. IDs may later be reused.

Voice requires microphone permission. For restrictive networks configure coturn with use-auth-secret and set TURN_URL and TURN_SECRET on the backend only. Rooms are in memory. Mesh voice with ten participants can be demanding. Files transfer peer to peer with possible TURN relay. The receiver needs direct-to-disk saving for files above 100 MB, up to the app limit of 7 GB. Keep both devices online. Test your target devices before launch.
