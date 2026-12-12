# Das-letzte-Ziel
Repository for hosting the game developed for the Game Development course at UNIFecaf college.

## GitHub Pages

The `main` branch automatically deploys the Unity WebGL game to GitHub Pages:
https://williamkerpen.github.io/Das-letzte-Ziel/

In the repository settings, set **Pages > Build and deployment > Source** to
**GitHub Actions**. The workflow expands Unity's gzip-compressed `.unityweb`
files into regular static assets because GitHub Pages does not allow custom
`Content-Encoding` headers.
