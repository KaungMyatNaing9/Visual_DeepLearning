# Visual Deep Learning

An interactive 3D course, from neurons to GPT, in a single file: **`index.html`**.

1. **Neural Networks**: a 2-4-1 MLP learns XOR live (forward pass, loss, backprop, weight update).
2. **Deep Learning**: a deeper MLP untangles spirals / circles / moons; per-layer gradient bars show vanishing gradients.
3. **The Transformer**: a tiny encoder–decoder (d_model 16, 2 heads) trained in your browser to reverse 4 digits, walked through stage by stage.
4. **Decoder-only (GPT)**: a character-level model trained in the browser on a nursery rhyme, with causal attention and sampled generation.

All the ML math (MLP backprop, a small reverse-mode autograd, both Transformers, Adam) is plain JavaScript in the
`MODELS` region of the file. Every value on screen comes from a real forward or backward pass.

## Run

Open `index.html` in a recent Chrome. It loads Three.js from cdn.jsdelivr.net, so it needs internet access.
Some browsers restrict ES modules on `file://`; if the page stays on "Loading…", serve the folder:

```
python3 -m http.server 8000
```

then open http://localhost:8000/index.html.

Keys: <kbd>Space</kbd> play/pause · <kbd>→</kbd> step · <kbd>R</kbd> reset · <kbd>1</kbd>–<kbd>4</kbd> scenes.
