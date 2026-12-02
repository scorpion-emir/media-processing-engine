# Media Processing Engine

A small, reusable Python library and command-line tool for processing images.

> **Status:** in development (v0.1). PDF, audio and video support are planned.

## Features (v0.1 goals)

- [ ] Show image information (format, dimensions, file size)
- [ ] Convert between JPEG, PNG and WebP
- [ ] Resize while keeping the aspect ratio
- [ ] Compress with adjustable quality
- [ ] Batch-process a folder
- [ ] Before/after report
- [ ] Original files are never overwritten

## Requirements

- Python 3.12 or newer

## Installation (from source)

```bash
git clone https://github.com/<your-username>/media-processing-engine.git
cd media-processing-engine
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e .
```

## Usage (planned interface)

```bash
mediakit info photo.jpg
mediakit convert photo.png --to webp --output out/
mediakit resize photo.jpg --width 800 --output out/
mediakit compress photos/ --quality 75 --output out/
```

## Development

```bash
pip install -e . pytest ruff
pytest
ruff check .
```

## Roadmap

1. Images
2. PDF
3. Audio
4. Video
5. Desktop app and Telegram bot built on this engine

## License

MIT. See [LICENSE](LICENSE).

## Author

Your Name — [GitHub](https://github.com/<your-username>) · [LinkedIn](https://linkedin.com/in/<your-profile>)
