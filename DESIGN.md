# AI Bubble Monitor — Pastel research

The user-selected pastel reference was applied on 2026-12-18. The website, weekly infographic and Gmail body use the same palette. `theme.json` is the shared token reference; `email-template.html` is the delivery shell. Keep this palette when updating weekly data.

## Visual direction

Use ivory #FDFBF9 with soft rose, sky, lavender and mint radial backgrounds. Cards are white or gently tinted, with 24px corners and a subtle purple shadow. Text is deep violet gray #3B384A. Important metadata uses #6B657B instead of the reference's low-contrast decorative #8E8A9E. Preserve current dashboard sections, data dates, chart definitions and interactions.

The six chart colors in theme.json have at least 4.7:1 contrast on white. Use them for lines, points and colored labels, with light tints for fills. Keep distinct series labels, focus states, actual observation dates, missing-data gaps and semantic inventory phases. Do not assign an investment judgment solely from a positive or negative number.

## Responsive layout

At desktop widths, preserve the overview grid, metrics and news cards. At narrow widths, stack panels and allow wrapped controls. At widths below 360px, stack the three supply-chain KPI cells. Keep the Ramp chart's internal horizontal scroll wrapper rather than clipping the chart or allowing page-wide overflow. Preserve the existing map controls and keyboard interaction.

## Weekly infographic and Gmail

Render the pastel palette into all infographic panels, including the cover, chart backgrounds, labels and warnings. The cover is light lavender with dark text; use lavender, rose, sky and mint section accents. Prior dark-green covers and lime accents are superseded.

Read theme.json and email-template.html from the current main branch before producing a weekly email. Replace every template placeholder, escape text values and use only verified source URLs in sources_html. The template has four numbered inline-image slots; adapt the number only when content needs it. Each cid must match a multipart/related image part. Keep original data dates and actual report date distinct from the design update date.

The HTML email uses bgcolor plus inline background-color as solid fallbacks. Gradients are decorative enhancements; all information must remain readable without gradients, backdrop filters or external fonts. Links use #5B4B8A. Body width is at most 720px and images use width:100%;height:auto. Keep recipients and send logs out of this public repository. Updating visual styles alone does not create new market observations or imply an email was sent.
