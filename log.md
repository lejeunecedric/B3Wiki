# B3Wiki Log

> Reverse-chronological record of all wiki actions (newest first).
> Format: `## YYYY-MM-DD` headings, most recent first (OKF §9).

## 2026-11-30

* **Ingest**: Reuben Wilson + Big John Patton (2 new sources)
  - Ingested raw/articles/wikipedia-reuben-wilson.md (sha256 5eec358f…, oldid 1298067156) and raw/articles/wikipedia-john-patton.md (sha256 be8da835…, oldid 1362968542); hashes verified under the body.lstrip() convention.
  - Cross-checked both articles' key dates against their own cited references before writing: NPR obituary (Wilson, 2023-06-05: born April 9, 1935 Mounds OK; died May 26, 2023 Harlem, lung cancer, aged 88) and AllMusic bio (Patton: July 12, 1935 Kansas City – March 19, 2002 Montclair NJ).
  - Created entities/players/reuben-wilson.md — Blue Note run 1968–71 (*On Broadway* → *Set Us Free*), Groove Merchant/Cadet second acts, *Got to Get Your Own* (1975), 1990s revival via hip-hop sampling (Nas's "Memory Lane") and UK acid-jazz DJs; born/died in frontmatter.
  - Created entities/players/big-john-patton.md — Lloyd Price R&B apprenticeship (1954–59) → organ trio 1959 → Ike Quebec/Grant Green Blue Note run (*Along Came John* 1963 → *Accent on the Blues* 1969), John Zorn comeback, UK acid-jazz embrace; born/died in frontmatter. Both resolve below-threshold marks from the 2026-10-26 entity-extraction pass (each now 2 sources: dedicated Wikipedia article + prior vinyldiscovery roster citation).
  - Files updated: queries/b3-beyond-jimmy-smith.md (channel-1 wikilinks for Patton & Wilson, open-threads note, updated → 2026-11-30), entities/labels/blue-note-records.md (Patton + Wilson wikilinks), entities/labels/groove-merchant.md (Wilson wikilink), index.md (Players +2, total 87 → 89).
  - Lint: 0 issues (89 wiki pages; 4 known LANG false positives).


## 2026-11-23

* **Ingest**: Shirley Scott (2 new sources)
  - Ingested raw/articles/wikipedia-shirley-scott.md (Wikipedia) and raw/articles/npr-shirley-scott-queen-of-organ.md (NPR Jazz Night in America, 2015-10-29 — Ortlieb's Jazzhaus mentorship); sha256 verified under the body.lstrip() convention.
  - Created entities/players/shirley-scott.md — Philadelphia "Queen of the Organ" (1934–2002); born/died in frontmatter from the sources. Cross-linked from queries/b3-beyond-jimmy-smith.md (soul-jazz legion) and index.md (Players, total 86 → 87).
  - Resolves the "Shirley Scott" below-threshold note from the 2026-10-26 entity-extraction pass (now 2 dedicated sources).
  - scripts/lint.py updated for the OKF v0.3 house style: counts markdown bundle-path links ([Text](/entities/x/slug.md)) alongside legacy [[wikilinks]]; root /index.md & /log.md allowed as link targets; OKF-MAPPING.md treated as literal-example doc; entities/references/* exempt from the required `sources:` field. Was reporting 90 stale false issues post-migration; now clean.
  - Lint: 0 issues (87 wiki pages; 4 known LANG false positives). okflint: 0 errors, 0 warnings.

## 2026-11-20

* **Update**: OKF v0.3 conformance pass (full bundle re-conversion)
  - `scripts/to_okf.py` + `scripts/okflint.py` upgraded to spec v0.3: `^[raw/…]` markers now emit `[^id]` footnotes keyed to `sources[].id` (§5.1, replacing the v0.1-style numbered `# Citations`); legacy `timestamp` key dropped (`updated` → `generated.at`, §5.2); root `index.md` gains §8.1 bundle metadata (`title`, `description`, `license: CC-BY-SA-4.0`); `okf_version: "0.3"`.
  - Result: 169 files, 0 errors, 0 warnings. Decision record: OKF-MAPPING.md.

## 2026-11-16

* **Ingest**: Larry Young (2 new sources)
  - raw/articles/wikipedia-larry-young.md (sha256 fbadf502d9424663…)
  - raw/articles/allmusic-larry-young.md (sha256 930e3202a868687a…; Ron Wynn biography section only, extracted from the AllMusic artist page)
* **Create**: Larry Young
  - entities/players/larry-young.md — closes the biggest remaining gap in the soul-jazz legion (named in b3-beyond-jimmy-smith since the first pass). Born 1940-10-07 Newark, died 1978-03-30 NYC (Wikipedia + AllMusic agree); Prestige soul-jazz start, Coltrane-influenced Blue Note run (Into Somethin' 1964/65, Unity), Tony Williams Lifetime + Bitches Brew fusion, cause of death noted as unclear. confidence: high for dates/bio spine.
  - Files updated: queries/b3-beyond-jimmy-smith.md (larry-young wikilink in channel 1 + open-threads note; updated date bumped), index.md (Players +1, count 85 → 86).
* **Lint**: 0 issues
  - scripts/lint.py: clean; 86 pages. Pre-existing LANG false-positives only.

## 2026-11-09

* **Ingest**: clonewheel transition (2 new sources)
  - raw/articles/sos-korg-cx3-2001.md (sha256 a56a7c3cec37a845…; Gordon Reid's Sound on Sound review, Jan 2001)
  - raw/articles/sos-hammond-xk-5-2018.md (sha256 cbe8649c99946ffd…; Hugh Robjohns' Sound on Sound review, Jan 2018)
* **Create**: queries/clonewheel-transition.md + Hammond XK-5
  - queries/clonewheel-transition.md — resolves the last open thread from b3-beyond-jimmy-smith: three-wave transition story (analog clones 1979 → DSP modeling 2001 → touch/key-feel race 2002–2016). confidence: medium (two journalistic reviews + Wikipedia background).
  - entities/instruments/hammond-xk-5.md — new page (released: 2016, year-only; MTW I engine, bespoke keybed/3-contact system, full drawbars, Heritage system, FW 3.0 April 2018).
  - entities/instruments/korg-cx-3.md updated: New CX-3 2001 physical-modeling section from the SoS review; source + updated date bumped.
  - entities/instruments/hammond-xk-3.md updated: XK-3C year flagged (SoS says 2007 vs Wikipedia-derived 2008, ±1 uncertainty noted); successor wikilink; External links section added.
  - queries/b3-beyond-jimmy-smith.md: clonewheel-transition thread marked done. index.md +2 entries, count 83 → 85.
* **Lint**: 0 issues
  - scripts/lint.py: clean; 85 pages. Pre-existing LANG false-positives only (die/le/les/un/la/der inside English prose).

## 2026-11-02

* **Ingest**: gospel lineage + Dr. Lonnie Smith source pass (2 new sources)
  - raw/articles/npr-hammond-gospel-hit-train.md (sha256 f71a85d016193a72…; NPR Weekend Edition, Anne Ford, Jan 2016 — First Church of Deliverance, Clarence Cobbs 1939, Jerry Welch parts inventory)
  - raw/articles/nprillinois-dr-lonnie-smith-obituary.md (sha256 ff9ca85bbda455cd…; NPR, Sept 29 2021 — obituary, Blue Note run, A Tribe Called Quest sampling)
* **Create**: queries/hammond-gospel-lineage.md
  - Resolves the "gospel lineage warrants its own query page" open thread. Chicago 1939 entry point via radio pastor Clarence Cobbs; church→jazz pipeline (Wild Bill Davis, Jimmy Smith); modern continuation (Cory Henry); retreat + Jerry Welch parts-story. confidence: medium (journalistic sources, no scholarly backup yet).
  - entities/players/dr-lonnie-smith.md updated: Legacy section (death, hip-hop sampling), obituary source, External links added; updated date bumped. Resolves the "Dr. Lonnie Smith source pass" thread.
  - queries/b3-beyond-jimmy-smith.md: open threads updated (Lonnie done, gospel done; clonewheel-transition query still open). index.md +1 entry, count 82 → 83.
  - Note: attempted hammondorganco.com Hall of Fame page for Lonnie Smith — URL 404, skipped.

## 2026-10-26

* **Ingest**: Charles Earland + Emerson's L-100 rig (2 new sources)
  - raw/articles/wikipedia-charles-earland.md (sha256 63428e013a748775…)
  - raw/articles/musicradar-emerson-rig.md (sha256 10414112339fa287…; Geary Yelton's MusicRadar/EMEAPP feature with Al Goff interview)
* **Create**: Charles Earland + Hammond L-100
  - entities/players/charles-earland.md — resolves the long-standing open thread ("Earland has no page yet"); born 1941-05-24, died 1999-12-11; McGriff combo, Lou Donaldson, Prestige run, "Let The Music Play".
  - entities/instruments/hammond-l-100.md — resolves the candidate mark from the entity-extraction pass (2nd source found); economy spinet with M-100, no verified launch year in sources so no released: field; Emerson's stunt organ, wailing switch mod, burned Boston survivor at EMEAPP.
  - Files updated: entities/players/keith-emerson.md (L-100 wikilink + EMEAPP line + source; loaner corrected grandmother→father per sources), entities/players/jimmy-mcgriff.md (Earland wikilink), queries/b3-beyond-jimmy-smith.md (open threads updated: Earland done, McDuff stale note cleared), index.md (2 entries, count 80 → 82).

## 2026-10-21

* **Newsletter**: external new releases
  - NEW RELEASES = actual records released this week, curated from the reference outlets (Colemine, out Oct 23) into content/newsletters/new-releases.md; script includes it verbatim
  - Masthead configurable via WIKI_TITLE env
  - Regenerated 261021 issue
* **Newsletter**: this week, long ago
  - Section renamed to "This week, long ago"; now includes album release anniversaries (full dates in frontmatter, current week, last 60 years)
  - No verified in-window album this week; near-misses noted (Head Hunters 26 Oct 1973, Shaft chart entry 16 Oct 1971, Caravanserai 11 Oct 1972)

## 2026-10-20

* **Create**: Wiki initialized
  - Domain: the Hammond organ (history, technology, people, Leslie ecosystem, modern emulations)
  - Structure created: SCHEMA.md, index.md, log.md, raw/articles/, entities/, concepts/, comparisons/, queries/
* **Ingest**: Wikipedia: Hammond organ
  - raw/articles/wikipedia-hammond-organ.md (sha256 6f07d336b8e0…)
  - Files created: entities/laurens-hammond.md, entities/hammond-organ-company.md, entities/hammond-b3.md, entities/jimmy-smith.md, concepts/tonewheel-generator.md, concepts/drawbars.md, concepts/harmonic-percussion.md, concepts/vibrato-chorus.md
* **Ingest**: Wikipedia: Leslie speaker
  - raw/articles/wikipedia-leslie-speaker.md (sha256 0c0b4be20ea4…)
  - Files created: entities/donald-leslie.md, entities/leslie-speaker.md
* **Restructure**: Entity subfolders
  - entities/ split into instruments/ (hammond-b3, leslie-speaker), players/ (jimmy-smith), manufacturers/ (hammond-organ-company), people/ (laurens-hammond, donald-leslie)
  - SCHEMA.md updated with the subfolder convention; index.md regrouped by kind
  - Wikilinks use bare slugs, so no cross-page link changes needed
* **Ingest**: Hammond Organ Co.: The Hammond Story
  - raw/articles/hammondorganco-hammond-story.md (sha256 22e6f1c73177…)
  - Updated: entities/laurens-hammond.md, entities/donald-leslie.md (vendor-source corroborations, Jesse Crawford / First Church of Deliverance notes)
* **Ingest**: Wikipedia: Clonewheel organ
  - raw/articles/wikipedia-clonewheel-organ.md (sha256 eba6d772...)
  - Files created: concepts/clonewheel-organ.md, entities/instruments/korg-cx-3.md, entities/instruments/roland-vk-7.md, entities/instruments/hammond-xk-3.md, entities/instruments/nord-c2d.md, entities/manufacturers/korg.md, entities/manufacturers/roland-corporation.md, entities/manufacturers/clavia.md, entities/manufacturers/suzuki-musical-instrument.md
  - Files updated: entities/hammond-organ-company.md (-> suzuki-musical-instrument cross-link was implicit, no body change required this run)
* **Ingest**: Wikipedia: Jimmy Smith (musician)
  - raw/articles/wikipedia-jimmy-smith.md (sha256 ad95f5e9...)
  - Files updated: entities/players/jimmy-smith.md (birth date corrected from 1925 to 1928, full career timeline + influence lineage added)
  - Files created: entities/players/wild-bill-davis.md (2+ source threshold met: jimmy-smith wiki + hammondorganco-hammond-story)
* **Lint**: 0 broken wikilinks, 1 pass
  - Verified all new [[wikilinks]] point to existing pages.
  - All new pages have >= 2 outbound [[wikilinks]] except wildcard check below.
  - Total pages: 11 -> 19.
* **Lint**: orphan + index-completeness fix
  - comparisons/b3-vs-a100 and comparisons/b3-vs-c3 had been added previously with no inbound links and no index entry (both flagged as orphans).
  - Added ## Comparisons section to index.md with one-line summaries.
  - Appended inbound [[wikilinks]] from entities/instruments/hammond-b3.md.
  - Re-run lint: 0 broken wikilinks, 0 orphans, 0 thin pages, all tags in taxonomy. Page count: 22.
* **Create**: Comparison pages: Hammond models and rivals
  - comparisons/b3-vs-c3.md — same generator, different cabinet; covers B-2/C-2 and RT-3 lineage
  - comparisons/b3-vs-a100.md — self-contained B-3 with internal amp/speakers
  - comparisons/b3-vs-combo-organs.md — B-3 vs Vox Continental & Farfisa Compact/FAST (web research: Wikipedia Vox Continental, Farfisa)
  - comparisons/b3-vs-clonewheels.md — B-3 vs Korg CX-3 (1979/2001), Roland VK-7, Nord C series, Hammond-Suzuki XK-3/New B-3 (web research: Wikipedia Korg CX-3, Nord C Series)
  - index.md: added the two missing comparison entries; page count 22 -> 24
* **Create**: 5 entity pages + 1 query page
  - Files created: entities/players/jimmy-mcgriff.md, entities/players/dr-lonnie-smith.md, entities/players/jon-lord.md, entities/players/brian-auger.md, entities/labels/hammondbeat.md (new labels/ subfolder), queries/b3-beyond-jimmy-smith.md
  - Sources used: wikipedia-jimmy-mcgriff, wikipedia-dr-lonnie-smith, wikipedia-jon-lord, wikipedia-brian-auger, wikipedia-hammondbeat; query page synthesizes NPR Blog Supreme, vinyldiscovery, organissimo BFT-66 with provenance markers
  - index.md updated (Players, new Labels section, Queries)
* **Ingest**: Doctor Mix + 4 Wikipedia player articles
  - raw/articles/doctormix-rarest-hammond.md (sha256 a3e7e265...) — Brian Auger's stealth C3, Keyboard Specialties, Lombardi, 50/60 Hz
  - raw/articles/wikipedia-john-medeski.md, wikipedia-joey-defrancesco.md, wikipedia-barbara-dennerlein.md, wikipedia-booker-t-jones.md
* **Create**: 6 pages: portables concept, Lombardi, 4 modern players
  - concepts/portable-hammonds.md — factory portables (Hammond Portable B-3mk2, 2019 Porta-B, per NAMM 2019 demos/b3guys) vs chops (Keyboard Specialties stealth organ, Bertram music Germany [confidence: low, classified-listing evidence only], Oakland Chop tradition); the 50/60 Hz cycle problem; ~425 lb weight
  - entities/people/renato-lombardi.md — Italian engineer: resistor fix (~¼ output level), free PA stacks ("I already sold this three times"), built Auger's amp, fitted replacement power unit after the 220V socket accident
  - entities/players/john-medeski.md, joey-defrancesco.md (incl. acquisition of Jon Lord's modified Hammond per Wikipedia Hammond organ article citing Vail 2002), barbara-dennerlein.md, booker-t-jones.md
  - Updated: entities/players/brian-auger.md (new "The Italian sound" section), queries/b3-beyond-jimmy-smith.md (open threads: wild-bill-davis and joey-defrancesco now exist; Jack McDuff still pending), index.md (Players/People/Concepts sections)
  - Total pages: 30 -> 36
* **Lint**: wikilink + index check
* **Create**: Landmark Hammond albums query
  - queries/hammond-landmark-albums.md — Deep Purple (Lord: In Rock/Fireball/Machine Head/Burn, Marshall-driven C-3), ELP (Emerson: debut/Tarkus/Trilogy/Brain Salad Surgery, L-100 + Moog), Mother Earth (disambiguated: US Tracy Nelson band, organist Mark Naftalin, confidence low-medium; British band = 1990s acid jazz, Bryn Barklam), Santana (Rolie: 1969/Abraxas/III).
  - Raw ingested: 10 files in raw/articles/ (9 wikipedia-*, rockasteria-mother-earth-living-with-animals) with source_url/ingested/sha256 frontmatter.
  - entities/players/jon-lord.md: added Discography highlights line linking the query.
  - index.md: Queries entry added; page count fixed to actual (38 .md pages).
  - Lint: 0 broken wikilinks; query page has 3+ inbound links. Pre-existing orphans (booker-t-jones, barbara-dennerlein, b3-vs-combo-organs) left for the in-flight agent owning them.
  - Re-run lint: 0 broken wikilinks, 0 orphans, 0 pages missing from index, all tags in taxonomy.
  - One pre-existing false positive noted: path-style [[comparisons/...|alias]] links in hammond-b3.md resolve correctly.
  - Page count verified by find: 37 (index updated 36 -> 37).
* **Ingest**: Eddy Louiss (Wikipedia FR + EN) + revival-scene sources
  - raw/articles/wikipedia-eddy-louiss.md (sha256 f5e2e06dbd5c…; fr-Wiki main, en-Wiki stub confirms)
  - raw/articles/wikipedia-james-taylor-quartet.md (9b65cd5a9723…)
  - raw/articles/linkquartet-lastfm-apollonegri.md (d74395a7629e…; Last.fm wiki + apollonegri.com + IAJO)
  - raw/articles/men-from-spectre-allmusic-discogs.md (40bc5baf6f7c…)
  - raw/articles/leslie-overdrive-blog-allmusic.md (7c2714aa028d…)
* **Create**: Eddie→Eddy Louiss + Hammondbeat/acid-jazz revival wave
  - entities/players/eddy-louiss.md (note: the correct spelling is "Eddy", b. 1941 not 1943 per both Wikipedias; task brief's "1943–2015" and Eddy Mitchell claim were wrong — he is famous for 13 years with Claude Nougaro; "Eddie Louiss Project"/"Organ Explosion" albums not found in either Wikipedia discography)
  - entities/bands/ (new subfolder, added to SCHEMA.md): james-taylor-quartet.md, link-quartet.md, men-from-spectre.md (contradicted country: DE vs CH, flagged), leslie-overdrive.md
  - entities/players/paolo-negri.md
  - Files updated: entities/labels/hammondbeat.md (Roster section + wikilinks, sources bumped), queries/b3-beyond-jimmy-smith.md (channel 3 expanded; acid-jazz wave covered; Jack McDuff still pending), index.md (Bands subsection, 2 new Players, count 37→47)
  - Not given pages (weak single-source): Phat Fred, Sven Hammond Soul, The Special Agents, Low Fidelity Jet-Set Orchestra, The Dansettes etc. — listed roster-only on the label page
  - Lint: 0 broken wikilinks, 0 orphans (meta-file "[[wikilinks]]" literals in log/SCHEMA/README are false positives). Page count 37→47 (wiki .md excl raw).
* **Ingest**: modern organ scene sources (5)
  - raw/articles/wikipedia-delvon-lamarr-organ-trio.md (sha256 8d50b28a3b9c…)
  - raw/articles/wikipedia-cookin-on-3-burners.md (sha256 e61253dd7b18…)
  - raw/articles/flophouse-the-pulitzers-honk-honk.md (sha256 63aa33545207…)
  - raw/articles/bandcampdaily-parlor-greens-emeralds.md (sha256 5641a7739b59…)
  - raw/articles/sfjazz-cory-henry-funk-apostles.md (sha256 c3c1b6830ad7…)
* **Create**: The modern organ scene (7 pages)
  - entities/bands/delvon-lamarr-organ-trio.md, entities/players/delvon-lamarr.md
  - entities/bands/parlor-greens.md, entities/players/jimmy-james.md — user's "Jimmy James new trio" confirmed: Parlor Greens (Colemine, 2025, Emeralds)
  - entities/bands/the-pulitzers.md — VERIFIED but corrected: Dutch (not French) Hammond funk quartet, Frank Montis, Honk Honk (Zip Records, 2023)
  - entities/players/cory-henry.md (Cory Henry & The Funk Apostles, Divine Time 2025)
  - entities/bands/cookin-on-3-burners.md ("This Girl"/Kungs; Cookin' the Books 2025)
  - queries/modern-organ-scene.md — synthesis: labels (Colemine/Karma Chief, Zip, Soul Messin'), streaming/KEXP discovery, 60s-trio differences
  - index.md: 7 new entries; page count 47 -> 54
* **Restructure**: players folder audit
  - Intruder removed: entities/players/jimmy-james.md → entities/people/jimmy-james.md (guitarist, not an organist; note added in page + rule clarified in AGENTS.md §7)
  - All other 14 player pages verified: organists only
* **Ingest**: labels, manufacturers, landmark albums (13 new sources)
  - raw/articles/wikipedia-{blue-note-records, stax-records, verve-records, groove-merchant, farfisa, vox, rocky-mount-instruments, marshall-amplification, brain-salad-surgery, back-at-the-chicken-shack}.md
  - raw/articles/colemine-records-about-us.md + grammy-colemine-15-years.md (no Wikipedia article for Colemine)
  - raw/articles/ziprecords-nl-about.md (no Wikipedia article for Zip Records)
* **Create**: entity gap-fill: 6 labels, 4 manufacturers, 5 landmark albums
  - labels/: blue-note-records, stax-records, verve-records, colemine-records (Karma Chief covered inside), groove-merchant, zip-records — all with 2+ wiki citations except stax (1, but Booker T. page central) and marshall (per task brief)
  - Pilgrimage NOT created: only 1 wiki citation (dr-lonnie-smith) — below threshold
  - manufacturers/: farfisa, vox, rmi (Wikipedia title is "Rocky Mount Instruments"), marshall-amplification
  - albums/ (new): machine-head, abraxas, brain-salad-surgery, back-at-the-chicken-shack (chosen over The Sermon! — has its own Wikipedia article), i-told-you-so
  - frontmatter dates per AGENTS.md §9: founded: on labels/manufacturers, released: on albums (Machine Head 1972-03-30, Abraxas 1970-09-23, BSS 1973-12-07, Chicken Shack 1963 year-only, I Told You So 2021-01-29)
  - _index.md files created for all 7 entity subfolders; labels/manufacturers/albums fully populated
  - index.md: Labels/Manufacturers entries + new Albums section; count 54 -> 66
* **Lint**: 0 issues (66 wiki pages)
  - lint.py: _index.md files now treated as meta-files (excluded from slugs/FRONT/orphan checks)
  - 4 LANG warnings are false positives ("die" in book title, French/Dutch names) — allowed
* **Entities/references**: 4 new reference pages
  - Added entities/references/: magazines, blogs, radio-stations, youtube-channels (Hammond/organ sources for ingestion)
  - index.md updated (References section; total 66 -> 70)
* **Create**: entity-extraction pass (9 pages)
  - Scanned all 50 raw/articles sources + existing entity pages for entities cited without pages.
  - Created: players/keith-emerson, players/gregg-rolie, players/jack-mcduff, players/don-patterson, players/richard-groove-holmes, bands/mother-earth, people/mark-naftalin, manufacturers/crumar, albums/living-with-the-animals — all 2+ source citations (McDuff: 6+ sources).
  - Note: keith-emerson's first organ was an L-100 (single-source) — candidate: hammond-l-100 if a second source turns up. McDuff/Patterson/Holmes birth-death dates left out of frontmatter (unverified from ingested sources, per AGENTS.md §9).
  - Jack McDuff dedup: resolves the long-pending "Jack McDuff still pending" thread from the Eddy Louiss session log.
  - Files updated: entities/players/jon-lord.md (McDuff wikilink), queries/hammond-landmark-albums.md (Mother Earth/Naftalin/Rolie wikilinks), index.md (9 entries, count 70 -> 79).
  - Below-threshold (roster-mention only, no page): Charles Earland (2), Shirley Scott, Big John Patton, Tony Monaco, Larry Goldings, British Mother Earth, Bryn Barklam, Reuben Wilson, Sonny Phillips, Freddie Roach, Wayne Talbert, Barry Goldberg, Andy McMahon, Tracy Nelson, Boz Scaggs.
* **Newsletter**: first weekly newsletter + scripts/newsletter.py
  - Added `scripts/newsletter.py` (weekly generator: anniversaries from born/died/released frontmatter, recently updated pages, new raw references, queries on file)
  - Created `content/newsletters/261020-B3Wiki-newsletter.md`
* **Create**: Musik-Bertram + raw hash audit
  - Ingested 2 sources: raw/articles/theatreorgans-europe-shops.md (Hammond FAQ Europe shops — Musik-Bertram, Freiburg, Dec 1994), raw/articles/hammondjazznight-bertram-umbau.md ("Bertram-Umbau" — site parked, text from indexed snippet, flagged).
  - Created manufacturers/musik-bertram.md (confidence: medium); concepts/portable-hammonds.md Bertram entry updated, confidence low -> medium.
  - index.md: +1 entry (total 79 -> 80).
  - Hash audit: repo convention is sha256(body.lstrip()) — 42/47 raw files verified under it. True drift (match NO variant, stored sha != stored body): colemine-records-about-us.md, grammy-colemine-15-years.md, wikipedia-clonewheel-organ.md, wikipedia-jimmy-smith.md, ziprecords-nl-about.md. Missing sha256 field entirely: leslie-overdrive-blog-allmusic.md, linkquartet-lastfm-apollonegri.md, men-from-spectre-allmusic-discogs.md, wikipedia-eddy-louiss.md, wikipedia-james-taylor-quartet.md. To fix next session.
  - Note: lint.py does not verify raw hashes; ProgWiki README's check snippet uses sha256(body as-is), which mismatches this repo's lstrip convention.
* **Maintenance**: raw sha256 normalization + references update
  - raw/articles/: recomputed all frontmatter sha256 under the repo convention sha256(body.lstrip()) — 5 drifted files corrected (colemine-records-about-us, grammy-colemine-15-years, wikipedia-clonewheel-organ, wikipedia-jimmy-smith, ziprecords-nl-about), 5 truncated 12-hex sha256 fields completed to full 64-hex (leslie-overdrive-blog-allmusic, linkquartet-lastfm-apollonegri, men-from-spectre-allmusic-discogs, wikipedia-eddy-louiss — whose full hash confirmed the truncated prefix —, wikipedia-james-taylor-quartet). Source bodies untouched; raw integrity now 100%.
  - entities/references/blogs.md: added TheatreOrgans.com Hammond FAQ and hammondjazznight.de (Bertram-Umbau) as documented ingestion sources.
  - ProgWiki audited separately: 68/68 raw files consistent under its own sha256(body as-is) convention — no fix needed.
* **Newsletter**: 70s-press rewrite
  - Rewrote `scripts/newsletter.py` as a music-magazine dispatch: NEW RELEASES (week-of album anniversaries + nearest-upcoming preview), SPECIAL (rotating concept/label/manufacturer/query feature with prose pulled from the page), ANNIVERSARIES (birthdays/deaths + early-card fallback), BACK PAGES (recent edits, reference room, queries)
  - Regenerated `content/newsletters/261020-B3Wiki-newsletter.md`
* **Dates**: frontmatter date enrichment from Wikidata
  - Added `scripts/enrich-dates.py` (batched Wikipedia->Wikidata resolver, prose cross-check, --plan/--apply)
  - 15 player/people pages got `born:` (+ `died:`) from Wikidata, cross-checked against page prose; Wikipedia URL added to sources
  - Skipped (flagged or unresolved): jimmy-smith born (contested 1925/1928), back-at-the-chicken-shack released (WD says 1960 vs prose 1963), living-with-the-animals (no Wikidata item), jimmy-james (identity mismatch - Seattle guitarist, not UK artist), delvon-lamarr, paolo-negri, renato-lombardi (no Wikidata item)
  - Regenerated newsletter
* **Newsletter**: external-audience rules
  - No [[wikilinks]], no wiki-internal references (raw/, scripts, frontmatter); reference names prettified with external links
  - Anniversaries now strictly current-week (removed early-card fallback)
  - Regenerated 261020 issue
* **Newsletter**: external-audience rules
  - NEW RELEASES = records newly found in the references of the week (album pages updated this week), written up from the album pages
  - Removed Back pages section entirely (no wiki housekeeping in an external newsletter)
  - Regenerated 261020 issue
## [2026-12-07] ingest | Larry Goldings + Johnny "Hammond" Smith (Wikipedia)
* **Ingest**: 2 new sources
  - raw/articles/wikipedia-larry-goldings.md, raw/articles/wikipedia-johnny-hammond-smith.md (sha256 of body.lstrip(), convention-consistent)
* **Create**: 2 player pages
  - players/larry-goldings.md — modern trio mainstream (Bernstein/Stewart trio, NPR channel-4 voice; born 1968-08-28 from source); cross-links Jimmy Smith, Larry Young, Shirley Scott, Jack McDuff, B-3, percussion, clonewheel
  - players/johnny-hammond-smith.md — soul-jazz legion (born 1933-12-16, died 1997-06-04 from source); Prestige 1960s, CTI/Kudu, Mizell Brothers (Gears 1975), breakbeat/hip-hop afterlife
  - Both resolve long-standing roster mentions on queries/b3-beyond-jimmy-smith.md (channels 1 & 4)
* **Updated**: index.md (+2 entries, 89 → 91), queries/b3-beyond-jimmy-smith.md (open threads)
* **Lint**: see next entry
## [2026-12-07] lint | 4 issues found, fixed
* TAG fixes: [person, music] per taxonomy on both new player pages. Re-run: 0 issues (91 wiki pages; 4 LANG warnings are known false positives).
