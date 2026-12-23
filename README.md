# PolyGem

Three small tools in one React app: an AI SVG generator, a falling-block game, and a live dashboard demo. Inside the app it is called PolyGen.

![The Block 3D game in progress](docs/screenshot.png)

- **SVG Studio:** describe an image, and Gemini 2.5 Flash writes the SVG for it. You can preview it and download the file.
- **Block 3D:** a falling-block puzzle built with React state and `requestAnimationFrame`, with no game library. Play with the arrow keys or the on-screen buttons.
- **Analytics:** a dashboard with Recharts that updates every second. The numbers are random sample data.

## Run it

You need Node.js. A [Gemini API key](https://aistudio.google.com/apikey) is needed only for SVG Studio.

```sh
git clone https://github.com/kampitojha/PolyGem.git
cd PolyGem
npm install
echo "GEMINI_API_KEY=your-key" > .env.local
npm run dev
```

Then open http://localhost:3000.

The key is built into the browser code, so use this locally and don't deploy it publicly with your own key.

## Built with

React 19, TypeScript, Vite, Tailwind CSS (from its CDN), Recharts and the Google Gen AI SDK.
