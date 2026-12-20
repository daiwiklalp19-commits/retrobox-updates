# Retrobox updates

The Retrobox app checks this repository for new console software and installs it inside the app.

- `latest.json` names the newest version, its parts, its size and its SHA-256 checksum.
- `b<build>-NN.bin` are the parts of the compressed console page. The app joins them, checks the
  checksum, and only then installs the update. Anything that doesn't match is rejected.

Please don't edit these files by hand.
