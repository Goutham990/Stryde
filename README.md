# STRYDE

**A sneaker showcase built with zero external JavaScript dependencies.**

STRYDE is a self-contained sneaker showcase experience packaged with five transparent WebP sneaker assets. The project is designed to run without external JavaScript libraries or frameworks, keeping the implementation lightweight and the visual assets bundled with the experience.

## Highlights

- Sneaker-focused visual showcase
- Five transparent WebP sneaker assets included in the project
- Zero external JavaScript dependencies
- Self-contained project package
- Local assets, with no need to fetch sneaker images from a third-party image service

## Sneaker assets

The project includes five transparent `.webp` sneaker images. Keeping these assets with the project makes the showcase portable and ensures the visual content is available locally.

## Getting started

Clone the repository:

```bash
git clone https://github.com/Goutham990/Stryde.git
cd Stryde
```

Open the main HTML entry point in a modern browser.

If you are working with the packaged project archive, extract the archive first and keep the included asset files in their original relative locations so the page can load them correctly.

For a local HTTP preview, you can optionally start a simple static server from the project directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Dependencies

STRYDE does not require external JavaScript dependencies. A modern browser is sufficient to run the project.

## Project structure

The repository contains the showcase source and its five transparent WebP sneaker assets. Preserve the asset paths when moving or deploying the project.

```text
Stryde/
├── index.html          # Main showcase entry point (if present)
└── assets/             # Project assets, including sneaker imagery
```

*The exact filenames and folder layout may differ in the repository; use the checked-in structure as the source of truth.*

## Project

- **Repository:** [Goutham990/Stryde](https://github.com/Goutham990/Stryde/tree/main)

## License

Refer to the repository for the project's current license and usage permissions.
