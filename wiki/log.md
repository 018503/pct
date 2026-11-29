# Log

## [2026-11-29] ingest | 7 new teams (3 CybertronVGC, 4 James Baek)

Ingested every in-scope video since the last run whose pokepaste was not yet in the wiki (all Reg MC, all had transcripts):

- **CybertronVGC**: Spy Anya's TeraSquare Offline winner, Calm Mind Mega Floette + Mega Salamence with triple Fake Out (ZouDrgWyNY4). This is the bulkier original, with 22 Def / 2 Spe Floette and Jolly Basculegion. Fede's version (BSS4HQPN8B) was already in from the roundup, so both are kept. Emanuele Briganti's world #1 ladder Mega Gengar Perish Trap with Snorlax, fast Scrafty and Eject Button Rillaboom (7h8TDy3Lfuc). Tubby Toucan's 11-0 Champion tier Mega Beedrill String Shot + Trick Room with speedy Rhyperior (bRpIj_mTYSQ).
- **James Baek**: takoyaki's Top 256 Seed Sower Arboliva + Mega Raichu X terrain Trick Room (UleVPHoyxJ8). ManuelBarea98's Global Challenge II Mega Scrafty + Mega Charizard Y Tailwind with Aegislash (BxdfnOi9Geo). pikapatVGC's 19th-place Global Challenge Mega Altaria + Nasty Plot Gholdengo (iESL6KK6dq0). VGCJake's Mega Meganium + Mega Hawlucha Tailwind, recreated by James (YibfjnXXeD4).
- Added 6 species/forms to the type table (Beedrill, Beedrill-Mega, Rhyperior, Arboliva, Hawlucha, Hawlucha-Mega). Added move types Cross Chop (Fighting) and Pollen Puff (Bug). King's Shield was already mapped. Added badge mappings for TeraSquare Offline, Global Challenge (iESL6KK6dq0) and Ranked Ladder (the other three ranked videos). The Scrafty and Meganium teams have no placement, so they show as Ladder.
- Stat points validated at 66 for all 42 Pokemon. Base stats came from species.js or existing validated entries. Aegislash uses the existing 140/140 "Both" convention.
- **IVs are always 31 in Champions** (no IV adjustments exist). The Beedrill paste's `IVs:` lines (0 Spe Torkoal, 0 Atk Indeedee-F / Armarouge) are Showdown leftovers and were ignored, so Torkoal is 36 Spe. The skill now says to ignore `IVs:` lines.
- Data notes: James said the Arboliva team's Staraptor runs Reckless before mega, but the paste lists Intimidate, and the paste is used. The Meganium / Hawlucha paste lists the mega forms directly, so their abilities are Mega Sol / No Guard. The transcript's "Metagross"/"Magnezone" = Meganium and "Alakazam" = Hawlucha, corrected silently. The Altaria paste says Global Challenge II Top 32. The video title says 19th, and 19th is used.

## [2026-11-18] update | Taiwan PBL Camerupt page enriched from dedicated video

- Rewrote the strategy for [Mega Camerupt + Mega Raichu Y](teams/reg-mc-taiwan-1st-camerupt-raichu-y-trick-room.md) using CybertronVGC's "Mega Camerupt is a VGC CHAMPION!" (9o-ieqeipVk). Added the lead modes, when to pick Camerupt vs Raichu (closed vs open team sheet), weaknesses, and per-Pokemon piloting notes. Cybertron took the team to Champion tier on ladder.
- Correction: the Top 8 Nice Regionals result was Ricardo Stellini's original version of the team, not this team. Fixed in the wiki page and the JSON summary. The team's `vid` stays on the roundup it was ingested from; the dedicated video is linked on the page.

## [2026-11-18] ingest | 1 new team (James Baek)

- **James Baek, Reg MC**: poke_sasso's Top 300 Global Challenge hard Trick Room with Refrigerate Aurorus and Inner Focus Mudsdale (9oMZSwt4qBI). Focus Sash Gengar sets Trick Room and bluffs Mega Gengar / Perish Song. Mega Charizard Y is the only mega. Incineroar runs Blaze, not Intimidate, so Kingambit's Defiant doesn't trigger. Miracle Seed Rillaboom handles terrain and Water types.
- **Skipped** the CybertronVGC "Mega Camerupt is a VGC CHAMPION!" video (9o-ieqeipVk). Its paste (7300801d5d05770f, via t.co) and rental LW1GN6UJPN match the Taiwan Premier Ball winner, already in the wiki from the eLxRtZCGHbM roundup.
- No new species or moves were needed. Added the video to the Global Challenge badge mapping.
- Stat points validated: 66 for five Pokemon, 64 for Incineroar (the paste lists 32 HP / 32 Atk only). The paste has Modest Charizard. James said Quiet in the video; the paste is used.

## [2026-11-14] ingest | 21 new teams (16 CybertronVGC, 5 James Baek)

Ingested every in-scope video whose pokepaste was not yet in the wiki (all Reg MC, all had transcripts):

- **CybertronVGC singles**: Javier Varela's Gdansk Regionals winner, Mega Staraptor + Mega Tyranitar sand with Dragon Dance Tyranitar and Strength Sap Sinistcha (demE5A7VtiQ). Jhin0213's top 100 Champion tier Skill Link Mega Heracross (1LFQma82Dhs). A Champion tier Speed Swap / Future Sight Mega Alakazam hard Trick Room team from Reddit (QDk-14pzmvQ).
- **CybertronVGC roundup** "These are the best teams in Pokemon Champions (Reg MC)" (eLxRtZCGHbM), 13 of 17 teams: Taiwan Premier Ball winner Mega Camerupt + Raichu Y; Spy Anya / FedeCampo Floette + Salamence; Justin Tang's Floette + Delphox triple setup; Gdansk 2nd Floette + physical Scale Shot Mega Garchomp; Victory Road 2nd Staraptor + Glimmora Houndstone sand; Marco Fiero's Top 16 Gdansk Gengar + Hippowdon perish; UB_SLOW's Rank 1 Charizard Y + Garchomp Z; three WhimsiZard variants (Carson St. Denis Sneasler, Michael Kelsch Salamence; the Froslass one was already in); Paul Chua's Charizard + Venusaur Toxapex; Kieran's Australian-winning dual weather + Garchomp Z; DaniVGC's Gdansk Top 64 Raichu X + Golisopod rain; schianchi_luca's Nice Top 32 Raichu Y + Staraptor.
- **James Baek**: IdkVgc19's Top 16 Nice Mega Gengar + Hippowdon Shadow Tag Yawn sand (uU5fEb1DY_Y); denryu_ampharos's Global Challenge II Mega Ampharos + Mega Camerupt hard Trick Room (0p4bYKmn4bE); Jhin0213's Mega Heracross, 57th on the ladder (cBTk9SiRRA8); a Psych Up Empoleon + Mega Staraptor rebuild (4VHcikBuxcI); James's own Mega Dragalge + Araquanid Soak Toxic stall (AyaE8kkx5wI).
- **Skipped**: the roundup's Staraptor sand paste (f3296782162e51c4) has the same six sets in a different order as the dedicated Gdansk video paste (c9bab45f6fec8403). Also skipped the roundup's Salamence sand (d8dd7d70dff01410), Froslass WhimsiZard (ff52423031511fd7) and Raichu Y / Garchomp Z (0e35fd9cd52d7552), which were already in the wiki. The two Heracross pastes share rental P9S5X48KEN but differ slightly (Glimmora Modest vs Timid, Detect vs Protect), so both are kept, one per video.
- Added 4 species/forms to the type table (Heracross, Heracross-Mega, Houndstone, Araquanid) plus new move types, and tournament badges for the new videos (roundup badges come from each team's rank label).
- Stat points validated at 66 for all 126 Pokemon. Base stats from species.js. Pelipper base SpA is 95 (confirmed in the Showdown Champions calc). The 6 older Pelipper entries that used 85 were corrected in the JSON, DuckDB and wiki pages (final SpA 121→132, 122→132, 150→161). The Empoleon team's Mega Staraptor runs Roost, not the Tailwind listed in the paste (confirmed by the user). Transcript mishearings were corrected silently ("Stakataka" / "Mega Steelix" = Staraptor, "Mega Dragapult" = Dragalge, "Ferrothorn" = Farigiraf, "Palafin" = Pelipper).

## [2026-11-04] ingest | 9 new teams (3 CybertronVGC, 6 James Baek)

Ingested every in-scope video whose pokepaste was not yet in the wiki (all Reg MC, all had transcripts):

- **CybertronVGC**: Kyle Livinghouse's Puebla Regionals winner, Mega Froslass + Mega Charizard Y with Whimsicott / Kingambit / Garchomp / White Herb Sneasler (Pv8iXEzfNus). Louis Fontvieille's Nice Regionals winner, Mega Raichu X + Mega Golisopod Electric Seed Sneasler rain (VpQqdykD2PU; this is Cybertron's recreation). Drew Bliss's 8-3 Top 32 Brisbane mixed Mega Starmie + Mega Gengar hyper offence (r2KAIm9og7I).
- **James Baek**: ikdr_poke's 252nd ladder Kanto Zoroark + Mega Camerupt hard Trick Room (8Z5LPorpzjw). SwapDogVGC's least-used Unova monkeys + Mega Barbaracle Shell Smash (TX5XmsY9bpI). homura_kurenai_'s Mega Glalie Refrigerate Explosion + Last Respects (sILTLWjeSz0). Yuma Kinugawa's Mega Abomasnow + Beartic snow Trick Room (ueFafBGYNyo). morikamome39's Top 300 Mega Charizard X + Mega Glimmora sand (vMyE4UPo2yI). dodoriosiriru's Top 8 Japanese grassroots Mega Drampa + Slowking Cloud Nine psyspam (z-EA77UCV9g).
- Added 10 species/forms to the type table (Simipour, Simisage, Simisear, Gourgeist-Large, Samurott, Glalie, Glalie-Mega, Zoroark, Sirfetch’d, Beartic) and 7 moves to the move-type map (Upper Hand, Surf, Aqua Tail, Temper Flare, Blaze Kick, Megahorn, Sludge Wave). Added Puebla / Nice / Brisbane Regionals, Japanese Grassroots and Ranked Ladder badges.
- Skipped 9IId9doBBCw: its paste (c17953781c23d7fb) is already in the wiki from FKv55-sq4os. f9sRfTb4UgQ (Mega Hawlucha) has no pokepaste in its description.
- Stat points validated at 66 for all 54 Pokemon. The paste lists Moody on Glalie (James said Inner Focus) and Heat Wave on Armarouge (James said Armor Cannon). First use of the Hasty, Naive and Relaxed natures in calcs.

## [2026-10-27] ingest | 1 new team (James Baek)

- **James Baek, Reg MC**: Tanner Mask's Top 32 Baltimore Regionals Mega Blastoise + Mega Delphox psyspam balance (P05BOO6ZQAk). It adds Psychic Surge Indeedee-F and Revival Blessing Pawmot to the Incineroar + Sinistcha core. Techs: Expanding Force on unmega'd Delphox, and Mega Launcher Terrain Pulse on Blastoise.
- No new species or moves were needed. Added a Baltimore Regionals badge mapping for the video.
- Only in-scope video not yet ingested; the CybertronVGC FKv55-sq4os was already in the wiki. Stat points validated at 66 for all 6 Pokemon. The paste lists Levitate (the mega ability) on Delphox; pre-mega it is grounded.

## [2026-10-19] ingest | 7 new teams (2 CybertronVGC, 5 James Baek)

Ingested every in-scope video whose pokepaste was not yet in the wiki (all Reg MC, all had transcripts):

- **CybertronVGC**: London Faust's (gossamerguns) Louisville Top 16 Alcremie Decorate + Mega Garchomp Z sun room (FKv55-sq4os); hakushu_t's 65th Global Challenge Mega Absol Z + Mega Metagross Icy Wind hyper offence (UlN7dV7hSJg).
- **James Baek**: Mega Alakazam + Unburden Slurpuff After You (fumd2sN-YpE, James's recreation of a ladder team with Garchomp in Kingambit's slot); Andrew Cavanah's 9-3 Louisville Mega Greninja + special Mega Swampert rain with Aromatic Mist Tsareena (539NuJKcwYQ); sasisu_memo's 55th Global Challenge Mega Raichu X + Espathra Baton Pass (Y9onP4qB174); Ruuto's Top 64 Global Challenge Kanto Ninetales + Mega Floette Tailwind (CE3mnF3enw0); Sahil's Top 10 ladder Gliscor + Charizard Y (NgGNl9E5olk).
- Added 6 species/forms to the type table (Alcremie, Slurpuff, Alakazam, Alakazam-Mega, Basculegion-F, Gliscor), 4 moves to the move-type map (Aromatic Mist, Decorate, Night Slash, Steel Roller), and Louisville Regionals / Global Challenge / Ranked Ladder badges.
- Skipped YAdg2tR-L4M (CybertronVGC Grapploct): its paste is already in the wiki from James Baek's UIpl0QYhhHg. CWp0b11vhyU (Mega Meowstic) has no pokepaste in its description.
- Stat points validated at 66 for all 42 Pokemon. The Raichu X team's Whimsicott uses 0 Atk IVs (Atk 64). *(Corrected 2026-11-29: Champions has no IV adjustments, so Atk is 78.)* Mega Swampert's ability is recorded as Swift Swim (Showdown data); the paste lists Torrent.

## [2026-10-08] ingest | 8 new teams (2 CybertronVGC, 6 James Baek)

Ingested every in-scope video whose pokepaste was not yet in the wiki (all had transcripts):

- **CybertronVGC, Reg MC** — Joseph Ugarte's Baltimore Regionals winner, Mega Salamence + Mega Tyranitar sand (3Zt00dHwJWw; marcofiero's recreation, not Joe's exact spreads); Eric Rios's undefeated 17-0 Frankfurt winner, Mega Raichu Y + Mega Garchomp Z with Volcarona and Nasty Plot Gholdengo (R8zUm6AYVEs).
- **James Baek, Reg MB** — Mega Altaria Dragon Dance + sand Excadrill (UMAofE4-Kmc), turtle Trick Room Mega Blastoise (1OXd9v48A6w), Mega Emboar sun room with Mold Breaker Helping Hand (Dh5TVKJ5Mrg).
- **James Baek, Reg MC** — Squawkabilly + Mega Staraptor Contrary (Lk8hSUlB-2Y, Top 300 Global Challenge), Mega Mawile + Grapploct Trick Room (UIpl0QYhhHg, Frankfurt Day 2), Toxtricity + Swampert Tailwind (0SiHTYYYrEQ, 137th Global Challenge).
- Added 9 species/forms to the type table, 6 moves to the move-type map (Apple Acid, Feather Dance, Ice Spinner, Overdrive, Power Trip, Storm Throw), and Baltimore / Frankfurt / Global Challenge tournament badges. Blastoise has no Nature in its paste, so it is recorded as Hardy.
- Skipped J-FN6G59dI0's Blastoise/Orthworm paste (0d479f4c7b9e6a0b): already in the wiki as reg-ma-s1-blastoise-orthworm.
- Stat points validated at 66 for all 48 Pokemon; Vileplume uses its Gen 3+ base stats (SpA 110, SpD 90).

## [2026-10-03] ingest | 10 James Baek teams (transcripts now available)

Ingested the James Baek videos whose transcripts had become available since the last run (10 teams, all new pokepastes):

- **Reg MB** — Mega Greninja rain (atsKNXB8_wE), Mega Golurk + Medicham Trick Room bluff (6HeN4uUB3DA), Mega Houndoom sun (IUyRj5--Mw4), Mega Camerupt + Mega Abomasnow hard Trick Room (gDAf6sfoZ7U, Day 2 Worlds, bdogplatinum).
- **Reg MA** — Mega Slowbro Simple Beam / Stockpile / Psych Up (QDK-45nmbv4, Takuma's Top 64 Japan Nationals team).
- **Reg MC** — Mega Golisopod rain (m9IOSoDt4VY), Mega Garchomp Z sand HO (2hSrJDfAWu4), Mega Absol Z Will-O-Wisp support (bJnmkhmQrEM), Mega Baxcalibur snow Aurora Veil (KAQi81kXW0w), Mega Salamence Dragon Cheer + Slash (OD37p6ZYyho).
- Added 12 species/forms to the type table, 14 moves to the move-type map, and a 2026 Worlds badge for gDAf6sfoZ7U. Mega abilities come from species.js; pre-mega abilities in the wiki come from the transcripts.
- Not ingested: UMAofE4-Kmc, 1OXd9v48A6w, Dh5TVKJ5Mrg (no transcript yet). Houndoom (IUyRj5--Mw4) has no rental code.

## [2026-09-30] ingest | 2 more James Baek teams (HjzMsAiaJ5Q, Nwn-9SxyL7I)

Ingested the remaining James Baek videos that have transcripts (4 of 25 do; 9stSL_-n6Pg was done earlier):

- **Mega Meowstic + Mega Charizard Y — Psychic Terrain Dual Mega** (HjzMsAiaJ5Q, Sep 29 2026) — YvarVGC's Frankfurt Regionals Top 4 team. Added Meowstic-F, Meowstic-F-Mega and Indeedee to the type table; Added Frankfurt Regionals tournament badge.
- **Mega Lucario Z — Tailwind Hyper Offense** (Nwn-9SxyL7I, Sep 21 2026) — James's own ladder team with Talonflame Tailwind, Glimmora toxic spikes and Scarf Basculegion.
- **Skipped, already in the wiki from CybertronVGC videos** (same pokepastes): 5dgizKao2S4 (Lopunny + Gardevoir, Baltimore Top 16) and m5inFeuElp8 (Psych Up Metagross, Baltimore Top 16).
- The other 21 James Baek videos have no transcript yet, so they were not ingested.

## [2026-09-30] ingest | 1 James Baek team (9stSL_-n6Pg)

First video from a new channel, James Baek (UCJbbTSmMzaDhJg2uz6elyPA). Ingested 1 Reg MC team:

- **Mega Raichu Y + Mega Staraptor — Dual Mega Offense** (9stSL_-n6Pg, Sep 23 2026) — James's recreation of Mitchio Kelch's team that won the first Victory Road online tournament of Reg MC. Fake Out / Zap Cannon / Tailwind support for a Nasty Plot Gholdengo, plus Focus Sash Hisuian Arcanine, Rillaboom and Sylveon. No rental code.
- Added a video-creator field: `vc` in `champions-data.json` (existing 184 teams backfilled as CybertronVGC), `video_creator` column in `teams.duckdb`, and a "Video by" filter in `champions-teams.html`.

## [2026-09-29] ingest | 2 CybertronVGC teams (e5s6tpTwUTw, oy7mHS5uIS8)

Ingested 2 new Reg MC teams from CybertronVGC dedicated videos:

- **Mega Lucario Z — Terrain Pulse Offense** (e5s6tpTwUTw, Sep 25 2026) — shaikhvgc786's 2000+ ELO ladder team. Modest Mega Lucario Z with Terrain Pulse, powered by Indeedee-F (Psychic Surge) and Rillaboom (Grassy Surge), plus Life Orb Armarouge, Swords Dance Grassy Seed Sneasler and Sash Hisuian Arcanine. First Mega Lucario Z team in the wiki. Added Armarouge and Lucario-Mega-Z types; added Armor Cannon, Mystical Fire, Expanding Force, Terrain Pulse to move-type mapping.
- **Mega Lopunny + Mega Gardevoir — Baltimore Top 16** (oy7mHS5uIS8, Sep 27 2026) — Andreas Wilkerson's 13th place Baltimore Regionals team (HitTheCritty). Dual mega Scrappy Lopunny and Calm Mind Gardevoir with Fake Out enabled Swords Dance Ceruledge and Dragon Dance Dragonite, Psychic Seed Sneasler and Trick Room capable Indeedee-F. Reg MC.

## [2026-09-23] ingest | 3 CybertronVGC teams (d0UiMmqm_RE, n4Fd9FhYaLA, 2f0zyOC1qdo)

Ingested 3 new teams from CybertronVGC dedicated videos:

- **Anti-Meta Psych Up Metagross** (d0UiMmqm_RE, Sep 22 2026) — ArKaneVGC's Baltimore Regionals Top 16 team featuring Psych Up Metagross + Psychic Seed Coil Milotic combo, Life Orb Infiltrator Dragapult, Cloud Nine Altaria for anti-weather, and Rock Head Hisuian Arcanine. First Reg MC tournament result team in the wiki. Reg MC.
- **Garchomp-Z Metagross Dual Mega** (n4Fd9FhYaLA, Sep 19 2026) — BTrickroomZ/Yuta Ishigaki's dual-mega team pairing Mega Garchomp Z (base 151 Spe special attacker) with Mega Metagross and Quiver Dance Volcarona as a hidden third mega. Triple Fake Out with Incineroar, Rillaboom, Sneasler (Coaching). First Mega Garchomp Z team in the wiki. Added Garchomp-Mega-Z and Indeedee-F types. Reg MC.
- **Fast Tailwind Mega Mawile** (2f0zyOC1qdo, Aug 20 2026) — samidare281's Top 100 Champion Tier team with a fast Mawile (15 Spe pts, outspeeds Jolly Garchomp under Tailwind). Dual mega with Mega Blastoise, offensive Energy Ball Farigiraf, max speed Sylveon, Scarf Garchomp. Reg MB S2.

## [2026-09-20] ingest | 1 CybertronVGC team (xp4bnjZdAp0)

Ingested 1 new team from CybertronVGC dedicated video (Sep 17 2026):

- **Mega Golisopod + Sirfetch'd — Trick Room Offense** (xp4bnjZdAp0) — asc5543's team pairing Sirfetch'd with Mega Golisopod under Trick Room. Scrappy Close Combat covers Incineroar and Gholdengo; Leek-boosted crits add massive damage. Sucker Punch Golisopod for dark coverage against steels. Whimsicott + Mega Glimmora Tailwind as secondary mode for fire-type matchups. First Sirfetch'd team in the wiki. Added Meteor Assault to move-type mapping, added Sirfetch'd type.

## [2026-09-17] meta analysis | Reg MC Winners & Losers (TMR1JauPqzU)

Added Moxie Boosted's Regulation MC meta analysis to guides. Covers 6 winners (Gholdengo, Milotic, Sneasler, Volcarona, Mega Metagross, Hisuian Arcanine) and 6 losers (Basculegion, Garchomp, Farigiraf, Kingambit, Tyranitar, Charizard) with matchup details, calcs, and set discussion. No team pages or data updates — this is a metagame discussion, not a team ingest.

## [2026-09-17] ingest | 1 CybertronVGC team (yBmnj7WAX9w)

Ingested 1 new team from CybertronVGC dedicated video (Sep 15 2026):

- **Mega Baxcalibur — Coaching Offense** (yBmnj7WAX9w) — PathogenVGC's Coaching Sneasler + Mega Baxcalibur team. Baxcalibur-Mega keeps Thermal Exchange, runs max HP/Spe Adamant with Glaive Rush + Ice Shard + High Horsepower for steel coverage. Aurora Veil Alolan Ninetales (Light Clay), Life Orb Nasty Plot Gholdengo, Competitive Milotic, and Intimidate Incineroar round out support. First Mega Baxcalibur team in the wiki. Added types for Baxcalibur line, added Glaive Rush to move-type mapping.

## [2026-09-16] ingest | 1 CybertronVGC team (mo-qCv7wfD4)

Ingested 1 new team from CybertronVGC dedicated video (Sep 13 2026):

- **Mega Salamence — Mixed Tailwind Offense** (mo-qCv7wfD4) — SableyeVGC's tournament-winning Mega Salamence team (1st place, 150+ player MC online tournament). Mixed Naive Aerilate set with Hyper Voice + Double-Edge + Tailwind. Supported by Rillaboom (Grassy Seed for Sneasler's Unburden), Rock Head Hisuian Arcanine (recoilless Flare Blitz/Head Smash), four-attack Chople Kingambit, and Adaptability Basculegion as endgame Last Respects closer. First Mega Salamence team in the wiki. Added types for Salamence, Salamence-Mega, and Rillaboom. Added Grassy Glide and Wood Hammer to move-type mapping.

## [2026-09-11] ingest | 1 CybertronVGC team (R7y8NvkTq3U)

Ingested 1 new team from CybertronVGC dedicated video (Sep 10 2026):

- **Mega Golisopod — Trick Room Rain** (R7y8NvkTq3U) — First Regulation MC team. Cybertron's own Mega Golisopod build featuring Tough Claws four-attack sweeper (First Impression/Leech Life/Iron Head/Liquidation) under Trick Room with Farigiraf. Life Orb Politoed rain covers 4x fire weakness. Coaching Pawmot for non-TR mode. Choice Scarf Staraptor Final Gambit lead. Golisopod-Mega is Bug/Steel type with 150 Atk / 175 Def / 120 SpD base stats.

## [2026-09-09] ingest | 2 CybertronVGC teams (OBO4ljTvgqo, YUiR976ZhUI)

Ingested 2 new teams from CybertronVGC dedicated videos (Sep 07-08 2026):

- **Kleavor + Mega Metagross — 2026 Worlds Top 16** (OBO4ljTvgqo) — Chloe Bourke's Worlds Top 16 team. Unique pairing of Mega Metagross, Mega Raichu Y, and Kleavor (only 4 players brought Kleavor to Worlds). Kleavor's Stone Axe + stealth rocks shut down Charizard Y, freeing Metagross to sweep. Fairy Feather Whimsicott over Focus Sash for offensive Moonblast damage. Max-speed Kingambit with Low Kick for mirror matchups.
- **Mega Charizard X / Venusaur BLUFF — Champion Tier** (YUiR976ZhUI) — Okhotsk1222's team preview bluff where opponents expect Charizard Y + Sash Venusaur but face Belly Drum Charizard X and Mega Venusaur. Grimmsnarl dual screens enable Belly Drum setup. Breaking Swipe + Flame Charge let Charizard operate without Belly Drum when needed. Focus Sash Pelipper + Stamina Archaludon as non-mega rain mode.

## [2026-09-06] ingest | 1 CybertronVGC team (s6NQsWOt4ws)

Ingested 1 new team from CybertronVGC dedicated video (Sep 04 2026):

- **Best Mega Blaziken — Trick Room Primarina** (s6NQsWOt4ws) — Filip Wozniak's Top 16 (15th) team from 2026 World Championships. Mega Blaziken paired with Trick Room Farigiraf and Life Orb Primarina as pseudo-second mega. Max-speed Adamant Kingambit works outside Trick Room. Quiet Primarina's Aqua Jet surprises at KO thresholds. Torkoal/Venusaur sun mode as secondary lead option.

## [2026-09-03] ingest | 1 CybertronVGC team (dwDkRA9ET-U)

Ingested 1 new team from CybertronVGC dedicated video (Sep 02 2026):

- **2026 World Champion — Mega Dragonite / Mega Floette** (dwDkRA9ET-U) — Takuma Yamazaki's World Championship winning team. Dual mega pairing of Dragonite (Multiscale special attacker with Dragon Pulse / Heat Wave) and Floette-Eternal (near-max Speed/SpA Light of Ruin nuke). Fake Out + Feint Sneasler creates turn-one guessing games. Choice Scarf Garchomp outspeeds entire format. Specially defensive Chople Kingambit survives Light of Ruin. Life Orb Adaptability Basculegion as endgame Last Respects closer.

## [2026-08-28] ingest | 1 CybertronVGC team (8Q9ZIaIlvrc)

Ingested 1 new team from CybertronVGC dedicated video (Aug 26 2026):

- **Bwizzard 2.0 — Glaceon / Mega Froslass / Mega Glimmora** (8Q9ZIaIlvrc) — Betchman22's Top 32 team from a ~1500 player tournament (Victory Road TSF26). Dual mega pairing of Froslass (Snow Warning + Taunt) and Glimmora (Adaptability). Bright Powder + Snow Cloak Glaceon as primary special attacker with Blizzard spam and Freeze-Dry coverage. Life Orb offensive Talonflame. Speed-invested Chople Kingambit with Low Kick for mirror matchups.

## [2026-08-25] ingest | 1 CybertronVGC team (QS7GtlEbcDg)

Ingested 1 new team from CybertronVGC dedicated video (Aug 25 2026):

- **Swagger Mega Banette + Sneasler** (QS7GtlEbcDg) — roku_pokemon's Ranked Season M-4 547th place team. Prankster Swagger onto Lum Berry Unburden Sneasler for +2 Attack and doubled Speed on turn 1. Throat Chop Sneasler over Dire Claw for ghost-type coverage. Politoed Perish Song endgame after early KOs. Corviknight Iron Defense + Body Press walls physical megas in the late game. Archaludon runs Snarl over Dragon Pulse for special bulk.

## [2026-08-24] ingest | 1 CybertronVGC team (pZAP6oLwdE0)

Ingested 1 new team from CybertronVGC dedicated video (Aug 22 2026):

- **Mega Gengar + Swampert** (pZAP6oLwdE0) — Michael Kelch's Victory Road tournament winner. Regular Swampert paired with Mega Gengar for Yawn + Shadow Tag guaranteed sleep. Substitute over Perish Song for aggressive play. Inner Focus Dragonite and Rock Slide Sneasler. Choice Scarf Ninetales-Alola with Encore. Considered the strongest Mega Gengar archetype heading into Worlds 2026.

## [2026-08-21] ingest | 2 CybertronVGC teams (2f0zyOC1qdo, ALkqvm5uJfo)

Ingested 1 new team + enriched 1 existing team from CybertronVGC dedicated videos (Aug 18-20 2026):

- **Beat Up Mega Gallade / Milotic** (ALkqvm5uJfo) — Ryota Otsubo's (2017 World Champ) Season 4 top 100 team. Beat Up Maushold + Justified Gallade combo stacks +4 Attack before mega evolving. Dual mega with Raichu-Y (can keep base form for Lightning Rod). Coil Hypnosis Milotic, Wide Lens Weavile with Low Kick surprise, Nasty Plot Gholdengo for fairy coverage.
- **Mega Mawile / Blastoise TailRoom** (2f0zyOC1qdo) — Updated existing wiki page (originally from roundup nl7J2IYG2Ic) with richer strategy from the dedicated video. Highest-ranking Mega Mawile in Season 4 top 100. Fast Mawile under Tailwind outspeeds Garchomp, offensive Energy Ball Farigiraf OHKOs Mega Swampert.

## [2026-08-17] ingest | 2 CybertronVGC teams (pYN-aH6Qm-4, Pu44qg-AwHw)

Ingested 2 dedicated video teams from CybertronVGC (Aug 14-16 2026):

- **#1 Rank CM Floette / M-Garchomp** (pYN-aH6Qm-4) — Jude Lee's Season 4 #1 team with Coaching Sneasler + Calm Mind Mega Floette + Mega Garchomp dual mega. Notable for Coaching as setup enabler and very defensive Mega Garchomp spread.
- **Hippowdon / Tyrantrum Sand** (Pu44qg-AwHw) — Tatsuya Watanuki's Season 4 top 100 (#64) team. Most unique team in the top 100 featuring Hippowdon sand + Glimmora poison + Substitute Leftovers Focus Blast Gholdengo + Scarf Strong Jaw Tyrantrum.

## [2026-08-15] analysis | Farigiraf matchup calcs

Ran damage calcs for Farigiraf (Armor Tail) against the mono Grass team and vice versa using Showdown Champions calculator JS API. Tested 4 Farigiraf builds from wiki.

- **Meowscarada Knock Off** OHKOs 2/4 builds, favorable rolls on other 2 (90-132% range). Also removes Sitrus Berry. Meowscarada is immune to Psychic (Dark type).
- **Tsareena HJK** only 36-53% — no STAB, no damage item. Not viable even with Helping Hand (60-79%).
- **Farigiraf Psychic** does NOT OHKO any team member. Venusaur-Mega (Poison weak) takes worst at 73-85%. Neutral targets take 34-66%.
- **Armor Tail** only blocks priority moves targeting the opponent's side — Tailwind and Light Screen go through, only Encore is blocked.
- Created [farigiraf-calcs.md](teambuilds/farigiraf-calcs.md) with full calc tables

## [2026-08-15] team | Mono Grass team creation + Trevenant analysis

Created mono Grass team file and Trevenant vs Froslass analysis.

- **Trevenant**: Brave Expert Belt, 32 HP / 32 Atk / 2 SpD. Poltergeist OHKOs all Mega Froslass builds through Aurora Veil (3/4 guaranteed, 1/4 roll at 96-114%). Ghost typing blocks Fake Out from Sneasler.
- **Mono Grass team**: Meowscarada, Venusaur-Mega, Tsareena (Helping Hand over Trop Kick), Whimsicott, Sinistcha, Trevenant. 4 modes: Tailwind, Trick Room, Anti-priority, Anti-Froslass.
- Added Meowscarada Knock Off vs Froslass calcs to existing protean calcs page.
- Created [trevenant-froslass-calcs.md](teambuilds/trevenant-froslass-calcs.md) and [mono-grass-team.md](teambuilds/mono-grass-team.md)

## [2026-08-14] analysis | Meowscarada Protean coverage calcs

Ran Protean Meowscarada damage calcs against Reg M-B Charizard Y and Mega Staraptor wiki builds using Showdown Champions calculator JS API. Tested Power Gem (special, Rock), Triple Axel (physical, Ice), and Thunder Punch (physical, Electric) across multiple natures, items, and stat point spreads.

- **Optimal set**: Naive Life Orb, 32 Atk / 0 SpA / 32 Spe — guaranteed OHKOs every Zard Y build with Power Gem (uninvested SpA 101 is enough at 4x SE) and every Mega Staraptor build at +0 Def with Triple Axel
- **Key finding**: Charizard Y's 4x Rock weakness makes SpA investment unnecessary, freeing all offensive points for Atk to handle Staraptor's 2x Ice weakness
- Power Gem and Thunder Punch are ineffective vs Mega Staraptor; Triple Axel is the only viable OHKO option
- At +1 Def (Contrary Close Combat), Triple Axel still rolls for the OHKO on most builds
- Created [meowscarada-protean-calcs.md](teambuilds/meowscarada-protean-calcs.md) with full calc tables

## [2026-08-13] guides | VGCguide.com strategy knowledge

Read all 65 pages across Introduction (13 pages), Teambuilding (35 pages), and Battling (17 pages) from vgcguide.com. Distilled into 5 wiki guide pages:

- **vgc-fundamentals.md** — VGC rules, doubles mechanics, stats/IVs/EVs/natures, Showdown, foundational mindset
- **teambuilding.md** — Intent, 5-step process, synergy, cores/modes, archetypes, speed control, items, Protect, utility moves, Trick Room, EV spreads, playstyles, pitfalls (sixth Pokemon syndrome, island Pokemon), when to move on
- **battling.md** — Pressure/action-reaction, predictions, Protect in battle, switching, game plans, team preview frameworks (Aaron Zheng's 3-step + narrative-building), opponent analysis (8 dimensions), Trick Room counterplay, HP preservation, knowledge base, battle analysis, annotated Worlds/NAIC/Player's Cup matches
- **managing-variance.md** — Luck as a skill, accuracy vs power thresholds, 3 ways to improve luck (accurate moves, act first, resilient teams), consistency checklist, surprise factor tradeoffs
- **tournament-prep.md** — Bo1 vs Bo3 differences, positive team indicators, choosing a tournament team, pre-tournament checklist, time pressure advice, Showdown ELO ranges

Authors: Wolfe Glick (2016 World Champion), Aaron Traylor, Aaron Zheng. Skipped Circuit and In-Game Guide sections per user request.

## [2026-08-13] ingest | 2 CybertronVGC videos (August 2026)

Ingested 2 teams from dedicated CybertronVGC gameplay videos.

- **Bx1r7m-4Xho** (2026-08-10) — Mega Froslass / Dragonite by idntfwelon (Washy). Dual mega pairing that dominated champion tier across 3 seasons (4th, 5th, 13th). Rental N0TAJ72HYF.
- **9_OhmThH8AE** (2026-08-12) — Mega Altaria / Sableye by DragonairJ. Gravity + Sing combo (55% → 91% accuracy) with Pixilate Hyper Voice. Rental 40A2JAMJE4.
- New TYPES added: Altaria, Altaria-Mega
- Total teams in browser: 165 (was 163)

## [2026-08-12] batch ingest | 61 CybertronVGC videos (April-August 2026)

Ingested 102 teams from 61 CybertronVGC videos (54 single-team gameplay videos + 7 multi-team roundups).
Data: pokepaste URLs from video descriptions, base stats from Showdown Champions calculator species.js.
Final stats calculated at Level 50, 31 IVs, Champions point system (1 pt = 8 EVs).

- Reg MA videos: 29 single-team + 22 from roundups = 51 teams
- Reg MB videos: 25 single-team + 26 from roundups = 51 teams
- 56 new species added to TYPES constant
- Total teams in browser: 163 (was 61)
- Mega evolutions featured: Aerodactyl-Mega, Ampharos-Mega, Barbaracle-Mega, Blastoise-Mega, Blaziken-Mega, Camerupt-Mega, Charizard-Mega-X, Charizard-Mega-Y, Chimecho-Mega, Crabominable-Mega, Delphox-Mega, Dragalge-Mega, Dragonite-Mega, Drampa-Mega, Eelektross-Mega, Falinks-Mega, Feraligatr-Mega, Floette-Mega, Froslass-Mega, Garchomp-Mega...

## [2026-08-12] batch ingest | 4 CybertronVGC videos (May-June 2026)

Ingested 47 teams across 4 videos in one batch, covering Regulation MA and early Regulation MB.

### CybertronVGC — 15 TOP TEAMS to try (9m1QefuvaE8, 2026-05-01)
- 14 teams from a 6,000+ player tournament, Regulation MA
- Placements: 1st through Top 64
- Teams span: Mega Charizard-Y, Mega Froslass (x2), Mega Gengar (x3 — perish, disable, palafin), Mega Aerodactyl (x2), Mega Scovillain, Mega Kangaskhan, Mega Gardevoir (x2), Mega Scizor/Tyranitar, Sylveon

### CybertronVGC — 10 TOP teams (J-FN6G59dI0, 2026-05-16)
- 10 teams from Season 1 top 100 ladder, Regulation MA
- Teams span: Whimsicott/Glimmora, Typhlosion-Hisui, Mega Scovillain, Mega Froslass, Mega Lopunny, Mega Glimmora, Mega Blastoise (x2), Mega Gengar, Mega Camerupt/Crabominable

### CybertronVGC — BEST teams (lzF98fRb2_g, 2026-06-09)
- 11 teams (3 OTS skipped), end of Regulation MA, post-Regionals and Japan/Korea Nationals
- Notable results: Indianapolis Regionals (1st, 3rd, top 8), Japanese Nationals (1st, 2nd, top 16)
- Teams span: Mega Charizard-Y (x3), Mega Froslass (x2), Mega Gyarados, Mega Tyranitar, Mega Delphox, Mega Scovillain/Dragonite, Mega Aerodactyl/Kangaskhan, Mega Blastoise/Lopunny

### CybertronVGC — Top NEW MEGA teams (0YWCnAGJNUY, 2026-06-19)
- 12 teams featuring new Reg MB mega evolutions
- Creator credits included for all teams
- New megas: Raichu-Y, Eelektross, Dragalge, Pyroar, Staraptor, Malamar, Barbaracle, Scrafty, Metagross, Swampert, Sceptile, Blaziken, Mawile, Venusaur

## [2026-08-11] ingest | CybertronVGC — 15 of the BEST TEAMS in Pokemon Champions (nl7J2IYG2Ic)

- Ingested all 14 teams from the video (title says 15 but 14 pokepastes were shared)
- Source data: video transcript (42 min) + 14 pokepaste links + seen_videos.json description
- Base stats sourced from Showdown Champions calculator species data (calc.pokemonshowdown.com)
- Final stats calculated at Level 50, 31 IVs, Champions point system (1 point = 8 EVs)
- Created wiki index with rental codes and creator links
- Teams span: Mega Garchomp (physical + special), Mega Staraptor, Mega Charizard-Y, Mega Froslass, Mega Dragonite, Mega Raichu-Y, Mega Blastoise, Mega Mawile, Mega Kangaskhan, Mega Blaziken, Mega Venusaur, Mega Aerodactyl, Mega Delphox, Mega Tyranitar
