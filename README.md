# gember.io landing page

Single-page site for gember.io, in the Copper & Ink brand. Static HTML, no build step.

    index.html          the page
    fonts/              Archivo and Newsreader, woff2
    assets/favicon.svg  app icon
    assets/og.png       1200x630 social card (source: assets/og-source.html)
    preview-*.png       renders for review

## Run it

    cd /mnt/public/HermesAgentWorking/work/gember-io
    python3 -m http.server 8080

Then open http://localhost:8080/. Opening `index.html` directly works too.

## Deploy

gember.io already delegates DNS to Vercel (`ns1/ns2.vercel-dns.com`), so the domain is
attached at the DNS layer but has no project or certificate yet (TLS fails today).

    npx vercel login
    npx vercel --prod

Then add `gember.io` and `www.gember.io` as project domains in Vercel. Vercel issues the
certificate once the domain resolves to the project.

Any static host works the same way: upload the folder as-is.

## Brand

Ink `#17120F`, ash `#2A2320`, bone `#EDE6DC`, copper `#E2703A`, copper text `#A84A18`,
warm grey `#8A7E74`, warm text on bone `#655B52`, hairline `#3A322C`.

Archivo for structure (headings, labels, numbers), Newsreader for reading and the dry
italic aside. Copper is the only accent and appears as the point, one rule, or one pill.

The gember lockup is the shipped SVG from `Gember Brand/svg/`, embedded inline. It is not
set in live text.

## Copy sources

Experience numbers come from `KStam_Resume_Masterv2.docx` (C1, Presidio, WWT, Data
Strategy, Eastern Computer Exchange). Positioning and voice come from the Gember brand
board v1.0.

## Open items

- Contact email is `stamkj@gmail.com` because neither gember.io nor 3gingersconsulting.net
  has MX records yet. Swap in `kris@gember.io` once forwarding exists.
- No portrait. The About section is typographic on purpose; add a photo when there is one
  that matches the ink and bone palette.
- Claims to confirm before this is public: "founder" of 3Gingers Consulting, and the
  current Vetted Portal title.
