# Companies

Registry of company boards the daily poller reads. One row per board.

- The user can add rows by hand at any time. The weekly discovery run appends validated rows automatically.
- Format: `| Company | Vendor | Slug | Added | Source |`
- `Vendor` must be a key in `brain/companies/vendors.md` (greenhouse, lever, ashby, workable, recruitee, smartrecruiters, breezy).
- `Slug` is the board identifier in the board URL: `jobs.ashbyhq.com/posthog` gives `posthog`, `boards.greenhouse.io/stripe` gives `stripe`, `tether.recruitee.com` gives `tether`.
- Duplicate rows by vendor + slug are skipped. Dead boards (404 on two polls) move to `## Retired` with the date; never delete rows.

## Boards

| Company | Vendor | Slug | Added | Source |
|---|---|---|---|---|
| PostHog | ashby | posthog | 2026-12-17 | seed |
| Stripe | greenhouse | stripe | 2026-12-17 | seed |
| Tether | recruitee | tether | 2026-12-17 | seed |
| Uvation | breezy | uvation | 2026-12-17 | seed |
| 8thlightrebuild | greenhouse | 8thlightrebuild | 2026-12-20 | disc 2026-12-20 |
| Affirm | greenhouse | affirm | 2026-12-20 | disc 2026-12-20 |
| Alphasights | greenhouse | alphasights | 2026-12-20 | disc 2026-12-20 |
| BaubleBar | greenhouse | baublebar | 2026-12-20 | disc 2026-12-20 |
| Encoura | greenhouse | encoura | 2026-12-20 | disc 2026-12-20 |
| Energyhub | greenhouse | energyhub | 2026-12-20 | disc 2026-12-20 |
| GHX | greenhouse | globalhealthcareexchangeinc | 2026-12-20 | disc 2026-12-20 |
| GitLab | greenhouse | gitlab | 2026-12-20 | disc 2026-12-20 |
| Reddit | greenhouse | reddit | 2026-12-20 | disc 2026-12-20 |
| Smartsheet | greenhouse | smartsheet | 2026-12-20 | disc 2026-12-20 |
| Warp | greenhouse | warp | 2026-12-20 | disc 2026-12-20 |
| Gauntlet | lever | gauntlet | 2026-12-20 | disc 2026-12-20 |
| Iheartjane | lever | iheartjane | 2026-12-20 | disc 2026-12-20 |
| Mechanical Orchard | lever | mechanicalorchard | 2026-12-20 | disc 2026-12-20 |
| Supermove | lever | supermove | 2026-12-20 | disc 2026-12-20 |
| Ashby | ashby | ashby | 2026-12-20 | disc 2026-12-20 |
| Checkly | ashby | checkly | 2026-12-20 | disc 2026-12-20 |
| Cloudlinux | workable | cloudlinux-1 | 2026-12-20 | disc 2026-12-20 |
| Fuse Energy | workable | fuseenergy | 2026-12-20 | disc 2026-12-20 |
| Huggingface | workable | huggingface | 2026-12-20 | disc 2026-12-20 |
| Scalepex | workable | scalepex | 2026-12-20 | disc 2026-12-20 |
| Cyberarrow | recruitee | cyberarrow | 2026-12-20 | disc 2026-12-20 |
| Holepunch | recruitee | holepunch | 2026-12-20 | disc 2026-12-20 |
| Shortpoint | recruitee | shortpoint | 2026-12-20 | disc 2026-12-20 |
| BloKchain Talent, LLC | smartrecruiters | BloKchainTalentLLC | 2026-12-20 | disc 2026-12-20 |
| Cielo Projects | smartrecruiters | CieloProjects | 2026-12-20 | disc 2026-12-20 |
| Crunch | smartrecruiters | Crunch2 | 2026-12-20 | disc 2026-12-20 |
| Konecranes | smartrecruiters | Konecranes | 2026-12-20 | disc 2026-12-20 |
| Mirantis | smartrecruiters | Mirantis | 2026-12-20 | disc 2026-12-20 |
| Sutherland | smartrecruiters | Sutherland | 2026-12-20 | disc 2026-12-20 |
| VTekis Consulting LLP | smartrecruiters | VTekisConsultingLLP | 2026-12-20 | disc 2026-12-20 |
| Blenderbox | breezy | blenderbox | 2026-12-20 | disc 2026-12-20 |
| Continued | breezy | continued | 2026-12-20 | disc 2026-12-20 |
| Edfinity | breezy | edfinity | 2026-12-20 | disc 2026-12-20 |
| Euler | breezy | euler | 2026-12-20 | disc 2026-12-20 |
| Kiddiekredit | breezy | kiddiekredit | 2026-12-20 | disc 2026-12-20 |
| Mind Computing | breezy | mind-computing | 2026-12-20 | disc 2026-12-20 |
| Ninjaholdings | breezy | ninjaholdings | 2026-12-20 | disc 2026-12-20 |
| Serious Development | breezy | serious-development | 2026-12-20 | disc 2026-12-20 |
| Vetsez | breezy | vetsez | 2026-12-20 | disc 2026-12-20 |
| Voodoo | ashby | voodoo | 2026-12-21 | disc-google 2026-12-21 |
| BJAK | ashby | bjakcareer | 2026-12-21 | disc-google 2026-12-21 |
| Bags.fm | ashby | bagsfm | 2026-12-21 | disc-google 2026-12-21 |
| Singular | ashby | singular | 2026-12-21 | disc-google 2026-12-21 |
| Back Market | ashby | backmarket | 2026-12-21 | disc-google 2026-12-21 |
| HyperHug | ashby | hyperhug | 2026-12-21 | disc-google 2026-12-21 |
| Sirius | ashby | thesirius | 2026-12-21 | disc-google 2026-12-21 |
| Sensor Tower | ashby | sensor-tower | 2026-12-21 | disc-google 2026-12-21 |
| Phonely | ashby | phonely | 2026-12-21 | disc-google 2026-12-21 |
| Finvari | ashby | finvari | 2026-12-21 | disc-google 2026-12-21 |
| Remarcable | ashby | remarcable-inc | 2026-12-21 | disc-google 2026-12-21 |
| South Geeks | ashby | southgeeks | 2026-12-21 | disc-google 2026-12-21 |
| Truelogic | ashby | truelogic | 2026-12-21 | disc-google 2026-12-21 |
| Lingaro Group | lever | lingarogroup | 2026-12-21 | disc-google 2026-12-21 |
| Xsolla | lever | xsolla | 2026-12-21 | disc-google 2026-12-21 |
| Jobgether | lever | jobgether | 2026-12-21 | disc-google 2026-12-21 |
| Lever Education | lever | leverdemo193 | 2026-12-21 | disc-google 2026-12-21 |

## Retired

(no retired boards yet)
