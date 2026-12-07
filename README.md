# gember.io

The product site for Gember, the CRM and PSA for professional services firms. One static page in the Copper & Ink brand, served by GitHub Pages from the repo root. No build step, no external requests.

    index.html            the page
    fonts/                Archivo and Newsreader, woff2
    assets/product/       real Gember screenshots from a demo workspace (2x webp)
    assets/favicon.svg    app icon
    assets/og.png         1200x630 social card (source: assets/og-source.html)

## The page

The hero quotes a real Gember chat answer, "Hours ahead of progress: about 400 of 900 sold hours logged for 24 of 113 points Done.", next to the screenshot it came from. It comes from the demo workspace's 18-project sample portfolio. Before replacing it, check the new answer row by row against the record: the demo's model can miscount health across a portfolio that size. A copper bar draws beside the quoted lines on load; it's the page's only animation and it stays still under reduced motion. Below the hero, one bone sheet follows an engagement in five numbered stages (Win, Price and sign, Deliver, Time and close, Know). Each stage pairs a claim with a framed screenshot, and the copy cites its screenshots in the product's own bracket style, such as `[IP-001, Margin]`.

Screenshots are cropped with CSS only. Each figure is a size container, and each frame in it shows one region of its screenshot, set as fractions of the image (`--x0`, `--x1`, `--y0`, `--y1`), so the pixels are scaled and clipped but never edited. The regions change with the container width to keep the UI text legible, and every caption links the full screenshot. If a screenshot is replaced, recheck its crops.

Sign-in to the two workspaces (Vetted Portal, 3Gingers) is a `<details>` disclosure in the header, so it works without JavaScript. The small inline script only closes it on Escape, an outside click, or when focus leaves it.

## Run it

    python3 -m http.server 8080

Then open http://localhost:8080/. Opening `index.html` from disk also works, though Chrome logs a CORS error for the two preloaded fonts under `file://`.

## Social card

`assets/og.png` is a headless Chrome render of `assets/og-source.html` at exactly 1200x630. Re-render it after changing the source, serving the repo over http so the fonts load.

## Brand

Ink `#17120F`, ash `#2A2320`, bone `#EDE6DC`, copper `#E2703A`, copper text on bone `#A84A18`, warm grey `#8A7E74` (large text only), muted text `#655B52` on bone and `#A89C91` on ink, hairline `#3A322C` on ink.

Archivo for structure, headings, labels and numbers; Newsreader for reading text and the one dry aside. Copper marks what to look at or act on: the button, the source bar, citations, focus rings, and the single point in the mark.

The gember lockup is inline SVG outlines of Archivo Bold, never live text.

## Open items

- Contact email is `stamkj@gmail.com`. Swap it everywhere (header, hero, close, footer) once a gember.io address exists.
