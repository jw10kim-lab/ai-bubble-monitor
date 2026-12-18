# AI Bubble Monitor — Pen and paper

## Website · UI 3.2

The web UI uses white paper, black ink, neutral grays and exactly two pastel accents. Sky blue #D6EDF9 and light yellow #FFF1A6 work as highlighter marks, chart areas and selection cues. Use the CSS variables in index.html for the website. Keep the hand-drawn mascot, pen circles, stars, arrows, dotted rules and numbered section headings. Use the bundled Single Day and Patrick Hand web fonts for headings, navigation and prominent numbers. Use plain type for longer notes, precise dates, labels and tables. Font licenses are in assets/fonts.

Keep dark strokes, distinct dashes, filled or hollow points and labeled keys on the charts. Preserve date windows, missing-data gaps, controls, source links, keyboard navigation and observation dates. Retain the semantic inventory phases. Color alone does not indicate risk or investment merit. The infographic and delivery templates have their own palette below.

## Responsive layout

At desktop widths, preserve the overview grid, metrics and news cards. At narrow widths, stack panels and allow wrapped controls. At widths below 360px, stack the three supply-chain KPI cells. Keep the Ramp chart's internal horizontal scroll wrapper rather than clipping the chart or allowing page-wide overflow. Preserve the existing map controls and keyboard interaction.

## Weekly infographic and Gmail

For email and the associated images, continue using the palette in theme.json and the delivery shell in email-template.html.

Render the pastel palette into all infographic panels, including the cover, chart backgrounds, labels and warnings. The cover is light lavender with dark text; use lavender, rose, sky and mint section accents. Prior dark-green covers and lime accents are superseded.

Read theme.json and email-template.html from the current main branch before producing a weekly email. Replace every template placeholder, escape text values and use only verified source URLs in sources_html. The template has four numbered inline-image slots; adapt the number only when content needs it. Each cid must match a multipart/related image part. Keep original data dates and actual report date distinct from the design update date.

The HTML email uses bgcolor plus inline background-color as solid fallbacks. Gradients are decorative enhancements; all information must remain readable without gradients, backdrop filters or external fonts. Links use #5B4B8A. Body width is at most 720px and images use width:100%;height:auto. Keep recipients and send logs out of this public repository. Updating visual styles alone does not create new market observations or imply an email was sent.
