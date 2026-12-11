# Applied visual system

Query: `barbershop appointment booking --design-system -f markdown`. Original output retained in ui-ux-pro-max-output.md. Palette uses every semantic value unchanged; heading/body Inter. Reference owns layout, hierarchy, sizing and motion; tool funnel/layout/effect suggestions are reference_owned. On-media text uses the returned card white; scrims use returned foreground navy with opacity. These are semantic role mappings, no alternate palette.

| Field | Implemented | Authority |
|---|---|---|
| Primary | #0284C7 | adopted |
| Secondary | #0EA5E9 | adopted |
| CTA | #059669 with #000000 text | adopted |
| Background | #F0F9FF | adopted |
| Text | #0F172A | adopted |
| Card | #FFFFFF | adopted |
| Muted text | #475569 | adopted |
| Heading/body | Inter 400/600/700/800 | adopted |
| Section geometry/motion | Porem blueprint | reference_owned |

Local Inter font comes from Google Fonts. Theme tokens are packages/config-tailwind; components use semantic classes.

## Required contrast exception

Original primary#0284C7 on paper#F0F9FF measures3.84:1, below4.5 for12px labels. Keep original primary for filled/ring roles; add primaryink#0369A1 for readable foreground labels (5.57:1). This is an objective minimum contrast correction, not aesthetic reselection. CTA#059669 with tool-selected black text measures5.57:1.
