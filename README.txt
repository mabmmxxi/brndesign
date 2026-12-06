Configurator website - upload this whole folder to any web hosting.

Files
  index.html        the website (the model selection page and the configurator)
  products.json     the list of models and their options (names, finishes, colours, sizes)
  models/           the 3D models (stored as text; leave the .txt names as they are)
  hand.png, marble.jpg, anatomy.png    images used by the page

Important
  - It must be served over http(s) from a host. Opening index.html directly from your
    computer (file://) will not work, because the browser blocks loading the models that way.
  - The page loads the 3D library (three.js) and the fonts from the internet,
    so visitors need an internet connection.
  - Keep every file in the same relative place.

Easy ways to publish it
  Any static host works (for example Netlify, Cloudflare Pages, GitHub Pages or your own hosting).
  Upload or drag the folder, and the host gives you a public address you can connect to your domain.
