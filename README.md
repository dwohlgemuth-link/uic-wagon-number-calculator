![UIC Wagon Number Calculator](docs/images/banner.png)

# UIC Wagon Number Calculator

[![Latest release](https://img.shields.io/github/v/release/dwohlgemuth-link/uic-wagon-number-calculator?label=release)](https://github.com/dwohlgemuth-link/uic-wagon-number-calculator/releases/latest)
![Platform](https://img.shields.io/badge/platform-web%20browser-0078d4)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e)
![Offline](https://img.shields.io/badge/offline-ready-2ea043)
![No uploads](https://img.shields.io/badge/uploads-none-lightgrey)

**[Open the live app](https://dwohlgemuth-link.github.io/uic-wagon-number-calculator/)** (nothing to install)

Calculate the check digit (*Selbstkontrollziffer*) of a European railway wagon number and follow every step of the Luhn algorithm. It all runs in your browser. No account, no cookies, no analytics.

**[Deutsche Version](README.de.md)**

## Preview

Screenshot with invented sample data.

![Calculator: entered number, complete wagon number with check digit and the calculation step by step](docs/images/preview.png)

## Features

| Feature | Details |
| --- | --- |
| Instant result | The check digit appears as soon as the eleventh digit is typed |
| Readable format | Complete number grouped as `XX XX XXX X XXX-D` |
| Calculation steps | Multiplier, product and digit sum for every position |
| Copy | Puts the formatted number on the clipboard |
| Mobile | Numeric keypad and a hint for adding the app to the iOS home screen |
| Languages | German and English, switchable at any time |

## Quick start

1. Open the live app.
2. Type the first eleven digits of the wagon number.
3. Read the check digit and copy the complete number.

**On the home screen:** The app detects your device and browser and shows the matching steps, on first visit and in the info dialog.

## Offline

On the first visit a service worker stores the app, its styles and the font in your browser. From then on it also opens without a connection. When you are online, updates to the app arrive by themselves.

## How it works

1. Multiply the eleven digits alternately by 2 and 1, starting on the left.
2. If a product is 10 or more, add its two digits (14 becomes 1 + 4 = 5).
3. Add all values.
4. The difference to the next multiple of 10 is the check digit (0 if the sum already is one).

## Known limits

- It calculates the check digit; it does not look up a vehicle or check whether a number is assigned.
- Please verify results before using them in operations.
- The first visit needs an internet connection; after that the app works offline.

## Run locally

There is no build step. The app is `index.html`; opened as a file it runs without the offline function.

```powershell
git clone https://github.com/dwohlgemuth-link/uic-wagon-number-calculator.git
start uic-wagon-number-calculator/index.html
```

Built with: HTML · JavaScript · Tailwind CSS.

## Privacy and license

© 2026 Damon C. Wohlgemuth-Link ([@dwohlgemuth-link](https://github.com/dwohlgemuth-link))

The numbers you type are processed inside your browser. They are not sent or stored anywhere. The page itself loads Tailwind CSS and the Inter font from external servers, see [PRIVACY.md](PRIVACY.md). Released under the [MIT License](LICENSE); third-party components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
