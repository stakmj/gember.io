# gember.io

The product site for Gember CRM and Gember PSA, for professional services firms. One static page in the Copper & Ink brand, served by GitHub Pages from the repo root. No build step, no external requests.

    index.html                the page
    fonts/                    Archivo and Newsreader, woff2
    assets/product/           one WebP per screenshot crop, cut from real captures of the two demo apps
    assets/product/larger/    the larger views, opened from each caption's "Larger view" link
    assets/favicon.svg        app icon
    assets/og.png             1200x630 social card
    assets/og-source.html     the page og.png is rendered from

## The page

The h1 is "Win the work. Run the work. Know the numbers." Under it, the hero shows the quote hand-off on both apps at once: Redfern Health Partners' approved quote in Gember PSA on the right, the deal it created in Gember CRM on the left, with the same $113,808.00 on the same row and a copper line drawing from one to the other. That line is the page's only animation; under reduced motion it's drawn from the start.

Below the hero, one bone sheet follows Redfern, an invented customer, through six stages (Win, Price and sign, Deliver, Support, Close, Know), then back to its CRM company page and a "Run one, or both" section. On wide screens the CRM sits in the left lane and the PSA in the right, with a seam between them. Copper on the sheet means one thing: something crossing from one app to the other. Captions cite their screenshots in the product's bracket style, such as `[Redfern, PSA quote]`.

## Screenshots

Every frame on the page is its own pre-cut WebP, so a phone downloads only the crops it shows. Frames with a different crop for narrower screens use `<picture>`; frames shown at only some widths are lazy and `display:none` where they're hidden, so they never download there.

The crops and the larger views were cut from captures of the two demo apps by a script kept with the design notes, not in this repo. A larger view is the biggest part of a capture that still leaves out what the page doesn't show, so no link opens a whole capture. To replace a screenshot, re-cut its crops and its larger view from the new capture with that script.

## Run it

    python3 -m http.server 8080

Then open http://localhost:8080/.

## Social card

`assets/og.png` is a headless Chrome capture of `assets/og-source.html` at exactly 1200x630. Serve the repo over http (as above) and capture http://localhost:8080/assets/og-source.html, so the fonts and images load.

## Brand

Ink `#17120F`, ash `#2A2320`, bone `#EDE6DC`, copper `#E2703A`, copper text on bone `#A84A18`, warm grey `#8A7E74` (large text only), muted text `#655B52` on bone and `#A89C91` on ink, hairline `#3A322C` on ink.

Archivo for structure, headings, labels and numbers; Newsreader for reading text and the one dry aside. The gember lockup is inline SVG outlines of Archivo Bold, never live text.
