# Review Memo

Review notes on the AI-generated Japanese translation (`astra/paradiso/*.txt`) and commentary (`astra/paradiso/*.md`), checked against an older scholarly edition, the Temple Classics *Paradiso* (Wicksteed's translation, Oelsner's text, notes by both; `dante-la-el`: `texts/en-paradiso/`). See also `dante-la-el/commentary/en/paradiso/MEMO.md` for shared reference context. The commentary was fixed by them on 2026-12-25: each canto ends with a status of what was applied to it and what is still open. The translation (`*.txt`) has not been changed. The findings describe the text before the fixes, with its section ranges.

Note: the reference edition is 100+ years old, so scholarly consensus may have shifted. A difference from it is not necessarily an error.

Base text: the translations are made from the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), not from the text printed in the reference. Where the readings differ (see `dante-la-el/glossary/variants.tsv`), the translation is judged by the base text.

## Cross-canto points

Points that run through the whole canticle. They are matters of consistency, not errors of single lines, and mostly not repeated in the sections of the cantos.

- **Latin and Hebrew in the verse (`NN.txt`)**: nearly all the Latin of the base text (e.g. 3:121–122, 7:1–3, 12:93, 13:100, 15:28–30, 18:91–93, 20:94, 25:98, 29:15, 32:12, 32:59, 32:95) is translated into Japanese in the verse, as in `en/`, `el/` and `eo/` (except transliterated liturgical words such as `ホサンナ`/`ホサナ` in 7:1 and 8:29). In 18:91–93 (*DILIGITE IUSTITIAM QUI IUDICATIS TERRAM*) this obscures the letter-counting and visual shaping of D, I, L and M discussed by the commentary.
- **The name of the ninth heaven and the Empyrean**: the ninth heaven (*Primum Mobile*) is consistently and rightly called `原動天` throughout the commentaries (`01`, `02`, `13`, `23`, `27`–`30`), avoiding the "First Mover" confusion found in `el/` and `eo/`. The Empyrean is called `至高天` and `エンピレオ` (often paired as `至高天（エンピレオ）`).
- **Closing quotation marks in the verse (`NN.txt`)**: `。」` in Cantos 1, 2, 6–8, 10, 12, 14–16, 20, 22–25 and 27–31; `」。` in Cantos 4, 5, 11, 13, 18, 19, 32 and 33; both in Cantos 3, 9, 17, 21 and 26.
- **Dialogue brackets (`「」` / `『』`) in the verse**: a continuous speech is split by `」` / `「` in 30:132–133, a narrator tag has broken brackets in 20:31–33, and several nested quotations inside speeches use outer `「...」` instead of inner `『...』` (e.g. 5:67, 7:55–57, 7:124–129, 8:37, 8:75, 11:25–26, 12:123, 19:70–78).
- **Spelling of names**:
  - Cacciaguida: `カッチャグイーダ` (`15.txt`, `15.md`–`18.md`) vs. `カッチャグイダ` (`14.md`).
  - St Bernard: `聖ベルナルド` (`11.txt`, `31.txt`, `33.txt`; `11.md`, `31.md`, `33.md`) vs. `聖ベルナルドゥス` (`32.md`, alongside `ベルナルド`).
  - Charles II of Naples: `カルロ` (`06`, `08`, `09`, `19.md`, `20.txt`) vs. `シャルル二世` (`20.md`).
  - Lucia: `ルチア` (`32.txt`, `32.md`) vs. `ルチーア` (`33.md`).

### Status (2026-12-25)

Applied to the commentary:

- Cacciaguida is `カッチャグイーダ` (`カッチャグイダ` changed in `14.md`); St Bernard is `聖ベルナルド` / `ベルナルド` (`ベルナルドゥス` changed in `32.md`); Charles II of Naples is `カルロ二世` (`シャルル二世` changed in `20.md`); Lucia is `ルチア` (`ルチーア` changed in `33.md`).

Not applied:

- Variation between `至高天` and `エンピレオ` across cantos: left for the merge.

Still open (`*.txt` is not changed):

- The Latin of the base text translated in the verse (especially 18:91–93), closing quotation marks (`。」` vs. `」。`), and dialogue bracket splits/nesting.

## Canto 1

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/002-canto-01.md`)

Targets:
- [01.txt](01.txt)
- [01.md](01.md)

### Translation (`01.txt`)

#### Issues

No major errors found. Multi-tercet Italian `«...»` speeches (ll. 88–93, 97–99, 103–141) are properly kept intact with closing `。」` throughout.

- **l. 60 «煮えたぎる鉄のように»** for *ferro che bogliente esce del foco*: *bogliente* here means white-hot / molten iron; `煮えたぎる` ("boiling violently") usually suggests liquid and feels slightly off. Minor.
- **l. 77 «あなたを慕いつつ»** for *la rota che tu sempiterni / desiderato*: grammatically *desiderato* modifies *tu* (God causes the wheel's eternal motion *by being desired*); shifting the participle onto the wheel (`あなたを慕いつつ`) preserves the overall sense but softens the Aristotelian point. Minor.
- **l. 122 «その光によって、永遠に静止する天を満たしています»** for *del suo lume fa 'l ciel sempre quïeto*: *fa … quïeto* means Providence *keeps* the heaven ever still by its light, rather than merely filling it (`満たしています`). Minor.
- **ll. 133–134 «そして、落下するのが見られるように、 / 雲からの火が、»** for *e sì come veder si può cadere / foco di nube*: preserves the Italian inversion, making the Japanese clause slightly clunky. Minor.
- **ll. 31–33 «それゆえ、喜びに満ちたデルフォイの神に、 / ペネイオスの娘の葉は、喜びを生むはずです»**: splits the Italian *Sì … che* consecutive construction at the period after l. 30, substituting `それゆえ`; also repeats `喜び` (`喜びに満ちた` / `喜びを生む`). Minor.
- **ll. 136–138 «自分が昇ることを、小川について驚く以上には、 / それが高い山から低いところへ流れ下るとしても»**: slightly stiff inversion; smoothable to `高い山から低いところへ流れ下る小川に驚く以上に`. Minor.
- **l. 51 «旅人»** for *pelegrin*: accurate, though `巡礼者` better retains the religious overtone. Minor.

#### Variant readings (no problem; recorded for reference)

- ll. 25–26 «あなたが、私があなたの愛する木の根元へ / やって来て、その葉を冠とするのをご覧になるでしょう»: follows base text (*al piè del tuo diletto legno / venire, e coronarmi de le foglie*). Oelsner reads *venir … allor di quelle foglie*.
- l. 44 «そして、あちらの半球はほとんどすべてが明るく»: follows base text (*e quasi tutto era là bianco*). Oelsner reads *tal foce quasi, e tutto era là bianco*.
- l. 135 «偽りの快楽に曲げられると、その被造物を地へ引き落とします»: follows base text (*l'atterra torto*). Oelsner reads *a terra è torto*.

#### Good points

- l. 57 «人類本来の住まいとして造られた» and ll. 73–74 «自分のうちであなたが新たに造られた魂だけ» clearly convey the theological force of *per proprio* and *novellamente*.
- ll. 109–111 reorder the Italian inversion cleanly for natural Japanese readability.
- l. 141 `燃え盛る火が、地上で静止しているのと同じように。` keeps the sharp contrast of the closing tercet.

### Commentary (`01.md`)

#### Line ranges and gaps

All section headings (`1～3` through `136～142`) are contiguous, cover all 142 lines, and contain no out-of-range quotes. All quoted Japanese lines match `01.txt` verbatim.

- **§6 `43～66行`**: ll. 43–45 (morning there, evening here, hemisphere almost all white) are not quoted or discussed. Wicksteed/Oelsner stresses that this establishes **noon** at the Earthly Paradise, fixing the hour of the ascent. Also ll. 58–63 (sparkling iron, a second sun/day added to day as they approach the sun) and ll. 64–66 (Beatrice gazing at the eternal wheels) are skipped without comment.
- **§8 `76～93行`**: ll. 79–81 (heaven aflame like a lake) are not quoted or explained. The reference identifies this as passage through the **sphere of fire**.
- **§9 `94～120行`**: l. 99's `軽い物体` (*corpi levi*) are not identified as air and fire (Aristotelian cosmology). Ll. 115–120 (the bow shooting both unintelligent and intelligent creatures) are summarized without quotation (minor).
- **§4 `22～36行`**: ll. 22–27 are not quoted (minor).
- **§11 `127～135行`**: the artist/deaf-matter simile (ll. 127–129) is passed over without quote or discussion (minor).

#### Content

- **Quote mismatch (§4, l. 32)**: prose cites `「ペネイオスの娘に由来する」`, whereas `01.txt` l. 32 reads `ペネイオスの娘の葉は`. Minor.
- **Harmony of the spheres (§8, l. 78)**: Wicksteed/Oelsner notes that Aristotle expressly rejected this concept — one of the few points where Dante departs from him. Optional addition.

#### Consistent with the references

- God as the unmoved mover and motion through desire; universal order as likeness to God
- Both peaks of Parnassus (Muses and Apollo), Marsyas, Daphne/Peneus, Cirrha
- Four circles (horizon, equator, ecliptic, equinoctial colure) and three crosses, Aries
- Glaucus (Ovid), *Trasumanar*, St Paul's ascent (*2 Cor.* xii), soul created directly by God
- The Empyrean and *Primum Mobile*, providence's bow, free will and false pleasure

#### Priority

1. Explain noon at the Earthly Paradise (ll. 43–45) and the sphere of fire (ll. 79–81); identify "light bodies" (l. 99) as air and fire.
2. Fix the wording mismatch in §4 (`ペネイオスの娘に由来する` vs. `01.txt` l. 32).
3. Optional: note Aristotle's rejection of the harmony of the spheres (l. 78), and polish the minor phrasing points in `01.txt` (ll. 60, 77, 122, 133–134).

---

### Status (2026-12-25)

- **Applied (`01.md`)**:
  - §4 (`22～36行`): harmonized prose wording `ペネイオスの娘に由来する` → `ペネイオスの娘の葉` to match `01.txt` l. 32, clarifying Daphne's transformation into the laurel.
  - §6 (`43～66行`): quoted ll. 43–45 verbatim and explained that they fix the hour of the ascent at noon in the Earthly Paradise (midnight in Jerusalem); added a brief summary of ll. 58–66 (sparkling molten iron, the second day/sun as they approach the sun, and Beatrice gazing at the eternal wheels).
  - §8 (`76～93行`): quoted ll. 79–81 verbatim and identified the flame-like heaven as passage through the Aristotelian sphere of fire; noted that Aristotle explicitly rejected the harmony of the spheres (l. 78), one of Dante's rare departures from him.
  - §9 (`94～120行`): identified `軽い物体` (l. 99 *corpi levi*) as air and fire in Aristotelian cosmology, and briefly summarized the bow simile (ll. 115–120).
  - §11 (`127～135行`): briefly covered the artist/unresponsive-matter simile (ll. 127–129).
- **Unchanged (`01.txt`)**: Translation file intentionally left untouched per instructions; minor phrasing notes in the memo (ll. 51, 60, 77, 122, 133–134, 136–138) remain open if desired.

## Canto 2

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/003-canto-02.md`)

Targets:
- [02.txt](02.txt)
- [02.md](02.md)

### Translation (`02.txt`)

#### Issues

No major errors found. Long speech by Beatrice (ll. 61–148) is cleanly enclosed in a single `「...」`, and all closing quotes consistently use `。」`.

- **l. 69 «その配分に多少の違いがあるにすぎないでしょう»** for *più e men distributa e altrettanto*: *e altrettanto* ("and equally") is omitted. Minor.
- **l. 38 «一つの物体が、どうして別の物体を受け入れられるのかは»** for *com' una dimensione altra patio*: paraphrasing *dimensione* as `物体` works smoothly, though `空間的な広がり` / `次元` keeps the distinction from *corpo* in l. 39. Minor.
- **l. 9 «熊座»** for *l'Orse*: singular-looking rendering for the plural Bears (Ursa Major and Minor); `二つの熊座` is slightly more exact. Minor.
- **ll. 73–76 «この天体は、一部で端から端まで、 / それほどまでに物質が乏しいか、 / あるいは、…この天体も、»**: readable reordering of *esto pianeto*, though the subject repeats (`この天体は … この天体も`). Minor.
- **l. 128 «槌の働き»** for *l'arte del martello*: *arte* is "art/craft" (directed skill, not merely motion/effect). Minor.

#### Variant readings (no problem; recorded for reference)

- l. 27 «心の動き»: follows base text (*cura*). Oelsner reads *opra* ("my doing").
- l. 117 «それ自身とは区別されながら»: follows base text (*distratte*). Oelsner reads *distinte*, noting it can bear the same sense.

#### Good points

- ll. 23–24 «一本の矢が的に達し、 / 飛び、弩の留め具から放たれるほどの間に» preserves the reversed *hysteron proteron* vividly and clearly explains *posa* and *noce*.
- ll. 106–111 handle the Aristotelian substrate (*suggetto*) accurately (`雪のもとをなすものが裸になり、もとの色も冷たさも失うように`).
- ll. 64–66 (`質においても量においても`), ll. 97–105 (three-mirror experiment), and ll. 133–138 (soul/organs analogy) are crystal clear.

### Commentary (`02.md`)

#### Line ranges and gaps

All section headings (`1～9` through `139～148`) are contiguous, cover all 148 lines, and contain no out-of-range quotes. All quoted Japanese lines match `02.txt` verbatim.

- **§4 `34～48行`**: ll. 46–48 (Dante's thanks to God) are included in §4 rather than discussed separately (minor).
- **§7 `73～93行`**: discusses the glass-and-lead mirror and anticipated objection without quoting ll. 82–93 (minor).

#### Content

- **Inaccuracy / mismatch with `02.txt` (§8, ll. 106–111)**: prose writes `日光で雪が融け、その下の地が現れた状態にたとえられます` ("the ground beneath the snow is revealed"). In Aristotelian/Scholastic physics (and Wicksteed/Oelsner notes), *suggetto* is the underlying substrate of the **snow itself** (stripped of its accidental qualities, coldness and whiteness), *not* the ground underneath. `02.txt` l. 107 gets this right (`雪のもとをなすものが裸になり`).
- **Cain in the moon (§5, ll. 49–51)**: explained well; optional cross-reference to *Inf.* xx. 126.
- **Physics of the mirror experiment (§8, ll. 97–105)**: notes the distinction from modern astronomy; Oelsner additionally notes the moon behaves like a lit sheet of paper rather than a mirror (optional).
- **l. 117 (*distratte*)**: Oelsner notes ambiguity between fixed stars and lower spheres/planets (optional).
- **l. 131 (`mente profonda`)**: identified as angelic intelligence in §11; Wicksteed/Oelsner notes it can mean God or the cherub guiding the stellar sphere (optional).

#### Consistent with the references

- Two kinds of readers, "bread of angels", the Argonauts and Jason
- Reversed order of the arrow simile (ll. 23–24)
- Dante's self-correction of *Convivio* ii. 14 on rarity and density
- Solar eclipse, three mirrors, Empyrean / *Primum Mobile* / fixed stars, angelic movers and the smith/hammer analogy

#### Priority

1. Fix the *suggetto* explanation in §8 (`その下の地` → underlying substrate of the snow itself, matching `02.txt` l. 107).
2. Minor: restore `e altrettanto` in `02.txt` l. 69.

---

### Status (2026-12-25)

- **Applied (`02.md`)**:
  - §4 (`34～48行`): briefly noted Dante's thankful response to God (ll. 46–48).
  - §5 (`49～57行`): added cross-reference to *Inf.* xx. 126 for Cain in the moon.
  - §8 (`94～111行`): fixed the inaccuracy on *suggetto* (l. 107) — quoted ll. 106–108 verbatim and clarified that *suggetto* is the underlying substrate of the snow itself (water/vapour) stripped of its accidental qualities of whiteness and coldness, not the ground beneath the snow.
  - §10 (`127～132行`): noted *mente profonda* (l. 131) as God or the cherub guiding the stellar sphere.
- **Unchanged (`02.txt`)**: Translation file intentionally left untouched per instructions; minor memo items (ll. 9, 38, 69 *e altrettanto*, 73–76, 128) remain open if desired.

## Canto 3

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/004-canto-03.md`)

Targets:
- [03.txt](03.txt)
- [03.md](03.md)

### Translation (`03.txt`)

#### Issues

No major errors found. Multi-tercet Italian `«...»` speeches (ll. 25–33, 37–41, 43–57, 58–66, 70–87, 97–120) are cleanly kept intact (split only around `と、彼女は言った。` at ll. 25–26 and 98).

- **Mixed closing-quote punctuation**: `03.txt` alternates between `。」` (ll. 33, 120) and `」。` (ll. 41, 57, 66, 87). Standardize to one style across the file (and across Cantos 1–6: `01`, `02`, `06` use `。」`, while `04`, `05` use `」。`).
- **ll. 14–15 «白い額に置かれた真珠も、 / それに劣らず、私たちの瞳に映るほどである»** for *che perla in bianca fronte / non vien men forte a le nostre pupille*: leaving out the adjective after `それに劣らず` makes the comparison slightly ambiguous (it can be read as "no less vividly" rather than "comes no less strongly [i.e., the reflection is at least as hard to discern as a pearl on a white brow]"). Clarifying `それに劣らず淡く` or `それより弱く映ることは決してない` helps. Minor.
- **l. 12 «底が見えなくなるほどには深くない»** for *non sì profonde che i fondi sien persi*: takes *persi* as "lost" (valid traditional reading alongside Wicksteed's "darkened"). Choice.
- **l. 66 «より親しく神に近づくために»** for *per più farvi amici*: interpretive addition of `神に` matches the sense ("friends of God"); Wicksteed renders "more dear". Choice.

#### Variant readings (no problem; recorded for reference)

- l. 15 «それに劣らず、私たちの瞳に映る»: follows base text (*men forte*). Oelsner reads *men tosto* ("not slowlier").
- l. 54 «その定めによって形づくられ»: follows base text (*del suo ordine formati*). Oelsner reads *informati*.
- l. 84 «私たちに御心と同じことを望ませる»: follows base text (*'n suo voler ne 'nvoglia*). Oelsner reads *a suo voler*.

#### Good points

- l. 30 «ここに置かれているのです» avoids making *rilegate* sound like penal exile.
- l. 85 «そして、神の意志のうちに、私たちの平和があります。» is concise and resonant.
- ll. 95–96 «どのような織物を織りかけて、 / その端まで杼を通しきれなかったのかを。» renders the weaving/shuttle metaphor faithfully and vividly.
- l. 108 «その後の私の生涯がどうであったかは、神がご存じです。» captures Piccarda's restraint.

### Commentary (`03.md`)

#### Line ranges and gaps

All section headings (`1～9` through `127～130`) are contiguous, cover all 130 lines, and contain no out-of-range quotes. All quoted Japanese lines match `03.txt` verbatim. Unlike `en/`, §6 (`70～90行`) properly includes and discusses ll. 88–90.

- **§7 `91～108行`**: ll. 91–96 (food simile and weaving/shuttle metaphor *tela … spuola* for the unfinished vow) are not quoted or discussed. Minor.

#### Content

- **Qualification on vows (§7, ll. 101–102)**: the lines are quoted (`愛が、その方の御心にかなうものとした誓願を`), but the prose does not emphasize what Wicksteed/Oelsner stresses: *not every* vow is accepted by God — only one charity conforms to his pleasure (anticipating Canto 5, ll. 64–84). Worth adding.
- **Why the moon is "slowest" (§4, l. 51)**: prose notes the moon is nearest Earth and lowest, without explaining the astronomy noted by Wicksteed/Oelsner (slowest in the daily East-to-West revolution, though swiftest in its own West-to-East orbit). Minor.
- **Forese Donati note (§4, l. 49)**: mentions Piccarda's brothers Forese and Corso well; optionally add a caution against confusing this Forese with Dante's brother-in-law Forese (Gemma Donati's brother).

#### Consistent with the references

- Beatrice as sun, inverted error of Narcissus, "substances" vs. accidental appearance
- *voti* / *vòti* pun (l. 57), *crea* vs. *natura face* (l. 87)
- St Clare, Corso Donati, Rossellino della Tosa (§7)
- The three "winds" of Swabia (Barbarossa, Henry VI, Frederick II) and legend status of Constance's religious vows

#### Priority

1. Standardize `。」` / `」。` punctuation in `03.txt` (and ideally across Cantos 1–6).
2. Add the qualification on acceptable vows (ll. 101–102) in §7.
3. Optional: clarify ll. 14–15 in `03.txt` and briefly discuss ll. 91–96 and the "slowest sphere" astronomy (l. 51).

---

### Status (2026-12-25)

- **Applied (`03.md`)**:
  - §4 (`34～54行`): clarified that Forese Donati here is Dante's friend (son of Simone Donati, *Purg.* xxiii), not Gemma's brother (son of Manetto Donati); explained why the Moon's sphere is `もっとも遅い天球` (l. 51: smallest radius, hence slowest in the east-to-west diurnal rotation, though swiftest in its own west-to-east orbital period).
  - §7 (`91～108行`): quoted ll. 91–96 verbatim and explained the food simile and weaving/shuttle metaphor (*tela … spuola*) for Piccarda's unfinished vow; added the theological qualification on acceptable vows (ll. 101–102: only vows charity conforms to God's pleasure are accepted, anticipating *Par.* v. 64–84).
- **Unchanged (`03.txt`)**: Translation file intentionally left untouched per instructions; memo notes on mixed `。」`/`」。` punctuation and ll. 14–15 phrasing remain open.

## Canto 4

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/005-canto-04.md`)

Targets:
- [04.txt](04.txt)
- [04.md](04.md)

### Translation (`04.txt`)

#### Issues

No major errors found. Beatrice's long speech (ll. 16–114) is cleanly enclosed in `「...」`, properly uses inner `『...』` for the quoted question (ll. 19–21), and consistently uses `」。`.

- **l. 140 «それほどまでに神々しい愛の火花で»** for *di faville d'amor così divini*: grammatically *divini* (masc. pl.) agrees with *occhi* (l. 139) rather than *faville* (fem. pl.) — i.e., eyes so divine, filled with sparks of love. Minor.
- **l. 63 «星々をユピテル、メルクリウス、マルスと呼ぶにまで至ったのです»** for *a nominar trascorse*: `星々を` is a helpful interpretive addition; strictly, calling upon/naming them as deities is meant (clarified in `04.md` §5). Minor.
- **ll. 67–69 «信仰へ向かう理由であって、 / 異端的な邪悪さのしるしではありません»** for *è argomento / di fede e non d'eretica nequizia*: clear reading of a famously disputed line (Wicksteed renders "argument of faith", glossed as "subject matter on which faith exercises itself"). Choice.

#### Variant readings (no problem; recorded for reference)

- l. 81 «聖なる場所へ逃げ帰ることができたのに»: follows base text (*rifuggir nel santo loco*). Oelsner reads *ritornare al*.

#### Good points

- ll. 1–6 (free man, lamb, dog/hinds) and ll. 100–105 (Alcmaeon, *per non perder pietà si fé spietato*) are sharp and natural.
- l. 30 «さらにはマリアさえも、» cleanly captures the inclusive sense of *non Maria*.
- ll. 124–138 (truth as the beast's den, doubt as a shoot at the foot of truth, balance/scales) read smoothly and accurately.

### Commentary (`04.md`)

#### Line ranges and gaps

All section headings (`1～12` through `136～142`) are contiguous, cover all 142 lines, and contain no out-of-range quotes. Unlike `en/`, §4 (`40～48行`) and §5 (`49～63行`) align properly with the archangels (ll. 46–48) and planetary gods (ll. 61–63). All quoted Japanese lines match `04.txt` verbatim.

#### Content

- **Alcmaeon backstory (§8, ll. 100–105)**: mentions only that he killed his mother at his father's command. Wicksteed/Oelsner gives the myth (Eriphyle bribed with the necklace of Harmonia, Amphiaraus) and cross-references *Inf.* xx and *Purg.* xii. Worth adding briefly.
- **Wording mismatches with `04.txt`**:
  - §2 cites `「胆汁」` for l. 27 *felle*, while `04.txt` l. 27 translates it as `毒` (matching l. 65 *velen*).
  - §9 cites `「最初に愛する方の愛する者」` for l. 118 (*O amanza del primo amante*), while `04.txt` l. 118 has `根源の愛の主に愛される方よ`.
  - §4 mentions `『トビト記』`, while `04.txt` l. 48 writes `トビア`; a brief note that the Vulgate calls both father and son *Tobias* (the father is healed) prevents confusion.
- **Disputed line and glosses (optional)**:
  - §6 (ll. 64–69): does not mention that *argomento di fede* is a much-disputed passage.
  - §5 (ll. 49–54): does not mention that Dante knew the *Timaeus* through Chalcidius's Latin paraphrase.
  - §10 (l. 131): `疑い` matches `04.txt`, though Wicksteed/Oelsner stresses *dubbio* means "question/difficulty" rather than skeptical doubt (the prose itself explains this well).

#### Consistent with the references

- Buridan's ass parallel, Daniel ii, Empyrean as the true home of all blessed souls
- Sense and intellect (Aristotle), Scripture's figurative language, *Timaeus* and soul as form
- Star influences vs. idolatry, St Lawrence and Mucius Scaevola
- Absolute vs. conditioned will, doubt as a shoot springing from truth

#### Priority

1. Add the brief Alcmaeon backstory (Eriphyle, Harmonia's necklace, Amphiaraus) in §8.
2. Harmonize the minor wording mismatches with `04.txt` (`胆汁`/`毒`, `最初に愛する方の愛する者`, `トビア`/`トビト記`).
3. Optional: note Chalcidius for the *Timaeus*, the disputed reading of *argomento di fede*, and *dubbio* = "question".

---

### Status (2026-12-25)

- **Applied (`04.md`)**:
  - §2 (`13～27行`): harmonized `胆汁` → `毒` to match `04.txt` l. 27, noting *felle* literally means "bile/gall" and echoes l. 65 *velen*.
  - §4 (`40～48行`): harmonized wording with `04.txt` l. 48 (`トビアの病を癒やした`), identifying Raphael and noting the Vulgate uses *Tobias* for both father and son (*Tobit* xi. 2–17).
  - §5 (`49～63行`): noted Dante knew Plato's *Timaeus* via Chalcidius's Latin paraphrase.
  - §6 (`64～78行`): noted that *argomento di fede* (ll. 68–69) is a famously disputed phrase.
  - §8 (`91～114行`): added Alcmaeon's full backstory (Eriphyle bribed with Harmonia's necklace to betray Amphiaraus, cf. *Inf.* xx. 31–36, *Purg.* xii. 50–51).
  - §9 (`115～123行`): harmonized `最初に愛する方の愛する者` → `根源の愛の主に愛される方よ` to match `04.txt` l. 118 (*O amanza del primo amante*).
  - §10 (`124～135行`): clarified that *dubbio* (l. 131) denotes a question/difficulty sprouting from newly grasped truth, not skeptical doubt.
- **Unchanged (`04.txt`)**: Translation file intentionally left untouched per instructions; minor memo notes (ll. 63, 140) remain open if desired.

## Canto 5

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/006-canto-05.md`)

Targets:
- [05.txt](05.txt)
- [05.md](05.md)

### Translation (`05.txt`)

#### Issues

No major errors found. Multi-tercet Italian `«...»` speeches (ll. 1–15, 19–84, 115–120, 122–123, 124–129) are properly kept intact, and closing quotes consistently use `」。`.

- **l. 67 «彼は「私は過ちを犯した」と言うべきでした、»** for *cui più si convenia dicer ‘Mal feci’*: uses nested `「」` inside Beatrice's outer `「...」` speech (ll. 19–84). Should use `『私は過ちを犯した』` for consistency with Canto 4 ll. 19–21.
- **l. 15 «魂を神の裁きへの不安から解き放つことができるか»** for *che l'anima sicuri di letigio*: *letigio* means "dispute/suit/process" (as in a claim before divine justice); `神の裁きへの不安から` slightly psychologizes it. Minor.
- **l. 70 «美しいわが身の運命を嘆き»** for *onde pianse Efigènia il suo bel volto*: literally "wept for her own fair face" (lamenting her beauty that did not save her). Minor nuance.
- **l. 84 «自分ひとりで、好き勝手に跳ね回ってはなりません»** for *seco medesmo a suo piacer combatte*: softens *combatte* ("fights/butts playfully with itself"). Minor.

#### Variant readings (no problem; recorded for reference)

- l. 3 «あなたの視力が耐えられる限度を»: follows base text (*del viso tuo*). Oelsner reads *degli occhi tuoi*.
- l. 76 «新約と旧約の聖書»: follows base text (*il novo e 'l vecchio*). Oelsner reverses the order.
- l. 126 «その光がきらめくのですから»: follows base text (*perch' e' corusca*, referring to the light). Oelsner reads *ei corruscan* (the eyes).

#### Good points

- ll. 35, 39 distinguish the *dispensa* wordplay naturally (`免除を認める` / `消化するには`).
- l. 33 «あなたは不当に取り戻したもので、善い仕事をしようとしているのです。» renders *maltolletto* clearly.
- ll. 109–111 handle *carizia* precisely (`苦しいほどの欠乏`), matching the commentary's explicit gloss.
- ll. 55–57 and 136–137 reorder the Italian cleanly compared with the stiffer English order.

### Commentary (`05.md`)

#### Line ranges and gaps

All section headings (`1～18` through `127～139`) are contiguous, cover all 139 lines, and contain no out-of-range quotes. Unlike `en/`, §6 (`64～72行`) properly includes Iphigenia and §7 (`73～84行`) properly includes the lamb simile. All quoted Japanese lines match `05.txt` verbatim.

- **§8 `85～99行`**: l. 87 (`世界が最も生き生きとしている方へ`) is not quoted or explained. Wicksteed/Oelsner notes *quella parte ove 'l mondo è più vivo* can mean the equator, the equinoctial point, or the sun — all three of which coincide at the date of the vision.

#### Content

- **Evil greed / pardoners (§7, ll. 79–81)**: explained only generally (`貪欲に惑わされる人々`). Wicksteed/Oelsner stresses that these lines target unscrupulous **pardoners** (贖宥販売者・免償符売り) who encouraged rash vows and offered easy remissions (cf. *Par.* xxix. 118–126) — the main thrust of the warning. Important addition.
- **Minor wording mismatch (§4, l. 38)**: prose cites `「硬い食物」`, whereas `05.txt` l. 38 writes `固い食べ物`.
- **Optional details from reference**:
  - §4 (l. 51): cites *Leviticus* xxvii; could also mention *Exodus* xiii. 13, xxxiv. 20, *Numbers* xviii. 15–18.
  - §11 (ll. 115–117): note the Church Militant vs. Church Triumphant distinction behind *milizia* / *trionfo etternal*.
  - §12 (ll. 124–126): note this is the last reference to a blessed spirit's facial features seen by Dante in the revolving spheres.

#### Consistent with the references

- Knowledge preceding love, free will as God's greatest gift to angels and humans
- Matter vs. compact of a vow, *Leviticus* xxvii, the two keys (*Purg.* ix) and "four in six"
- Jephthah and Agamemnon/Iphigenia; thoughtful historical framing of l. 81
- Mercury veiled by the sun's rays, fish-pool simile, *carizia*, Justinian's radiant concealment

#### Priority

1. Identify the pardoners in §7 (ll. 79–81).
2. Explain l. 87 (`世界が最も生き生きとしている方`) in §8.
3. Change nested `「」` to `『』` in `05.txt` l. 67; harmonize `硬い食物` / `固い食べ物` in §4.

---

### Status (2026-12-25)

- **Applied (`05.md`)**:
  - §4 (`43～54行`): harmonized `硬い食物` → `固い食べ物` to match `05.txt` l. 38, and added references to *Exodus* xiii. 13, xxxiv. 20 and *Numbers* xviii. 15–18 alongside *Leviticus* xxvii.
  - §7 (`73～84行`): identified corrupt pardoners / false preachers as the target of `邪悪な欲望` (ll. 79–81) in contrast to Scripture and the Pope, with a cross-reference to *Par.* xxix. 118–126 (Sant'Antonio's pigs).
  - §8 (`85～99行`): quoted ll. 85–87 verbatim and explained *a quella parte ove 'l mondo è più vivo* (celestial equator, equinoctial point, and sun — all coinciding at the spring equinox of the vision).
  - §11 (`115～126行`): noted the Church Militant vs. Church Triumphant contrast behind `地上での戦い` / `永遠の勝利` (ll. 116–117).
  - §12 (`127～139行`): noted that ll. 124–126 mark the last reference to Dante discerning a blessed spirit's facial features in the revolving planetary spheres.
- **Unchanged (`05.txt`)**: Translation file intentionally left untouched per instructions; memo notes (l. 67 nested `「」` → `『』`, ll. 15, 70, 84) remain open.

## Canto 6

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/007-canto-06.md`)

Targets:
- [06.txt](06.txt)
- [06.md](06.md)

### Translation (`06.txt`)

#### Issues

No major errors found. The entire canto (ll. 1–142) is properly enclosed as one unbroken speech by Justinian, closing with `。」`.

- **ll. 104–105 «あの旗に正しく従ってはいないのだから、 / 正義とあの旗を切り離す者は、いつでも。»** for *ché mal segue quello / sempre chi la giustizia e lui diparte*: preserves the Italian inversion, leaving `いつでも` trailing awkwardly at the end. Minor.
- **l. 78 «突然の、痛ましい死を遂げた»** for *la morte prese subitana e atra*: *atra* is literally "black/grim/dismal"; `痛ましい` is slightly soft. Minor.
- **l. 45 «諸国の連合»** for *collegi*: good choice (matches `el/` and `eo/` "leagues", vs. Wicksteed "governments").

#### Variant readings (no problem; recorded for reference)

- l. 71 «次いで»: follows base text (*onde*). Oelsner reads *poscia*.
- l. 75 «モデナとペルージャは悲しみに沈んだ»: follows base text (*fu dolente*). Oelsner reads *fe' dolente* ("it made doleful").
- l. 124 «異なる声が、甘美な調べを作る»: follows base text (*fanno*). Oelsner reads *fan giù* ("upon earth make").

#### Good points

- l. 21 «矛盾し合う二つの命題は、 / 一方が偽なら他方は真であると» explains the law of contradictories accurately and effortlessly.
- l. 59 «イゼール川もソーヌ川も» correctly identifies *Era* as the Arar (Saône).
- l. 10 «私は皇帝であった。そして今もユスティニアヌスである。» preserves the tense shift sharply.
- ll. 109–111 clarify *l'armi* (`その鷲の紋章`) and *suoi gigli* (`カルロの百合`) naturally.

### Commentary (`06.md`)

#### Line ranges and gaps

All section headings (`1～9` through `139～142`) are contiguous, cover all 142 lines, and contain no out-of-range quotes. Unlike `en/`, §11 (`97～111行`) cleanly includes the "new Charles" (ll. 106–111). All quoted Japanese lines match `06.txt` verbatim.

#### Content

- **Law of contradiction (§3, ll. 19–21)**: prose notes the shift from faith to direct vision, but does not explain the **law of contradiction** (Aristotelian logic: of any pair of contradictory propositions, one must be true and the other false) or cross-reference `ii. 43–45` (`第一の真理`). Wicksteed/Oelsner treats this as a key point.
- **Republican heroes and enemies (§6, ll. 43–54)**: Brennus, Pyrrhus, Hannibal, Scipio, and Pompey are named without brief identification (e.g., Brennus and the Gauls, Pyrrhus of Epirus, Hannibal of Carthage, Scipio Africanus's youth, Pompey's early triumph). Torquatus, Cincinnatus, the Decii/Fabii (grouped without distinguishing them), the anachronism of "Arabs" for Carthaginians, and Fiesole *are* explained.
- **Minor wording mismatches with `06.txt`**:
  - §6 cites `「おまえが生まれた町の上の丘」`, whereas `06.txt` ll. 53–54 reads `おまえがその麓で生まれたあの丘`.
  - §6 writes `「アラブ人」`, whereas `06.txt` l. 49 has `アラビア人`.
  - §7 writes `ファルサロス` (`06.txt` l. 65: `ファルサリア`); §8 writes `ブルートゥス` (`06.txt` l. 74: `ブルトゥス`). Minor transliteration differences.
- **Optional details from reference**:
  - §11 (ll. 106–108): could add Charles II's sobriquet ("Charles the Lame"), his titles (King of Naples, titular King of Jerusalem), and note that `より強大な獅子` (l. 108) has no single agreed referent.
  - §14 (ll. 133–135): could name the four daughters' royal husbands (Louis IX of France, Henry III of England, Richard of Cornwall, Charles of Anjou) per Villani vi. 90.

#### Consistent with the references

- Constantine's eastward move reversing Aeneas, "bird of God", *Cesare fui e son Iustinïano*
- Justinian's law code (*Corpus Juris*), Agapetus and Monophysitism (with caution on the historical chronology), Belisarius
- Pallas, Alba Longa, Horatii/Curiatii, Sabine women, Lucretia, "Arabs" anachronism, Fiesole
- Caesar's campaigns, Augustus and the temple of Janus, Brutus and Cassius, Tiberius/Crucifixion, Titus, Charlemagne and the Lombards
- Guelfs vs. Ghibellines, Charles II of Anjou, Mercury's harmony of voices, legend of Romeo de Villeneuve and Dante's self-identification

#### Priority

1. Explain the law of contradiction and cross-reference `ii. 43–45` in §3 (ll. 19–21).
2. Add brief identifications of Brennus, Pyrrhus, Hannibal, Scipio, and Pompey in §6 (ll. 43–54).
3. Fix the minor quote mismatch in §6 (`町の上の丘` vs. `06.txt` ll. 53–54; `アラブ人`/`アラビア人`) and optionally smooth `06.txt` ll. 104–105.

### Status (2026-12-25)

- **Applied (`06.md`)**:
  - §3 (`13～27行`): explained the Aristotelian law of contradiction / contradictories at ll. 19–21 and cross-referenced *Par.* ii. 43–45 (`人が認める第一の真理のように`).
  - §6 (`43～54行`): briefly identified Brennus, Pyrrhus, Hannibal, Scipio Africanus, and Pompey, and distinguished the Decii and Fabii; harmonized `アラブ人` → `アラビア人` (l. 49) and `おまえが生まれた町の上の丘` → `おまえがその麓で生まれたあの丘` (ll. 53–54, Fiesole) to match `06.txt`.
  - §7 (`55～72行`) and §8 (`73～81行`): harmonized transliterations `ファルサロス` → `ファルサリア` (`06.txt` l. 65) and `ブルートゥス` → `ブルトゥス` (`06.txt` l. 74).
  - §11 (`97～111行`): added Charles II's sobriquet (`跛王カルロ`) and titles (King of Naples, titular King of Jerusalem), and noted that `より強大な獅子` (l. 108) has no single agreed referent.
  - §14 (`127～138行`): named Raymond Berengar's four daughters' royal husbands (Louis IX, Henry III, Richard of Cornwall, Charles of Anjou) per Villani vi. 90.
- **Unchanged (`06.txt`)**: Translation file intentionally left untouched per instructions; minor memo notes (ll. 78, 104–105) remain open if desired.

## Canto 7

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/008-canto-07.md`)

Targets:
- [07.txt](07.txt)
- [07.md](07.md)

### Translation (`07.txt`)

#### Issues
No major errors found. Minor points:
- **ll. 55–57 and 124–129 (nested quote brackets inside Beatrice's speech)**: Beatrice's speech runs continuously from l. 19 (`「私の誤ることのない見通しによれば、`) to l. 148 (`。」`), but both embedded speeches of Dante use `「...」` rather than `『...』` (`あなたは言う、「聞いたことは、よくわかります。...ほかならぬこの方法を」と。` and `あなたは言う、「私には、水も火も、...ではありませんか」と。`), closing the outer `「` prematurely.
- **ll. 1–3 «「ホサンナ、聖なる万軍の神よ、...これらの王国の、幸いなる炎を！」»**: Justinian's mixed Latin/Hebrew hymn is translated wholly into Japanese. Acceptable for readability, and `07.md` §1 preserves the original wording and explains the mixed languages.
- **ll. 106–108 «だが、行いは、それをなす者からの贈り物として、／いっそう喜ばれるものである、それがいっそうよく表すほど、／その行いの源である心の善良さを。»**: *da l'operante* means "on the part of the doer / from the doer" (Wicksteed: "the doer's deed is the more gracious"); `からの贈り物として` slightly over-interprets the phrasing, and the trailing clause order is somewhat awkward.
- **ll. 109–111 «世界にその刻印を押す神の善は、／ご自身のすべての道を進むことを、／あなたがたを再び引き上げるために、よしとされた。»**: Keeps the Italian clause order slightly; readable, though `あなたがたを再び引き上げるために、ご自身のすべての道を進むことをよしとされた` would be smoother.

#### Variant readings (no problem; recorded for reference)
- **l. 21 «罰せられた»**: *punita* (base text). Oelsner reads *vengiata* ("avenged").
- **l. 76 «賜物»**: *dote* (base text). Oelsner reads *cose*.
- **l. 133 «元素»**: *li alimenti* (base text, archaic sense). Oelsner reads *gli elementi*. `07.md` §10 explains `alimenti`.

#### Good points
- **l. 72 «後から生じた被造物の力には»** for *a la virtute de le cose nove*: very clear explanatory rendering of *cose nove* (contingent/changing created things).
- **ll. 139–141 «あらゆる動物と植物の魂を、…引き出すのは、／聖なる天体の光と運動である。»**: Natural Japanese cleft construction that avoids the awkwardness of preserving the Italian word order.
- **l. 112 «最初の日から最後の夜までのあいだに»**: Reverses the Italian order smoothly into idiomatic Japanese.

### Commentary (`07.md`)

#### Line ranges and gaps
All 12 section headings (`1～9`, `10～24`, `25～39`, `40～51`, `52～63`, `64～78`, `79～90`, `91～105`, `106～120`, `121～138`, `139～144`, `145～148`) are contiguous, with zero out-of-range quotes.
- Note: §3 (`25～39行`) quotes ll. 25–33 and summarizes ll. 34–39 only in a short closing paragraph without quoting them; acceptable.

#### Content
- **l. 6 (`doppio lume`, "double light")**: §1 explains it as `皇帝としての栄光と、至福者としての栄光` ("glory as emperor and glory as a blessed soul"). Temple Classics (Oelsner) takes it as the glory of the **lawgiver** and the glory of the **emperor**. Both readings exist in commentary tradition, so it is worth noting the alternative reading stressed by Oelsner.
- **ll. 70–72 (theological difficulty)**: Oelsner notes that *prima materia* and the material heavens are also direct creations of God, yet are not "free" in the sense of free choice (nor is *prima materia* exempt from change). Not mentioned in §6 (optional).
- **ll. 30–33 (Trinity)**: Oelsner points out the Trinity reference in *Word, Creator, Love*. §3 discusses the Word and Incarnation but does not highlight the Trinity (optional).
- **ll. 103–105 (*Psalm* xxv. 10)**: Oelsner links God's "ways" to mercy and truth (*Ps.* xxv. 10); not explicitly cited in §8–§9 (optional).
- **ll. 145–148 (resurrection of the damned)**: Oelsner notes Anselm's response to the objection concerning the "resurrection unto wrath" (optional).
- All quoted Italian and Japanese lines match `07.txt` verbatim.

#### Consistent with the references
- Mixed Latin/Hebrew hymn (`Osanna`, `sabaòth`, `malacòth`)
- Adam as "the man not born", the Word, one person and two natures
- Crucifixion as just (human nature) and unjust (divine person), with an appropriate historical caution against anti-Jewish readings
- Anselm's *Cur Deus homo* logic of satisfaction, God's two ways, mercy and justice
- Direct vs. secondary creation, `alimenti` = four elements, plant/animal vs. rational souls, resurrection of the body

#### Priority
1. Fix nested quote brackets (`『...』`) at `07.txt` ll. 55–57 and 124–129.
2. Note Oelsner's "lawgiver and emperor" reading for the "double light" (l. 6) in `07.md` §1.
3. Optional: mention the ll. 70–72 difficulty in §6 and smooth `07.txt` ll. 106–108.

---

### Status (2026-12-25)

- **Fixed in `07.md`:** Added Oelsner's (Temple Classics) reading of *doppio lume* (l. 6) as the combined glory of the lawgiver and military emperor alongside the standard blessed-light + imperial-glory reading in §1.
- **Deferred in `07.txt` (unchanged in this pass):** Nested quote brackets (`「...」` → `『...』`) at ll. 55–57 and 124–129; minor phrasing polish at ll. 106–108 (*da l'operante*) and 109–111.
- **Optional / left as is:** Notes on the *prima materia* theological difficulty (ll. 70–72), Trinity allusion (ll. 30–33), *Ps.* xxv. 10 (ll. 103–105), and Anselm on the resurrection of the damned (ll. 145–148).
- **Verification:** 12 sequential section headings (`1～148`), 85 quoted lines match canonical Italian/Japanese pairs verbatim, zero `〜` (U+301C).

## Canto 8

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/009-canto-08.md`)

Targets:
- [08.txt](08.txt)
- [08.md](08.md)

### Translation (`08.txt`)

#### Issues
No major errors found. Minor points:
- **l. 37 and l. 75 (nested quote brackets)**:
  - Inside Charles Martel's first speech (ll. 32–39, `「...」`), l. 37 uses `「知性によって第三天を動かすあなたがたよ」と。`, closing the outer `「` prematurely. Use `『...』`.
  - Inside Charles Martel's main speech (ll. 49–84, `「...」`), l. 75 uses `「死ね、死ね！」と叫ぶ反乱へ`, again closing the outer `「` prematurely. Use `『...』`.
- **l. 29 «「ホサナ」»**: Inconsistent with `07.txt` l. 1 (`「ホサンナ`). Pick one transliteration across cantos.
- **l. 1 «自らの魂を危うくすることに、»**: The particle `ことに` is slightly awkward Japanese; `自らの魂を危うくして` or `危うくすることにも` reads more smoothly.
- **ll. 25–27 «それまでのめぐりを離れ、…／高きセラフィムから始まった、そのめぐりを。»**: Slightly redundant trailing appositive repeating `めぐりを`.
- **ll. 80–81 «彼の船に、／すでに重荷を積んだ船に、»**: Slight repetition of `船に`.
- **ll. 106–108 «その働きの結果を、そのように生み出すでしょう、／秩序ある作品ではなく、破滅となるように。»**: The cataphoric `そのように` mirrors Italian *sì ... che* a bit literally.

#### Variant readings (no problem; recorded for reference)
- **l. 21 «内なる神を見る深さ»**: *viste interne* (base text). Oelsner reads *eterne* ("eternal vision").
- **l. 44 «どうか、あなたはどなたですか»**: *Deh, chi siete?* (base text). Oelsner reads *Di' chi siete?*.
- **l. 93 «どうして苦いものが生じうるのでしょうか»**: *com' esser* (base text). Oelsner reads *come uscir*.

#### Good points
- **l. 96 «今は背を向けているあなたも、顔を向けられるでしょう。»**: Supplies `今は` clearly (avoiding the contradiction of a literal rendering without "now"), preparing cleanly for l. 136.
- **ll. 97–99 «あなたの昇るこの王国のすべてを／動かし、満ち足らせる至善は、»**: Clean, idiomatic Japanese syntax for the inverted Italian clause.
- **ll. 109–111**: Handles the double-negative conditional (`e ciò esser non può, se ... non son manchi`) accurately and clearly.
- **l. 34 «天上の君たち»**: Preserves the Italian *principi celesti* phrasing without forcing an over-narrow translation.

### Commentary (`08.md`)

#### Line ranges and gaps
All 10 section headings (`1～12`, `13～33`, `34～48`, `49～57`, `58～90`, `91～102`, `103～117`, `118～126`, `127～138`, `139～148`) are contiguous, with zero out-of-range quotes.
- **Minor coverage gap in §5 (`58～90行`)**: ll. 85–90 (Dante's subtle double joy that Charles sees it *and* sees it in God) are included in §5's line range, but §5 does not discuss them.

#### Content
- **Angels of Venus (ll. 34–37) — Thrones vs. Principalities**: §3 quotes the *Convivio* canzone and calls them `天使`, but does **not** explain that in *Convivio* ii. 6 Dante assigned the third heaven to the **Thrones** (`座天使`) and later changed his mind to **Principalities** (`権天使`, cf. *Par.* xxviii. 125; also cf. *Par.* ix. 61). Oelsner stresses this shift as the main point of the self-quotation.
- **Generosity of Charles II (ll. 82–83)**: §5 repeats that Robert was born from a generous father without noting Oelsner's point that Dante nowhere else credits Charles II with generosity (cf. *Par.* vi. 106–108). Optional.
- **Winds "visible or not" (ll. 22–23)**: Not explained in §2 (Oelsner cites Averroes: lightning and wind). Optional.
- **Geography of Apulia/Naples (ll. 61–63)**: §5 summarizes it as `イタリア南部はナポリ王国` without explaining Tronto, Verde (Garigliano), Bari, Gaeta, and Catona. Optional.
- **Historical distinction**: Helpful note in §4 distinguishing Charles Martel of Anjou from Charles Martel of the Franks, and careful caveat in §10 that Louis and Robert are not explicitly named in ll. 145–147.
- All quoted Italian and Japanese lines match `08.txt` verbatim.

#### Consistent with the references
- Cyprian/Venus, third epicycle, Dione, Cupid and Dido (*Aen.* i)
- Charles Martel (d. 1295), Florence visit (1294), Hungary, Sicilian Vespers (1282), Robert and Catalan followers
- Aristotle on social/political nature, Solon, Xerxes, Melchizedek, Daedalus, Esau and Jacob, Romulus/Quirinus
- "King fit for preaching" (l. 147)

#### Priority
1. Explain the change from Thrones to Principalities (ll. 34–37) in `08.md` §3.
2. Fix nested quote brackets (`『...』`) at `08.txt` ll. 37 and 75, and align `ホサナ` / `ホサンナ` between `07.txt` and `08.txt`.
3. Add a brief note on Dante's joy seen in God (ll. 85–90) in §5 (or adjust §5–§6 boundaries), and optionally note Charles II's generosity (ll. 82–83).

---

### Status (2026-12-25)

- **Fixed in `08.md`:** Added explanation in §3 (ll. 34–37) of Dante's shift from *Convivio* ii. 6 (Thrones / `座天使` moving Venus) to Principalities (`権天使`, cf. *Par.* xxviii. 125; Thrones as mirrors of divine judgment in *Par.* ix. 61). Covered ll. 85–90 in §5 with canonical quote block and discussion of Dante's double joy discerned in God, plus a brief note on Charles II's generosity (ll. 82–83).
- **Deferred in `08.txt` (unchanged in this pass):** Nested quote brackets (`「...」` → `『...』`) at ll. 37 and 75; cross-canto `ホサナ` / `ホサンナ` alignment with `07.txt` l. 1; minor phrasing polish at ll. 1, 25–27, 80–81, and 106–108.
- **Optional / left as is:** Winds "visible or not" (ll. 22–23) and Apulia/Naples river/town glosses (ll. 61–63).
- **Verification:** 10 sequential section headings (`1～148`), 59 quoted lines match canonical Italian/Japanese pairs verbatim, zero `〜` (U+301C).

## Canto 9

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/010-canto-09.md`)

Targets:
- [09.txt](09.txt)
- [09.md](09.md)

### Translation (`09.txt`)

#### Issues
No major errors found. Minor points:
- **l. 29 «一つの小さな炎»**: *una facella* (diminutive of *face*) is "little torch / firebrand" (for the tyrant Ezzelino). `小さな炎` slightly softens the ominous firebrand imagery.
- **l. 135 «書き込みのある余白»**: *vivagni* means "edges/margins"; adding `書き込みのある` ("annotated") is a reasonable gloss, though slightly narrower than "worn/thumbed margins".
- **ll. 82–84 (split opening)**: Splits Folco's speech across `incominciaro allor le sue parole` (`「...」と、／そのとき、彼の言葉が始まった。／「...`), faithfully matching the base Italian punctuation. No issue, noted for completeness.

#### Variant readings (no problem; recorded for reference)
- **l. 4 «進む»**: *muover* (base text). Oelsner reads *volger*.
- **l. 68 «貴いものと»**: *per cara cosa* (base text). Oelsner reads *preclara cosa* ("illustrious").
- **l. 107 «これほど大きな愛の働き»**: *affetto* (base text). Oelsner reads *effetto*.
- **l. 108 «上の世界は下の世界をめぐらせている»**: reads *torna* transitively as "revolves" (standard modern reading); Wicksteed translates "bringeth back".

#### Good points
- **l. 54 «マルタの牢に入った者»**: Base text has lowercase *malta* (a papal prison). Explicitly rendering it `マルタの牢` prevents readers from confusing it with the island of Malta.
- **l. 84 «大地を取り巻くあの海から入り込み、»**: Clear, natural choice following Wicksteed's "forth from that sea".
- **l. 99 «私の髪の色に恋がふさわしかった歳月のあいだは»**: Renders *infin che si convenne al pelo* very clearly.
- **ll. 73, 81 (`s'inluia`, `m'intuassi`, `t'inmii`)**: Clear translations backed by a thorough explanation of Dante's coinages in `09.md` §6.

### Commentary (`09.md`)

#### Line ranges and gaps
All 11 section headings (`1～6`, `7～24`, `25～36`, `37～45`, `46～63`, `64～81`, `82～102`, `103～108`, `109～126`, `127～135`, `136～142`) are contiguous, with zero out-of-range quotes.

#### Content
- **Fall of Acre, 1291 (l. 126)**: §9 does not quote ll. 124–126 or mention the **fall of Acre in 1291**, which Oelsner identifies as the immediate occasion for the rebuke of the pope's indifference to the Holy Land.
- **Length of the Mediterranean (ll. 85–87)**: §7 lists Ebro, Macra, Bougie, and Marseilles, and mentions Caesar's siege of Marseilles, but does **not** explain ll. 85–87 (`ついには子午線となる、／もとの場所では地平線であったものが`): in Dante's geography the Mediterranean spans a 90° quadrant.
- **«bella Clemenza» (l. 1)**: §1 states `一般にはカルロの娘と解されますが、同名の妻とする説もあります。` Oelsner stresses serious chronological/textual difficulties with *both* identifications (the wife died before 1300 or 1301; calling a father "thy Charles" to a daughter is awkward) and leaves the question open. Calling it disputed would be safer.
- **Small wording mismatches with `09.txt`**:
  - §3 writes `「小さな火」（*facella*）`, while `09.txt` l. 29 has `一つの小さな炎` (l. 31 has `その火`).
  - §5 writes `「親切な司祭」`, while `09.txt` l. 58 has `気前のよい司祭`.
- **Optional omissions**: §7 names Dido, Phyllis, and Hercules without summarizing their stories (ll. 97–102); §3 omits Cunizza's 1265 manumission deed in the house of the Cavalcanti; §6 omits the Seraphim allusion (*Isaiah* vi. 2) in l. 78.
- All quoted Italian and Japanese lines match `09.txt` verbatim.

#### Consistent with the references
- Ezzelino da Romano, Cunizza and Sordello, Folco of Marseilles (troubadour, monk, bishop; Albigensian Crusade caveat)
- Padua / Can Grande (1314), Rizzardo da Camino (1312), Bishop Alessandro Novello of Feltre, `malta` prison
- Thrones as mirrors of divine judgment, *s'inluia* / *m'intuassi* / *t'inmii*
- Rahab, the earth's shadow cone, `palma` pun, Lucifer (`ルチフェロ`, ll. 127–129 — explained properly!), florin, Decretals, Nazareth, Roman martyrs

#### Priority
1. Add the **fall of Acre (1291)** for l. 126 and explain the **90° Mediterranean geography** (ll. 85–87) in `09.md`.
2. Soften "generally understood as the daughter" for `bella Clemenza` (l. 1) to reflect the dispute.
3. Align minor quote wording in `09.md` §3 (`小さな火` vs. `小さな炎`) and §5 (`親切な司祭` vs. `気前のよい司祭`).

---

### Status (2026-12-25)

- **Fixed in `09.md`:** Softened *bella Clemenza* (l. 1) in §1 to note both Charles Martel's wife Clemence of Habsburg and daughter Clemence of Hungary and the chronological/textual dispute. Explained Dante's 90° Mediterranean length vs. modern ~42° in §7 with canonical quote block (ll. 85–87). Added the fall of Acre (1291) deflecting the papacy from the Holy Land in §9 with canonical quote block (ll. 124–126). Aligned wording with `09.txt` in §3 (`小さな火` → `小さな炎`) and §5 (`親切な司祭` → `気前のよい司祭`).
- **Deferred in `09.txt` (unchanged in this pass):** Minor nuances at l. 29 (*facella*), l. 135 (*vivagni*).
- **Optional / left as is:** Summaries of Dido, Phyllis, and Hercules (ll. 97–102); Cunizza's 1265 manumission deed; Seraphim allusion (*Isa.* vi. 2, l. 78).
- **Verification:** 11 sequential section headings (`1～142`), 79 quoted lines match canonical Italian/Japanese pairs verbatim, zero `〜` (U+301C).

## Canto 10

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/011-canto-10.md`)

Targets:
- [10.txt](10.txt)
- [10.md](10.md)

### Translation (`10.txt`)

#### Issues
No major errors found. Minor points:
- **ll. 1–2 «父と子とが永遠に発する愛とともに、その御子を見つめて、／――その愛は、両者から永遠に発するものである――»**: Line 2 (`che l'uno e l'altro etternalmente spira`) is translated twice — once folded into l. 1 and again redundantly in the parenthetical l. 2. Trim the duplicate phrasing from l. 1 (e.g., `愛とともに、その御子を見つめて、／――その愛は、父と子とから永遠に発するもの――`).
- **l. 57 «喜びのすべてをもって»** for *con tutto 'l suo gradir*: *gradir* means "willing consent / will" (Wicksteed: "with all its will"). Better than "gratitude", but `意志のすべて` or `喜ばしい同意のすべて` would be more exact.
- **l. 96 «迷いさえしなければ、そこでよく養われる道を。»**: Cross-canto inconsistency with `11.txt` ll. 25 and 139, where the exact same line is rendered `そこではよく肥え太る` (`むなしいものを追って迷わなければ`).
- **l. 120 «そのラテン語の著述を»** for *del cui latino*: *latino* can also mean "discourse" (Wicksteed: "discourse"), as `12.txt` l. 144 translates it (`言葉`). Minor.

#### Variant readings (no problem; recorded for reference)
- **l. 99 «ケルンのアルベルトゥスであり»**: *è di Cologna* (base text). Oelsner reads *fu di Colonia*.

#### Good points
- **l. 51 «いかに聖霊を発し、いかに御子を生むかを示すことで。»**: Clear, explicit rendering of the Trinity's inner processions.
- **l. 63 «一つに集中していた私の心を、再び幾つものものへ向けた。»**: Smooth and idiomatic.
- **l. 132 «そのリカルドゥスは、観想において人間を超えるほどであった。»**: Clarifies the antecedent cleanly.
- **l. 148 «喜びが永遠となる、あの場所でなければ。»**: Captures Dante's coinage *s'insempra* naturally.

### Commentary (`10.md`)

#### Line ranges and gaps
All 15 section headings (`1～6`, `7～21`, `22～27`, `28～39`, `40～54`, `55～63`, `64～81`, `82～93`, `94～102`, `103～108`, `109～114`, `115～123`, `124～129`, `130～138`, `139～148`) are contiguous, with zero out-of-range quotes. (Already keeps ll. 19–21 properly inside §2 `7～21行`.)

#### Content
- **The spring equinox / Aries (ll. 28–33)**: §4 (`28～39行`) does **not** explain that ll. 31–33 (the sun joined to "that part recalled above", circling on the spirals where it appears ever earlier) pinpoint the **spring equinox** (nor does §2 name Aries/Libra as the intersection points in ll. 7–9). Oelsner emphasizes that the passage fixes the equinox with exact precision.
- **Siger's death (ll. 133–135)**: §14 does not explain why Siger felt death came slowly (`苦しい思いの中で、死が訪れるのを遅いと感じた`); Oelsner notes he died (apparently assassinated) at the papal court in Orvieto. Optional.
- **The *filioque* controversy (l. 2)**: §1 notes Western theology accurately (`父と子から聖霊が発する`) without naming the *filioque* or 1054 schism (optional).
- **Boethius' theological tracts / foreknowledge and free will**: Optional background stressed in Oelsner's extended note.
- All quoted Italian and Japanese lines match `10.txt` verbatim (including the duplicate wording at ll. 1–2).

#### Consistent with the references
- Trinity in creation, ecliptic/equator, Sun as minister and "Sun of the angels", *eclissò*
- **Latona's daughter = Diana / Moon and halo** (ll. 67–69 — properly explained!)
- Thomas and Albert, Gratian, Peter Lombard and the poor widow, Solomon (1 Kings iii)
- Pseudo-Dionysius, Orosius, Boethius and Ciel d'Oro, Isidore, Bede, Richard of St. Victor
- Siger of Brabant and the Rue du Fouarre, clock simile, *s'insempra*

#### Priority
1. Remove the duplicated clause in `10.txt` ll. 1–2 (and update the matching quote in `10.md` §1).
2. Add the **spring equinox** (and Aries/Libra) to `10.md` §2/§4.
3. Align `10.txt` l. 96 (`よく養われる`) with `11.txt` ll. 25 and 139 (`よく肥え太る`), and optionally refine *gradir* (l. 57) and note Siger's death at Orvieto.

---

### Status (2026-12-25)

- **Fixed in `10.md`:** Identified the two intersection points of the diurnal celestial equator and oblique ecliptic in §2 (ll. 7–9) as the vernal equinox (first point of Aries) and autumnal equinox (first point of Libra). Added canonical quote block (ll. 28–33) in §4 explaining that the sun joined to that intersection and circling on the spirals where it appears ever earlier pinpoints the vernal equinox in Aries.
- **Deferred in `10.txt` (unchanged in this pass):** Trimming the duplicated clause at ll. 1–2 (matching quote in `10.md` §1 left untouched verbatim); cross-canto alignment of l. 96 (`よく養われる`) with `11.txt` ll. 25 and 139 (`よく肥え太る`); minor refinements at l. 57 (*gradir*) and l. 120 (*latino*).
- **Optional / left as is:** Siger's death at Orvieto (ll. 133–135); naming the *filioque* controversy / 1054 schism (l. 2); Boethius' theological tracts.
- **Verification:** 15 sequential section headings (`1～148`), 99 quoted lines match canonical Italian/Japanese pairs verbatim, zero `〜` (U+301C).

## Canto 11

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/012-canto-11.md`)

Targets:
- [11.txt](11.txt)
- [11.md](11.md)

### Translation (`11.txt`)

#### Issues
No major errors found. Minor points:
- **ll. 25–26 (nested quote brackets)**: Inside Thomas's continuous speech (ll. 19–139, `「...」`), ll. 25–26 use `「そこではよく肥え太る」` and `「第二の者は生まれなかった」` instead of `『...』` — closing the outer `「` prematurely. By contrast, l. 139 properly uses `『そこではよく肥え太る、むなしいものを追って迷わなければ』`.
- **ll. 67–69 «また、彼女が恐れずにいるのを見たという話も、役には立たなかった、／アミクラテとともに、その声にも動じずにいた彼女を、／世界じゅうを恐れさせたあの者が見たという話も。»**: Repeats `という話も` awkwardly across the tercet, and `その声にも` is slightly ambiguous as to whether "that voice" is Caesar's or Amyclas's.
- **ll. 58–59 «ある女性のために戦いへと／父に向かって走ったからだ。»**: Slightly awkward/ambiguous Japanese for *in guerra del padre corse* ("ran into war against his father"); `父に背く戦いへと走った` would be clearer.
- **l. 138 «限定の意味»** for *il corrègger*: Clear choice for the condition "if one does not stray". (Oelsner notes the variant *coreggier*, "the Dominican [rebuking]".)

#### Variant readings (no problem; recorded for reference)
- **l. 22 «はっきり説明してほしい»**: *si ricerna* (base text). Oelsner reads *discerna*.
- **l. 26 «第二の者は生まれなかった»**: *nacque* (base text). Oelsner reads *surse* (matching x. 114).
- **l. 72 «彼女はキリストとともに十字架の上で泣いたというのに。»**: *pianse* (base text). Oelsner reads *salse* ("mounted the cross"). **`11.md` §6 mistakenly follows *salse* — see below.**

#### Good points
- **l. 70 «揺るがず、勇敢であったことも»**: Captures *feroce* accurately as "undaunted/courageous".
- **l. 66 «この人が現れるまで、求婚されることなく過ごしていた。»**: Clear syntax (no subject confusion).
- **l. 117 «それ以外の死の床を望まなかった»**: Natural rendering of *bara*.
- **l. 139**: Correctly uses `『...』` inside the outer `「...」` speech.

### Commentary (`11.md`)

#### Line ranges and gaps
All 13 section headings (`1～12`, `13～27`, `28～42`, `43～57`, `58～63`, `64～75`, `76～87`, `88～99`, `100～108`, `109～117`, `118～123`, `124～132`, `133～139`) are contiguous, with zero out-of-range quotes. (Already includes ll. 25–27 properly in §2 `13～27行`.)

#### Content
- **CRITICAL discrepancy on l. 72 (`pianse` vs. `salse`)**: §6 states `清貧はキリストとともに十字架に上った、という像です。` ("mounted the cross with Christ"), following Oelsner's variant **`salse`**, whereas both the base Italian text (*dante-corpus*) and `11.txt` l. 72 read **`pianse`** (`彼女はキリストとともに十字架の上で泣いた`). Align §6 with *pianse* and optionally note *salse* as a famous variant reading.
- **Discrepancy on l. 7 (`rubare`)**: §1 summarizes the pursuits as `法律、医学、聖職、権力、商業、肉欲、怠惰`, turning `rubare` (`略奪`, plunder/robbery) into `商業` ("commerce") and omitting `公の務め` (*civil negozio*).
- **Stray English word in §1**: `その reasoning は誤った結論へ進みます。` Replace `reasoning` with `推論`.
- **Assisi geography (ll. 43–48)**: §4 writes only `ウンブリア地方の地理が詳しく示された後`, omitting the specific landmarks stressed by Oelsner: Tupino, the Chiascio (stream from Blessed Ubaldo's hill), Perugia's Porta Sole, and Nocera/Gualdo's "heavy yoke" (Angevin rule or the barren eastern slope).
- **Optional omissions**: §4 omits the wordplay on *Ascesi* ("I have ascended") vs. *Oriente* (l. 53); §8 omits the enigma of `meglio in gloria del ciel si canterebbe` (ll. 94–96); §1 does not specify Hippocrates' *Aphorisms* (l. 4); §13 does not mention the variant *coreggier* (l. 138).
- All quoted Italian and Japanese lines match `11.txt` verbatim.

#### Consistent with the references
- The two doubts (x. 96, 114), Seraphim and Cherubim
- *Ascesi* and Orient, Ganges, bishop's court, Pietro Bernardone, *et coram patre*
- **Amyclas and Caesar** (Lucan, *Phars.* v — properly explained!)
- Bernard, Giles, Sylvester, Innocent III (1209–1210), Honorius III (1223), al-Kamil (1219), La Verna (1224), death (1226)
- Decline of the Dominicans spoken by Thomas

#### Priority
1. Fix the `pianse` vs. `salse` discrepancy in `11.md` §6 (`十字架に上った` → `十字架の上で泣いた`, optionally mentioning the *salse* variant).
2. Fix the stray English word `reasoning` and `商業` → `略奪` (and `公の務め`) in `11.md` §1.
3. Fix nested quote brackets (`『...』`) at `11.txt` ll. 25–26, and expand the geography of ll. 43–48 in `11.md` §4.

---

### Status (2026-12-25)

- **Fixed in `11.md`:** Replaced stray English `reasoning` with `推論` and corrected the l. 7 summary from `商業` to `略奪` (*rubare*) and `公の務め` (*civil negozio*) in §1. Expanded Assisi's surrounding geography in §4 with canonical quote block (ll. 43–48) naming the Tupino, the Chiascio (from Blessed Ubaldo's hill), Mount Subasio, Perugia's Porta Sole, and Nocera/Gualdo under the "heavy yoke" (Angevin/Perugian domination, noting the alternative harsh-slope reading). Fixed the critical `pianse` vs. `salse` discrepancy in §6 (l. 72) by quoting ll. 70–72 and changing `十字架に上った` to `十字架の上で泣いた`, with a note on the traditional variant *salse*.
- **Deferred in `11.txt` (unchanged in this pass):** Nested quote brackets (`「...」` → `『...』`) at ll. 25–26; minor phrasing polish at ll. 58–59 and 67–69.
- **Optional / left as is:** *Ascesi* vs. *Oriente* wordplay (l. 53); Hippocrates' *Aphorisms* (l. 4); *coreggier* variant (l. 138).
- **Verification:** 13 sequential section headings (`1～139`), 82 quoted lines match canonical Italian/Japanese pairs verbatim, zero `〜` (U+301C), no stray `reasoning` or `十字架に上った`.

## Canto 12

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/013-canto-12.md`)

Targets:
- [12.txt](12.txt)
- [12.md](12.md)

### Translation (`12.txt`)

#### Issues
No major errors found. Minor points:
- **l. 123 (nested quote brackets)**: Inside Bonaventura's continuous speech (ll. 31–145, `「...」`), l. 123 uses `「私は、かつての私のままである」と読める頁を。` instead of `『...』`, closing the outer `「` prematurely. (By contrast, l. 78 properly uses `『私はこのために来たのだ』`.)
- **l. 93 «神の貧しき人々のものである十分の一税でもなく、»**: Translates the Latin *decimas, quae sunt pauperum Dei* into Japanese. Acceptable and readable; note that unlike `07.md` §1 (which preserves the Latin hymn), `12.md` §8 does not quote l. 93.
- **l. 142 «これほど偉大な勇士を讃えるよう»** for *ad inveggiar*: Standard choice for this crux ("to praise" vs. "to emulate / vie with", Wicksteed: "to emulous speech").

#### Variant readings (no problem; recorded for reference)
- **l. 21 «内側の輪に»**: *a l'intima* (base text). Oelsner reads *all' ultima* (understood as the innermost).
- **l. 22 «ほかの大いなる祝祭も»**: *l'altra festa grande* (base text). Oelsner reads *l'alta* ("high great festival").

#### Good points
- **ll. 79–80 «フェリーチェ――幸いな人！／…ジョヴァンナ――神の恵みを受けた人»**: Glosses both etymologies directly in the verse translation so l. 81 makes immediate sense.
- **ll. 88, 94 «教皇座に…／彼が求めたのは»**: Smoothly handles the six-line gap between *a la sedia* and *addimandò* in natural Japanese.
- **l. 129 «左手に属する心づかい»**: Matches `12.md` §12 verbatim (`「左手に属する心づかい」`).
- **l. 78**: Properly uses `『...』` inside the outer speech.

### Commentary (`12.md`)

#### Line ranges and gaps
All 13 section headings (`1～9`, `10～21`, `22～36`, `37～45`, `46～60`, `61～81`, `82～87`, `88～96`, `97～105`, `106～114`, `115～126`, `127～141`, `142～145`) are contiguous, with zero out-of-range quotes. (Already keeps the Noah covenant properly inside §2 `10～21行`.)

#### Content
- **Name mismatches between §12's table and `12.txt` ll. 130–134**:
  - l. 130: `12.txt` has `アウグスティヌス` (Latin form), while `12.md` table has `アゴスティーノ` (Italian form).
  - l. 133: `12.txt` has `サン・ヴィクトルのユーグ` (French), while `12.md` table has `サン＝ヴィクトルのフーゴー` (German/Latin).
  - l. 134: `12.txt` has `ピエトロ・マンジャドーレ`, while `12.md` table has `ペトルス・コメストル` without noting they are the same person ("Peter the Eater").
- **Minor wording mismatches with `12.txt`**: §1 `「聖なる臼」` (`12.txt` l. 3: `聖なる挽き臼`), §4 `おびえ` (`12.txt` l. 39: `疑いに満ち`), §6 `「幸福な者」` / `「主の恩寵」` (`12.txt` ll. 79–80: `幸いな人` / `神の恵みを受けた人`), §12 `「第一の学芸」` (`12.txt` l. 138: `学芸の第一`).
- **«the first counsel» (l. 75)**: §6 notes Dominic's inclination to poverty from the floor anecdote, but does not explicitly explain `キリストが最初に与えた勧め` (l. 75) as the evangelical counsel of poverty (*Matt.* xix. 21, the first of the three "counsels of perfection").
- **Optional omissions**: Papal sanction date of **1216** (Honorius III, l. 98); naming **Boniface VIII** as the degenerate pope of l. 90; noting Jerome as the source for *Giovanna*'s etymology (ll. 80–81); mentioning Petrus Hispanus's 12 treatises (*Summulae Logicales*, l. 135); briefly noting the *inveggiar* crux (l. 142) and Joachim's Age of the Spirit (ll. 140–141).
- All quoted Italian and Japanese lines match `12.txt` verbatim.

#### Consistent with the references
- Millstone simile, Iris, Echo, Noah's covenant
- Emperor and army, Calahorra (`Calaroga`), arms of Castile and León, *drudo*, mother's and godmother's dreams, *Dominicus*
- **Felice and Giovanna** (ll. 79–81 — explained properly!)
- Ostiense and Taddeo, papal see vs. holder, the three declined requests, 24 plants
- *gromma*/mold, Casale and Acquasparta in the right order, **"left-hand care"** (matched verbatim!)
- Bonaventura's companions (including Joachim), *discreto latino*

#### Priority
1. Harmonize the companion names in `12.md` §12 table with `12.txt` ll. 130–134 (especially noting `ピエトロ・マンジャドーレ` = `ペトルス・コメストル`).
2. Fix nested quote brackets (`『...』`) at `12.txt` l. 123.
3. Briefly explain Christ's "first counsel" (poverty, *Matt.* xix. 21) in `12.md` §6, and optionally add the 1216 sanction date and Boniface VIII.

### Status (2026-12-25)

- **Fixed in `12.md`:** Bridged the names of the companions in §12's table with `12.txt` ll. 130–134 (`アウグスティヌス（アゴスティーノ）`, `サン・ヴィクトルのユーグ（サン＝ヴィクトルのフーゴー）`, `ピエトロ・マンジャドーレ（ペトルス・コメストル）`, noting the shared "Eater" meaning). Identified Christ's "first counsel" (l. 75) in §6 with canonical quote block (ll. 73–75) as evangelical poverty (*Matt.* 19:21, the first of the three counsels of perfection). Aligned minor wording with `12.txt` in §1 (`聖なる臼` → `聖なる挽き臼`), §4 (`おびえ` → `疑いに満ち`), §6 (`幸福な者` / `主の恩寵` → `幸いな人` / `神の恵みを受けた人`), and §12 (`第一の学芸` → `学芸の第一`).
- **Deferred in `12.txt` (unchanged in this pass):** Nested quote brackets (`「...」` → `『...』`) at l. 123.
- **Optional / left as is:** Honorius III sanction date (1216, l. 98); naming Boniface VIII (l. 90); Jerome's etymology of *Giovanna* (ll. 80–81); *Summulae Logicales* (l. 135); *inveggiar* crux (l. 142); Joachim's Age of the Spirit (ll. 140–141).
- **Verification:** 13 sequential section headings (`1～145`), 74 quoted lines match canonical Italian/Japanese pairs verbatim, zero `〜` (U+301C).

## Canto 13

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/014-canto-13.md`)

Targets:
- [13.txt](13.txt)
- [13.md](13.md)

### Translation (`13.txt`)

#### Issues
- No major errors found.
- **l. 18 «一方は前へ、他方は後ろへと進むさまを。»** for *che l'uno andasse al primo e l'altro al poi*: a known crux—contrary rotation (as rendered here and in `13.md` §1) versus one taking the lead and the other following (Wicksteed: "one should take the lead, and the other follow"). A legitimate choice.
- **l. 41 «貫かれる前にも後にも、これほど十分な償いをなし、»** for *e prima e poscia tanto sodisfece*: accurate to the Italian word order, though slightly ambiguous in Japanese as to whether "before and after" means before and after the piercing itself or satisfaction for sins committed both before and after the Crucifixion (the standard theological sense). Minor.
- **ll. 79–80 «熱い愛が、明澄な知によって、／第一の力に属するその知によって、素材を整え、印を刻むなら、»** for *se 'l caldo amor la chiara vista / de la prima virtù dispone e segna*: Oelsner calls the original syntax ambiguous (Love acting via Vision as instrument vs. Love and Vision acting together with the primal Power). The translation cleanly resolves it as instrumental, but repeating `明澄な知によって、／第一の力に属するその知によって、` is slightly clunky. Minor.
- **l. 106 «『現れた』という言葉に»** for *al “surse”*: clearly tracks the back-reference to *Par.* 10.114 (*surse*), while l. 142 translates *surgere* as `立ち上がる` (`一方は立ち上がるかもしれず`). Consistent and readable; `13.md` §12 usefully points out the shared verb *surgere*.
- **Closing quotation punctuation**: `13.txt` places the period outside the closing bracket (`」。`, l. 142), whereas `14.txt`–`16.txt` place it inside (`。」`) and `17.txt` mixes both. Minor cross-canto style point.

#### Variant readings (no problem; recorded for reference)
- l. 41: base text *e prima e poscia* (Oelsner reads *e poscia e prima*). Same sense.
- l. 46: base text *miri* (Oelsner reads *ammiri*). Rendered `いぶかしく思う`.
- l. 78: base text *ch'a l'abito de l'arte ha man che trema* (Oelsner reads *ch' ha l'abito dell'arte e man che trema*). Same sense.

#### Good points
- Clear, idiomatic Japanese throughout the difficult philosophical and astronomical passages (ll. 1–24, 52–87, 97–102).
- l. 25 cleanly glosses *Peana* (`パイアンたるアポロン`), and l. 101 adds `内接する形で` for the semicircle-triangle problem so the geometry is immediately intelligible.
- All single- and multi-tercet speech marks (`「...」` and nested `『...』`) are properly balanced and match the base Italian without premature splits.

### Commentary (`13.md`)

#### Line ranges and gaps
- All 12 sections are contiguous (`1–24` through `139–142`) with zero out-of-range quote blocks and zero drift between quote blocks and `13.txt`.
- **§7 `79～93行` / §8 `94～111行`**: ll. 88–93 (the transition asking how Solomon had no peer, and referring to *“Chiedi”* in 1 Kings 3) fall in §7, though §7 only briefly transitions to Solomon while §8 explains the request. Shifting to `79–87` / `88–111` would align slightly more tightly with the content. Minor.

#### Content
- **The nine "subsistences" (l. 59)**: §5 explains them as 「九階級の天使的知性」 (the nine orders of angelic intelligences), whereas Wicksteed/Oelsner take *nove sussistenze* as the nine heavens. Both readings are current in scholarship; briefly acknowledging the alternative reading ("nine heavens") would be fair. Optional.
- **The Chiana (l. 23)**: already explained in §1 (slow-moving Chiana vs. fastest *Primum Mobile*), unlike `en/13.md`. Optionally could add that in Dante's time it wound sluggishly through malarial swamps.
- **The four academic questions (ll. 97–102)**: concisely listed in §8. Optionally could explain the syllogistic rule behind necessary + contingent premises (as Oelsner does) and cite Euclid iii. 31 for the triangle in a semicircle.
- **The sword simile (ll. 128–129)**: §10 takes the "hacking/cutting" sense (`切り刻まれる`). Oelsner notes the alternative image of a distorted reflection in a sword blade. Optional.

#### Consistent with the references
- 15 + 7 + 2 = 24 stars, Ariadne's crown, the Chiana vs. *Primum Mobile*, Bacchus and Paean
- Trinity and Incarnation, Adam ("old") and Christ ("new Adam"), the Word as divine Idea
- Wax and seal, the artist with a trembling hand, direct creation of Adam and the Virgin
- Solomon in 1 Kings 3, royal prudence, *surse* restricted to kings, lead at the feet
- Parmenides/Melissus/Bryson via Aristotle, Sabellius and Arius, winter thorn and foundering ship, Berta and Martin, and the echo of *surgere* in l. 142

#### Priority
1. Optionally note the alternative reading of *nove sussistenze* (l. 59) as the nine heavens.
2. Optionally tighten §7/§8 boundary to `79–87` / `88–111` and expand briefly on the logic/geometry questions (ll. 97–102).

---

### Status (2026-12-25)
- **`13.md` updated**:
  - Adjusted §7/§8 boundary from `79～93` / `94～111` to `79～87` / `88～111` so ll. 88–93 (*“Chiedi”*, transition to Solomon) sit cleanly in §8.
  - §5: acknowledged the alternative reading of *nove sussistenze* (l. 59) as the nine heavens alongside the nine angelic orders.
  - §8: expanded the four scholastic/geometrical puzzles rejected by Solomon (ll. 97–102), including the syllogistic rule (necessary + contingent premises) and Euclid iii. 31 (triangle in a semicircle).
  - §1: added a brief note on the marshy slowness of the Chiana (l. 23); §10: noted the alternative sword-blade reflection reading for ll. 128–129.
- **`13.txt` unchanged** (outside scope): minor style items remain (ll. 41 word order, ll. 79–80 repeated clause, closing quotation punctuation `」。`).

## Canto 14

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/015-canto-14.md`)

Targets:
- [14.txt](14.txt)
- [14.md](14.md)

### Translation (`14.txt`)

#### Issues
- No major errors found.
- **l. 96 «おお、エリオスよ、かの霊たちをかくも飾りたもう方よ！»** for *«O Elïòs che sì li addobbi!»*: the pilgrim addresses God using Dante's hybrid word combining Hebrew *El/Eli* ("God") with Greek *helios* ("sun"). Transliterating it as `エリオス` is faithful to the Italian, **but because `14.md` never explains it**, Japanese readers will likely mistake it for the pagan sun-god Helios.
- **l. 26 «あの場所で味わったことがないのだ、»** for *non vide quive*: renders *quive* as referring to heaven (`あの場所` = *colà sù*), which is grammatically faithful to Italian *quivi* ("there"), though Wicksteed translates "here" (on earth). Worth noting as a defensible interpretive choice.
- **l. 118 «ジーガや竪琴が»** for *giga e arpa*: transliterates *giga* without explanation (a medieval bowed stringed instrument, viol/fiddle); a brief gloss in `14.md` §11 would help. Minor.
- **l. 125 «復活せよ」「勝利せよ」** for *«Resurgi» e «Vinci»*: naturally translates the Latin imperatives inside the verse, and `14.md` §11 helpfully supplies the original Latin `Resurgi` / `Vinci`.

#### Variant readings (no problem; recorded for reference)
- No Oelsner variant recorded for this canto that alters the sense.

#### Good points
- **l. 51 «その熱から生まれる輝きも増すのです。»** cleanly resolves *da esso* as the ardor (l. 50), avoiding the ambiguous "that" of `en/14.txt`.
- **ll. 136–137 «私が自らを責めるその点について、私を許してくれるだろう、／弁明のために責めているのだが、»** handles a famously knotty terzina clearly and gracefully.
- Quotation marks (`「...」`) are balanced and consistent (`。」` throughout).

### Commentary (`14.md`)

#### Line ranges and gaps
- All 12 sections are contiguous (`1–9` through `130–139`) with zero out-of-range quote blocks and zero drift between quote blocks and `14.txt`.

#### Content
- **Missing explanation of *Elïòs* (l. 96)**: §9 (`82～96行`) explains *olocausto* very well, but omits *Elïòs* completely. Explain that it blends Hebrew *El/Eli* ("God") with Greek *helios* ("sun") so readers do not take it as a pagan invocation of the sun-god.
- **Milky Way and motes in the sunbeam (ll. 97–99, 112–117)**: §10 mentions the Milky Way only in passing and skips the dust-motes simile entirely. Oelsner points to *Conv.* ii. 15 on why the wise debated the nature of the Milky Way. Optional.
- ***giga* (l. 118)**: briefly gloss `ジーガ` as a medieval bowed stringed instrument (viol/rebec). Optional.
- **Third circle and Holy Spirit (ll. 67–78)**: §8 takes a cautious line against mapping the three circles one-to-one onto the Trinity, whereas Oelsner reads the third circle explicitly as representing the Holy Spirit (noting its initial dimness mirrors the philosophical difficulty of the Third Person vs. vividness in spiritual experience). The commentary's caution is fair.
- **Bernard on the resurrection (ll. 64–66)**: §7 could optionally cite St. Bernard's *De diligendo Deo* (noted in Oelsner) alongside its excellent discussion of *mamme* and *forse*.

#### Consistent with the references
- Water ripples in a round vessel, Beatrice's unspoken question, Solomon as the speaker (angelic modesty)
- Grace → vision → ardor → brightness, resurrected body completing the person, coal and flame, "Amen" and the mothers/fathers
- Third circle and Holy Spirit, ascent to red Mars, *olocausto* (carefully distinguished from the modern historical term)
- Cross of Mars, *Cristo* rhymed only with itself, "Resurgi" and "Vinci", Beatrice's eyes growing purer as they ascend

#### Priority
1. Explain *Elïòs* (l. 96) in §9.
2. Optionally gloss `ジーガ` (l. 118) and expand briefly on the Milky Way (*Conv.* ii. 15) and the motes simile (ll. 112–117).

---

### Status (2026-12-25)
- **`14.md` updated**:
  - Fixed cross-canto spelling `カッチャグイダ` → `カッチャグイーダ` in §9 (matching `15.txt` and `15.md`–`18.md`).
  - §9: added canonical quote block for ll. 94–96 and explained *Elïòs* (`エリオス`, l. 96) as Dante's medieval etymological blend of Hebrew *El / Eli* ("God") and Greek *helios* ("Sun"), distinct from the pagan sun-god Helios.
  - §10: noted the medieval Milky Way debate (*Conv.* ii. 15) and the sunbeam dust-motes simile (ll. 112–117).
  - §11: glossed `ジーガ` (*giga*, l. 118) as a medieval bowed stringed instrument (viol/rebec).
- **`14.txt` unchanged** (outside scope): no major errors noted.

## Canto 15

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/016-canto-15.md`)

Targets:
- [15.txt](15.txt)
- [15.md](15.md)

### Translation (`15.txt`)

#### Issues
- **ll. 28–30 «おお、わが血を引く者よ、…／天の門が二度開かれたことがあろうか。」** for *«O sanguis meus ... bis unquam celi ianüa reclusa?»*: these three lines are **Latin** in the original, echoing Virgil and Scripture, but are translated into plain Japanese with no signal in `15.txt`. `15.md` §3 notes 「カッチャグイーダの最初の言葉はラテン語であり」, which the reader cannot tell from `15.txt` alone (same issue as `en/15.txt`).
- **ll. 1–2 «正しく向けられた愛がいつも溶け入る、善意に満ちた意志が、／その愛を絶えず受け入れながら、»** for *Benigna volontade in che si liqua / sempre l'amor che drittamente spira*: redundant padding in line 2 (`溶け入る` and `その愛を絶えず受け入れながら` say the same thing twice). Minor.
- **ll. 143–144 «その教えを奉じる民が不当に奪っているものに対して、／牧者たちの罪によって、おまえたちの正当な権利が奪われているのだ。»** for *di quella legge il cui popolo usurpa, / per colpa d'i pastor, vostra giustizia*: breaks the relative clause awkwardly and repeats `奪っている` / `奪われている` without making clear that *vostra giustizia* ("what is yours by right") is the direct object of *usurpa*. Smoothing the two lines together would clarify the syntax. Minor.
- **l. 23 «光の筋に沿って走っていった、»** for *per la lista radïal*: loses the geometric nuance of *radial* (along the radius/limb of the cross, without leaving its line; Wicksteed: "along the radial line"). Minor.
- **ll. 11–12 «永遠には続かないものへの愛のために、／あの愛を自ら脱ぎ捨ててしまう者は。»** for *per amor di cosa che non duri / etternalmente, quello amor si spoglia*: takes *etternalmente* with *non duri* rather than *si spoglia* (Wicksteed: "eternally doth strip him of this love"). A legitimate reading of a known syntactic ambiguity.

#### Variant readings (no problem; recorded for reference)
- l. 36: base text *gloria* (Oelsner reads *grazia*).
- l. 44: base text *sfogato* (Oelsner reads *sfocato*).
- l. 71: base text *arrisemi* (Oelsner reads *arrosemi*).
- l. 101: base text *gonne* (Oelsner reads *donne*).

#### Good points
- Warm, dignified tone for Cacciaguida's greeting, the humble speech of Dante (ll. 73–87), and the vivid domestic vignettes of old Florence (ll. 97–129).
- Quotation marks (`「...」`) are balanced and consistent (`。」` throughout).

### Commentary (`15.md`)

#### Line ranges and gaps
- All 12 sections are contiguous (`1–12` through `145–148`) with zero out-of-range quote blocks and zero drift between quote blocks and `15.txt`. Notably, `15.md` avoids all three boundary mismatches present in `en/15.md` (§3 covers `25–30`, §7 covers `88–96` including Alighiero, and §10 covers `130–138` including the brothers and wife).

#### Content
- **Bellincion Berti, the Nerli, and the Vecchietti (ll. 112–117)**: passed over without mention in §9 (`112～129行`). Bellincion Berti was the father of "good Gualdrada" (*Inf.* xvi. 37), and the Nerli and Vecchietti were leading old Florentine families whose simplicity contrasts with contemporary luxury.
- ***nona* and the Badia (l. 98)**: §8 gives `三時課` and `九時課` as 「おおむね午前9時と午後3時」, without naming the **Badia** (the abbey whose bell sounded the hours). Also, while *nona* is historically the 9th canonical hour (~3 PM), in Dante's Florence (*Conv.* iii. 6; iv. 23; noted by Oelsner) the bell of *nona* was rung at **noon (12:00)**. Worth clarifying.
- **Montemalo and Uccellatoio (ll. 109–111)**: only called 「ローマとフィレンツェの繁栄を比較する地名」 in §8; explaining that they are the hilltop vantage points where travelers first catch sight of Rome (Montemario) and Florence (Uccellatoio) makes the line vivid.
- **Sardanapalus (ll. 107–108)**: labeled 「贅沢と放縦の典型」, though adding that he was the legendary king of Assyria/Nineveh would help unfamiliar readers. Minor.
- **Editorial leftover in intro**: `訳は文脈に即したものとし、行をまたぐ構文も各行に分けて示します。` (line 5) reads like a drafting note absent from the other cantos. Minor.
- **Optional additions**: the numerical analogy of 5 and 6 radiating from 1 (ll. 55–57); the documentary fact that Alighiero was still alive in 1201, making Dante's "100 years and more" (ll. 92–93) slightly inaccurate; Moronto and Eliseo (l. 136) and the possible Elisei family link; and Mary invoked in childbirth (l. 133) vs. Diana (*Purg.* xx. 19–21).

#### Consistent with the references
- Lyre of heaven, shooting star and alabaster, Anchises and Aeneas (*Aeneid* vi)
- Mirror of God, "unequal wings" of mortal will and instrument, Alighiero on the terrace of pride
- Old walls, dowries, Cianghella and Lapo Salterello vs. Cincinnatus and Cornelia
- Baptistery, wife from the Po valley, Conrad III and the Second Crusade (with appropriate caution on historical evidence)

#### Priority
1. Note the Latin opening (ll. 28–30) more visibly in `15.txt` (or note the policy across cantos).
2. Clarify *nona* (noon in Dante's Florence) and name the Badia (l. 98); add notes on Bellincion Berti / Nerli / Vecchietti (ll. 112–117) and Montemalo / Uccellatoio (ll. 109–111).
3. Smooth the syntax of ll. 143–144 and remove the redundancy in ll. 1–2 and the intro drafting note.

---

### Status (2026-12-25)
- **`15.md` updated**:
  - Removed the leftover drafting note from the introduction.
  - §3: explicitly clarified that original ll. 28–30 (*O sanguis meus, o superinfusa / gratïa Deï...*) are spoken in Latin, echoing Anchises's *sanguis meus* in *Aeneid* vi.
  - §8: identified the church ringing *terza e nona* (l. 98) as the Badia Fiorentina, clarified that *nona* rang around noon in Dante's Florence (*Conv.* iii. 6; iv. 23), glossed Sardanapalus (ll. 107–108) as the legendary Assyrian king of Nineveh, and explained Montemalo (Monte Mario outside Rome) and Uccellatoio (north of Florence) as travelers' first hilltop viewpoints (ll. 109–111).
  - §9: added canonical quote block for ll. 112–117 and covered Bellincion Berti (father of "good Gualdrada", *Inf.* xvi. 37), the Nerli, and the Vecchietti (*quel del Vecchio*).
- **`15.txt` unchanged** (outside scope): minor items remain (Latin ll. 28–30 not marked in translation, ll. 1–2 repetition, l. 23 *radial*, ll. 143–144 syntax).

## Canto 16

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/017-canto-16.md`)

Targets:
- [16.txt](16.txt)
- [16.md](16.md)

### Translation (`16.txt`)

#### Issues
- No major errors found.
- **l. 143 «もし神が、お前をエーマ川に渡してしまっていたなら、»** for *se Dio t'avesse conceduto ad Ema*: `エーマ川に渡してしまっていたなら` can easily be misread as "let you cross the Ema" (*渡る/渡す*), whereas the Italian means "surrendered/handed you over to the Ema" (i.e., drowned you in it). Phrasing such as `エーマ川に引き渡していたなら` or `エーマ川に沈めてしまっていたなら` removes the ambiguity.
- **ll. 145–147 «だが、あの欠けた石像に対しては、そうなるはずだった、／橋を見守るその像に、フィレンツェが捧げることに、／最後の平和の時に、一人の犠牲者を。»** for *Ma conveniesi a quella pietra scema / che guarda 'l ponte, che Fiorenza fesse / vittima ne la sua pace postrema*: slightly broken/clunky particle syntax (`に対しては…捧げることに`), trying to follow the Italian clause order too closely. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 10: base text *a Roma s'offerie* (Oelsner reads *Roma sofferie*).
- l. 38: base text *trenta* (580 returns of Mars → c. 1091); Oelsner agrees on *trenta*, noting the MS variant *tre* (553 → 1106).
- l. 69: base text *del vostro* (Oelsner reads *del corpo*). Same sense.
- l. 138: base text *puose* (Oelsner reads *posto*). Same sense.

#### Good points
- **l. 69 «あなたがたの体の病の始まりとなるように。»** cleanly supplies `体の` (body's), fixing the unanchored "of yours" found in `en/16.txt`.
- **l. 123 «ジューダ家もインファンガーティ家も、立派な市民だった。»** uses natural Japanese word order (unlike `en/16.txt`).
- **l. 61** avoids the stray mid-sentence capitalization seen in `en/16.txt`, and **l. 103** vividly renders *la colonna del Vaio* (`リスの毛皮模様の柱を紋章とする家`).
- Quotation marks (`「...」`) are balanced and consistent (`。」` throughout).

### Commentary (`16.md`)

#### Line ranges and gaps
- All 14 sections are contiguous (`1–9` through `148–154`) with zero out-of-range quote blocks and zero drift between quote blocks and `16.txt`.
- **§12 `127～135行` / §13 `136～147行`**: ll. 133–135 (the Gualterotti, Importuni, and their "new neighbors" the Buondelmonti in Borgo) fall in §12's range but are never mentioned in §12's prose. Shifting to `127–132` / `133–147` (or adding a sentence in §12) fixes this cleanly.

#### Content
- **Factual error — Hugh of Tuscany's death year (§12, l. 129)**: states `1101年12月21日`. This is off by a full century: Hugh of Tuscany died on **December 21, 1001** (Villani / Oelsner mistakenly give **1006**; either way, **1101** is impossible since Cacciaguida himself was born around 1091!).
- **The four riddles of the family list** (shared omission with `en/16.md`):
  - **l. 56** (`アグリオーネの田舎者や、シーニャの男`): **Baldo d'Aguglione** (who defected from Whites to Blacks, cut a record out of the public books cf. *Purg.* xii. 105, and drafted the 1311 decree excluding Dante from recall) and **Fazio da Signa** (also defected to the Blacks, bitter foe of Henry VII).
  - **ll. 94–96** (`あの門の上には、新たな裏切りの重荷`): Porta San Pietro, held in Dante's time by the **Cerchi** (leaders of the Whites; cf. l. 65).
  - **l. 103** (`リスの毛皮模様の柱を紋章とする家`): the **Pigli**.
  - **l. 105** (`あの升のことで顔を赤らめる者たち`): the **Chiaramontesi**, one of whom falsified the salt measure (cf. *Purg.* xii. 105).
- **Buondelmonte murder year (§13)**: gives `1215年` (traditional date in Villani v. 38; other sources give **1216**). Worth noting consistency across cantos.
- **Optional additions**: *tre* (553 → 1106) variant for l. 38; Ravignani/Bellincione (ll. 97–99), Calfucci/Donati (l. 106), Ubertino Donati (l. 119), the Della Pera gate (ll. 124–126), the *consorteria* of the Amidei (Uccellini and Gherardini, l. 139), and Mosca de' Lamberti's fatal counsel (*Inf.* xxviii. 106).

#### Consistent with the references
- Mantle and shears, *voi* to Caesar, the Lady of Malehaut's cough
- 580 returns of Mars and 1091, Mars and the Baptist, Church as "stepmother" to Caesar
- Unlike `en/16.md`, §7 explains the blind bull and one sword vs. five (ll. 70–72), and §10 explains the Visdomini and Tosinghi (ll. 112–114)
- Uberti and Lamberti, Adimari, Hugh of Tuscany and Giano della Bella, Amidei and Buondelmonte, statue of Mars, lily of 1251

#### Priority
1. Fix the century-off typo `1101年` → `1001年` (noting Villani/Oelsner's `1006`) for Hugh of Tuscany in §12.
2. Solve the four riddles (ll. 56, 94–96, 103, 105) in §§6 and 9.
3. Clarify `エーマ川に渡して` (l. 143) and smooth ll. 145–147 in `16.txt`; align §12/§13 around ll. 133–135.

---

### Status (2026-12-25)
- **`16.md` updated**:
  - Fixed critical historical error in §12: Marquis Hugh of Tuscany's death date corrected from `1101年12月21日` → `1001年12月21日` (St. Thomas's feast day; noting Villani gives `1006年`).
  - Adjusted §12/§13 boundary from `127～135` / `136～147` to `127～132` / `133～147` and added coverage of the Gualterotti, Importuni, and their "new neighbors" the Buondelmonti in Borgo (ll. 133–135) in §13.
  - Solved all four family riddles: §6 identifies Baldo d'Aguglione and Fazio Morubaldini da Signa (l. 56); §9 identifies the Cerchi over Porta San Piero (Ravignani/Bellincione house, ll. 94–96), the Pigli (*colonna del Vaio*, l. 103), and the Chiaramontesi salt-stave fraud (*quei ch'arrossan per lo staio*, l. 105).
  - §13: noted that `1215年` for Buondelmonte's murder is Villani's traditional date (other sources give `1216年`).
- **`16.txt` unchanged** (outside scope): minor items remain (l. 143 `エーマ川に渡して` ambiguity, ll. 145–147 particle syntax).

## Canto 17

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/018-canto-17.md`)

Targets:
- [17.txt](17.txt)
- [17.md](17.md)

### Translation (`17.txt`)

#### Issues
- No major errors found.
- **Inconsistent closing quotation punctuation inside `17.txt` itself**: ll. 12, 27, 92, 99, and 142 place the period outside (`」。`), while **l. 120** places it inside (`。」`). Unify within the canto (and across cantos 13–18).
- **ll. 29–30 «そして、望んだとおりに、／ベアトリーチェが望んだとおりに、私の願いは打ち明けられた。»** for *e come volle / Beatrice, fu la mia voglia confessa*: redundant repetition of `望んだとおりに、` across the line break. Minor.
- **ll. 121–122 «私の宝が、その中で喜び輝いていた光は、／私がそこで見いだした宝を包む光は、まず、きらめいた、»** for *La luce in che rideva il mio tesoro / ch'io trovai lì, si fé prima corusca*: awkward repetition of both `宝` and `光は、` across the line break. Minor.
- **l. 13 «おお、私の愛する根なる方、»** for *O cara piota mia*: *piota* literally means "sole of the foot" or "turf" (Wicksteed: "Dear turf, wherein I root me"). Translating as `根` harmonizes with *radice* (15.89) and is standard. A choice.
- **l. 84 «金銭にも労苦にも心を奪われない、その姿に。»** for *in non curar d'argento né d'affanni*: `心を奪われない` ("not captivated by") fits `金銭` well, slightly soft for `労苦` (toils/hardships). Minor.

#### Variant readings (no problem; recorded for reference)
- l. 42: base text *torrente* (Oelsner reads *corrente*).
- l. 119: base text *viver* (Oelsner reads *vita*).
- l. 135: base text *fa* (Oelsner reads *fia*).
- l. 141: base text *ascosa* (Oelsner reads *nascosa*).

#### Good points
- **l. 130 «おまえの声が不快であるとしても、»** uses natural present tense (avoiding the awkward "will be" in `en/17.txt`).
- **l. 129 «疥癬のある者には、かゆいところを掻かせておけばよい。»** preserves the vivid bluntness of *lascia pur grattar dov' è la rogna*.
- **l. 8** preserves the exact Italian interruption (`mi disse`) cleanly; **l. 24** neatly glosses *tetragono* (`四角い石のように`).

### Commentary (`17.md`)

#### Line ranges and gaps
- All 11 sections are contiguous (`1–12` through `133–142`) with zero out-of-range quote blocks and zero drift between quote blocks and `17.txt`. Unlike `en/17.md`, §8 (`76～99行`) properly covers Cangrande's later deeds and the "incredible" things (ll. 85–93) as well as the conclusion (ll. 94–99).

#### Content
- **"Heavy words" (ll. 22–24)**: §1 refers only generally to 「地獄と煉獄で与えられた断片的な予告」. Oelsner cites the specific passages (Farinata *Inf.* x. 79–81, 121–123; Brunetto xv. 61–78, 88–99; Vanni Fucci xxiv. 142–151; Oderisi *Purg.* xi. 140–141; plus Currado Malaspina viii. 133–139 and Forese xxiv. 43–48). Naming at least the key ones would sharpen §1.
- **Cangrande's "incredible" deeds (ll. 85–93)**: mentioned briefly in §8; optionally cross-reference the *veltro* prophecy (*Inf.* i. 100–111), as Oelsner does.
- **l. 6 (lamp that changed its place)** and **ll. 100–102 (warp and weft, *trama* / *tela*)**: not explained. Optional.

#### Consistent with the references
- Phaethon and Clymene, foreknowledge and freedom, the ship on the stream
- Hippolytus and Phaedra, papal court ("where Christ is bought and sold"), condemnation of 1302
- La Lastra (1304) with fair caution, Bartolomeo and Cangrande della Scala, eagle on the ladder, Clement V and Henry VII
- "A party for thyself", the bitter bread and stairs, the wind and highest peaks, the purpose of famous *exempla*

#### Priority
1. Unify `」。` vs. `。」` at `17.txt` l. 120 (and clean up the repetitions in ll. 29–30 and 121–122).
2. Name the key earlier prophecies (Farinata, Brunetto, Vanni Fucci, Oderisi) in `17.md` §1.
3. Optionally compare *Inf.* i. 100–111 for Cangrande (ll. 85–93).

---

### Status (2026-12-25)
- **`17.md` updated**:
  - §1: named the key earlier prophecies of exile (Farinata *Inf.* x, Brunetto Latini *Inf.* xv, Vanni Fucci *Inf.* xxiv, Oderisi *Purg.* xi, Currado Malaspina *Purg.* viii, and Forese *Purg.* xxiv).
  - §8: noted the scholarly cross-reference to the *veltro* prophecy (*Inf.* i. 100–111) for Cangrande's unrevealed deeds.
- **`17.txt` unchanged** (outside scope): minor items remain (closing quote punctuation mismatch at l. 120 `。」` vs. `」。`, repetitions in ll. 29–30 and ll. 121–122, l. 84 `心を奪われない`).

## Canto 18

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/019-canto-18.md`)

Targets:
- [18.txt](18.txt)
- [18.md](18.md)

### Translation (`18.txt`)

#### Issues
- **ll. 91, 93 «「正義を愛せ」が、最初の、» / «「地を裁く者たちよ」が、最後に続いた。»** for *‘DILIGITE IUSTITIAM’* ... *‘QUI IUDICATIS TERRAM’*: translating the Latin inscription into Japanese **breaks the visual and numerical structure of the canto** (same issue as `en/18.txt`). L. 78 spells out **D, I, L**; l. 88 counts **five times seven (35) letters**; l. 94 stops at **the M of the fifth word**—none of which match the translated Japanese words. The Latin *DILIGITE IUSTITIAM* and *QUI IUDICATIS TERRAM* should remain in `18.txt`, with the Japanese translation given in `18.md` (where it already appears).
- **Name forms inconsistent between `18.txt` and `18.md` §2**: `18.txt` uses Italian forms (`オルランド`, `グリエルモ`, `リノアルド`, `ゴットフリード公`, `ロベルト・グイスカルド`), while `18.md` §2 uses French forms (`ローラン`, `ギヨーム`, `ルヌアール`, `ゴドフロワ・ド・ブイヨン`, `ロベール・ギスカール`). Either align them or note the equivalents in `18.md` §2 so readers can connect the two effortlessly. Minor.
- **l. 1 «ただ自らの思いを楽しんでいた、»** for *solo del suo verbo*: takes *verbo* as "inner word / thought" (like `en/18.txt`) rather than "discourse" (Wicksteed). A choice.

#### Variant readings (no problem; recorded for reference)
- l. 54: base text *parlare* (Oelsner reads *parole*). Same sense.
- l. 75: base text *or altra schiera* (Oelsner reads *or lunga*).
- l. 126: base text *dietro* (Oelsner reads *retro*). Same sense.

#### Good points
- Vividly conveys the transition from red Mars to white Jupiter (ll. 64–69), the sparkling letters (ll. 73–81), and the biting satire of John XXII and the florin (ll. 127–136).
- **l. 18** clearly renders *col secondo aspetto* (`反射する光となって`), and **l. 113** accurately renders *d'ingigliarsi a l'emme* (`Mの上で百合の形になることに`).
- Quotation marks (`「...」`) are balanced and consistent (`」。` outside throughout).

### Commentary (`18.md`)

#### Line ranges and gaps
- All 8 sections are contiguous (`1–27` through `133–136`) with zero out-of-range quote blocks and zero drift between quote blocks and `18.txt`. Notably, `18.md` fixes the boundary issue found in `en/18.md`: §5 (`94～114行`) properly includes ll. 112–114.

#### Content
- **The lily on the M (*ingigliarsi*, ll. 112–114)**: falls inside §5 (`94～114行`) and is translated in `18.txt` l. 113, **but is never mentioned or explained in `18.md` §5** (nor how the remaining souls complete the eagle's body and wings from the lily-topped M). Worth adding a sentence.
- **Warrior-saint names (ll. 43–48)**: cross-reference the Italian forms in `18.txt` with the French forms used in §2 (see above), and optionally distinguish which heroes are historical (Godfrey, Robert Guiscard) vs. from romance (Roland, William, Rainouart).
- **Omens from sparks (ll. 100–102)**: not explained (people struck a burnt log and counted the sparks to divine how many lambs or florins they would receive). Optional.
- **l. 136 (*Polo*)**: optionally note the colloquial/dismissive shortening of *Paolo* to *Polo* (contrasted with *il pescator* for Peter). Optional.
- **l. 111 (*nests*)**: §5 cleanly explains natural form/instinct coming from God; Oelsner also mentions the alternative interpretation of nests as nested heavens or bird instinct as a symbol of all created intelligence. Optional.
- **l. 130 (excommunication cancelled for money)**: accurately explained in §7; John XXII's dates (`1316〜1334`) are accurate in §8.

#### Consistent with the references
- "Blessed mirror", "second aspect" (paraphrased clearly), tree living from its summit
- Joshua, Judas Maccabeus, Charlemagne and Roland, William and Rainouart, Godfrey, Robert Guiscard
- Blush fading to white Jupiter (temperate between cold Saturn and hot Mars), Pegasus/Muse, *Wisdom* 1:1 (5 words, 35 letters), *TERRAM*
- Imperial eagle, painter without a teacher, smoke obscuring Jupiter's ray, cleansing of the temple, excommunication, John XXII, and the Florentine florin

#### Priority
1. Restore the Latin inscription *DILIGITE IUSTITIAM* / *QUI IUDICATIS TERRAM* in `18.txt` ll. 91, 93 (keeping the translation in `18.md`).
2. Mention *ingigliarsi* / the lily on the M (ll. 112–114) in `18.md` §5 and reconcile the Italian vs. French hero names between `18.txt` and `18.md` §2.
3. Optionally explain the spark-divination simile (ll. 100–102).

### Status (2026-12-25)
- **`18.md` updated**:
  - §2: bridged hero names with `18.txt` Italian forms (`マカベオ`, `オルランド`, `グリエルモ`, `リノアルド`, `ゴットフリード公`, `ロベルト・グイスカルド`) alongside the French/standard forms, distinguishing historical leaders (Godfrey, Robert Guiscard) from romance heroes (Roland, William, Rainouart).
  - §4: explicitly cited the full Latin inscription **DILIGITE IUSTITIAM QUI IUDICATIS TERRAM** (*Wisdom* 1:1, 5 words, 35 letters ending in **M**) to connect `18.txt`'s Japanese translation with the visual spelling (D, I, L and M → Eagle).
  - §5: explained *ingigliarsi a l'emme* (ll. 112–114) — the Gothic M crowned with a lily before shifting into the imperial Eagle's body and wings — and glossed the spark-divination simile (ll. 100–102).
  - §8: noted the colloquial shortening *Polo* (l. 136) contrasted with *il pescator* for Peter.
- **`18.txt` unchanged** (outside scope): ll. 91 and 93 still translate the Latin inscription into Japanese.

## Canto 19

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/020-canto-19.md`)

Targets:
- [19.txt](19.txt)
- [19.md](19.md)

### Translation (`19.txt`)

#### Issues
- **l. 69 «おまえがあれほど繰り返し問い続けていた正義を。»**: Syntax error (dangling accusative particle `を`). Line 67–68 sets up `奥底が` as the subject of `開き示された`, so `正義を` has no governing verb. Rewording to `問い続けていた、その正義を隠す奥底が。` or `その正義について。` fixes the construction.
- **ll. 70–78 «「ある人が岸辺に生まれる、…本人の罪はどこにあるのか」。»**: Nested quotation-mark error. The eagle's speech opened at l. 40 with `「` and closes at l. 90 with `」。`, so the inner quote (`“Un uom nasce… se ei non crede?”`) should use double corner brackets `『…』` (as l. 106 already does with `『キリスト、キリスト！』`), not `「…」。`.
- **ll. 107–108 «その者たちははるかに近くないところにいるだろう、 / キリストを知らない、ある者よりも、キリストから遠くに。»**: Awkward and tautological rendering of *assai men prope*. Saying both `はるかに近くないところに` and `キリストから遠くに` repeats the same point clumsily; `はるかに遠くにいるだろう` reads naturally.
- **l. 147 «自分たちの獣のために嘆き、叫んでいることを。»**: *per la lor bestia* means "because of / over their beast", not "for the sake of their beast". `ために` is slightly ambiguous; `のゆえに` or `のせいで` would be clearer. Minor.
- **ll. 43–45 «その力をどれほど深く刻み込もうとも、…変わりはなかった。»**: Softens *non poté suo valor sì fare impresso… che 'l suo verbo non rimanesse* ("could not so impress his power… that his Word did not remain"). Meaning is preserved, though slightly paraphrased. Minor.
- **l. 81 «わずか一尺にも満たぬ、その短い視力で。»**: *una spanna* is a hand-span (~20–23 cm), slightly under a *shaku* (~30 cm). Intelligible, but `19.md` §6 renders it literally as `一手幅`. Minor inconsistency.
- **ll. 22–23 «永遠に咲く花々よ、 / 永遠の喜びの花々よ、»**: Slightly repetitive phrasing for *perpetüi fiori / de l'etterna letizia*. Minor.
- **Note on closing quote punctuation**: `19.txt` places periods *outside* closing quotes (`」。`), whereas `20.txt` (ll. 72, 138), `21.txt` (ll. 102, 111, 135), `22.txt`, and `23.txt` generally place them *inside* (`。」`). Standardize across cantos.

#### Variant readings (no problem; recorded for reference)
- **l. 52 «おまえたちの見る力は»** (*vostra*): Oelsner reads *nostra* ("our") and notes *vostra* as the other reading. Follows the base text.
- **l. 56 «自らの根源を見きわめるほどには、»** (*che suo principio discerna*): Follows the base text (without *non*), taking *suo principio* as the object of *discerna*. Oelsner reads *non discerna*, turning the clause so that God discerns far beyond what appears to human sight.
- **ll. 116–117 «まもなく筆を動かして記される、あの行いが、»** (*moverà la penna*): Takes *penna* as the recording pen (matching Oelsner's note, while Wicksteed prints "wing" in the text). Acceptable choice; `筆を動かして記される` slightly paraphrases the active causative construction.

#### Good points
- **l. 120 «猪の一撃で死ぬことになる»**: Smoothly resolves the metonymy of *di colpo di cotenna* ("blow of boar's hide"), unlike an overly literal rendering.
- **l. 138 «国と二つの王冠を辱めたのだ。»**: Clear, natural handling of *han fatte bozze*.
- **l. 141 «ヴェネツィアの貨幣をまねて災いを招いた»**: Clearly unpacks *che male ha visto il conio di Vinegia*.
- **ll. 13–18, 22–33, 40–90, 97–99, 103–148**: All multi-tercet speeches are kept intact without premature splitting (aside from the nested bracket level at ll. 70–78).
- **l. 106 «『キリスト、キリスト！』»**: Properly uses nested double corner brackets inside the outer speech.

### Commentary (`19.md`)

#### Line ranges and gaps
All line ranges are contiguous and every quote block falls inside its section's stated range (no silently dropped quotes). However, there are three narrative boundary mismatches:
- **§5 `（70～84行）` / §6 `（85～96行）` / §7 `（97～102行）`**:
  - ll. 79–81 (*sedere a scranna*, *veduta corta d'una spanna*) are inside §5, yet discussed in **§6**.
  - ll. 82–84 (the role of Scripture: *se la Scrittura sovra voi non fosse*) are **not discussed at all**.
  - ll. 91–96 (the stork simile) are inside §6, yet discussed in **§7**.
  - Suggested fix: §5 `70～78行` (or keep `70～84行` and discuss Scripture in ll. 82–84), §6 `79～90行`, §7 `91～102行`.
- **§9 `（112～126行）` / §10 `（127～138行）`**: ll. 121–126 (Scotland, England, Spain, Bohemia) lie inside §9, yet are discussed in **§10** (after Charles II and Frederick!). Suggested fix: §9 `112～120行`, §10 `121～138行` (and reorder §10's prose to follow the text).
- **§2 `（22～39行）`**: ll. 34–39 (the falcon freed from its hood) lie inside §2, yet are **not discussed at all**. Optional, as in the `en/` memo.

#### Content
- **ll. 121–126, 136–138 (unnamed monarchs)**: §10 names Charles II and Frederick, but omits the names of the rulers of Scotland/England (Edward I and his Scottish opponents), Spain/Bohemia (Ferdinand IV of Castile and Wenceslaus II of Bohemia; Temple Classics Table II prints "Wencislas IV"), and the uncle and brother (James II of Majorca/Balearic Isles and James II of Aragon — §10 says only `アラゴンとマヨルカの王家`). Optionally, §11 could also name Denis of Portugal, Haakon V of Norway (Temple Classics Table III: "Hakon VI"), and Stephen Uroš II Milutin of Rascia. Also consider noting Frederick as Frederick II/III of Sicily (1296–1337) to distinguish him from Frederick II Hohenstaufen.
- **§10 paragraph order**: Introduces Charles II (ll. 127–129) and Frederick (ll. 130–135), then jumps back to ll. 121–126 (Scotland, England, Spain, Bohemia) before moving forward to ll. 136–138.
- **Wording mismatches between `19.md` prose quotes and `19.txt`**:
  - §2 `「断食」` vs `19.txt` `飢え` (*digiuno*).
  - §6 `「裁判官の席に座る」` / `一手幅` vs `19.txt` `裁きの座に着き` / `一尺にも満たぬ`.
  - §9 `アルブレヒト1世` (German) vs `19.txt` `アルベルト` (Italian) — fine, though glossing `アルベルト（アルブレヒト1世）` helps.
  - §9 `「猪の皮の一撃」` vs `19.txt` `猪の一撃で` (no `皮`).
- **Well handled relative to `en/`**: `19.md` *does* discuss the stork simile and ll. 97–99 (§7), and *does* explain `省略された文字` (*lettere mozze*, §10). Also gives a careful note on historical Ethiopian Christianity vs the literary trope in l. 109.

#### Consistent with the references
- "I"/"we", the embers, the compass, Lucifer's impatience, the sea metaphor
- The man by the Indus, the judge's seat, the divine will as the measure of justice
- The stork and the incomprehensible song, *Matthew* 7:21 ("Lord, Lord"), the Ethiopian and the Persians
- Albert in Bohemia (1304), Philip the Fair (debased coinage, boar death 1314)
- Charles II with I and M, Frederick of Sicily (*lettere mozze*), Aragon/Majorca, Portugal, Norway, Rascia
- Hungary, Navarre (Pyrenees), Nicosia/Famagosta (Henry II of Lusignan)

#### Priority
1. Fix `19.txt` l. 69 dangling `を` and ll. 70–78 nested quote brackets (`『…』`).
2. Align section boundaries in `19.md` (§§5–7, §§9–10), reorder §10, and add discussion of ll. 82–84 (Scripture).
3. Name the monarchs in §10 (ll. 121–126, 136–138) and harmonize quoted phrases with `19.txt` (especially `猪の皮の一撃`).
4. Fix minor `19.txt` awkwardness (ll. 107–108, l. 147) and optionally add a sentence on the falcon (ll. 34–39).

---

### Status (2026-12-25)
- Fixed (`19.md`): Realigned section boundaries (§5 `70～78行`, §6 `79～90行`, §7 `91～102行`; §9 `112～120行`, §10 `121～138行`) and reordered §10 prose to follow the text order (ll. 121–126 before ll. 127–138).
- Fixed (`19.md`): Added canonical quote block and explanation for Scripture freeing the reader from subtle doubts (ll. 82–84) in §6, and added a brief note on the falcon freed from its hood (ll. 34–39) in §2.
- Fixed (`19.md`): Identified the `L-V-E` (*lue*) acrostic across ll. 115–141 and the unnamed European monarchs across §§9–11 (Albert I, Philip the Fair, Edward I/II & Robert Bruce, Ferdinand IV of Castile & Wenceslaus II of Bohemia, Charles II of Naples, Frederick II/III of Sicily, James II of Majorca & James II of Aragon, Dinis of Portugal, Haakon V of Norway, Stefan Uroš II Milutin of Rascia, Andrew III / Charles Martel's Hungary, Henry II de Lusignan of Cyprus).
- Fixed (`19.md`): Harmonized prose wording with `19.txt` (`飢え` / *digiuno* in §2, `裁きの座に着き` and `一尺にも満たぬ` / *una spanna* in §6, `アルベルト（アルブレヒト1世）` and `猪の一撃` / *di colpo di cotenna* in §9).
- Verified (`19.md`): All 11 section headings tile `1～148行` with fullwidth `～` (U+FF5E), zero gaps/overlaps, and all 57 quote lines sit inside their section ranges.
- Out of scope (`19.txt`): Not modified in this pass (l. 69 dangling `を`, ll. 70–78 nested `「…」。`, minor phrasing/punctuation standardization remain for the translation pass).

## Canto 20

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/021-canto-20.md`)

Targets:
- [20.txt](20.txt)
- [20.md](20.md)

### Translation (`20.txt`)

#### Issues
- **ll. 31–33 «「私のうち、太陽を見つめ、その光に耐える部分、 / 地上の鷲にもあるその部分をと、鷲は私に語り始めた、 / 今こそ、じっと見つめるがよい、»**: Broken quotation marks around narrator attribution. The quote opened at l. 31 is never closed before `と、鷲は私に語り始めた、` nor reopened at l. 33. Should be `…その部分」と、鷲は私に語り始めた、「今こそ、じっと見つめるがよい、…`. Also `その部分をと、` has an awkward stray `を` carried over from the object clause before `と`.
- **ll. 76–78 «私には、その刻印の像も、そのように見えた、 / 永遠の喜びの刻印、その意志に従って、 / あらゆるものが、それぞれ今あるものとなる、その喜びの。»**: Slightly tangled Japanese word order with a double trailing apposition (`永遠の喜びの刻印…その喜びの`). On interpretation, *al cui disio* is taken as God's own desire/will rather than Wicksteed's "by longing for whom" (an acceptable scholarly choice, shared with `en/`). Minor.
- **l. 94 «天の国は、激しい力を受ける、»**: Translates the Latin *Regnum celorum* (*Matthew* 11:12) directly into Japanese without marking it as Latin (`20.md` §10 notes it). Minor / stylistic choice.

#### Variant readings (no problem; recorded for reference)
- **l. 11 «いっそう強く輝きながら、»** (*vie più lucendo*): Oelsner reads *vie più lucenti*; no difference in sense.
- **l. 26 «鷲の、»** (*aguglia*): Oelsner reads *aquila*.

#### Good points
- **ll. 13–15 «あの笛の調べのうちで»**: Handles the much-disputed *flailli* cleanly.
- **l. 54 «地上で今日起こるはずのことを明日へ延ばすとしても。»**: Clear, lucid rendering of *fa crastino là giù de l'odïerno*.
- **l. 63 «生きているカルロとフェデリーゴのためにも泣いている»**: Preserves the contrast between dead William II and living Charles II and Frederick.
- **l. 105 «一人はこれから受難する御足を、一人はすでに受難した御足を信じて。»**: Faithful and clear; paired cleanly with `20.md` §11.
- **l. 125 «異教の悪臭に。»**: Accurately reflects the base text's *puzzo* ("stench").
- **ll. 88–138**: Long eagle discourse stays unbroken inside a single `「…。」` pair.

### Commentary (`20.md`)

#### Line ranges and gaps
All line ranges are contiguous and every quote block falls inside its section's stated range (no silently dropped quotes). However, there are three narrative boundary mismatches:
- **§2 `（16～36行）` / §3 `（37～42行）`**: ll. 31–36 (the eagle telling Dante to gaze upon its eye, the six chief lights) lie inside §2, yet are discussed in **§3** (`鷲はまず、太陽を直視できるとされた鷲の眼に注目するよう促します。`). Suggested fix: §2 `16～30行`, §3 `31～42行`.
- **§9 `（73～87行）` / §10 `（88～99行）`**: The last paragraph of §9 discusses *creder / veder come* and *quiditate* (`クイディタス`), which are **ll. 88–93** inside **§10**! Suggested fix: move that paragraph into §10 (keeping §9 `73～87行`, §10 `88～99行`), or re-bound to §9 `73～93行`, §10 `94～99行`.
- **§13 `（130～144行）` / §14 `（145～148行）`**: ll. 142–144 (the singer and harpist simile) lie inside §13, yet are discussed in **§14** (`その直前では、優れた歌い手に弦楽器の奏者が音を合わせる様子がたとえとして置かれています。`). Meanwhile, ll. 139–141 (*soave medicina*) are not discussed. Suggested fix: §13 `130～141行`, §14 `142～148行`.
- **Optional omissions**: ll. 13–15 (*flailli*, noted by Wicksteed as much disputed) are not discussed in §1.

#### Content
- **§7 naming inconsistency**: Writes `シャルル二世とフェデリーゴ` (French *Charles*), whereas `20.txt` writes `カルロ` and `19.md` writes `カルロ2世`. Align to `カルロ二世` / `カルロ2世` (and optionally add William II's reign dates 1166–1189 and identify Charles II of Naples / Frederick II [III] of Sicily).
- **Well handled relative to `en/`**:
  - `20.md` *does* discuss the lark simile (ll. 73–78, §9).
  - `20.md` *does* explain the image of the pierced feet (`passuri / passi piedi`, §11).
  - Trajan's short second life (ll. 112–117) is properly covered inside §11 (`100～117行`), and the eagle's neck/beak (ll. 22–30) is properly inside §2 (`16～36行`).
- **Quote/text check**: All quoted lines and prose paraphrases match `20.txt` (including `「恩寵から恩寵へ」`, `「三人の女たち」`, `「予定」`, `「第一原因」`). Note that §10 mentions `クイディタス`, which `20.txt` l. 92 translates as `本質` — glossing `本質（クイディタス）` helps connect the two.

#### Consistent with the references
- Sunset and the stars lit by the sun, the river murmur and the instruments
- David and the ark (2 *Samuel* 6), Trajan and the widow (*Purg.* 10), Hezekiah's 15 years (2 *Kings* 20 / *Isaiah* 38)
- Constantine and the Donation (recognized as a later forgery), William II ("the Good"), Ripheus (*Aeneid* 2)
- "Quiddity", *Matthew* 11:12, Gregory the Great's prayer for Trajan, the three theological virtues (*Purg.* 29), predestination, the twin flames

#### Priority
1. Fix `20.txt` ll. 31–33 broken quotation marks around `と、鷲は私に語り始めた、` (and the stray `を`).
2. Fix section boundaries in `20.md` (§§2–3, §§9–10, §§13–14).
3. Unify `シャルル二世` → `カルロ二世` in `20.md` §7 and clarify the *al cui disio* phrasing in `20.txt` ll. 76–78.

---

### Status (2026-12-25)
- Fixed (`20.md`): Realigned section boundaries (§2 `16～30行`, §3 `31～42行`; §13 `130～141行`, §14 `142～148行`).
- Fixed (`20.md`): Moved the paragraph on believing vs. understanding `本質（クイディタス）` (ll. 88–93) from §9 into the opening of §10, and bridged the Latin *Regnum celorum* (l. 94) to the Japanese quote.
- Fixed (`20.md`): Added a closing sentence on `優しい薬` (*soave medicina*, ll. 139–141) to §13.
- Fixed (`20.md`): Harmonized `シャルル二世` → `カルロ二世` in §7 (matching `20.txt` and `19.md`) and noted reign dates for William II (1166–1189) and identifiers for Charles II of Naples and Frederick II/III of Sicily.
- Verified (`20.md`): All 14 section headings tile `1～148行` with fullwidth `～` (U+FF5E), zero gaps/overlaps, and all 88 quote lines sit inside their section ranges.
- Out of scope (`20.txt`): Not modified in this pass (ll. 31–33 broken quotes / stray `を`, ll. 76–78 phrasing remain for the translation pass).

## Canto 21

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/022-canto-21.md`)

Targets:
- [21.txt](21.txt)
- [21.md](21.md)

### Translation (`21.txt`)

#### Issues
- **ll. 25–29 «世界を取り巻くその水晶の天球は、 / かつてこの世を治めた、慕わしい王の名を帯びていた、 / その治世には、あらゆる悪が息絶えていた王の名を。 / 光線の透き通る黄金の色をした、 / 一つの梯子が上へ向かって立っているのを、私は見た。»**: Translation omission (*Dentro*). The Italian `Dentro al cristallo… vid' io uno scaleo eretto in suso` places the ladder **inside** the crystal sphere of Saturn. Splitting l. 25–27 into an independent sentence drops `Dentro`, severing that spatial link. Add `その中に` or `その内側で` at the start of l. 28–29 (or keep it as a single phrase).
- **Internal closing-quote punctuation inconsistency**: Lines 18, 48, 51, 60, 72, and 78 end with `」。`, whereas ll. 102, 111, and 135 switch to `。」` / `！」` within the same file. Standardize.
- **l. 132 «後ろから裾を持ち上げる者までも。»**: *chi di rietro li alzi* literally means "someone to lift/hoist them up from behind" (onto their horses, because they are so heavy). Rendering it as lifting the hem of their robes (`裾を持ち上げる`) is a plausible gloss but narrows the physical satire. Minor.
- **ll. 84, 87 «私を包むこの光を» / «その光の源である、至高の本質を。»**: Softens the bodily metaphors *m'inventro* ("am embowelled/wombed") and *è munta* ("is milked"). Acceptable idiomatic choices. Minor.
- **l. 12 «雷に打ち砕かれる木の枝のようになるでしょう。»**: *fronda* can also mean "foliage" (Wicksteed). Acceptable choice.

#### Variant readings (no problem; recorded for reference)
- **l. 19** (*Qual savesse*): Oelsner reads *Chi sapesse*; same meaning.
- **l. 26 «慕わしい王の名を»** (*caro duce*): Oelsner reads *chiaro* ("illustrious"). Follows the base text.
- **l. 122 «そして罪人ピエトロであったのは»** (*fu'* = *fui*): Matches the base text and Oelsner. Many editions read *fu* ("was"), making Pietro Peccator a different man; `21.md` §8 handles this well.

#### Good points
- **l. 35 «コクマルガラス»**: Accurate zoological rendering of *pole* (jackdaws).
- **l. 115 «オリーブの油を用いた食べ物だけで»**: Accurate and avoids the literal trap of suggesting Peter Damian drank only olive oil (matches Temple Classics note).
- **ll. 133–134 «一枚の皮の下を、二頭の獣が進んでいきます。»**: Crisp, forceful rendering of the famous satire.
- **ll. 4–18, 61–72, 73–78, 83–102, 113–135**: All multi-tercet speeches and attribution splits are punctuated correctly (aside from the `」。` vs `。」` switch).

### Commentary (`21.md`)

#### Line ranges and gaps
All line ranges are contiguous and every quote block falls inside its section's stated range (no silently dropped quotes). Two issues:
- **§9 `（127～138行）` / §10 `（139～142行）`**: ll. 136–138 (the other flames descending from step to step and whirling around Peter Damian) lie inside §9, yet are discussed in **§10** (`ダミアーノの言葉に応じて、ほかの魂たちも梯子を下り、その周囲に集まります。`). Suggested fix: §9 `127～135行`, §10 `136～142行`.
- **§7 `（103～120行）`**: **ll. 118–120** (Fonte Avellana once bore rich fruit to heaven, has now become empty/barren, and will soon be revealed) are **not discussed at all** (same omission as `en/`). Add a short paragraph on the cloister's decline.

#### Content
- **§8 (Peter Damian / Pietro Peccator)**: Careful, balanced discussion of *fu'* vs *fu* and Pietro degli Onesti of Santa Maria in Porto near Ravenna. Optionally note Peter Damian's dates (1007–1072), his appointment as Cardinal Bishop of Ostia (1057; Temple Classics prints 1058), and the third hypothesis cited by Temple Classics (Santa Maria in Pomposa).
- **§9 (Cephas and Paul, modern prelates)**: Good treatment of *due bestie*. Optionally add the scriptural citations (*John* 1:42 for Cephas, *Acts* 9:15 for the vessel). Note that `後ろから衣を持ち上げてもらわなければ` aligns with `21.txt`'s `裾を持ち上げる` (narrower than *di rietro li alzi*).
- **Clean prose**: No stray editorial/instruction wording (unlike `en/` §8's "supplied").

#### Consistent with the references
- Semele, Saturn under Leo, the Golden Age, Jacob's ladder (*Genesis* 28), the jackdaws
- Silence and the withheld smile, the seraph, the mind smoking on earth
- Monte Catria and Fonte Avellana, *latria*, olive-oil Lenten fare
- Peter Damian and the *Pietro Peccator* crux, the cardinal's hat
- Cephas and the chosen vessel, the two beasts, the thunderous cry

#### Priority
1. Add discussion of ll. 118–120 (Fonte Avellana's decline) to `21.md` §7.
2. Restore the missing `Dentro` ("inside") spatial link in `21.txt` ll. 25–29.
3. Adjust section boundary in `21.md` (§9 `127～135行`, §10 `136～142行`) and standardize `」。` / `。」` inside `21.txt`.
4. Optionally mention *John* 1:42 / *Acts* 9:15 and Peter Damian's dates in §§8–9.

---

### Status (2026-12-25)
- Fixed (`21.md`): Added canonical quote block and explanation for Fonte Avellana's decline from fertile harvest to barrenness (ll. 118–120) in §7.
- Fixed (`21.md`): Realigned section boundaries (§9 `127～135行`, §10 `136～142行`).
- Fixed (`21.md`): Added Peter Damian's dates (1007–1072) and cardinal-bishop appointment year (1057) in §8, scriptural citations (*John* 1:42, *Acts* 9:15) and a brief note bridging `後ろから裾を持ち上げる` / *chi di rietro li alzi* in §9.
- Verified (`21.md`): All 10 section headings tile `1～142行` with fullwidth `～` (U+FF5E), zero gaps/overlaps, and all 49 quote lines sit inside their section ranges.
- Out of scope (`21.txt`): Not modified in this pass (ll. 25–29 omitted `Dentro`, internal `」。` vs `。」` punctuation standardization remain for the translation pass).

## Canto 22

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/023-canto-22.md`)

Targets:
- [22.txt](22.txt)
- [22.md](22.md)

### Translation (`22.txt`)

#### Issues
No major errors found.
- **l. 93 «白かったものが黒くなったのを見るだろう。»**: *bruno* means "dark / dusky" (Wicksteed: "dusky"); `黒く` slightly intensifies it. Minor.
- **l. 85 «死すべき人間の肉は、それほど弱く、»**: Takes *blanda* in the sense "weak / easily seduced" rather than "seducing" (Temple Classics notes both). Valid choice.
- **ll. 144 «マイアの子とディオネの娘が»**: Thoughtfully unpacks Dante's shorthand (*Maia e Dïone*) into "son of Maia and daughter of Dione", though readers still need the commentary to identify them as Mercury and Venus. Good improvement over a bare literal rendering.
- **l. 151 «この小さな土地が、»**: *aiuola* means a small plot / garden bed (or threshing-floor, Wicksteed). Clear; explained in `22.md` §10.

#### Variant readings (no problem; recorded for reference)
- **l. 22** (*ritornai*): Oelsner reads *dirizzai*; no important difference.
- **l. 99 «全体が渦を巻いて上っていった。»** (*in sù tutto s'avvolse*): Oelsner reads *tutto in su s'accolse* ("was all gathered upward"). Follows the base text.
- **l. 146 «そこから»** (*quindi*): Oelsner reads *quivi* ("there"). Follows the base text.

#### Good points
- **l. 67 «それは空間の内にはなく、極を軸として回転もしないからだ。»**: Clear rendering of *non s'impola*.
- **l. 109–110 «あなたが指を火から抜き、また入れるよりも、»**: Faithfully preserves Dante's *hysteron proteron* (*tratto e messo*).
- **l. 127 «その救いの内へさらに深く入る前に、»**: Smoothly handles *t'inlei*.
- **ll. 61–96**: Benedict's long discourse stays unbroken within a single `「…。」` pair.
- **ll. 124–132**: Beatrice's speech is properly bracketed around the attribution.

### Commentary (`22.md`)

#### Line ranges and gaps
All line ranges are contiguous and every quote block falls inside its section's stated range (no silently dropped quotes). However, there are several boundary/placement mismatches and one omission:
- **§1 `（1～24行）` / §2 `（25～36行）`**: ll. 22–24 (`cento sperule` glowing with mutual rays) lie inside §1, yet are discussed in **§2** (`ダンテの前には、多数の小さな光の球が現れ…`). Suggested fix: §1 `1～21行`, §2 `22～36行`.
- **§2 `（25～36行）` / §4 `（52～72行）`**: The last paragraph of §2 discusses the rose opening to the sun (`太陽に開く薔薇のように`), which is **ll. 55–57** inside **§4**. Move to §4 (or note explicitly that it looks ahead).
- **§5 `（73～81行）`**: **ll. 79–81** (that even heavy usury does not offend God as much as the illicit monastic revenues) lie inside §5, yet are **not discussed at all** (same omission as `en/`). Add a sentence on usury vs monastic greed (or shift `79～81` into §6 and discuss it there).
- **§6 `（82～99行）` / §7 `（100～111行）`**: ll. 97–99 (the contemplatives gathering and swirling upward like a whirlwind) lie inside §6, yet are discussed at the opening of **§7**. Suggested fix: §6 `82～96行` (or `79～96行`), §7 `97～111行`.

#### Content
- **ll. 139–147 (celestial epithets in §9)**: `22.md` is noticeably better than `en/` here — it explains `ラトナの娘` = the Moon (linking back to Canto 2's spots), `ヒュペリオンの子` = the Sun, and mentions Mercury, Venus, Mars, Jupiter, and Saturn. However, it still does **not** explicitly pair the remaining epithets with the planets: `マイアの子` = Mercury, `ディオネの娘` = Venus, `父` = Saturn, `子` = Mars (tempered by Jupiter). Spell those four identifications out explicitly so the reader does not have to guess.
- **Minor optional additions**:
  - §3: Mention Apollo's temple at Monte Cassino (Temple Classics note).
  - §6: Cite *Psalm* 114 (Vulgate 113):3, 5 for the Jordan and Red Sea (and *Acts* 3:6 for Peter having neither gold nor silver); optionally discuss ll. 85–87 (the oak growing to acorn-bearing).
  - §8: Note the birth-date range implied by the sun in Gemini (Temple Classics: 18 May–17 June).
  - §9: Note Temple Classics' comment that Dante thought the Moon's far side lacked spots, and that l. 153 *da' colli a le foci* does not mean the entire inhabited globe (cf. *Par.* 27.76–87).

#### Consistent with the references
- The pale child and the mother, the sword of divine justice, mutual rays
- Benedict (Monte Cassino, c. 529, Gregory's *Dialogues*), Macarius and Romuald
- The Empyrean outside space and poles, Jacob's ladder (*Genesis* 28)
- The den of thieves, *Acts* 3:6 (implied), Francis, Jordan and the sea (*Psalm* 114)
- Gemini and free will, the seven spheres, *Somnium Scipionis*, the little plot (*aiuola*)

#### Priority
1. Explicitly map `マイアの子` = Mercury, `ディオネの娘` = Venus, `父` = Saturn, `子` = Mars in `22.md` §9 (ll. 142–147).
2. Fix section boundaries in `22.md` (§§1–2, move rose simile from §2 to §4, §§6–7) and add discussion of *grave usura* (ll. 79–81).
3. Optionally note Dante's birthday window (May 18–June 17) in §8 and *Psalm* 114 / *Acts* 3:6 in §6.

---

### Status (2026-12-25)
- Fixed (`22.md`): Realigned section boundaries (§1 `1～21行`, §2 `22～36行`; §6 `82～96行`, §7 `97～111行`).
- Fixed (`22.md`): Moved the rose-opening simile (ll. 55–57) from the end of §2 into the opening of §4.
- Fixed (`22.md`): Added canonical quote block and explanation of *grave usura* (monastic misappropriation of Church revenues belonging to God's poor as worse than usury, ll. 79–81) in §5.
- Fixed (`22.md`): Added scriptural citations (*Acts* 3:6; *Psalm* 114 [Vulgate 113]:3, 5) in §6.
- Fixed (`22.md`): Explicitly mapped all celestial epithets in §9 one-to-one (`ラトナの娘` = Moon, `ヒュペリオンの子` = Sun, `マイアの子` = Mercury, `ディオネの娘` = Venus, `父` = Saturn, `子` = Mars around Jupiter).
- Verified (`22.md`): All 10 section headings tile `1～154行` with fullwidth `～` (U+FF5E), zero gaps/overlaps, and all 61 quote lines sit inside their section ranges.
- Out of scope (`22.txt`): Not modified in this pass (minor lexical notes in the memo only).

## Canto 23

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/024-canto-23.md`)

Targets:
- [23.txt](23.txt)
- [23.md](23.md)

### Translation (`23.txt`)

#### Issues
- **l. 102 «最も明るい天を、サファイアの輝きで彩るその宝石を。»**: Syntax error (orphaned accusative particle `を`). Lines 100–102 read `あの竪琴の響きに比べるなら（100）、美しいサファイアを、冠となって取り巻くあの響きに（101）、最も明るい天を、サファイアの輝きで彩るその宝石を（102）。` The particle `を` at the end of l. 102 has no governing verb (left over from *il bel zaffiro* as the object of *si coronava* in l. 101). Restructuring ll. 101–102 as a single modifying clause (`最も明るい天をサファイアの輝きで彩る、あの美しいサファイアを冠となって取り巻く響きに`) fixes it cleanly.
- **ll. 106–108 «天の貴婦人よ、私は巡り続けます、あなたが / 御子の後を追い、いっそう神々しく輝かせるあいだ、 / あなたが入ることによって、至高の天を。»**: Probable mistranslation of *mentre che* (`あいだ` vs `まで`). Standard commentaries (and Wicksteed: **"until thou followest thy son"**) read *mentre che* here as "until" (*finché*), meaning Gabriel circles Mary until she ascends after Christ into the Empyrean. Rendering it as `あいだ` ("while") makes it sound as if he circles only *during* the ascent itself.
- **ll. 52–54 «決して消えることのないほどの感謝に値するものであった、 / 過ぎ去ったことを記す、記憶の書から。»**: Awkward Japanese word order. Because `決して消えることのない` is embedded as a modifier of `感謝`, the trailing `記憶の書から。` hangs detached from its verb. Rewording to `過ぎ去ったことを記す記憶の書から決して消えることのないほどの、大きな感謝に値するものであった。` reads smoothly. Minor.
- **l. 128 «「天の女王よ」と、»**: Translates the Latin hymn incipit *Regina celi* into Japanese (consistent with translating *Regnum celorum* in Canto 20). Note that `23.md` §11 refers to it as `「レジーナ・チェリ」`; glossing the Latin title or matching the two helps readers. Minor.
- **l. 132 «よき田畑であった蔵のうちに！»**: Follows the "acres / ploughlands" sense of *bobolce* (matching Wicksteed's "goodly acres"). Modern scholarship often favors "ploughmen / sowers" (*buone seminatrici / aratrici*, from Latin *bubulcus*). Valid interpretive choice.
- **l. 137 «自らの勝利を祝い、»**: *di sua vittoria* is taken as Peter's victory rather than Christ's. Both readings are attested in commentaries (cf. Wicksteed's ambiguous "in his victory"). Acceptable choice.

#### Variant readings (no problem; recorded for reference)
- **l. 53 «感謝»** (*grato*): Oelsner reads *grado*; same sense.
- **l. 60 «それが聖なる顔をどれほど明るくしたかを»** (*facea mero*): Follows the base text (no second *il*). Some editions add *il*, turning it to "how bright the holy aspect [Christ] made it [the smile]".
- **l. 67 «海»** (*pareggio*): Oelsner reads *pileggio* ("voyage"). Nearly the same sense.
- **l. 125 «その光の頂を伸ばし»** (*cima*): Oelsner reads *fiamma* ("with its flame"). Follows the base text.

#### Good points
- **l. 12 «太陽が最も歩みを緩めて見える方角へと。»**: Clear, natural rendering of the solstice/noon zone (*plaga*).
- **ll. 26–30, 40–45, 79–87, 112–117**: Vivid and faithful rendering of the moon/Trivia simile, lightning expanding in the cloud, sunlight through a broken cloud onto a meadow, and the *Primum Mobile* ("royal mantle").
- **ll. 19–21, 35–39, 46–48, 70–75, 103–108**: All speeches are punctuated accurately and kept unbroken.

### Commentary (`23.md`)

#### Line ranges and gaps
All line ranges are contiguous and every quote block falls inside its section's stated range (no silently dropped quotes). Two narrative boundary mismatches:
- **§8 `（79～90行）` / §9 `（91～111行）`**: ll. 88–90 (`Il nome del bel fior ch'io sempre invoco / e mane e sera…`) lie inside §8, yet are discussed at the opening of **§9** (`ダンテは、朝夕に祈りの中で呼びかけるマリアの名を聞くと…`). Suggested fix: §8 `79～87行`, §9 `88～111行`. (Unlike `en/`, §9 *does* keep Gabriel's speech intact.)
- **§11 `（121～132行）` / §12 `（133～139行）`**: ll. 130–132 (*arche ricchissime*, *buone bobolce*) lie inside §11, yet are discussed in **§12** (`直前の豊かな収穫のイメージも…`). Suggested fix: §11 `121～129行`, §12 `130～139行`. (Unlike `en/`, §11 *does* keep *Regina celi*, ll. 127–129, with the infant simile.)
- **Optional minor gap**: ll. 49–54 (waking from a forgotten vision; the book of memory) fall in §5 (`46～54行`) without comment.

#### Content
- **Phrase mismatches between `23.md` and `23.txt`**:
  - §10 `「世界のすべての球を包む王の外套」` vs `23.txt` `すべての天球を包む王者の外套`.
  - §11 `「レジーナ・チェリ」` vs `23.txt` `「天の女王よ」` (easy to link, but glossing `「天の女王よ（レジーナ・チェリ）」` avoids confusion).
- **Optional citations**: §4 could cite 1 *Corinthians* 1:24 (`sapienza e possanza`), and §12 could cite *Matthew* 16:19 for the keys of heaven.
- **Note on l. 106–108**: §9 does not remark on *mentre che* ("until" vs "while"); clarify alongside fixing `23.txt`.
- **Optional**: §9 does not mention the sapphire metaphor (*s'inzaffira*, ll. 101–102).

#### Consistent with the references
- The expectant bird, the triumph of Christ and cosmic harvest, Trivia and the stars
- Lightning and ecstasy, the Muses (Polyhymnia), the leap of the sacred poem, the little boat
- *John* 1:14 (the Rose), the apostolic lilies, Christ ascending out of mercy
- Gabriel's crown and song, the *Primum Mobile*, the infant reaching to its mother, *Regina celi*
- Babylonian exile, *Matthew* 16 (Peter's keys), the old and new council

#### Priority
1. Fix `23.txt` l. 102 orphaned `を` and ll. 106–108 *mentre che* (`あいだ` → `まで`).
2. Align section boundaries in `23.md` (§§8–9 and §§11–12).
3. Smooth `23.txt` ll. 52–54 word order and harmonize `23.md` §10/§11 wording with `23.txt`.

### Status (2026-12-25)
- Fixed (`23.md`): Realigned section boundaries (§8 `79～87行`, §9 `88～111行`; §11 `121～129行`, §12 `130～139行`).
- Fixed (`23.md`): Harmonized `王者の外套` in §10 (l. 112) and bridged `『レジーナ・チェリ』（訳の「天の女王よ」）` in §11 (l. 128).
- Fixed (`23.md`): Added a note on *mentre che* (`～するまで` / *finché* vs. `あいだ`, ll. 106–108) and the sapphire metaphor (*s'inzaffira*, ll. 101–102) in §9, plus scriptural citations (1 *Corinthians* 1:24 in §4; *Matthew* 16:19 in §12).
- Verified (`23.md`): All 12 section headings tile `1～139行` with fullwidth `～` (U+FF5E), zero gaps/overlaps, and all 64 quote lines sit inside their section ranges.
- Out of scope (`23.txt`): Not modified in this pass (l. 102 orphaned `を`, ll. 106–108 *mentre che* `あいだ` → `まで`, and ll. 52–54 word order remain for the translation pass).

## Canto 24

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/025-canto-24.md`)

Targets:
- [24.txt](24.txt)
- [24.md](24.md)

### Translation (`24.txt`)

#### Issues

No major errors found.

- **l. 12 «巡りはじめた»** for *a volte*: the base text has *fiammando, a volte, a guisa di comete* ("flaming, at times / as they turn, like comets"). The translation merges *a volte* into the inchoative verb "began to revolve" rather than keeping the intermittent/turning sense. Minor.
- **l. 59 «この尊い旗頭»** for *l'alto primipilo*: *primipilo* is specifically the chief centurion of a Roman legion. «旗頭» preserves the military-leader image, though it loses the Roman-legion rank nuance. Minor.
- **l. 113 «『神よ、あなたをたたえます』»** for *un ‘Dio laudamo’*: this is the *Te Deum*. Translating the words without naming the hymn makes it harder for readers to recognize (and `24.md` §8 does not name it either, while quoting a different Japanese wording). Minor.
- **l. 126 «墓へと向かう、より若い者の足をも凌いだのです。」** for *ver' lo sepulcro più giovani piedi», comincia' io, «tu vuo'...*: the Italian has a comma after the closing guillemet because ll. 124–126 are the vocative opening of the clause resumed at l. 127. Adding a full stop `。` before `」` prematurely closes the vocative sentence. Minor.
- **l. 130–147 / quote marks**: speech marks properly follow the Italian interruptions (`comincia' io` at ll. 59 and 127; `diss' io` at l. 107). No multi-tercet speeches are split prematurely.

#### Variant readings (no problem; recorded for reference)

- l. 12 *a volte*: Oelsner reads *forte* ("mightily").
- l. 19 «私が最も尊いと見て取った輪から» (*di più carezza*): Oelsner reads *bellezza* ("of most beauty").
- l. 60 *bene espressi* (Oelsner *esser espressi*) and l. 143 *la mente mi sigilla* (Oelsner *nella mente mi sigilla*): same sense.
- l. 138 «燃える聖霊が、あなたがたを聖なる者としたのちに。» (*almi*): Wicksteed translates "fosterers" and notes that "holy" is the more usual rendering. A choice.

#### Good points

- l. 117 «私たちが梢の最後の葉に近づくと、» renders *l'ultime fronde* accurately as "last leaves" (end of the examination), unlike the English translation's "highest leaves".
- l. 118 «おまえの心と愛を交わす恩寵が、» renders *La Grazia, che donnea* naturally and faithfully.
- l. 141 «「それらはある」と「それはある」を、ともに成り立たせます。» captures the grammatical contrast between plural *sono* and singular *este* clearly in Japanese.
- All quote blocks in `24.md` match `24.txt` verbatim.

### Commentary (`24.md`)

#### Line ranges and gaps

- **No out-of-range quote blocks.** All quote blocks fall inside their section headings.
- **§6 `91～102行` / §7 `103～114行` / §8 `115～138行`**: ll. 97–102 (Peter's question on why Scripture is divine and Dante's appeal to miracles) are summarized at the start of §7 rather than §6; ll. 112–114 (*Dio laudamo* / *Te Deum*) are inside §7's range yet discussed only at the start of §8. Re-aligning to `91～96行` / `97～111行` / `112～138行` would match the prose cleanly.
- **§1 `1～12行`**: ll. 10–12 (souls forming spheres and flaming like comets) are skipped in §1 and loosely folded into §2 (`13～33行`).
- **§2 `13～33行`**: Peter's greeting to Beatrice (ll. 28–30) is passed over without discussion.

#### Content

- **ll. 112–114 (*Te Deum*)**: `24.md` §8 refers to «「神よ、われらはあなたをたたえます」という賛歌» without identifying it as the *Te Deum*, and its wording differs from `24.txt` l. 113 (`『神よ、あなたをたたえます』`).
- **ll. 124–126 (Peter and John racing to the tomb)**: the allusion to *John* 20:3–6 (and Wicksteed's note that Dante conflates first arriving with first entering) is completely omitted in §8.
- **Minor details omitted**: `primipilo` (l. 59), "no room for sophist's wit" (ll. 79–81), `baron` / "last leaves" (ll. 115–117), and *City of God* xxii as the specific title for Augustine's apologetic argument (§7).

#### Consistent with the references

- *Revelation* 19 marriage supper, the clock simile, the folds and overly vivid color
- The keys (*Matthew* 16) and walking on water (*Matthew* 14), the bachelor and the master
- *Hebrews* 11:1 and its medieval attribution to Paul, *sustanza*, *quiditate*, and *argomento*
- The coin metaphor, the old and new parchments, the circular proof of miracles, Augustine's argument
- Aristotle's unmoved mover, *sono* and *este*, distinction between philosophical proof and Trinitarian revelation, the threefold circling

#### Priority

1. Explain ll. 124–126 (*John* 20:3–6) and identify the *Te Deum* (ll. 112–114), harmonizing the wording with `24.txt` l. 113.
2. Adjust the section boundaries of §§6–8 (`91～96行` / `97～111行` / `112～138行`).
3. Polish minor translation details (l. 126 `。` before `」`, l. 12 *a volte*).

---

### Status (2026-12-25)

- **Applied to `24.md`**:
  - Re-aligned section boundaries of §§6–8 to `91～96行` / `97～111行` / `112～138行` to match the prose and quote blocks.
  - Harmonized §8's wording with `24.txt` l. 113 (`『神よ、あなたをたたえます』`) and explicitly identified *Dio laudamo* as the *Te Deum laudamus*.
  - Added canonical quote block and explanation for ll. 124–126 (Peter's faith outstripping John's "younger feet" toward the sepulchre; *John* 20:3–6, noting Dante's conflation of entering first with arriving first).
  - Added concise explanations for ll. 10–12 (spheres flaming like comets), ll. 28–30 (Peter's greeting to Beatrice), *primipilo* (l. 59), ll. 79–81 (no room for sophist's wit), *City of God* xxii (§7), and *baron* / "last leaves" (ll. 115–117).
- **Translation (`24.txt`)**: Left unchanged as instructed (minor polish items noted in memo remain untouched: l. 12 *a volte*, l. 59 *primipilo*, l. 113 naming the *Te Deum*, and l. 126 `。` before `」`).
- **Verification**: 10 sections tiling 1–154 with zero gaps/overlaps; all 66 quote lines fall within their section ranges and match `24.txt` verbatim; no `〜` (U+301C).

## Canto 25

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/026-canto-25.md`)

Targets:
- [25.txt](25.txt)
- [25.md](25.md)

### Translation (`25.txt`)

#### Issues

No major errors found.

- **l. 98 «「あなたに望みを置くように」»** for *‘Sperent in te’*: the original uses Latin (*Psalm* 9:11 Vulgate) for the heavenly chorus, contrasting with Dante's Italianized *‘Sperino in te’* in l. 73. Using the exact same Japanese rendering loses that vernacular-versus-Latin echo. Minor.
- **l. 26 «私の前に»** for *coram me*: flattens the Latin phrase without notice. Minor.
- **ll. 46–47 «また、どれほどそれによって花咲いているか、 / あなたの心が。»**: postposed subject mirrors Italian word order slightly awkwardly in Japanese. Minor.
- **ll. 138–139 «私はいたというのに、 / 彼女のすぐそばに、しかも幸福な世界の中に！»**: mildly trailing inversion echoing the Italian enjambment; still clear and expressive. Minor.
- **ll. 88–90**: follows the base text's comma after *addita* (`pongon lo segno, ed esso lo mi addita, / de l'anime...`), repeating `目標` twice (`目標を定め、その目標を私に指し示しています、 / 神がご自分の友とした魂たちの目標を。`). Clear, though slightly tautological on *esso*.
- **Quote marks**: balanced (`「` = `」` = 14) with no prematurely split multi-tercet speeches.

#### Variant readings (no problem; recorded for reference)

- l. 3 «長年にわたって私を痩せ衰えさせた» (*per molti anni*): Oelsner reads *più anni*. No important difference.
- l. 33 «とりわけ深い愛を示した» (*fé più carezza*): Oelsner reads *chiarezza* ("gave more light").
- ll. 107, 109 *a nota ... ne la rota*: Oelsner swaps the order (*a rota ... nella nota*).

#### Good points

- l. 134 «それまで水を繰り返し打っていた櫂が、» correctly translates *pria* as "until then", avoiding the error in the English translation.
- l. 103–105 «何ひとつ、ふさわしくない思いからではなく。» captures *non per alcun fallo* gracefully.
- All quote blocks in `25.md` match `25.txt` verbatim.

### Commentary (`25.md`)

#### Line ranges and gaps

- **No out-of-range quote blocks.** All quote blocks fall inside their section headings.
- **§6 `64～72行` / §7 `73～81行`**: ll. 70–72 (*sommo cantor del sommo duce*, David) are skipped in §6 and discussed at the start of §7 instead. `64～69行` / `70～81行` would fit better.
- **§8 `82～99行` / §9 `100～111行`**: ll. 82–87 (James's martyrdom/palm and third question) are skipped in §8, and ll. 97–99 (*Sperent in te* sung by the carols) are discussed at the start of §9 rather than §8.
- **§10 `112～123行` / §11 `124～135行` / §12 `136～139行`**: ll. 118–123 (the solar eclipse simile and John's opening challenge) sit in §10's range yet are discussed in §11 and §12; meanwhile ll. 130–135 (the sudden silencing of the threefold dance, compared to oars resting at a whistle) lie inside §11's range and are passed over completely. Re-aligning to `112～117行` / `118～129行` / `130～139行` would match the prose.
- **§3 `25～39行`**: ll. 34–39 (James's encouragement and Dante lifting his eyes *a' monti*, alluding to *Psalm* 121:1) are passed over without mention.

#### Content

- **Wording mismatch with `25.txt` (§7)**: `25.md` §7 puts `「最高の指揮者を歌う最高の歌い手」` in quotation marks as if quoting `25.txt`, whereas `25.txt` l. 72 reads `至高の君を歌う、至高の歌い手`.
- **ll. 79–81 (flash of lightning inside James's flame)**: inside §7's range and skipped without mention.
- **ll. 130–135 (oars resting at a whistle)**: skipped in §11 despite being a key simile closing the apostolic examination.
- **Optional scriptural precision**: specific chapter/verse numbers are omitted for *James* 1:5 (ll. 29–30), *Psalm* 9:10 [Vulgate 9:11] (ll. 73–74), *James* 1:12 (l. 77), *Isaiah* 61:7, 10 (ll. 91–92), *Revelation* 7:9 (l. 95), and *John* 21:22–23 (ll. 118–126). Also optional: mention of Enoch and Elijah (Wicksteed's note on ll. 127–129) and the Latin *Sperent in te* at l. 98.

#### Consistent with the references

- Exile in 1302, San Giovanni baptistery, Santiago de Compostela, doves greeting
- The three disciples and three virtues, note distinguishing James son of Zebedee from the Epistle's traditional author
- Church militant, Egypt and Jerusalem, Peter Lombard's definition, David and *James*
- Double robe / white robes (*Isaiah* and *Revelation*), the Cancer crystal simile accurately explained (ll. 100–102)
- The pelican, *John*'s Gospel rumor of not dying, Christ and Mary as the two lights with two robes, the eclipse blindness

#### Priority

1. Fix the quote mismatch in `25.md` §7 (`「最高の指揮者を歌う最高の歌い手」` vs `25.txt` l. 72 `至高の君を歌う、至高の歌い手`).
2. Add brief discussion of ll. 34–39 (*Psalm* 121:1), ll. 130–135 (oars simile), and the Latin contrast at l. 98 (*Sperent in te*).
3. Re-align the section boundaries of §§6–7 and §§10–12.

---

### Status (2026-12-25)

- **Applied to `25.md`**:
  - Fixed §7 prose quote mismatch: changed `「最高の指揮者を歌う最高の歌い手」` to `「至高の君を歌う、至高の歌い手」` matching `25.txt` l. 72.
  - Re-aligned section boundaries of §§6–7 (`64～69行` / `70～81行`) and §§10–12 (`112～117行` / `118～129行` / `130～139行`); moved *Sperent in te* (ll. 97–99) cleanly into §8 (`82～99行`).
  - Added explanation for ll. 34–39 (*Leva li occhi a' monti*, echoing *Psalm* 121:1 [Vulgate 120:1]).
  - Noted the Latin *Sperent in te* at l. 98 (*Psalm* 9:11 Vulgate) contrasting with Dante's Italianized *Sperino in te* at l. 73.
  - Added canonical quote block and explanation for ll. 130–135 (the threefold dance and voices stopping simultaneously like oars at a whistle), plus brief mentions of ll. 79–81 (lightning flash), ll. 82–87 (James's martyrdom/palm and third question), Enoch/Elijah note (§11), and exact scriptural references (*James* 1:5, 1:12; *Psalm* 9:10 [Vulg. 9:11]; *Isaiah* 61:7, 10; *Revelation* 7:9; *John* 21:22–23).
- **Translation (`25.txt`)**: Left unchanged as instructed (minor items noted in memo remain untouched: l. 98 Latin contrast, l. 26 *coram me*, ll. 46–47 / 138–139 word order, ll. 88–90 repetition).
- **Verification**: 12 sections tiling 1–139 with zero gaps/overlaps; all 66 quote lines fall within their section ranges and match `25.txt` verbatim; no `〜` (U+301C).

## Canto 26

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/027-canto-26.md`)

Targets:
- [26.txt](26.txt)
- [26.md](26.md)

### Translation (`26.txt`)

#### Issues

No major errors found.

- **Inconsistent quotation punctuation**: `26.txt` mixes `」。` (ll. 24, 51, 84, 96) with `。」` (ll. 12, 18, 45, 66, 142), and uses `、「` at l. 91 vs `。「` elsewhere (ll. 4, 13, 22, 25, 55, 82, 103). Should be standardized to one convention across the file. Minor.
- **Polite/plain register shifts inside speeches**: inside Dante's speech ll. 25–45, polite `です` (ll. 27–38) shifts to plain `である` / `明らかにする` (ll. 40–43); similarly in ll. 55–66, polite `のです。` (l. 57) shifts to plain `置いた。` / `愛する、` (ll. 63–65). Minor.
- **ll. 134, 136 «イ» / «エル»** for *I* / *El*: Japanese avoids the English pronoun ambiguity ("I was"), which is a major advantage, though setting `「I」`/`「El」` (or `「イ」`/`「エル」`) off in quotes would clarify them and match `26.md` §9 (which prints `「I」` and `「El」`). Minor.
- **l. 48 «おまえの愛のうち最高のものは、神へと向かっている。»** for *d'i tuoi amori a Dio guarda il sovrano*: takes *guarda* as indicative (matching the English, Greek, and Esperanto translations). Wicksteed takes it as imperative ("keep for God the sovereign one"). A choice.
- **l. 73 «目に映るものにひるむ、»** for *aborre*: modern mainstream reading ("recoils/shrinks from"). Wicksteed has "confoundeth". A choice.
- **Quote marks**: balanced (`「` = `」` = 11) with no prematurely split multi-tercet speeches.

#### Variant readings (no problem; recorded for reference)

- l. 17 «アルファであり、オメガである» (*Alfa e O*): Oelsner reads *Omega*.
- l. 24 «誰が» (*chi*): Oelsner reads *che* ("what").
- l. 75 *non* (Oelsner *nol*), l. 109 «聞きたい» (*udir*; Oelsner *saper*, "know"), and l. 125 «取りかかるよりも前に» (*innanzi che*; Oelsner *innanzi assai ch'*, "long before"): no major difference.

#### Good points

- l. 78 «千マイルを超える彼方まで輝き渡る、その光で。» accurately captures the brilliance radiating *outward* from Beatrice's eyes standing beside Dante, avoiding the English translation's "from more than a thousand miles away".
- l. 134 «地上では、最高善はイと呼ばれていた、» avoids the English "I was" ambiguity completely.
- All quote blocks in `26.md` match `26.txt` verbatim.

### Commentary (`26.md`)

#### Line ranges and gaps

- **No out-of-range quote blocks.** All quote blocks fall inside their section headings.
- **§1 `1～12行`**: already includes Ananias (ll. 10–12), unlike the English memo.
- **§2 `13～24行` / §3 `25～48行`**: ll. 19–24 (John's second prompt, finer sieve, bow and target) are inside §2's range but discussed at the start of §3. `13～18行` / `19～48行` would fit better.
- **§7 `115～123行` / §10 `139～142行`**: ll. 118–123 (4,302 years in Limbo and 930 years on earth) sit inside §7's range but are skipped there and discussed in §10 instead.

#### Content

- **l. 53 ("the eagle of Christ")**: John's traditional evangelist symbol (*Revelation* 4:7; *Purgatorio* 29) is not explained in §4.
- **ll. 43–45 ("the lofty proclamation")**: §3 identifies this as the prologue of John's Gospel (the mainstream modern consensus). Wicksteed instead favors *Revelation* 1:8 and notes 1 *John* 4:16; worth weighing as a scholarly difference, not an error.
- **Minor omissions**: the waking-up simile (ll. 70–75), the bending-branch simile (ll. 85–90), the animal moving beneath a cover (ll. 97–102), Adam's listing of Dante's four unspoken questions (ll. 109–114), the heavenly influence behind changing tastes (*seguendo il cielo*, ll. 127–129), naming Horace for the leaf simile (§9), and specific references for *Exodus* 33:19 and Aristotle's *Metaphysics* xii (§3).
- **Minor notation mismatch**: `26.md` §9 refers to `「I」` and `「El」` while `26.txt` ll. 134, 136 uses `イ` and `エル`.

#### Consistent with the references

- *Acts* 9 (Ananias), Alpha and Omega, Aristotle and *Exodus* 33, the garden of the eternal gardener
- Adam created mature, daughter and daughter-in-law, the truthful mirror (*speglio* / *pareglio*)
- Transgression of the limit (*trapassar del segno*), 4,302 and 930 years, *De vulgari eloquentia* I, Babel/Nimrod, changing names of God, six to seven hours in Eden

#### Priority

1. Explain "the eagle of Christ" (l. 53).
2. Standardize `」。` vs `。」` (and `、「` vs `。「`) and speech politeness register in `26.txt`; align `イ`/`エル` vs `「I」`/`「El」` between `26.txt` and `26.md`.
3. Re-align the boundary between §2 and §3, and note or move the discussion of ll. 118–123 in §7.

---

### Status (2026-12-25)

- **Applied to `26.md`**:
  - Re-aligned section boundaries of §§2–3 (`13～18行` / `19～48行`) and added an opening note for ll. 19–24 (finer sieve, bow and target).
  - Removed an unintended duplicate sentence in §3 while integrating the opening transition.
  - Added explanation of "the eagle of Christ" (`キリストの鷲`, l. 53; *Revelation* 4:7, cf. *Purgatorio* 29).
  - Noted the scholarly divergence on ll. 43–45 (*l'alto preconio*) between the prologue of John's Gospel (*John* 1:1ff.) and *Revelation* 1:8 (plus 1 *John* 4:16), and added exact references (*Exodus* 33:19; Aristotle *Metaphysics* xii).
  - Added canonical quote block and explanation for the animal-under-a-cover simile (ll. 97–102), plus brief notes on the waking-up simile (ll. 70–75), bending-branch simile (ll. 85–90), Adam's four unspoken questions (ll. 109–114), the 4,302 and 930 years (ll. 118–123 in §7 cross-referenced to §10), heavenly influence on tastes (ll. 127–129), and Horace (*Ars Poetica*) for the leaf simile (§9).
  - Bridged §9's notation with `26.txt` ll. 134, 136 as `「イ」（I）` and `「エル」（El）`.
- **Translation (`26.txt`)**: Left unchanged as instructed (minor items noted in memo remain untouched: `」。` vs `。」` and `、「` vs `。「` punctuation, polite/plain shifts, `イ`/`エル` quoting).
- **Verification**: 10 sections tiling 1–142 with zero gaps/overlaps; all 64 quote lines fall within their section ranges and match `26.txt` verbatim; no `〜` (U+301C).

## Canto 27

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/028-canto-27.md`)

Targets:
- [27.txt](27.txt)
- [27.md](27.md)

### Translation (`27.txt`)

#### Issues

No major errors found.

- **ll. 67–68 «凍った水気が雪片となって降るように、 / 私たちの空を下へ降るように、»**: repeats `降るように` on consecutive lines. Tightening to one verb phrase would read more smoothly. Minor.
- **ll. 136–138 «このように、白い肌は黒くなってしまう、 / あの美しい娘をひと目見るや、 / 朝をもたらし、夕べを残す者の娘を。»**: renders *nel primo aspetto de la bella figlia* as "upon first seeing the fair daughter" (implying Circe or a seductive object of sight rather than Wicksteed's "at the first aspect [of] his fair daughter [humanity]"). Both readings are attested in the scholarly tradition, but without commentary explanation in `27.md` the Japanese reader is left with no clue who the daughter is or why seeing her turns white skin black.
- **l. 145 «あの順風が、»** for *la fortuna*: medieval *fortuna* means "storm/tempest" (Wicksteed: "fated season"). «順風» softens the forceful storm/reversal image somewhat, though the outcome is favorable. Minor.
- **l. 71 «勝利を得た霊たち»** for *vapor trïunfanti*: clear, though it drops the echo with *vapor gelati* in l. 67. Minor.
- **Quote marks**: balanced (`「` = `」` = 5), and Peter's two speeches properly match the Italian break between l. 27 and l. 40.

#### Variant readings (no problem; recorded for reference)

- l. 144 «これら高き天の輪は、そのように光を放ち、» (*raggeran*): Oelsner reads *ruggiran* ("will roar"). A well-known crux.
- ll. 136–138 (*bella figlia*): Wicksteed favors Humanity; others favor Circe or the Church.

#### Good points

- ll. 133–135 «また、片言で話すころには、母を愛し、 / その言葉に従う者も、十分に話せるようになると、 / やがて、その母が葬られるのを見たいと願う。» avoids the English translation's ambiguous "who" completely.
- l. 108 «ここを起点として始まる。» renders *come da sua meta* cleanly as "starting point".
- l. 118 «この植木鉢に» faithfully keeps the concrete *testo* image.
- All quote blocks in `27.md` match `27.txt` verbatim.

### Commentary (`27.md`)

#### Line ranges and gaps

- **No out-of-range quote blocks.** All quote blocks fall inside their section headings.
- **§2 `10～39行`**: already covers the reddening of heaven and Beatrice's change (ll. 28–36), unlike the English memo.

#### Content

- **ll. 136–138 (white skin turned black; the fair daughter of the sun)**: completely omitted in §10 (`127～141行`). Because `27.txt` commits to the *ひと目見るや* reading, this famous crux badly needs a note explaining the sun (l. 138) and the competing identifications (Humanity, Circe, Church, etc.).
- **ll. 79–81 (the arc of the first clime) and ll. 85–87 (sun more than a sign away)**: omitted in §7 (`79～99行`). Without this, readers do not learn that Dante has revolved through a quadrant (~6 hours) since Canto 22, or why the sun's position cuts off his view eastward.
- **ll. 35–36 (eclipse at the Crucifixion)**: only alluded to briefly in §2 without citing the Gospel darkness. Optional.
- **ll. 115–117 (ten measured by half and fifth)**: passed over in §8 without explanation. Minor.
- **Minor wording mismatches with `27.txt`**: §9 quotes `「ボッツァッキオーニ」` in prose while `27.txt` l. 126 translates it as `病んだ実`; §10 quotes `「たどたどしい言葉」` and `「十分な言葉」` while `27.txt` ll. 130, 133–134 has `片言で話すころ` and `十分に話せるようになると`.
- **Minor omissions**: Celestine V's resignation (background to Boniface VIII's "usurpation"), names/martyrdom of Sixtus, Pius, Calixtus, and Urban (ll. 44–45), and Aristotle (*Physics* iv.12) for time in §8.

#### Consistent with the references

- Boniface VIII and the vacant seat, Linus and Cletus, the keys and partisan war, seals and simony
- John XXII of Cahors and Clement V of Gascony, Scipio, Capricorn, Ulysses and Europa, Leda's nest
- The Primum Mobile, time rooted in the Primum Mobile
- Greedy waves and blighted plums, Julian calendar and the hundredth of a day, ship reversal

#### Priority

1. Add commentary explaining ll. 136–138 (and align/clarify with `27.txt`'s reading).
2. Explain ll. 79–81 and 85–87 (the quadrant / ~6-hour rotation and the sun's position).
3. Smooth the repeated `降るように` in `27.txt` ll. 67–68 and align the quoted wording in `27.md` §§9–10.

---

### Status (2026-12-25)

- **Applied to `27.md`**:
  - Expanded §7's quote block to ll. 79–87 and explained the ~6-hour / 90° rotation across half the first *clima* (from the meridian of Jerusalem to Cadiz) and the sun's position more than one sign westward cutting off the view east of Phoenicia.
  - Added canonical quote block and commentary in §10 for the famous crux of ll. 136–138 (*nel primo aspetto de la bella figlia* of the Sun), explaining both the *Human nature* reading and the *Circe* reading (matching `27.txt`'s `ひと目見るや`), plus brief mentions of Aurora and the Church.
  - Aligned quoted prose wording with `27.txt`: §9 `*bozzacchioni*（27.txtでは「病んだ実」）` (l. 126) and §10 `「片言で話すころ」` / `「十分に話せるようになると」` (ll. 130, 133–134).
  - Added brief notes on Celestine V's resignation (§2), the Crucifixion darkness (ll. 35–36), popes Sixtus, Pius, Calixtus, and Urban (ll. 44–45), and Aristotle *Physics* iv.12 plus the "ten measured by half and fifth" simile (ll. 115–117) in §8.
- **Translation (`27.txt`)**: Left unchanged as instructed (minor items noted in memo remain untouched: ll. 67–68 repeated `降るように`, l. 145 *fortuna* = `順風`, l. 71 *vapor trïunfanti*).
- **Verification**: 11 sections tiling 1–148 with zero gaps/overlaps; all 73 quote lines fall within their section ranges and match `27.txt` verbatim; no `〜` (U+301C).

## Canto 28

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/029-canto-28.md`)

Targets:
- [28.txt](28.txt)
- [28.md](28.md)

### Translation (`28.txt`)

#### Issues

No major errors found.

- **ll. 40–41 «私の導き手は、私が思いに沈むのを見て、 / 深く思い惑う私に、彼女は言った。»**: duplicates both the subject (`私の導き手は` / `彼女は`) and the object (`私が` / `私に`) within two lines. Tightening to one clause would read much better. Minor.
- **l. 93 «チェス盤の倍加をも超えて、幾千倍にも増していた。»** for *più che 'l doppiar de li scacchi s'inmilla*: slightly overstates *s'inmilla* ("runs into thousands beyond the doubling of the chessboard" rather than "multiplies a thousandfold beyond..."), though poetically close. Minor.
- **l. 4 «二本の蝋燭の炎»** for *fiamma di doppiero*: strictly a double-wicked torch/taper rather than two separate candles, though close. Minor.
- **l. 95 «それぞれの場所に»** for *a li ubi*: flattens the Latin philosophical term *ubi* without notice. Minor.
- **Quote marks**: balanced (`「` = `」` = 6) with no prematurely split multi-tercet speeches.

#### Variant readings (no problem; recorded for reference)

- l. 55 «なぜ写しと、» (*come*): Oelsner reads *perchè*. Same sense.
- l. 118 «そして絶え間なく『ホサナ』をさえずっています、» (*sberna*): Oelsner reads *sverna* ("unwinters", sings in spring). Close sense.
- l. 121 «さらに神的な存在たちがいます。» (*l'altre dee*): Oelsner reads *le tre dee* ("the three divinities").
- l. 127 «みな上方を仰ぎ見て、» (*s'ammirano*): Oelsner reads *rimirano*. No major difference.

#### Good points

- l. 32 «ユノの使いである虹も、» helpfully glosses *il messo di Iuno* as the rainbow right in the verse line.
- l. 39 «思うに、その一点の真理を、より深く受けているためだ。» handles Dante's neologism *s'invera* cleanly.
- l. 37 has no capitalization issue (unlike the English memo).
- All quote blocks in `28.md` match `28.txt` verbatim.

### Commentary (`28.md`)

#### Line ranges and gaps

- **OUT-OF-RANGE QUOTE BLOCK — §2 `16～24行`**: §2 quotes **ll. 41–42** (`forte sospeso, disse: «Da quel punto / depende il cielo e tutta la natura.`), which lie far outside `16～24行` and belong to §4 (`40～57行`). **`templates/build.py` silently drops any quote block whose lines fall outside the section's heading range!** Move this quote block to §4 and leave a prose cross-reference in §2 (e.g., 「後述の41～42行」).
- **§2 `16～24行` gaps**: ll. 19–21 (smallest star beside the point would look like the moon) and ll. 22–24 (the halo simile) lie inside `16～24行` and are not mentioned.
- **§10 `127～132行` / §11 `133～139行`**: ll. 130–132 (Dionysius naming and distinguishing the orders) sit in §10's range yet are discussed at the start of §11. `127～129行` / `130～139行` would fit better.

#### Content

- **ll. 31–33 (Juno's messenger / Iris, the rainbow)**: completely omitted in `28.md` §3 (`25～39行`). Although `28.txt` l. 32 adds `である虹`, the commentary never explains the astonishing scale comparison (the seventh circle being wider than a full-circle rainbow).
- **ll. 79–87 (Boreas blowing from his gentler cheek)**: skipped completely in §6 (`79～96行`), which reduces the extended meteorological simile to «ベアトリーチェの説明によって疑問が晴れると».
- **ll. 22–24 (the halo simile)**: omitted in §2/§3. Optional.
- **Minor omissions**: specific chapter/verse for 2 *Corinthians* 12:2–4 (§11), the exact difference in Gregory's hierarchy (swapping Virtues and Principalities; Wicksteed also notes *Convivio* ii.6), the Empyrean not being spatial (l. 54), and the ~18.4 quintillion chessboard total (optional).

#### Consistent with the references

- Mirror simile, point without parts, Aristotle's *Metaphysics* xii
- Seraphim and Primum Mobile, the copy/pattern reversal, *virtù* as power, chessboard doubling
- Vision before love (Aquinas-aligned reading), nightly Aries (autumn/winter), *dee*, the three hierarchies / nine orders table
- Pseudo-Dionysius (accurately distinguished from the historical Areopagite), Gregory smiling at his own error, Paul's rapture

#### Priority

1. Fix the out-of-range quote block of **ll. 41–42** in `28.md` §2 (`16～24行`), which `templates/build.py` silently drops.
2. Add commentary on Iris/the rainbow (ll. 31–33) and the Boreas simile (ll. 79–87).
3. Re-align §10/§11 (`127～129行` / `130～139行`) and tighten `28.txt` ll. 40–41.

### Status (2026-12-25)

- **Applied to `28.md`**:
  - **CRITICAL FIX**: Removed the out-of-range quote block of ll. 41–42 from §2 (`16～24行`), rewrote §2 smoothly to cover ll. 16–24 (including the smallest star seeming like a moon [ll. 19–21], the halo simile [ll. 22–24], and a cross-reference to ll. 40–45), and placed the canonical quote block of ll. 40–45 (*Da quel punto / depende il cielo e tutta la natura*; Aristotle *Metaphysics* xii.7) cleanly at the start of §4 (`40～57行`).
  - Re-aligned section boundaries of §§10–11 to `127～129行` / `130～139行`.
  - Added explanation of Iris / Juno's messenger rainbow (ll. 31–33) in §3, the non-spatial Empyrean (l. 54) in §4, the canonical quote block and explanation of Boreas blowing from his gentler cheek (ll. 79–87) and the chessboard total (~1.84 × 10^19) in §6, plus 2 *Corinthians* 12:2–4 and Gregory's exact difference (swapping Virtues and Principalities; cf. *Convivio* ii.6) in §11.
- **Translation (`28.txt`)**: Left unchanged as instructed (minor items noted in memo remain untouched: ll. 40–41 duplicated subject/object, l. 93 *s'inmilla*, l. 4 *doppiero*, l. 95 *ubi*).
- **Verification**: 11 sections tiling 1–139 with zero gaps/overlaps; all 72 quote lines fall within their section ranges (the silently-dropped quote bug in §2 is fixed) and match `28.txt` verbatim; no `〜` (U+301C).

## Canto 29

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/030-canto-29.md`)

Targets:
- [29.txt](29.txt)
- [29.md](29.md)

### Translation (`29.txt`)

#### Issues
No major errors found.

- **l. 33 «純粋な現実態として生み出された、世界の中の実体であった。»** for *e quelle furon cima / nel mondo in che puro atto fu produtto*: *in che* refers to *quelle* (the substances in whom pure act was produced), and *nel mondo* modifies *furon cima* ("occupied the summit in the world"). The Japanese reads intelligibly, but the word order makes `世界の中の実体` sound as though it contrasts with substances outside the world, and `として` flattens *in che*. Tightening to e.g. `純粋な現実態が生み出された実体であった、世界の頂を占めたのは` would be more exact.
- **l. 77 «神の御顔によって、そこから顔を背けたことがない、»** for *poi che fur gioconde / de la faccia di Dio, non volser viso / da essa*: *de la faccia di Dio* depends on *gioconde* ("gladdened by the face of God"), not on *non volser viso*. Because of the line break, `神の御顔によって` reads first as modifying `顔を背けたことがない`. Minor; `神の御顔を仰いで喜びを得て以来、` would avoid the misparse. Also `volser viso` -> `顔を背けた` is slightly more negative than "turned their gaze away."
- **ll. 89–90 «それほどの憤りもなく、ないがしろにされるときよりは、 / 聖なる書が、あるいは歪められるときよりは。»**: awkward double inversion across the line break; hard to parse smoothly on a first reading. Minor.
- **l. 15 «私は存在する」 vs l. 110 『行って、世にたわごとを説き広めよ』**: both are quotations nested inside Beatrice's `「…」` speech, using `「」` in l. 15 and `『』` in l. 110. Minor punctuation inconsistency.
- **l. 127 «向け直そう、»** for *ritorci*: *ritorci* is 2sg imperative ("turn back thine eyes"), softened to hortative `向け直そう`. Minor.
- **l. 65 «功徳となるのは、…度合いによる»** for *ricever la grazia è meritorio / secondo che l'affetto l'è aperto*: slightly shifts "is meritorious to the degree that" to "depends on the degree." Minor.
- **l. 141 «燃え、また和らぐ»** for *ferve e tepe*: *tepe* means "is lukewarm / mild"; `和らぐ` softens the contrast slightly. Minor.
- **l. 124 «これによって聖アントニウスの豚は肥え、»**: readable (intransitive *ingrassare* with St. Anthony's pig as subject), though Italian also allows St. Anthony as subject ("fattens his pig"). No problem in context.

#### Variant readings (no problem; recorded for reference)
- l. 100 «だが、その者は偽りを語る。光は姿を隠したのだから、» (*e mente, ché*): Oelsner reads *ed altri che*, making this a second fable. Here and in `29.md` §7 it is treated as the truth, matching the base text.
- l. 47 «創られた» (*creati*; Oelsner *eletti*), l. 51 «四元素を支えるもの» (*alimenti*; Oelsner *elementi*), l. 123 «飛びつこうとする» (*correrebbe*; Oelsner *converrebbe*), l. 140 «愛する甘美さ» (*d'amar*; Oelsner *d'amor*): all follow the base text accurately.

#### Good points
- **l. 22 «結びついたものも、それぞれ純粋なものも»** cleanly avoids the apparent contradiction found in literal English ("joined and unmixed").
- **l. 51 «お前たちの四元素を支えるもの»** preserves the *suggetto d'i vostri alimenti* ambiguity (Earth vs. *prima materia*).
- **l. 81 «別個の表象によって思い起こすこと»** (*rememorar per concetto diviso*) is philosophically precise.
- **l. 112 «彼らの口に響いた»** renders *guance* idiomatically rather than literally ("cheeks").
- Multi-tercet speech (ll. 10–145) is kept intact without premature `」`/`「` splits.

### Commentary (`29.md`)

#### Line ranges and gaps
- All quote blocks fall strictly within their section heading line ranges (`build.py` will not drop any).
- **§1 (`1～12行`)**: does not quote or discuss **ll. 10–12** (Beatrice reading Dante's questions where every *ubi* and *quando* converges). Shifting to `1～9行` / `10～21行` (or adding a sentence on ll. 10–12 in §1) would match the text better.
- **§4 (`46～66行`)**: **ll. 46–48** (where, when, how; three ardors quenched) are passed over without mention. Minor.
- **§7 (`97～114行`)**: **ll. 109–114** (Christ did not say "Go and preach trifles" to his first assembly; the Gospel as shield and lance) are completely omitted from both §7 and §8 despite sitting inside §7's line range.
- **§6 (`85～96行`)**: ll. 88–90 and 94–96 (preachers silencing the Gospel) are only lightly bridged. Minor.

#### Content
- **ll. 109–114** (Christ's charge to the apostles, Gospel as shield and lance): important contrast with the vain preachers that Wicksteed/Oelsner highlight; currently missing from `29.md`.
- **ll. 49–51** (what the fallen angels disturbed): §4 notes the fall happened before counting to twenty, without discussing *il suggetto d'i vostri alimenti* (Earth vs. *prima materia*, noted by Wicksteed). Optional.
- **l. 118** (*uccel* for devil): Wicksteed notes devils are *uccelli* in *Inf.* xxii. 96, xxxiv. 47 (angels are birds only in *Purg.*). Optional.
- **ll. 103–104** (Lapi and Bindi): nicely explained as common Florentine names.
- Note: `29.md` §2 properly explains *Subsisto* as created reflected radiance, and §3 correctly identifies the united form+matter in the middle (ll. 35–36) as the imperishable heavens, matching Wicksteed's notes.

#### Consistent with the references
- Sun and moon in Aries and Libra on the horizon; Beatrice's brief silence
- Creation outside time, *Subsisto*, simultaneous creation of angels, *prima materia*, and heavens
- Jerome's error and the movers' function; Lucifer at the center; grace and merit
- Angelic knowledge without discontinuous memory; dreaming awake; *Daniel* 7
- Passover full moon and universal eclipse; Lapi and Bindi; devil in the hood; St. Anthony's pigs; mirrors reflecting one light

#### Priority
1. Add discussion/quote for **ll. 109–114** (and briefly **ll. 10–12**) in `29.md`.
2. Smooth **l. 77** line-break attachment and **l. 33** wording (*in che* = *quelle*) in `29.txt`.
3. Minor polish: **ll. 89–90** inversion, **l. 15/110** nested quote marks, and **l. 127** imperative vs. hortative.

---

### Status (2026-12-25)

- **Applied to `29.md`**:
  - Added canonical quote and explanation for ll. 10–12 in §1 (`1～12行`): Beatrice reads Dante's unuttered questions in God, "where every *ubi* and every *quando* is centred" (`ogne ubi e ogne quando`), bridging into creation outside space and time.
  - Added canonical quote and explanation for ll. 109–114 in §7 (`97～114行`): contrasts vain contemporary preachers with Christ's charge to his first assembly (not *‘Andate, e predicate al mondo ciance’*), fighting to kindle faith with the Gospel alone as shield and lance.
- **Structure verified**: 10 sequential sections tiling `1～145行` with fullwidth `～`; all quote blocks fall strictly inside their section bounds and match `29.txt` verbatim.
- **Left untouched**: `29.txt` (translation items noted in memo—e.g., l. 33 wording, l. 77 attachment, ll. 89–90 inversion, l. 15/110 quote marks, l. 127 imperative—are out of scope for commentary-only edits).

## Canto 30

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/031-canto-30.md`)

Targets:
- [30.txt](30.txt)
- [30.md](30.md)

### Translation (`30.txt`)

#### Issues
- **ll. 37–38 «彼女は、ためらいのない導き手の身ぶりと声で、 / 彼女は再び語り始めた。»**: duplicated subject `彼女は` in consecutive lines. Delete one of them.
- **ll. 132–133 «…もうわずかであるほどに。」 / «そして、すでにその上に置かれた冠にひかれて、»**: premature `」`/`「` split. In the base Italian (`dante-corpus`), l. 132 has no closing `»` and l. 133 has no opening `«`; **ll. 128–148** are one continuous speech by Beatrice.
- **ll. 88–89 «そして、その水を飲むやいなや、 / 私のまぶたの縁が飲むやいなや、私には、»**: awkward repetition of `飲むやいなや` across consecutive lines. Smooth into a single verb phrase.
- **ll. 134 / 136 «あの大いなる座には、 … / そこには座るでしょう、»**: redundant `座には` / `そこには` caused by keeping Italian line order. Minor.
- **ll. 143–144 «表での振る舞いと、裏での振る舞いとで、 / 彼に対する歩みを異にする者でしょう。»** for *palese e coverto / non anderà con lui per un cammino*: translates the line as duplicity (pretending one thing openly and doing another secretly), which is one valid reading (and Wicksteed's primary note). However, `30.md` §10 paraphrases it as `公然にも密かにも皇帝と同じ道を歩まない` (the other scholarly reading: opposing Henry both openly and covertly). Align translation and commentary or note both readings.
- **l. 2 «第六時の正午が燃え立ち»** (with l. 1 «六千マイルも遠く離れたところで»): avoids the English translation's error ("for us"), though adding `私たちから` would explicitly capture *ci* ("away from us"). Minor.
- **l. 87 «そこに映る者の目をよくするために流れている»** for *che si deriva perché vi s'immegli*: narrows "that one may become better there" (Wicksteed: "that we may better us") specifically to the eyes/reflection. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 111 *nel verde* (Oelsner *nell'erbe*), l. 125 *e dilata* (Oelsner *si dilata*), l. 148 *intrar* (Oelsner *esser*): all follow the base text accurately with no significant shift in sense.

#### Good points
- **ll. 1–2** avoids misreading *ci* as "for us" (keeping the dawn setting clear).
- **l. 19 «あらゆる尺度を超え»** (*si trasmoda*), **l. 40–42** chain of light/love/gladness, **l. 78 «それぞれの真実を影のうちに示す、序»** (*umbriferi prefazi*), and **l. 121 «何も加えず、何も減らさない»** (*né pon né leva*) are vivid and accurate.

### Commentary (`30.md`)

#### Line ranges and gaps
- All quote blocks fall strictly within their section heading line ranges (`build.py` will not drop any).
- Unlike the English memo, §5 (`61～81行`) and §6 (`82～96行`) already have clean boundaries.

#### Content
- **Disagreement with `30.txt` on ll. 143–144**: §10 states `公然にも密かにも皇帝と同じ道を歩まない` (opposing Henry both openly and secretly), whereas `30.txt` renders duplicity (`表での振る舞いと、裏での振る舞いとで、彼に対する歩みを異にする`). Wicksteed's note explicitly recognizes both interpretations; `30.md` should note the ambiguity or align with `30.txt`.
- **ll. 1–3** (six thousand miles): the astronomical reckoning (roughly a quarter of the earth's ~20,400-mile circumference, placing the scene ~1 hour before dawn) is not explained. Optional.
- **ll. 106–108** (ray reflected from the top of the Primum Mobile): not discussed in §7; Wicksteed has a note linking this reflected *splendor* to the saints' power to gaze on God. Optional.
- **l. 145** (interval between deaths): Henry's death (1313) is given, Clement V's (April 1314) is omitted. Optional.
- Minor wording divergence: §1 quotes `「太陽のきわめて明るい侍女」` (`30.txt` ll. 7–8 has `ひときわ明るいあの侍女が、太陽に先立って`); §5 quotes `「影を帯びた序」` (`30.txt` l. 78 has `影のうちに示す、序`).

#### Consistent with the references
- Dawn as handmaid; point enclosed yet enclosing; Beatrice's transcendent beauty
- Empyrean as pure intellectual light; two hosts and resurrected bodies; *salute*; *Revelation* 22
- River of light to circle of eternity; drinking with the eyes; masks; near and far; white robes
- Henry VII (1310 expedition, 1313 death), Clement V, Boniface VIII, Simon Magus, *Inferno* XIX

#### Priority
1. Remove duplicated `彼女は` in **ll. 37–38** and remove premature `」`/`「` split in **ll. 132–133** of `30.txt`.
2. Smooth repeated `飲むやいなや` in **ll. 88–89** (and `座には` / `そこには` in **ll. 134/136**) of `30.txt`.
3. Reconcile or annotate the **ll. 143–144** reading between `30.txt` and `30.md` §10.

---

### Status (2026-12-25)

- **Applied to `30.md`**:
  - Added canonical quote for ll. 142–144 and reconciled §10 (`133～148行`) with `30.txt`: explains both the duplicity reading adopted in `30.txt` (appearing one way openly and acting another secretly) and the alternative reading (opposing Henry VII both openly and covertly) for *palese e coverto / non anderà con lui per un cammino*.
  - Harmonized minor inline quotation wording to match `30.txt`: §1 `「ひときわ明るいあの侍女」` and §5 `「それぞれの真実を影のうちに示す、序」`.
- **Structure verified**: 10 sequential sections tiling `1～148行` with fullwidth `～`; all quote blocks fall strictly inside their section bounds and match `30.txt` verbatim.
- **Left untouched**: `30.txt` (translation items noted in memo—e.g., ll. 37–38 duplicated `彼女は`, ll. 132–133 quote split, ll. 88–89 repeated `飲むやいなや`—are out of scope for commentary-only edits).

## Canto 31

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/032-canto-31.md`)

Targets:
- [31.txt](31.txt)
- [31.md](31.md)

### Translation (`31.txt`)

#### Issues
No major errors found.

- **ll. 100–101 «そして天の女王が、その方への思いで私は燃えている、 / 全身を愛に燃やしているのだが、その方が私たちに必要な恵みをことごとく与えてくださる、»**: awkward repetition of `燃えている` / `燃やしている` and `天の女王が…その方が`. Minor polish issue.
- **ll. 105–106 «いくら見ても満たされないように。 / そして、それが示されている間、心の中で言う、»** (similarly **ll. 45–46** and **ll. 126–127**): closing the `Qual è colui…` simile clause with `。` before `ma dice nel pensier` (still inside the comparative half before `tale era io` in l. 109) slightly fragments the simile structure. Minor flow issue.
- **ll. 112 «「恩寵の子よ、この喜びに満ちた境地は」、»**: comma outside closing `」` before `と` on l. 113 is slightly unusual in Japanese typography (and mirrors Italian `», cominciò elli, «`). Very minor.
- **ll. 7–8 «花々の中へ入りこむ蜜蜂の群れが、 / ある時は花へ、またある時は帰ってゆくように、»**: slight repetition of `花々` / `花`. Minor.
- **ll. 95–96 «完全に成し遂げるために、 / 祈りと聖なる愛が、そのために私を遣わしたのだが、»**: slight repetition of `ために` / `そのために`. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 46 «生きた光の上をたどりながら» (*su per* with preceding comma; Oelsner *sì per*), l. 105 «長年の渇望» (*fame*; Oelsner *fama*), l. 20 *moltitudine* (Oelsner *plenitudine*), l. 49 *a carità süadi* (Oelsner *di carità… suadi*), l. 54 *fiso* (Oelsner *il viso*), l. 120 *soverchia* (Oelsner *soperchian*), l. 140 *caler* (Oelsner *calor*): all follow the base text accurately.

#### Good points
- **l. 41 «たしかに、…»** cleanly begins a new sentence after l. 40's `!`, matching capitalized *Certo*.
- **l. 140 «彼の熱愛する方へ»** renders base-text *caler* ("object of his ardent love/care") accurately.
- **l. 124 «かつてファエトンが操り損ねた車の»** / `轅` (*temo*) and **l. 18 «翼を羽ばたかせながら»** (*ventilando il fianco*) are idiomatic and precise.
- No premature speech splits (l. 94–95 cleanly absorbs *disse* ahead of the quote).

### Commentary (`31.md`)

#### Line ranges and gaps
- All quote blocks fall strictly within their section heading line ranges (`build.py` will not drop any).
- Unlike the English memo, §§5–7 (`52～78`, `79～93`, `94～111`) and §8–9 (`112～138`, `139～142`) already have clean boundaries.
- **§2 (`16～27行`) / §3 (`28～42行`)**: **ll. 25–27** (the secure and gladsome realm turning look and love to one mark) are discussed at the start of §3 (`直前には…`) rather than in §2. Minor boundary shift (`16～24` / `25～42` would fit better).
- **§1 (`1～15行`)**, **§4 (`43～51行`)**, **§5 (`52～78行`)**: ll. 13–15 (angels' flaming faces, golden wings, snow-white robes), ll. 49–51 (*visi a carità süadi*), and ll. 70–78 (Beatrice's crown and the thunder-to-sea-bottom simile) are lightly skipped over. Minor.

#### Content
- **Typo in §8**: `「オリアンマ／オリフラム」に当たる原語 *oriafiamma*` — **`オリアンマ` is a garbled katakana transliteration** (drops `フィア`; should be `オリアフィアンマ` or simply `オリフラム`).
- **ll. 31–33 (Helice and her son)**: §3 only writes `北方の異民族`, without explaining Helice (Callisto / Ursa Major) and her son (Arcas / Boötes). Same omission as English memo.
- **ll. 35–36 (Lateran)**: §3 does not explain why the Lateran stands for Rome (the ancient imperial palace given to the popes; Wicksteed has a long note). Same omission as English memo.
- **l. 124 (Phaethon's chariot-pole)** and **l. 132 (each angel as a distinct species)** and **l. 88 (`magnificenza` = Aristotelian munificence)**: optional details noted by Wicksteed that are omitted here.
- **Cross-canto naming note**: `31.md` (and `33.md`) use `聖ベルナルド`, while `32.md` uses `聖ベルナルドゥス`.

#### Consistent with the references
- White rose and Church as bride; bees and angels; peace and ardor; unblocked divine light
- Trinity and earthly storm; Florence vs. just people; pilgrim in the temple of his vow
- Bernard of Clairvaux (contemplative vision, Marian devotion); *Inferno* II; freedom from servitude
- The Veronica at Rome; oriflamme as French royal standard turned banner of peace; Mary's beauty gladdening all saints

#### Priority
1. Fix the katakana typo **`オリアンマ`** → `オリアフィアンマ` (or `オリフラム`) in `31.md` §8.
2. Add brief explanations of **Helice and her son** (ll. 31–33) and the **Lateran** (ll. 35–36) in `31.md` §3.
3. Polish **ll. 100–101** repetition and **ll. 105–106** simile punctuation in `31.txt`; adjust §2/§3 boundary for **ll. 25–27** in `31.md`.

---

### Status (2026-12-25)

- **Applied to `31.md`**:
  - Fixed katakana typo in §8 (`112～138行`): `オリアンマ／オリフラム` → `オリアフィアンマ（オリフラム、フランス王の黄金の戦旗）`.
  - Adjusted §2/§3 section boundaries from `16～27行` / `28～42行` to `16～24行` / `25～42行` so ll. 25–27 sit inside §3 where they are discussed, and updated the opening phrasing (`直前には` → `冒頭（25～27行）では`).
  - Added canonical quote for ll. 31–36 and brief explanations in §3 for Helice/Callisto and her son Arcas (Great and Little Bear circling ceaselessly above the northern horizon) and for the Lateran (ancient imperial palace given to the popes, surpassing mortal works).
- **Structure verified**: 9 sequential sections tiling `1～142行` with fullwidth `～`; all quote blocks fall strictly inside their section bounds and match `31.txt` verbatim.
- **Left untouched**: `31.txt` (minor polish items in ll. 100–101 and simile punctuation are out of scope for commentary-only edits).

## Canto 32

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/033-canto-32.md`)

Targets:
- [32.txt](32.txt)
- [32.md](32.md)

### Translation (`32.txt`)

#### Issues
- **l. 44–45 «というのも、ここにいるのはみな、 / 真の選択能力を持つ前に迎え入れられた魂なのだ。»** for *ché tutti questi son spiriti ascolti / prima ch'avesser vere elezïoni*: **`迎え入れられた` translates *accolti* ("welcomed/received") rather than base-text *ascolti***, which is a Tuscan/Pisan form of *assolti* ("released/freed [from the body / from original sin]"; compare Oelsner *assolti* and Wicksteed "all released"). Should be `解き放たれた` / `解放された`.
- **ll. 87, 105, 150 (`」。`)**: places the period outside the closing quotation mark, consistent within `32.txt` (and `33.txt` l. 39), whereas `29.txt`–`31.txt` use `。」`. Minor cross-canto punctuation inconsistency.

#### Variant readings (no problem; recorded for reference)
- l. 44 *ascolti* (Oelsner *assolti*): same intended meaning ("released"), flagged above because `32.txt` renders *accolti* instead.
- l. 50 «解いてやろう» (*discioglierò*; Oelsner *ti solverò*), l. 129 *clavi* (Oelsner *chiavi*), l. 149 *mi seguirai* (Oelsner *mi segui*): follow base text accurately.

#### Good points
- **l. 1 «自らの喜びの対象に心を寄せていた»** clearly identifies *suo piacer* as Mary, avoiding the English memo's ambiguity ("his delight").
- **ll. 124–126** keeps natural Japanese syntax (avoiding the English awkward inversion).
- **ll. 122–123 «味わったために…苦い味を味わわせた»** nicely preserves Dante's *gusto/gusta* wordplay.
- **ll. 70–72 «髪の色の違いにも似た、こうした恩寵の違いに応じて»** gives a clear, helpful rendering of a notoriously compressed line.
- No premature speech splits.

### Commentary (`32.md`)

#### Line ranges and gaps
- All quote blocks fall strictly within their section heading line ranges (`build.py` will not drop any).
- **§8 (`115～132行`) / §9 (`133～138行`)**: **Anna (ll. 133–135)** is discussed in the last paragraph of §8 (`さらに、マリアの母アンナが娘を見つめています。`), NOT in §9, even though `133～135` belongs to §9's range. Move the Anna paragraph into §9, or adjust headings to `115～135行` / `136～138行`.
- **§2 (`4～18行`)**: ll. 16–18 (from the seventh rank down, Hebrew women divide all the petals) are only implied, not explicitly noted. Minor.

#### Content
- **Minor name/wording mismatches**:
  - `32.md` §2 writes `リベカ` vs. `32.txt` l. 10 `レベッカ`.
  - `32.md` uses `聖ベルナルドゥス` throughout vs. `聖ベルナルド` in `31.md` and `33.md`.
  - §5 quotes `「最初の鋭さ」` (`32.txt` l. 75: `生まれながらの見る力の鋭さ`); §8 quotes `「槍と釘によって獲得された美しい花嫁」` (`32.txt` ll. 128–129: `槍と釘とによって贖い取られた花嫁`).
- **l. 84**: `32.md` §6 carefully distinguishes medieval theology from modern Catholic teaching on unbaptized infants, though it omits Wicksteed's note that the historical Bernard himself hesitated to draw this strict conclusion. Optional.
- **l. 57** (ring-and-finger image) and **l. 139** (*che t'assonna*): not discussed. Optional.
- Note: **ll. 70–72** (*color d'i capelli*) IS well explained in §5 (avoiding the English memo's shared omission).

#### Consistent with the references
- Eve and Mary typology; Rachel and Beatrice; Ruth as David's great-grandmother (*Miserere*, *Psalm* 51)
- John the Baptist's two years in Limbo; Francis, Benedict, Augustine; equal filling of Old and New Testament halves
- Jacob and Esau (*Genesis* 25, *Romans* 9); three ages of infant salvation (faith, circumcision, baptism); Limbo
- Gabriel's *Ave Maria* and palm; Adam and Peter as roots; John the Evangelist (*Apocalypse*) and Moses; Anna; Lucy (*Inferno* II)

#### Priority
1. Fix **l. 44–45** `迎え入れられた` (*accolti*) → `解き放たれた` (*ascolti*/*assolti*) in `32.txt`.
2. Align **Anna (ll. 133–135)** between `32.md` §8 and §9 (move paragraph to §9 or change boundaries to `115～135` / `136～138`).
3. Harmonize `リベカ`/`レベッカ` and consider unifying `聖ベルナルドゥス`/`聖ベルナルド` and `。」`/`」。` across cantos.

---

### Status (2026-12-25)

- **Applied to `32.md`**:
  - Harmonized `聖ベルナルドゥス` / `ベルナルドゥス` → `聖ベルナルド` / `ベルナルド` across all 9 occurrences (matching Cantos 11, 31, and 33).
  - Harmonized `リベカ` → `レベッカ` in §2 (matching `32.txt` l. 10).
  - Adjusted §8/§9 section boundaries from `115～132行` / `133～138行` to `115～135行` / `136～138行` so Anna (ll. 133–135) belongs to §8 where she is discussed.
  - Harmonized inline quotes: §5 `「生まれながらの見る力の鋭さ」（原語 *primiero acume*）` (matching `32.txt` l. 75) and §8 `「槍と釘とによって贖い取られた花嫁」` (matching `32.txt` ll. 128–129).
- **Structure verified**: 10 sequential sections tiling `1～151行` with fullwidth `～`; all quote blocks fall strictly inside their section bounds and match `32.txt` verbatim.
- **Left untouched**: `32.txt` (memo's l. 44–45 *ascolti*/*accolti* fix and quote-period convention are out of scope for commentary-only edits).

## Canto 33

References:
- Temple Classics, Wicksteed / Oelsner (`dante-la-el`: `texts/en-paradiso/034-canto-33.md`)

Targets:
- [33.txt](33.txt)
- [33.md](33.md)

### Translation (`33.txt`)

#### Issues
No major errors found.

- **l. 20 «あなたのうちに気高さがあり»** for *in te magnificenza*: as Wicksteed notes (citing Aristotle's *megaloprepeia*), *magnificenza* here means munificence / generosity on a grand scale (compare `31.txt` l. 88 `大いなる恵み`). `気高さ` ("nobility") misses that nuance slightly. Minor.
- **l. 39 «私の祈りに合わせ、あなたへと両手を合わせているのを！」。»** (and **`」。`**): slight repetition of `合わせ` / `合わせて` in one line; also places period outside closing quote (matching `32.txt`, differing from `29.txt`–`31.txt`). Very minor.

#### Variant readings (no problem; recorded for reference)
- l. 56 «語りが示せるものより» (*che 'l parlar mostra*; Oelsner *nostro*): follows base text accurately.
- l. 48 «その極みへと至らせた» (*finii*): follows the widely accepted "brought to its peak/fulfillment" sense rather than Wicksteed's "quenched."
- l. 90 «私の語ることは、ほんのかすかな光にすぎない» (*è un semplice lume*): follows the "mere glimmer" reading (humility formula). Wicksteed takes the other accepted sense ("one simple flame," referring to all things fused into one undivided light), which fits §6's unity theme nicely—worth noting in commentary.

#### Good points
- **ll. 71–72** cleanly avoids misattributing the subject away from the tongue (unlike the English translation).
- **l. 57 «これほどの超越»** (*tanto oltraggio*), **l. 64 «その姿を失い»** (*si disigilla*), **l. 94–96** (Argo and twenty-five centuries), **l. 124–126** (self-knowing Trinity), **l. 138 «そこに宿るのか»** (*s'indova*), and **ll. 142–145** are clear, dignified, and accurate.
- No premature speech splits.

### Commentary (`33.md`)

#### Line ranges and gaps
- All quote blocks fall strictly within their section heading line ranges (`build.py` will not drop any).
- Unlike the English memo, §11 (`133～141行`) and §12 (`142～145行`) already have clean boundaries.
- **§7 (`94～102行`) / §8 (`103～114行`)**: §7 discusses only **ll. 94–96** (Argo), while **ll. 100–102** (impossibility of turning away from that light) are discussed at the opening of §8 (`ダンテが神の光から目をそらせなくなるのは…`). Shifting to `94～99行` / `100～114行` (or noting ll. 97–99 too) would match better.
- **§5 (`55～84行`)**: **ll. 76–84** (that Dante would have been lost had he turned away; uniting his gaze with the Infinite Worth; consuming his sight) are not discussed despite lying within §5's range. Minor gap.
- **§1 (`1～9行`)**, **§2 (`10～21行`)**, **§8 (`103～114行`)**: ll. 7–9 (love rekindled in Mary's womb), ll. 13–15 (flying without wings), ll. 19–21 (mercy, pity, munificence), and ll. 106–108 (infant at breast) are lightly passed over. Minor.

#### Content
- **Cross-canto name consistency**: §2 writes `ルチーア` vs. `32.md` §9 / `32.txt` l. 137 `ルチア`. Uses `聖ベルナルド` (matching `31.md`, vs. `32.md` `聖ベルナルドゥス`).
- **Minor quote mismatches**: §1 quotes `「あなたの御子の娘」` (`33.txt` l. 1: `あなたの子の娘`); §10 quotes `「私たちの姿」` (`33.txt` l. 131: `私たち人間の姿`).
- **Optional interpretive notes from Wicksteed**:
  - **l. 90**: alternative reading "one simple flame" (unity of all things in God) vs. "mere glimmer."
  - **l. 48**: *finii* crux ("brought to its peak" vs. "quenched/stilled").
  - **ll. 49–51**: Bernard signaling while Dante already looks upward as a sign that spatial sight does not bind Paradise.
  - **ll. 1–39**: Bernard's own homilies on Mary (*De laudibus Virginis matris*).
  - **ll. 133–135**: exact mathematical framing (incommensurability of radius and circumference, not just generic "squaring the circle").
  - **ll. 142–145**: *Epistola ad Can Grande* §§15–16 on the practical goal of the *Comedy*.

#### Consistent with the references
- Virgin and mother; charity at noon and hope below; grace preceding prayer
- Unspoken assent to God's light; viewer's sight changing rather than God
- *Oltraggio*, dream, snow, Sibyl's leaves (*Aeneid*); volume of the universe; substance and accident; Argo
- Three circles and *Filioque*; self-knowing and self-loving God; human effigy in the second circle
- Geometer's failure and flash of grace; wheel of desire and will; *stelle* closing all three canticles

#### Priority
1. Adjust **§7/§8** boundary in `33.md` for **ll. 100–102** (and optionally add a brief note on **ll. 76–84** in §5).
2. Minor polish in `33.txt`: **l. 20** *magnificenza* nuance, **l. 39** `合わせ` repetition, and quote-period order (`」。` vs `。」`) across cantos.
3. Optional: unify `ルチーア`/`ルチア` and add a note on **l. 90** (*semplice lume*) in `33.md` §6.

### Status (2026-12-25)

- **Applied to `33.md`**:
  - Harmonized `ルチーア` → `ルチア` in §2 (matching `32.txt` and `32.md`).
  - Harmonized inline quotes: §1 heading and body `「あなたの子の娘」` (matching `33.txt` l. 1) and §10 `「私たち人間の姿」` (matching `33.txt` l. 131).
  - Added canonical quote and explanation for ll. 76–84 in §5 (`55～84行`): Dante's eyes enduring the sharpening beam, noting he would have been bewildered/lost (*sarei smarrito*) had he turned away, uniting his gaze with Infinite Worth and consuming his sight.
  - Added concise interpretive note on l. 90 (*è un semplice lume*) in §6 covering both the humility reading ("mere glimmer") and the unity reading ("one simple flame").
  - Adjusted §7/§8 section boundaries from `94～102行` / `103～114行` to `94～99行` / `100～114行` so ll. 100–102 sit in §8 where they are discussed.
- **Structure verified**: 12 sequential sections tiling `1～145行` with fullwidth `～`; all quote blocks fall strictly inside their section bounds and match `33.txt` verbatim.
- **Left untouched**: `33.txt` (minor polish items on l. 20 *magnificenza*, l. 39 repetition, and quote-period order are out of scope for commentary-only edits).
