# Base64 Lab 00 — Decode a note

**Video:** [Base64 Lab 00: Decode a Note (Not Encryption)](https://youtu.be/fKJHDoc5K6A)

One HTML page, the same bytes on one line and wrapped, then SHA-256 of that page. Encoding writes the bytes down. The checksum only says whether the file changed.

```bash
cd labs/defensive-blue/companions/blob-00-note
base64 -d hidden.b64; echo
base64 -d hidden-wrapped.b64; echo
sha256sum -c note.sha256
```
