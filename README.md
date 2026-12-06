# mapit.py

This script, `mapIt.py`, automatically opens a Google Maps search for a given address. It works in one of two ways:

- **Command-line mode**: If you run it with one or more address arguments (e.g., `python mapIt.py "1600 Amphitheatre Parkway"`), it joins those arguments into a single address string.
- **Clipboard mode**: If run without arguments, it grabs the address from your system clipboard.

In both cases, it constructs a Google Maps URL (`https://www.google.com/maps/place/<address>`) and launches it in your default web browser.

*(Note: The script uses `pyperclip.paste()` but does not import the `pyperclip` module, which would cause a `NameError` unless it's imported elsewhere or installed.)*