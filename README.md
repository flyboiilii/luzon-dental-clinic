# Luzon Dental Clinic - unofficial website preview

A bilingual preview site for Luzon Dental Clinic (عيادة لوزان للأسنان), Sharjah, Al Majaz (Al Khan Street), United Arab Emirates. English at `/`, Arabic at `/ar`. Made for the clinic's review only. Not the clinic's official site, and not indexed.

Every page carries `noindex, nofollow, nocache` and a visible bilingual line saying it is an unofficial preview made for the clinic's review and not the clinic's official site. The footer credits the page to Hady Ashraf.

## Facts and sources (checked 17 December 2026)

| Fact on the site | Value used | Source |
| --- | --- | --- |
| Clinic name | Luzon Dental Clinic (عيادة لوزان للأسنان) | The clinic's public Google listing |
| Area | Sharjah, Al Majaz (Al Khan Street), United Arab Emirates | Google listing |
| Address | Al Medfaa Building, unit M03, Al Khan Street, Al Majaz, Sharjah. Plus code 89HF+X3. | Google listing address field |
| Phone | +971 52 335 8835 | Google listing |
| WhatsApp | +971 52 335 8835 (wa.me/971523358835) | The clinic listing points its own chat link at +971 55 433 7161. Opening wa.me on that number shows no WhatsApp Business name, only the bare number, so the button uses +971 52 335 8835, which opens a WhatsApp Business profile named "Luzon Dental Clinic" (checked 17 December 2026). |
| Google rating | 4.9 from 89 reviews | Google listing, read 17 December 2026 |
| Opening hours | Sunday to Tuesday 14:00 to 22:00, Wednesday 11:00 to 22:00, Thursday 12:00 to 22:00, Friday 14:00 to 22:00, Saturday 13:00 to 22:00 | Google listing hours panel, read 17 December 2026 |
| Treatments | The twelve treatments on the page were carried over from the earlier build of this page, which recorded them as the clinic's own published list. They were not re-verified against a live clinic page in this pass. | As recorded |
| Photographs | Listing photographs only | The hero photograph and the three room photographs are the clinic's own photographs from its public Google listing, captioned on the page as exactly that. |
| Review quote | One review, Arabic as written plus our English translation | Amane Khattab, 5 stars, 3 weeks before 17 December 2026, about root canal treatment, a crown and an extraction. Arabic as written on the listing, with our English translation labelled as ours. |
| Review topics | Dr. Rawan 11, Dr. Ramzi 10, clinic cleanliness 11, reception team 7 | The grouped topics on the clinic's Google reviews panel, read in the English listing on 17 December 2026. Only the topics shown on the panel are used; the labels are the listing's own. |
| Owner posts | None on the listing | The listing's place panel carries no owner posts, updates or offers section (checked 17 December 2026). |
| Arabic numerals | Arabic-Indic throughout, unbreakable | Every Arabic-Indic numeral run is wrapped in a span with class nw at render, and a build gate fails if any bare run survives in the body. Phone numbers, plus codes and unit numbers stay in Latin digits. |

## Deliberately left out

- No price, no warranty, no certification, no doctor invented. Nothing on the page claims a result.
- No stock photography, no illustration captioned as the clinic.
- No before/after pairs presented as this clinic's cases. The pairs on the page are generated illustrations and are captioned as illustrations.

## What changed in this upgrade

- The WhatsApp button was pointing at +971 55 433 7161, the listing chat link with no business name. Corrected to the business-verified line.
- Typography brought to the current template and the font files re-pointed inside this repository instead of the earlier build's folder.
- One review added in the patient's own Arabic with our English translation marked as ours.
- Arabic route: Arabic disclaimer first, hours ranges no longer broken by bidi, one numeral system for the rating row, letter-spacing removed from Arabic text, and the hours summary under the rating enlarged on phones.

## Build

Single-page static export of the `drahmedelhoshy` dental template (Next.js, `output: "export"`), served from this repository on GitHub Pages with `basePath` set to `/luzon-dental-clinic`. Typography follows the current template: Hanken Grotesk for Latin body, IBM Plex Sans Arabic for Arabic body, Amiri for Arabic display, Instrument Serif for Latin display. Fonts are self-hosted in `fonts/`.
