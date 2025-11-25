# YouTube Analytics AI

Interactive notebook that pulls transcripts and metadata from any set of YouTube
videos and runs a suite of NLP and analytical workflows to help you understand
content performance.

## Key Capabilities
- Fetch native or auto-generated transcripts, translate them, and persist them
  to `transcript_results.txt`.
- Collect rich metadata (views, likes, comments, duration, privacy status, tags)
  plus top-level comments, saving everything to `video_metadata.csv`.
- Run sentiment scoring, keyword extraction, pacing checks, word clouds,
  abstractive summarization, topic modeling, TF-IDF similarity analysis, and
  cross-video keyword comparisons.
- Visualize engagement metrics and topic similarity matrices right inside the
  notebook.

## Requirements
- Python 3.10+
- Jupyter (any environment that can open `.ipynb` files)
- Packages listed at the top of the notebook (`youtube_transcript_api`,
  `googletrans`, `nltk`, `transformers`, `scikit-learn`, `pandas`, `matplotlib`,
  `seaborn`, `wordcloud`, `google-api-python-client`, etc.). Install them with
  `pip install -r requirements.txt` if you export one, or manually as needed.

## Configuration
1. Create a Google Cloud project with the YouTube Data API v3 enabled.
2. Generate an API key and expose it as an environment variable before launching
   Jupyter:
   ```powershell
   setx YOUTUBE_API_KEY "<your-key>"
   ```
   Restart the shell so the notebook can read the value via
   `os.getenv("YOUTUBE_API_KEY")`.

## Running The Notebook
1. Launch Jupyter and open `YT_Data-Analysis.ipynb`.
2. Execute the first cell to load dependencies (the notebook automatically
   downloads the VADER lexicon the first time).
3. Run the final cell; the CLI-style `interactive_menu()` prompts you for:
   - comma-separated video IDs (e.g. `Ks-_Mh1QhMc,9bZkp7q19f0`)
   - a target language code for translation (ISO 639-1, e.g. `en`)
4. After transcripts and metadata are fetched, choose any analysis option (1–14)
   to explore sentiment, topics, similarity heatmaps, engagement charts, and
   more. Outputs appear inline, and CSV/TXT artifacts land beside the notebook.

## Repository Structure
- `YT_Data-Analysis.ipynb` — primary notebook with menu-driven workflow.
- `transcript_results.txt` — generated transcript dump (created at runtime).
- `video_metadata.csv` — structured metadata export (created at runtime).
- `README.md` — this document.

## Notes
- The notebook translates via Google Translate's unofficial `googletrans`
  library; for production workloads, swap in an officially supported API.
- Summarization and topic modeling can be resource-intensive—consider running on
  a machine with adequate RAM/GPU for long transcripts.
- Credentials are deliberately read from the environment; never hard-code API
  keys before publishing or committing.


