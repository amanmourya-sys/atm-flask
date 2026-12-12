# ATM deposit check on Linux Flask

A small Linux Flask project (Python) for this. Adds a face check to a large cash deposit at an ATM.

The machine captures a face and matches it to the card holder before accepting the deposit.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Going further

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Only tested on the hardware I had around, so your mileage may vary.
