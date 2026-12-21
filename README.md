# Twitter JSON Search: Geolocated OSINT Tool

An open-source intelligence (OSINT) tool for searching a collection of geotagged tweets. It finds keywords, category terms or regex patterns that might point to criminal activity, then plots where those tweets came from on an interactive map or heat map.

## Features

| Feature | What it does |
|---|---|
| **Display tweets** | Lists each tweet's place, country, date, coordinates and text |
| **Keyword search** | Finds tweets that contain a term and plots them on `plotted.html` |
| **Category search** | Preset word lists for drugs, violence and fraud, with each category plotted on the map |
| **Regex search** | Runs any regular expression across the dataset (for example phone numbers or handles) |
| **Density heat map** | Plots every geotagged tweet as a heat map (`heatmap.html`) to show hotspots |

## Input format

The tool reads a JSON Lines file (one tweet object per line) with these fields:

```json
{"text": "...", "createdAt": {"$date": "..."}, "geoLocation": {"latitude": 53.47, "longitude": -2.24},
 "place": {"name": "...", "fullName": "...", "countryCode": "GB"}}
```

The data was collected through the Twitter API, which has since become the paid X API. Any dataset in this format will work, for example an academic archive or a synthetic test set.

## Running it

```bash
pip install folium
python twitter_json_search.py
```

Maps open on a world view and zoom to fit the plotted tweets.

## Limitations and ethics

- **Keyword matching is crude.** "Knife" also matches cooking tweets. Results are leads for an analyst, not evidence. (A natural next step: a small text classifier or LLM to rank how relevant each hit is.)
- **Geotags are sparse and can be spoofed.** Only a small share of tweets carry exact coordinates.
- **Use public data only.** Follow the platform's terms and local data-protection law (such as GDPR), and don't use the tool to profile individuals.

## Author

Tazzzzzzzzzz
