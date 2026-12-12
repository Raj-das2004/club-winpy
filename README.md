# A Windows Python take on club membership check

A small Windows Python project (Python) for this. Checks members at the door of a private club.

A capture at entry is matched to the member photo; staff get a manual fallback on a miss.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Related

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Lift whatever's useful here into your own project.
