hello
# Riley / Faluin Digital Library
A static digital-library interface for browsing anime book-cover artwork. The project presents an illustrated catalogue divided into adventure, romantic, and horror categories, with a search form that connects to Open Library.
## Features
- Three anime-themed catalogue sections:
  - Adventure
  - Romantic
  - Horror
- Responsive navigation and hover effects
- Anime and book-cover artwork
- Search form that submits queries to Open Library
- Lightweight HTML and CSS implementation
## Project structure
```text
.
├── index.html        # Main webpage
├── style.css         # Layout and visual styling
├── match.js          # Reserved JavaScript file
├── denamic.php       # Reserved PHP file
├── img/              # Cover and icon artwork
└── README.md
```
## Run locally
No build tools or dependencies are required.
1. Clone the repository:
   ```bash
   git clone https://github.com/Yune0217/Taru-library.git
   cd Taru-library
   ```
2. Start a local web server:
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in a browser.
You can also open `index.html` directly, although using a local server is recommended.
## Search behavior
The navigation search form posts to `https://openlibrary.org/`. The current form field does not yet have a dedicated `name` attribute, so submit behavior may depend on the browser and Open Library's handling of the request.
## Technologies
- HTML5
- CSS3
- Open Library search
## Contributing
Contributions are welcome. For changes or fixes:
1. Fork the repository.
2. Create a branch.
3. Commit and push your changes.
4. Open a pull request.
