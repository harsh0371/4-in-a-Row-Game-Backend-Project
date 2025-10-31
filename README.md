# 4-in-a-Row-Game-Backend-Project

4-in-a-Row-Game-Backend-Project is an offline-first PWA multiplayer connection board game. You decide the number of columns and rows. The first player to form a horizontal, vertical, or diagonal line of N pieces wins the game.

## Demo

You can play with your friends in person or with AI at https://harsh0371.github.io/4-in-a-Row-Game-Backend-Project/

![App Screenshot](./screenshot.png)

## Local Development

### Prerequisites

- A modern web browser with ES module support (Chrome, Firefox, Safari, Edge - latest versions)
- A local HTTP server (required for service worker functionality)

### Setup Instructions

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/harsh0371/4-in-a-Row-Game-Backend-Project.git
   cd connect-n
   ```

2. **Start a local HTTP server**

   Since this is a Progressive Web App (PWA) with service workers, you need to serve the files through an HTTP server. ES modules and service workers require HTTP(S) protocol and won't work with `file://` protocol.

   Choose one of the following methods:

   **Option A: Using Python 3**
   ```bash
   python -m http.server 8000
   ```

   **Option B: Using Python 2**
   ```bash
   python -m SimpleHTTPServer 8000
   ```

   **Option C: Using Node.js (http-server)**
   ```bash
   npx http-server -p 8000
   ```

   **Option D: Using PHP**
   ```bash
   php -S localhost:8000
   ```

   **Option E: Using VS Code Live Server**
   - Install the "Live Server" extension in VS Code
   - Right-click on `index.html` and select "Open with Live Server"

3. **Open the application**
   - Navigate to `http://localhost:8000` (or the port you specified) in your web browser
   - The service worker will automatically register and cache the application files

### Notes

- The application works offline once cached by the service worker
- For the best development experience, use Chrome DevTools to debug service worker issues
- Changes to `service-worker.js` require unregistering the service worker or using "Update on reload" in DevTools


## Controls

You can play using a mouse or touchscreen by clicking and dragging. You can also play using a keyboard as follows.

| Action              | Key                                  |
| ------------------- | ------------------------------------ |
| Move Left           | <kbd>A</kbd> or <kbd>←</kbd>         |
| Move Right          | <kbd>D</kbd> or <kbd>→</kbd>         |
| Drop Piece          | <kbd>S</kbd> or <kbd>↓</kbd>         |
| Take Back Piece     | <kbd>W</kbd> or <kbd>↑</kbd>         |
| Go to First Column  | <kbd>1</kbd> or <kbd>Delete</kbd>    |
| Go to Middle Column | <kbd>2</kbd> or <kbd>End</kbd>       |
| Go to Last Column   | <kbd>3</kbd> or <kbd>Page Down</kbd> |
| Restart Game        | <kbd>Backspace</kbd>                 |
