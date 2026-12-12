# Club membership check on Node liveness

A small Node liveness project (JavaScript) for this. Checks members at the door of a private club.

A capture at entry is matched to the member photo; staff get a manual fallback on a miss.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## A few caveats

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

This is example code, not production. Tune the thresholds before shipping.
