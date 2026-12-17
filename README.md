# Langley Park NAP tool

Single-file tool (`index.html`) for the Langley Park Neighborhood Action Plan: work plan, NAP workbook, evidence needs, evidence explorer, Partner Ecosystem map, and NAP drafting.

- Data: Supabase project `rc-pipeline` (casa_ tables), read and written from the browser with the publishable key.
- Partner Ecosystem tab: reads the casa_partner_* tables; organizations can be added with the "Add organization" form. Contact details are never read by the tool.
- Hosting: GitHub Pages, served from the root of the main branch.
