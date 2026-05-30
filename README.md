# SEEN

An interactive shade-finder concept built for Estée Lauder, exploring how the founder's
principle of showing a woman the result on her own skin can live online.

Choose your skin along an inclusive range, refine your undertone and depth, or upload a
photo, and the page returns Double Wear shade matches with live confidence scores, a
palette, and a personalised note. Everything runs in the browser, so no image ever
leaves the device.

## How it works
- Skin tone is converted into LAB colour space, which is perceptually uniform, so equal
  numeric distances correspond to equal perceived colour differences.
- Each Double Wear shade is matched by Euclidean distance in LAB, then ranked by closeness.
- Photo input is sampled with a skin-pixel filter and a brightness-balanced average, with
  manual sliders for fine-tuning, since lighting affects detection for everyone.

## Built with
Vanilla HTML, CSS, and JavaScript. No dependencies. Same LAB colour method behind my
project Chroma.

Prepared by Harleen Monder for the Estée Lauder x Kode With Klossy internship, 2026.
