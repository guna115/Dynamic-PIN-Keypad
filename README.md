# Dynamic PIN Keypad

A lightweight, browser-based proof of concept for a randomized lock-screen keypad. Unlike a conventional keypad, all ten digits move to new positions after every numeric keypress, making fixed touch patterns less useful for inferring a PIN.

## Features

- Choose a 4, 6 or 8-digit PIN, then create and confirm it.
- Random initial layout and automatic reshuffling after every digit.
- Guaranteed movement of all ten digits between consecutive keypress layouts.
- Cryptographically secure randomness using the Web Crypto API.
- Minimal white interface, black numbers and a short blink animation.
- Masked PIN indicators, clear and delete controls, PIN verification and a lock-again option.
- Responsive design, offline operation and no external dependencies.

## How it works

1. Generate a random permutation of digits 0–9 using Fisher–Yates shuffle.
2. Record the selected digit in the current PIN entry.
3. Generate a new permutation and reject it if any digit occupies its previous position.
4. Repeat until a valid **derangement** is found, then display the new layout.
5. Verify the entered PIN once the selected length is reached.

The random index generator uses `crypto.getRandomValues()` with rejection sampling to avoid modulo bias. There are 3,628,800 possible initial arrangements and 1,334,961 valid derangements relative to each layout. The animation briefly fades in the new numbers while input is temporarily disabled to prevent accidental taps.

## Technologies

HTML5, CSS3, vanilla JavaScript, Web Crypto API, Fisher–Yates shuffle and derangement validation.

## Run locally

Download or clone this repository and open `index.html` in a modern browser. No installation, build step, API key or server is required.

For a demonstration, choose a PIN length, create and confirm a test PIN, then enter it using the changing keypad. Select **Lock again** to repeat the demonstration.

## Deploy with GitHub Pages

1. Create a GitHub repository (suggested name: `dynamic-pin-keypad`).
2. Upload `index.html` and `README.md` to the root of the `main` branch.
3. Open the repository's **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Once deployment completes, open the URL shown in GitHub Pages.

## Project structure

```text
dynamic-pin-keypad/
├── index.html   # Complete HTML, CSS and JavaScript demo
└── README.md    # Project documentation
```

## Security limitations

This is an educational prototype, not a production authentication system or a replacement for the Android system lock screen. The test PIN is held as plaintext in temporary JavaScript memory and is cleared when the page reloads. There is no persistent credential storage, brute-force protection or trusted system authentication. Randomizing the keypad does not increase PIN entropy or prevent attacks that capture both the screen and the user's touches. Use only test PINs, never real device or banking credentials.

## Future development

- Automated randomness, correctness and usability tests.
- Native Android prototype.
- Secure credential handling and attempt limiting.
- Explore native Android SystemUI integration while preserving system authentication.
- Security review and threat-model validation.

## Project status

Version 0.1 — proof of concept.
