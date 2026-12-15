# Radio Room

Turn a script or prose into a multi-voice audio play. Claude adapts and tags the text; ElevenLabs renders the dialogue.

A single static page (`index.html`), no build step. Bring your own keys: the Anthropic and ElevenLabs API keys are entered in the app's **Keys** tab and stay in your browser (saved to localStorage only if you tick "remember").

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Hosted on Vercel as a static site; every push to `main` redeploys.
