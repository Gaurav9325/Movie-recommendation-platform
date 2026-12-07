# 🎬 Movie Recommendation Platform

A lightweight web app built with **Flask** and **pandas** that recommends movies similar to one you type in. Recommendations are based on how closely the plot descriptions of movies in a dataset match each other.

## Features

- **Content-based recommendations**: enter a movie title and get up to 5 similar movies.
- **Title suggestions**: matching titles from the dataset are suggested as you submit a search, and clicking one fills the input.
- **Case-insensitive search**: `iron man`, `Iron Man` and `IRON MAN` all work.
- **"Load More" results**: the first 3 recommendations are shown, with the rest in an expandable section.
- **Friendly error handling**: a clear message is shown if the movie is not in the database.
- **Modern dark UI**: glassmorphism-style card layout with a responsive container.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3, Flask 3.0.0 |
| Data handling | pandas |
| Similarity | `difflib.SequenceMatcher` (standard library) |
| Frontend | HTML, CSS, Jinja2 templates |
| Data | CSV file (`movies.csv`) |

## Project Structure

```
Movie-recommendation-platform/
├── app.py              # Flask app, routes and recommendation logic
├── movies.csv          # Movie dataset (title, description)
├── requirements.txt    # Python dependencies
├── Templates/
│   └── index.html      # Single-page UI
├── LICENSE             # MIT License
└── README.md
```

## How It Works

1. `movies.csv` is loaded into a pandas DataFrame when the app starts.
2. The user submits a movie title through the form (`POST /`).
3. The app looks up the title (case-insensitive) and fetches its description.
4. Every movie's description is compared with the selected movie's description using `SequenceMatcher.ratio()`, which returns a similarity score between 0 and 1.
5. Movies are sorted by score in descending order. The top match is the movie itself, so it is skipped, and the next 5 are returned as recommendations.
6. In parallel, titles that contain the typed text are collected (up to 5) and shown as suggestions.

## Getting Started

### Prerequisites

- Python 3.8 or higher
- `pip`
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Gaurav9325/Movie-recommendation-platform.git
cd Movie-recommendation-platform

# 2. (Recommended) Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt
pip install pandas
```

> **Note:** `pandas` is imported by `app.py` but is not yet listed in `requirements.txt`, so install it separately or add `pandas` to that file.

> **Linux users:** Flask looks for a folder named `templates` (lowercase). If you see a `TemplateNotFound` error, rename `Templates/` to `templates/`.

### Run the app

```bash
python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

## Usage

1. Type a movie name (for example `Avengers`) into the search box.
2. Click **Recommend**.
3. View the recommended movies below the form. Click **Load More** to see the rest.
4. If the title is not found, try one of the suggested titles.

## Dataset

`movies.csv` has two columns:

| Column | Description |
|---|---|
| `title` | Name of the movie |
| `description` | Short plot summary used for similarity matching |

**Adding your own movies:** append rows to `movies.csv` in the same format, then restart the app.

```csv
title,description
Black Panther,A king defends his hidden African nation and its advanced technology.
```

Tips for good data:
- Keep one row per movie, with no duplicate titles or alternate spellings of the same movie (duplicates have identical descriptions and will recommend each other).
- Write descriptions with consistent length and detail so scores are comparable.

## Configuration

| Setting | Where | Default |
|---|---|---|
| Debug mode | `app.run(debug=False)` in `app.py` | Off |
| Number of recommendations | `results.iloc[1:6]` in `app.py` | 5 |
| Number of suggestions | `[:5]` in the suggestion logic in `app.py` | 5 |
| Results shown before "Load More" | `recommendations[:3]` in `index.html` | 3 |

## Known Limitations

- **Small dataset:** the bundled CSV has only 14 entries, including some duplicate spellings.
- **Exact title match required:** recommendations only run if the typed title matches a dataset title exactly (ignoring case). Extra spaces or typos return "not found".
- **Basic similarity:** `SequenceMatcher` compares raw characters, not meaning, so it can miss movies that are thematically similar but worded differently.
- **Suggestions are not live:** they appear after the form is submitted, not while typing.
- **Not production-ready:** it uses Flask's built-in development server and modifies a shared DataFrame on each request.

## Roadmap

- [ ] Add `pandas` to `requirements.txt` and rename `Templates/` to `templates/`
- [ ] Remove duplicate rows and normalize titles
- [ ] Switch to TF-IDF + cosine similarity (scikit-learn) for better recommendations
- [ ] Live autocomplete with JavaScript
- [ ] Fuzzy title matching for typos
- [ ] Larger dataset (MovieLens, TMDB API) with posters, genres and ratings
- [ ] Deployment (Render, Railway or similar) with Gunicorn

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

## Author

**Gaurav Kharke**
GitHub: [@Gaurav9325](https://github.com/Gaurav9325)
