# Review Memo

Review notes on the AI-generated Japanese translation (`astra/purgatorio/*.txt`) and commentary (`astra/purgatorio/*.md`), checked against an older scholarly edition, the Temple Classics *Purgatorio* (Okey's translation, Oelsner's text and notes; `dante-la-el`: `texts/en-purgatorio/`). See also `dante-la-el/commentary/en/purgatorio/MEMO.md` for shared reference context. The commentary was fixed by them on 2026-12-25: each canto ends with a status of what was applied to it and what is still open. The translation (`*.txt`) has not been changed. The findings describe the text before the fixes, with its section ranges.

Note: the reference edition is 100+ years old, so scholarly consensus may have shifted. A difference from it is not necessarily an error.

Base text: the translations are made from the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), not from the text printed in the reference. Where the readings differ (see `dante-la-el/glossary/variants.tsv`), the translation is judged by the base text.

## Cross-canto points

Points that run through the whole canticle. They are matters of consistency, not errors of single lines, and mostly not repeated in the sections of the cantos.

- **Latin and Occitan in the verse (`NN.txt`)**: nearly all the Latin of the base text (psalms, hymns, Beatitudes, *Aeneid*) and the Occitan of Arnaut Daniel (26:140–147) are translated into Japanese in the verse, as in `en/`, `el/` and `eo/`, except short liturgical titles transliterated into katakana (e.g. 5:24 `ミゼレーレ`, 16:19 `アニュス・デイ`, 28:80 `デレクタスティ`).
- **Closing quotation marks in the verse (`NN.txt`)**: `。」` in Cantos 2, 4, 5, 7, 8, 11, 13, 14, 16, 18, 19, 22, 23, 24, 27 and 28; `」。` in Cantos 9, 12, 15, 17, 20, 21, 25 and 30–33; both in Cantos 1, 3, 6, 10 and 26.
- **Dialogue brackets (`「」` / `『』`) in the verse**: a few narrator tags sit inside `「...」` without closing/reopening brackets (e.g. 1:41–43, 7:8–9, 9:121–123, 23:56–57, 24:43–44, 26:73–75; 23:112 has an extra opening `「`), a few continuous speeches are split across lines by `」` / `「` (e.g. 17:87–88, 19:138–139, 24:48–49, 27:132–133), and some nested quotations use outer `「...」` instead of inner `『...』` (e.g. 5:105–108, 9:55–57, 11:105, 20:116–117, 22:40–41, 22:70–72).
- **Second-person pronouns**: Virgil addresses Dante variously as `お前`, `おまえ`, and `君` across cantos.
- **Terms for the terraces**: `環道` in most cantos (`09.md`–`28.md`) alongside `段`, and `階層` once (`19.md`).
- **Introductory translation note**: `02.md`, `09.md`, `11.md`, `12.md`, `17.md`, `20.md` and `31.md` describe the quoted translation in their opening note as `私訳` ("personal translation") or `拙訳` ("my humble translation") rather than `試訳` ("trial translation", used in e.g. *Inf.* `01.md`).

### Status (2026-12-25)

Applied to the commentary:

- The opening translation note (`私訳` / `拙訳`) in `02.md`, `09.md`, `11.md`, `12.md`, `17.md` and `31.md` was changed to `試訳` (and a stray `私訳` note in `20.md` removed).
- Proper names and quoted phrases in the commentaries are aligned or bridged with each canto's `.txt`.

Not applied:

- Terrace terminology variation (`環道` / `段`) across cantos: left for the merge.

Still open (`*.txt` is not changed):

- The Latin and Occitan of the base text translated in the verse, closing quotation marks (`。」` vs. `」。`), dialogue bracket splits/nesting, and second-person pronoun variation.

## Canto 1

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/002-canto-01.md`)

Targets:
- [01.txt](01.txt)
- [01.md](01.md)

### Translation (`01.txt`)

#### Issues

- **ll. 40–48 «「おまえたちは何者だ… / 永遠の牢獄から逃れてきたとは、 / その気高いひげを動かしながら、彼は言った。 / 誰がおまえたちを導いたのか… / …私の岩場へ来るというのか。」»**: the Italian has two paired speeches (`«Chi siete voi... etterna?», diss' el ... «Chi v'ha guidati... mie grotte?»`). The Japanese omits the closing `」` after l. 41 and the opening `「` at l. 43, placing the narrative line l. 42 inside Cato's quotation marks as if he spoke it.
- **l. 9 «いまひとたび立ち上がり»** for *alquanto surga*: *alquanto* means "somewhat / a little" (Okey: "rise somewhat"), not "once more" (*ancora una volta*).
- **l. 11 «哀れなピエリデスたち»** for *le Piche misere*: *Piche* literally means "magpies" (referring to the Pierides transformed into magpies). Naming them Pierides clarifies the myth (and matches `01.md` §2), though it drops the visual image of the birds. Minor.
- **l. 115 «明け方の薄闇»** for *l'ora mattutina*: one of two accepted readings of *ora* ("hour" vs *ôra* = "breeze", as in Okey's "breath of morn"). Rendering *ora* specifically as "morning gloom/darkness" (`薄闇`) is slightly interpretive. Minor.
- **ll. 17–18, 22–23, 97–98, 134–136 (minor phrasing/repetition)**: ll. 17–18 repeat `死の大気の外へ出るとすぐに、 / …その大気から。`; ll. 22–23 repeat `注意を向けた、 / …目を向け、`; ll. 97–98 repeat `覆われたままで`; ll. 134–136 translate *scelse* ("chose/plucked") and *avelse* ("tore up") similarly as `抜き取った` / `引き抜いた`. Also l. 131 expands *sue acque* ("its waters") slightly to `沖の海`.
- **Closing-quote punctuation**: mixes `。」` (l. 48) and `」。` (ll. 84, 108, 114). Minor.

#### Variant readings (no problem; recorded for reference)

- l. 15 `大気`: follows base text *del mezzo*. Oelsner reads *dell' aer*.
- l. 43 `何がおまえたちの灯火となったのか`: follows base text *che vi fu lucerna*. Oelsner reads *chi*.

#### Good points

- Consistent use of `イグサ` for *giunco* (ll. 95, 102) and throughout `01.md` (§§10, 12), with *schietto* accurately rendered as `節のない`.
- ll. 134–135 preserve *qual … cotal* faithfully (`選んで抜き取った…植物と同じものが、再び生まれた`).
- l. 60 (`残された時は、ごくわずかになっていました`) and ll. 122–123 (*ad orezza* as `涼しい日陰で`) read cleanly and accurately.

### Commentary (`01.md`)

#### Line ranges and gaps

- All 12 section line ranges (`1～6` through `130～136`) are contiguous, and every quote block falls inside its section's stated range.
- **§5 `28～39行`**: l. 30 (*il Carro*, the Wain already below the horizon) and ll. 34–36 (Cato's long beard and double-braided hair) are not discussed. Minor.
- **§10 `94～108行`**: ll. 106–108 (Cato's instruction not to return this way and to follow the rising sun to an easier ascent) are not discussed. Minor.

#### Content

- **Venus in Pisces (ll. 19–21)**: Oelsner notes that Venus was not actually in Pisces in the spring of 1300 and that Dante likely follows a tradition on the planets at the Creation. Not mentioned in §3.
- **Cato's salvation and role (ll. 31 ff.)**: §5 notes the paradox of a pagan suicide guarding Purgatory, but omits Oelsner's specific textual sources (*Aen.* viii. 670, Lucan *Pharsalia* ii. 373–391, *Conv.* iv. 5, 6, 27, 28, *De Mon.* ii. 5) and the comparison with Ripheus (*Par.* xx).
- **Marcia (ll. 78–80)**: §9 omits *Conv.* iv. 28, where Marcia's return to Cato allegorizes the noble soul's return to God.
- **Minor wording drift**: §3 prose calls *l'aura morta* `「死んだ大気」`, whereas `01.txt` l. 17 has `死の大気`.
- Strong point: §12 properly covers both the Ulysses echo (ll. 130–132, *Inf.* xxvi) and the Golden Bough parallel (ll. 133–136, *Aen.* vi).

#### Consistent with the references

- The Pierides and Calliope (Ovid, *Metam.* v)
- The four stars as the cardinal virtues, and "first people" as Adam and Eve
- Cato of Utica (d. 46 BCE) and liberty as the link with Dante's journey
- The "last evening" as bodily and spiritual death
- Acheron as the "evil river"
- Ulysses (*Inf.* xxvi) and the shore from which no one sailed back

#### Priority

1. Fix the missing `」` / `「` around l. 42 in `01.txt` (ll. 40–48).
2. Revise l. 9 `いまひとたび` for *alquanto* ("somewhat").
3. Optional: add Oelsner's source notes on Cato (*Aen.* viii. 670, *Conv.* iv. 28), Marcia, and Venus in Pisces; briefly cover l. 30 and ll. 106–108.

---

### Status (2026-12-25)

- **Applied (`01.md`)**:
  - §3: harmonized `死んだ大気` to `死の大気` to match `01.txt` l. 17; noted that Venus was not actually in Pisces in spring 1300 and that Dante likely follows a tradition on planetary positions at the Creation (cf. *Inf.* i. 37–40).
  - §5: added brief notes on the Wain disappearing below the horizon (l. 30) and Cato's beard/hair (ll. 34–36), plus textual sources (*Aen.* viii. 670, Lucan *Pharsalia* ii. 373–391, *Conv.* iv. 5, 6, 27, 28, *De Mon.* ii. 5) and comparison with Ripheus (*Par.* xx).
  - §9: noted Marcia's return to Cato as an allegory of the noble soul's return to God in *Conv.* iv. 28.
  - §10: added brief coverage of ll. 106–108 (Cato's instruction to follow the rising sun to an easier ascent).
- **Unchanged / deferred (`01.txt` untouched per rule)**: `01.txt` ll. 40–48 missing closing/opening quotation marks around l. 42, l. 9 `いまひとたび` for *alquanto*, l. 11/l. 115 minor choices, repetitions, and closing-quote punctuation.

## Canto 2

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/003-canto-02.md`)

Targets:
- [02.txt](02.txt)
- [02.md](02.md)

### Translation (`02.txt`)

#### Issues

- No major errors found. Direct-speech quotation marks are unbroken and consistent (`。」` throughout).
- Minor note on `02.txt` l. 112 (`「愛が私の心のうちで語りかける」`) vs `02.md` §8 prose heading (`「愛が私の心のうちで語る」`): tiny wording mismatch.

#### Variant readings (no problem; recorded for reference)

- l. 13 `明け方に不意をつかれた`: follows base text *sorpreso dal mattino*. Oelsner reads *sul presso del mattino* ("on the approach of morn").
- l. 44 `ただ言葉で描くだけでも、人を至福に満たすほどだった`: follows base text *faria beato pur descripto*. Oelsner reads *parea beato per iscritto*.
- l. 108 `苦しみ`: follows base text *doglie*. Oelsner reads *voglie* ("desires").
- l. 131 `走り去るのを見た`: follows base text *fuggir*. Oelsner reads *gire in*.

#### Good points

- l. 6 (`夜が昼より長くなると、その手から落ちる天秤を`) makes *soverchia* crystal clear, matching Oelsner's note on the autumn equinox.
- l. 36 (`死すべきものの毛のようには生え変わらないのだ`) accurately captures *si mutan* as moulting.
- ll. 52–54 (*selvaggia ... del loco*) and ll. 55–57 (*saette conte* as `狙い確かな光の矢`) read very naturally in Japanese.
- l. 46 keeps the Psalm opening cleanly (`「イスラエルがエジプトを出たとき」`), matching `02.md` §3.

### Commentary (`02.md`)

#### Line ranges and gaps

- All 10 section line ranges (`1～12` through `124～133`) are contiguous, and every quote block falls inside its section's stated range.
- **§4 `52～66行`**: ll. 55–57 (the sun driving Capricorn from mid-heaven) are not discussed. Oelsner explains that Capricorn stands on the meridian when Aries rises.
- **§1 `1～12行`**: the Scales falling from Night's hand (l. 6) are named only in passing without explaining the equinox geometry.

#### Content

- **The Exodus psalm (ll. 46–48)**: §3 rightly gives the Vulgate/modern numbering (113 / 114) and the spiritual sense, but omits Dante's own exposition of the psalm in *Ep. ad Can Grande* § 7 and *Conv.* ii. 1.
- **Minor boilerplate note**: the intro says `以下、引用の日本語訳は、文脈に即した拙訳です。`, though the quoted lines match `02.txt`. Harmless.

#### Consistent with the references

- Sunset at Jerusalem, midnight on the Ganges, sunrise in Purgatory
- Casella as a musician and friend of Dante
- The three months as the period since the Jubilee of 1300
- The mouth of the Tiber as the port of Rome and seat of the Church
- *Amor che nella mente mi ragiona* and the *Convivio* (Book iii)

#### Priority

1. Add Dante's own citation of *In exitu Israel de Aegypto* (*Ep. ad Can Grande* § 7; *Conv.* ii. 1) in §3.
2. Optional: briefly explain the Scales (l. 6) and Capricorn at mid-heaven (ll. 55–57).
3. Minor: align `語る` / `語りかける` between `02.md` §8 and `02.txt` l. 112.

---

### Status (2026-12-25)

- **Applied (`02.md`)**:
  - §1: explained the equinox geometry of the Scales falling from Night's hand (l. 6) alongside sunset at Jerusalem, midnight on the Ganges, and sunrise in Purgatory.
  - §3: added Dante's fourfold allegory of Psalm 114 (Vulgate 113) from the *Epistle to Can Grande* §7 (literal, allegorical, moral, anagogical) and cross-reference to *Conv.* ii. 1.
  - §4: explained ll. 55–57 (the rising sun in Aries chasing Capricorn from mid-heaven/meridian).
  - §8: aligned heading `語りかける` with `02.txt` l. 112.
- **Unchanged / deferred (`02.txt` untouched per rule)**: no translation issues flagged in `02.txt`.

## Canto 3

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/004-canto-03.md`)

Targets:
- [03.txt](03.txt)
- [03.md](03.md)

### Translation (`03.txt`)

#### Issues

- **ll. 40–42 «そして、おまえたちがむなしく願い求めるのを見た者たちも、 / その望みを満たされていたはずなのだ、 / 今はその望みが、永遠の悲しみとして与えられている者たちも。»**: awkward passive phrasing (`その望みを満たされていたはず` should be `その望みが満たされていたはず` or `満たしてもらえていたはず`) and redundant `者たちも` ending both l. 40 and l. 42.
- **l. 51 «あの岩壁に比べれば、なだらかで開けた。»**: hangs awkwardly after `階段のようなものだ、` on l. 50 due to preserved Italian post-modification.
- **ll. 133–134 «彼らの呪いによって、それほどまでに失われるわけではない、 / 戻ってこられなくなるほどに、永遠の愛が。»**: keeping the Italian inversion obscures the subject (`永遠の愛が`) until the end of l. 134, making the canto's key theological statement harder to parse on first reading.
- **l. 37 «「そうであるという事実」に満足せよ»** for *al quia*: conveys the meaning clearly, though `03.md` §3 explains the Latin term *quia*, which readers do not see in `03.txt`. Minor.
- **Transliteration / punctuation**: l. 49 has `レーリチとトゥルビーア` vs `03.md` §5 `レリチからラ・テュルビー`; closing-quote punctuation mixes `」。` (l. 105) and `。」` (l. 145). Minor.

#### Variant readings (no problem; recorded for reference)

- l. 28 `何も影ができなくても`: follows base text *s'aombra*. Oelsner reads *s'adombra*.
- l. 50 `最も険しく崩れた斜面`: follows base text *la più rotta ruina*. Oelsner reads *la più romita via*.
- l. 56 `心のうちで考え`: follows base text *essaminava*. Oelsner reads *esaminando*.
- l. 64 `そこで彼は目を上げ`: follows base text *Guardò allora*. Oelsner reads *Guardò a loro*.
- l. 126 `神のこの一面を、よく読み取っていたなら`: *faccia* bridges both "face/aspect" and "page" smoothly.

#### Good points

- l. 101 (`「向きを変えて、では、私たちの先をお進みなさい」と言い、`) handles the split speech smoothly.
- All multi-tercet speeches (Virgil ll. 22–45, 73–78, 94–99; Manfred ll. 112–145) maintain unbroken quotation marks.
- l. 3 (`神の正義が私たちを駆り立てる山`), l. 27 (Brindisi to Naples), and l. 132 (`灯火を消して`) are crisp and accurate.

### Commentary (`03.md`)

#### Line ranges and gaps

- All 12 section line ranges (`1～15` through `142～145`) are contiguous, and every quote block falls inside its section's stated range (note §6 cleanly covers ll. 79–93).

#### Content

- **§2 grammar slip**: `遺骸をナポリへ移された` uses `を` with passive `移された`; should be `遺骸がナポリへ移された`.
- **§2 time synchronism (l. 25)**: does not explain *Vespero* (Oelsner: 3–6 P.M. in Italy, corresponding to 6 P.M. at Jerusalem and 6 A.M. in Purgatory). Minor.
- **§5 Lerici and La Turbie (l. 49)**: does not identify them as the eastern and western ends of Liguria (and spells them differently from `03.txt` l. 49). Minor.
- **§8 Manfred's background (l. 112)**: omits that Manfred usurped the crown from his nephew Conradin (1258) and why he was excommunicated (Oelsner note on ll. 103–145). Minor.
- Note: §10 *does* discuss *faccia* (`神の慈悲という「この面」を正しく読み取っていれば`), and rightly distinguishes legend from verified history regarding the disinterment.

#### Consistent with the references

- Virgil's body moved from Brindisi to Naples
- *quia* as knowledge *that* versus cause (*why*)
- The Incarnation as the answer to the limits of human reason
- Manfred, Benevento (1266), Clement IV, the bishop of Cosenza, and the Verde as the Garigliano
- Constance (daughter) as wife of Peter III of Aragon, distinguished from Empress Constance (grandmother)

#### Priority

1. Fix the awkward passive in `03.txt` ll. 40–42 and the particle slip (`を` → `が`) in `03.md` §2.
2. Smooth out the word order of `03.txt` ll. 50–51 and ll. 133–134.
3. Align Lerici / La Turbie transliteration and closing-quote punctuation; optionally note Liguria, *Vespero* timing, and Conradin.

---

### Status (2026-12-25)

- **Applied (`03.md`)**:
  - §2: fixed particle error `遺骸をナポリへ移された` → `遺骸がナポリへ移された`; added brief *Vespero* time-synchronism note (l. 25: 3–6 P.M. in Italy, 6 P.M. at Jerusalem, 6 A.M. in Purgatory).
  - §5: identified Lerici and La Turbie as the eastern and western extremities of Liguria (l. 49) and aligned transliteration (`レーリチ`, `トゥルビーア`) with `03.txt` l. 49.
  - §8: noted Manfred's 1258 usurpation of Sicily from his nephew Conradin and papal excommunication as a Ghibelline rival.
- **Unchanged / deferred (`03.txt` untouched per rule)**: `03.txt` ll. 40–42 passive phrasing, ll. 50–51 and ll. 133–134 word order, l. 37 *quia* visibility, and closing-quote punctuation.

## Canto 4

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/005-canto-04.md`)

Targets:
- [04.txt](04.txt)
- [04.md](04.md)

### Translation (`04.txt`)

#### Issues

- **l. 37 «一歩たりとも無駄にしてはならない。»** for *Nessun tuo passo caggia;*: *caggia* literally means "fall/descend", forming a direct spatial contrast with *pur su* ("ever upward") in l. 38 (Okey: "Let no step of thine descend"). `無駄にしてはならない` ("be wasted") loses the vertical direction.
- **Closing-quote punctuation**: almost every speech omits the terminal `。` (ll. 39, 45, 46, 75, 87, 96, 139) and l. 126 omits `？` (`出たのかい」`), while l. 135 includes `。` (`のだから。」`). Minor inconsistency.
- **Minor wording drift vs `04.md` §4**: `04.txt` l. 65 has `大熊と小熊` and l. 72 has `パエトンが戦車を御し損ね、災いを招いた道`, whereas `04.md` §4 quotes them as `「二頭の熊」` and `「パエトンがうまく車を走らせられなかった道」`.

#### Variant readings (no problem; recorded for reference)

- l. 12 `後者は対象にいわば縛られ、前者はその束縛を免れている`: a legitimate scholarly reading of *questa … quella* (and clearly explained in `04.md` §1). Okey/Oelsner reverse the referents ("the former … bound, the latter free").
- l. 26 `ビスマントヴァにもカクーメにも`: follows base text *in Bismantova e 'n Cacume*, treating Cacume as a mountain. Oelsner reads *Bismantova in cacume* ("to its summit").
- l. 129 `神の天使が`: follows base text *angel*. Oelsner reads *uccel* ("winged angel").
- l. 138 `そして、あちらの岸では`: follows base text *e a la riva*. Oelsner reads *e dalla riva* ("from Ganges' banks").

#### Good points

- l. 46 (`まず、あそこまで登っておいで`) correctly translates *infin quivi* as "there" (pointing up to the ledge), avoiding the "here" slip.
- ll. 15, 52–54, and 81 convey the astronomy and imagery accurately and smoothly.
- Quotation marks around all speeches are properly paired.

### Commentary (`04.md`)

#### Line ranges and gaps

- All 10 section line ranges (`1～18` through `136～139`) are contiguous, and every quote block falls inside its section's stated range (note §1 cleanly includes ll. 13–16, the fifty degrees of the sun).
- **§4 `55～84行`**: ll. 76–84 (Dante's restatement: the Equator lies between the sun and winter, seen to the north from Purgatory and to the south by the Hebrews) are not directly explained. Minor.

#### Content

- **§2 places (ll. 25–26)**: lists Sanleo, Noli, Bismantova, and Cacume without identifying where they lie (Oelsner: Sanleo in Urbino, Noli on the Ligurian coast, Bismantova in Emilia south of Reggio). Minor.
- **§4 `specchio` (l. 62)**: does not explain why the sun is called a "mirror" (Oelsner: reflecting divine light downward, or alternately lighting both hemispheres). Minor.
- **§10 time synchronism (ll. 137–139)**: notes noon in Purgatory and Morocco as the western edge, without specifying sunrise on the Ganges / sunset in Morocco (Spain) / midnight in Jerusalem. Minor.
- Align the quoted phrases in §4 (`「二頭の熊」`, `「パエトンが…」`) with `04.txt` ll. 65 and 72.

#### Consistent with the references

- Unity of the soul against the plurality of souls
- Fifty degrees as roughly three hours and twenty minutes after sunrise
- Jerusalem (Zion) and Purgatory as antipodes sharing one horizon
- The mountain slope growing easier toward the top
- Belacqua as a Florentine instrument maker, already assured of salvation
- Noon in Purgatory and night covering Morocco

#### Priority

1. Restore the downward sense of *caggia* in `04.txt` l. 37.
2. Normalize terminal punctuation inside closing quotes in `04.txt` (especially l. 126 `？`).
3. Optional: align §4's quoted phrases with `04.txt`, add brief notes on *specchio* (l. 62), ll. 76–84, and the locations in §2.

---

### Status (2026-12-25)

- **Applied (`04.md`)**:
  - §2: added geographic identifications for Sanleo (Urbino), Noli (Liguria), Bismantova (Emilia south of Reggio), and Cacume (Lazio peak, noting the *in cacume* variant).
  - §4: aligned quoted phrases (`大熊と小熊`, `パエトンが戦車を御し損ね、災いを招いた道`) with `04.txt` ll. 65 and 72; glossed `specchio` (「鏡」, l. 62) as reflecting divine light downward (or alternately lighting both hemispheres); briefly covered ll. 76–84 (Dante's restatement on the Equator).
  - §10: added full time-synchronism note (noon in Purgatory, sunrise on the Ganges, sunset in Morocco/Spain, midnight in Jerusalem).
- **Unchanged / deferred (`04.txt` untouched per rule)**: `04.txt` l. 37 downward sense of *caggia* and closing-quote punctuation.

## Canto 5

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/006-canto-05.md`)

Targets:
- [05.txt](05.txt)
- [05.md](05.md)

### Translation (`05.txt`)

#### Issues

- **l. 25 «私が道を譲っていないことに彼らが気づくと、»** for *ch'i' non dava loco / per lo mio corpo al trapassar d'i raggi*: misreads *dar loco* as "yielding the road to passers-by" before seeing *al trapassar d'i raggi* in l. 26, and then patches the sentence with `つまり私の身体が、光線を通さないことに気づくと、`. It should be rendered as a single clause: his body did not give way / allow passage to the sun's rays.
- **ll. 105–108 nested quotation marks**: inside Buonconte's speech (`「` on l. 94 to `」` on l. 129), the demon's direct speech uses outer `「...」` (l. 105 `「おい、天の者よ…` to l. 108 `…処置してやる！」`) instead of inner `『...』`. This collides with Buonconte's outer brackets and makes ll. 109–129 look unquoted (the same bracket collision appears in `05.md` §8's quote block).
- **l. 122 «本流の川»** for *lo fiume real*: clear in meaning (the Arno), though it drops the "royal river" (*fiume real*) epithet. Minor.

#### Variant readings (no problem; recorded for reference)

- l. 42 `駆けて来る`: follows base text *scorre*. Oelsner reads *corre*.
- l. 82 `泥`: base text reads *braco*, Oelsner *brago* (same meaning).

#### Good points

- l. 24 preserves the liturgical title `「ミゼレーレ」`, matching `05.md` §3.
- l. 97 (`その川の名が意味を失う場所に、`) renders *diventa vano* cleanly and naturally.
- ll. 126–127 (`胸の上の十字をほどいた、 / 苦痛に打ち負かされた時、私が自分の腕で作った十字を`) and l. 136 are accurate and evocative.

### Commentary (`05.md`)

#### Line ranges and gaps

- All 10 section line ranges (`1～9` through `130～136`) are contiguous, and every quote block falls inside its section's stated range.
- **§3 `22～45行`**: ll. 37–40 (*vapori accesi*, "flaming vapors" — medieval meteorology explaining shooting stars and summer lightning) are not discussed. Minor.

#### Content

- **§6 factual date error**: gives Jacopo del Cassero's assassination year as **`1297年`**. Oelsner (note on ll. 63–84) and the standard scholarly consensus give **1298** (en route from Bologna to take office as podestà of Milan).
- **§6 l. 69**: does not explain `ロマーニャとカルロの領地との間にある、あの地方` (the March of Ancona, between Romagna and Charles II of Anjou's Kingdom of Naples).
- **§6 `the Antenori` (l. 75)**: rightly identifies Antenor as the legendary Trojan founder of Padua, though misses the Dantean resonance of Antenor as a traitor (cf. *Antenora*, *Inf.* xxxii. 88), which adds bitter irony to Jacopo being killed in the "bosom of the Antenori".
- **§8 nested quote brackets**: fix `「...」` → `『...』` inside ll. 105–108 to match `05.txt`.
- **§9 geography (ll. 96, 116)**: *l'Ermo* (Camaldoli Hermitage) and *Pratomagno* are not glossed geographically. Minor.

#### Consistent with the references

- The *Miserere* (Ps. 50 Vulgate / 51)
- Jacopo del Cassero of Fano, podestà of Bologna, killed near Oriaco by order of Azzo VIII of Este
- Buonconte at Campaldino (1289), with Dante on the opposing side
- Contrast between Buonconte and his father Guido da Montefeltro (*Inf.* xxvii)
- Careful, non-dogmatic treatment of Pia's uncertain identity (consistent with Oelsner's note on the 1886 refutation)

#### Priority

1. Fix the *dar loco* mistranslation in `05.txt` ll. 25–26.
2. Replace nested `「...」` with `『...』` in `05.txt` ll. 105–108 and `05.md` §8.
3. Correct Jacopo del Cassero's death year from `1297年` to `1298年` in `05.md` §6.
4. Optional: gloss the March of Ancona (l. 69), Antenor's treachery (*Inf.* xxxii), and *vapori accesi* (ll. 37–40).

---

### Status (2026-12-25)

- **Applied (`05.md`)**:
  - §3: briefly explained *vapori accesi* (ll. 37–40, medieval meteorology for shooting stars and August heat lightning).
  - §6: corrected Jacopo del Cassero's assassination year from `1297年` → `1298年` (en route from Bologna to become podestà of Milan); added gloss on the March of Ancona (l. 69, between Romagna and Charles II of Anjou's Kingdom of Naples) and noted Antenor / *Antenori* = Paduans (l. 75), including the bitter irony of Antenor's treachery (*Inf.* xxxii. 88, *Antenora*).
  - §9: glossed *l'Ermo* (Camaldoli Hermitage, l. 96), `プラートマーニョ` (Pratomagno), and `大きな山の背` (main Apennine ridge, l. 116).
- **Unchanged / deferred**: `05.md` §8 quote block brackets left matching the canonical translation pair in `quotes/purgatorio_05.txt` (`05.txt` ll. 25–26 *dar loco* and ll. 105–108 nested quotation marks untouched per rule).

## Canto 6

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/007-canto-06.md`)

Targets:
- [06.txt](06.txt)
- [06.md](06.md)

### Translation (`06.txt`)

#### Issues

- **l. 98 «この女を»** for *costei*: shifts abruptly from `この獣` (l. 94, *esta fiera*) and back to `その鞍` (l. 99, *li suoi arcioni*). While Italian *costei* can pick up either feminine *fiera* (mare) or *Italia*, rendering it as `この女` breaks the sustained equestrian metaphor inside the same sentence. Minor.
- **l. 75 «同じ土地の者»** for *de la tua terra*: neutral, though the context is specifically the city of Mantua (Okey: "of thy city"); l. 80 renders *terra* better as `故郷の名`. Minor.
- **l. 15 «追われて逃げる途中に溺れた»** for *correndo in caccia*: one of two accepted senses (fleeing in pursuit vs chasing; Oelsner reports both accounts for Guccio de' Tarlati). Recorded for reference.
- **l. 140 «あれほど文明を誇ったが»** for *furon sì civili*: slightly free ("were so well-ordered / civilized"). Minor.
- **Consistency / punctuation**: l. 14 `ギン・ディ・タッコ` vs `06.md` §2 `ギーノ・ディ・タッコ`; l. 139 `ラケダイモン` vs `06.md` §12 `スパルタ` (gloss difference); closing-quote punctuation mixes `」。` (ll. 33, 60, 75) and `。」` (l. 48). Minor.

#### Variant readings (no problem; recorded for reference)

- l. 48 `ほほえみ、幸福に満ちた姿で`: follows base text *ridere e felice*. Oelsner reads *ridente*.
- l. 111 `いかに衰えているか`: follows base text *oscura*. Oelsner reads *sicura* (ironic).
- l. 130 `その矢を放つのは遅い`: follows base text *e tardi*. Oelsner reads *ma tardi*.

#### Good points

- l. 96 (`手綱に手をかけて以来`), l. 101 (`前例のない、明白な裁き`), l. 125 (`マルケッルス気取り`), and l. 135 (`「私が引き受けよう！」`) are vivid and accurate.
- All speeches have properly paired quotation marks.

### Commentary (`06.md`)

#### Line ranges and gaps

- All 12 section line ranges (`1～12` through `139～151`) are contiguous, and every quote block falls inside its section's stated range (note §7 cleanly covers ll. 88–96, keeping the churchmen lines ll. 91–96 together).
- **§8 `97～105行` spillover**: the final paragraph discusses `モンテッキ家、カッペッレッティ家など`, which lie in §9 (`106～117行`). Minor boundary mismatch.

#### Content

- **§2 the souls of ll. 13–21**: names Benincasa (omitting *da Laterina* and why Ghino di Tacco killed him) and Marzucco (omitting *Scornigiani* and the son's story), passes over `追われて溺死した者` (Guccio de' Tarlati, l. 15) and `フェデリーゴ・ノヴェッロ` (Conti Guidi, l. 17) without background, and completely omits **Count Orso** (l. 19, the Alberti feud of *Inf.* xxxii).
- **§5 Sordello's *planh* (l. 74)**: mentions his poems rebuking rulers without naming the celebrated lament for **Blacatz**, which Oelsner identifies as a key reason for Sordello's role here and in Canto 7.
- **§8 Albert's assassination and successor (ll. 100–102)**: mentions the 1308 assassination (good; and note `06.md` avoids the `1202` exile typo), but does not name his nephew John or his successor **Henry VII of Luxemburg** (l. 102). Also does not identify Verona (Montecchi/Cappelletti) and Orvieto (Monaldi/Filippeschi) for ll. 106–107.
- **§9 Santafiora (l. 111)**: not explained (a county in the Sienese Maremma held by the Aldobrandeschi, cf. *Purg.* xi). Minor.
- **§3 *Aeneid* vi (ll. 28–30, 40–42)**: cites the book accurately, though does not name Palinurus and the Sibyl. Minor.
- **Transliteration**: align `ギーノ・ディ・タッコ` (`06.md` §2) with `ギン・ディ・タッコ` (`06.txt` l. 14).
- Note: §10 *does* explain Marcellus (l. 125) accurately.

#### Consistent with the references

- *Zara* as a medieval dice game
- Pierre de la Brosse and Mary of Brabant
- *Aeneid* vi and pagan prayer severed from God
- Sordello of Goito near Mantua, writing in Occitan (Provençal)
- Justinian's law as the bridle and the empty saddle as the absent Emperor
- Albert and Rudolf of Habsburg, and Albert's 1308 assassination
- Marcellus (l. 125) as a Roman opponent of Caesar

#### Priority

1. Flesh out §2 with Guccio de' Tarlati, Federico Novello, Count Orso (*Inf.* xxxii), and Benincasa da Laterina / Marzucco Scornigiani.
2. Move the Montecchi/Cappelletti paragraph from §8 into §9, identifying Verona and Orvieto.
3. Align `ギーノ` / `ギン` (l. 14) and closing-quote punctuation; smooth l. 98 `この女を` to keep the equestrian image consistent.
4. Optional: name Sordello's lament for Blacatz (§5), Henry VII (§8), Santafiora (§9), and Palinurus/Sibyl (§3).

### Status (2026-12-25)

- **Applied (`06.md`)**:
  - §2: harmonized `ギーノ（訳の「ギン」＝ギーノ・ディ・タッコ）`; added concise identifications for Benincasa da Laterina, Guccio de' Tarlati, Federico Novello, Marzucco Scornigiani, and Count Orso (Alberti feud, *Inf.* xxxii. 41–60).
  - §3: named Palinurus and the Sibyl (*Aen.* vi. 372) for ll. 28–30, 40–42.
  - §5: added Sordello's *planh* (lament) for Blacatz (c. 1240) and its connection to this canto and Canto 7.
  - §8: named Albert's nephew John (1308 assassination) and successor Henry VII of Luxemburg (l. 102); moved the Montecchi/Cappelletti discussion cleanly out of §8 into §9.
  - §9: placed Montecchi & Cappelletti (Verona) and Monaldi & Filippeschi (Orvieto) (ll. 106–108) cleanly inside §9 (`106～117行`), noting non-exclusive faction scope (Monaldi as Guelf); added brief gloss on Santafiora (l. 111, Aldobrandeschi county in the Sienese Maremma, cf. *Purg.* xi).
  - §12: harmonized `ラケダイモン（スパルタ）` with `06.txt` l. 139.
- **Unchanged / deferred (`06.txt` untouched per rule)**: `06.txt` l. 98 `この女を` equestrian metaphor, l. 75 `同じ土地の者`, l. 14 `ギン・ディ・タッコ`, l. 140, and closing-quote punctuation.

## Canto 7

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/008-canto-07.md`)

Targets:
- [07.txt](07.txt)
- [07.md](07.md)

### Translation (`07.txt`)

#### Issues
- **ll. 4–9 «「神のもとへ昇るにふさわしい … そのとき、私の導き手はこう答えた。」»**: The closing bracket `」` is placed at the end of l. 9 instead of l. 8 (`…天国を失った。」`), enclosing the narrator tag `Così rispuose allora il duca mio.` inside Virgil's speech.
- **l. 96 «そのため、ほかの者による立て直しも遅れている。»**: For *sì che tardi per altri si ricrea*, `遅れている` ("is delayed / running late") softens *tardi* ("too late"; Okey: "too late through another is she succoured"), slightly muting the reproach that Rudolf missed the moment to save Italy.
- **ll. 115–117 «もし彼のあとに王として残っていたなら、 / その後ろに座る、あの若者が、 / 徳は確かに、一つの器から次の器へと移っただろう。»**: Awkward Japanese subject shift across lines: `あの若者が、` is left hanging when l. 117 changes topic to `徳は確かに`. Smooth as `もしその後ろに座るあの若者が、彼のあとに王として残っていたなら、徳は確かに…`.
- **l. 12 «「あの方だ……いや、違う……」»**: *Ella è . . . non è* uses the feminine pronoun referring to *cosa* ("a thing"). `あの方だ` narrows it to a person prematurely, though context makes it clear. Minor.
- **l. 57 «その闇が、できないということによって、意志を縛る。»**: Accurate for *quella col nonpoder la voglia intriga*, though `できないということによって` is slightly clunky/literal. Minor.
- **l. 61 «いぶかしむように»**: For *quasi ammirando* (Okey: "as tho' marvelling"), `いぶかしむ` leans toward puzzlement/suspicion rather than wonder or amazement. Minor.
- **l. 76 «そのくぼみの内に植わる草や花々には、»**: *posti* ("placed / set") is rendered `植わる` ("growing/planted"). Minor.
- **l. 97 «その表情で彼を慰めている»**: For *ne la vista lui conforta*, treats *vista* as Ottokar's expression/mien rather than Okey's "looks to be comforting him". A legitimate interpretive choice.
- **l. 102 «その息子は髭の生えた大人なのに、色欲と怠惰に養われている。»**: For *cui lussuria e ozio pasce* (Okey: "whom lust and sloth consume"), `養われている` ("is nourished by") reads *pasce* in a mild sustaining sense rather than "feeds upon / consumes". Defensible, but slightly flat.

#### Variant readings (no problem; recorded for reference)
- **l. 74 «藍も、明るく澄んだ輝きを放つ木も、»**: Base text has a comma (`indaco, legno lucido e sereno`: two items). Oelsner reads `indico legno` ("Indian wood").
- **l. 83 «そこから»**: Base text `quindi`. Oelsner reads `quivi` ("there").

#### Good points
- **l. 114 «あらゆる徳を帯として、その身にまとっていた。»**: Correctly translates *d'ogne valor portò cinta la corda* (unlike the English translation error where the cord itself is girded with worth).
- **l. 82 «サルヴェ・レジーナ»**: Keeps the Latin title transliterated, matching `07.md` §4.
- **l. 105 «百合の花の誉れを損なった。»** and **ll. 127–129**: Clean handling of the *disfiorando il giglio* wordplay and the Constance / Beatrice / Margaret comparison.
- Consistent quotation punctuation (`。」`, period inside `」`) throughout the canto.

### Commentary (`07.md`)

#### Line ranges and gaps
- All sections (1–136) are contiguous, and all quote blocks fall within their section headings and match `07.txt` verbatim.
- **ll. 79–81 (the thousand scents)**: Properly included in §4 (`64～90行`) and discussed alongside the *Salve Regina*.

#### Content
- **l. 96 (*per altri*, "through others")**: Does not mention who might be meant; Oelsner (on vi. 97 ff.) points to Emperor Henry VII of Luxemburg.
- **ll. 119–120 (James and Frederick vs. *Purg.* iii. 116)**: Omits the well-known apparent contradiction with Manfred calling them the "honor of Sicily and of Aragon" in *Purg.* iii. 116, which Oelsner discusses at length.
- **l. 74 (*indaco, legno*)**: Does not mention the uncertain identity of the wood or the Oelsner variant *indico legno*. Minor.
- **ll. 129, 133–136**: Constance is identified as Peter III's wife, though not explicitly as Manfred's daughter (linking to the Sicilian Vespers). In §10, William's son John I is unnamed and the seventeen-month imprisonment in an iron cage is omitted. Minor.
- **Modern numbering (no error)**: Uses modern historical numbering for Wenceslas II (`ヴァーツラフ2世`, vs. Oelsner's older "Wenceslas IV") and Frederick III of Sicily (`フェデリーコ3世`, vs. Oelsner's "Frederick II").
- **Cross-canto terminology**: Calls the cardinal virtues `四元徳` here vs. `四枢要徳` in `08.md` §6. Minor.

#### Consistent with the references
- Sordello's humble embrace and shift from civic kinship to classical cultural solidarity
- Limbo, the "high Sun" as God, the three theological and four cardinal virtues
- The night-law symbolism linking the sun to divine grace
- The valley's flowers, blended fragrance, and *Salve Regina*
- All rulers: Rudolf, Ottokar and Wenceslas, Philip III and Henry of Navarre, Peter III and Alfonso, James and Frederick, Charles I and II, Constance / Beatrice / Margaret, Henry III and Edward I, William of Montferrat

#### Priority
1. Fix the misplaced closing bracket `」` at `07.txt` l. 9 (move to end of l. 8).
2. Add discussion of the *Purg.* iii. 116 discrepancy (ll. 119–120) and Henry VII (*per altri*, l. 96) in `07.md`.
3. Smooth `07.txt` ll. 115–117 and sharpen *tardi* at l. 96.

---

### Status (2026-12-25)

Applied commentary fixes to `07.md`:
- **§2 (`22～39行`)**: Bridged cardinal-virtue terminology as `四元徳（四枢要徳）` to align with `08.md` §6.
- **§4 (`64～90行`)**: Noted the interpretive ambiguity of the wood at l. 74 and the Oelsner variant *indico legno*.
- **§5 (`91～96行`)**: Added explanation of *per altri* (l. 96) as pointing to Emperor Henry VII of Luxemburg arriving too late to restore Italy.
- **§8 (`112～123行`)**: Added discussion of the apparent discrepancy with *Purg.* iii. 116 regarding Peter III's sons (Alfonso III, James II, Frederick III), noting both the Manfred-perspective reading and the political/historical nuance alongside *Par.* xix. 130 and xx. 63.
- **§9 (`124～129行`)**: Identified Constance as Manfred's daughter, linking Peter III's claim to Sicily and the Sicilian Vespers.
- **§10 (`130～136行`)**: Added William VII's seventeen-month imprisonment in an iron cage (d. 1292) and named his son John I.

**Remaining (`07.txt`, untouched per scope)**: misplaced closing bracket `」` at l. 9 (should close at l. 8), *tardi* nuance at l. 96, and awkward subject shift at ll. 115–117.

## Canto 8

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/009-canto-08.md`)

Targets:
- [08.txt](08.txt)
- [08.md](08.md)

### Translation (`08.txt`)

#### Issues
- **l. 108 «歩調をそろえるように飛んで、上の持ち場へ戻った。»**: For *suso a le poste rivolando iguali*, `歩調をそろえる` ("keeping step") introduces a walking/footstep image into flight; `翼をそろえて` or `同じ速さで飛んで` fits the celestial hawks better. Minor.
- **l. 3 «親しい友らに別れを告げた、その日の夕べのように。»**: Adds `のように` ("as on the evening of..."), turning *lo dì c'han detto ai dolci amici addio* ("on the day they have said farewell...") into a simile. Minor.
- **l. 13 «「光の尽きる前に」という聖歌が»**: Translates the Latin incipit *Te lucis ante*, while `08.md` §2 quotes the Latin (`Te lucis ante` / *Te lucis ante terminum*). Minor.
- **l. 58 «「いや」と私は答えた。»**: Renders *«Oh!»* as a denial (`いや`), whereas l. 121 renders the identical *«Oh!»* as `「ああ」`. Minor.
- **l. 83 «あの正しい憤りの印が刻まれていた»**: Translates *dritto zelo* as `正しい憤り` ("righteous indignation"), while `08.md` §5 paraphrases it as `「正しい熱情」` ("righteous zeal"). Minor mismatch with the commentary.
- **l. 114 «頂上の花咲く地へ至るまでに»**: Smoothly interprets *sommo smalto* (lit. "highest enamel") as the flowery summit of the Earthly Paradise, consistent with `08.md` §8 (Oelsner also notes the Empyrean as an alternative reading). Minor.

#### Variant readings (no problem; recorded for reference)
- **l. 80 «ミラノの人々を戦場へ導く蝮の紋章は、»**: Base text `che Melanesi accampa`, reading the Milanese as object ("leads the Milanese into the field"). Okey takes them as subject ("that the Milanese blazons on his shield"). Both readings are accepted.
- **l. 117 «教えてほしい。»**: Base text `dillo`. Oelsner reads `dilla`.

#### Good points
- Faithful, evocative opening twilight passage (ll. 1–6) and crisp angel/serpent imagery (ll. 25–39, 97–108).
- **l. 54 «おまえが地獄の罪人たちの中にいないと知ったときに！»**: Clearly glosses *tra ' rei*.
- **ll. 121–139**: Natural, dignified rendering of Dante's praise of the Malaspina family and Conrad's prophecy.
- Consistent quotation punctuation (`。」`, period inside `」`) throughout the canto.

### Commentary (`08.md`)

#### Line ranges and gaps
- All sections (1–139) are contiguous, and all quote blocks fall within their section headings and match `08.txt` verbatim.
- **§1 (`1～6行`) / §2 (`7～18行`)**: Cleanly groups the bell and new pilgrim with the opening sunset (unlike `en/08.md`).
- **§8 (`109～120行`)** and **§9 (`121～132行`)**: Properly discuss the lamp and wax (*sommo smalto*, ll. 112–114) and the "guilty head" (*capo reo*, l. 131), both missing in `en/08.md`.

#### Content
- **§5 (Beatrice d'Este and the two Visconti families)**: States `同じヴィスコンティ姓でも、ここでは別系統の家が対比されています。` Oelsner notes that the Pisan and Milanese Visconti "appear to have been in no way connected with each other" (Guelph vs. Ghibelline). Describing them as "different branches" slightly implies a shared lineage that scholars treat as unconnected. Minor.
- **§5 (`正しい熱情` vs. `08.txt` l. 83 `正しい憤り`)**: Align phrasing for *dritto zelo*.
- **§6 (astronomical setting of the stars)**: Explains the cardinal-to-theological virtue symbolism well, but omits the astronomical explanation for why the four stars disappeared (the steep mountain blocks the western half of the heavens and the stars have sunk low on the other side, Oelsner p. 102). Minor.
- **§8 (*sommo smalto*)**: Gives only the Earthly Paradise reading; does not note the alternative reading (the Empyrean) reported by Oelsner. Minor.
- **§9 (*capo reo*, l. 131)**: Appropriately notes debate around Boniface VIII; could optionally cross-reference *Purg.* xvi. 94–112 as Oelsner does. Minor.
- **§5 (remarriage date)**: Commendably notes (unlike `en/` and `eo/`) that Beatrice's remarriage actually occurred later in 1300 after the spring journey.

#### Consistent with the references
- *Te lucis ante terminum* sung at Compline
- Green as hope; pointless swords as mercy/protection rather than lethal punishment
- Nino Visconti, judge of Gallura, Giovanna, Beatrice of Este, viper and cock emblems
- The three stars as the three theological virtues replacing the four cardinal virtues
- Conrad Malaspina the younger (d. 1294), Valdimagra/Lunigiana, and Dante's 1306 stay and peace negotiation

#### Priority
1. Fix the minor terminology/nuance mismatches: `歩調をそろえる` (`08.txt` l. 108), `正しい憤り` vs. `正しい熱情` (`08.txt` l. 83 / `08.md` §5), and the "different branches" claim for the two Visconti families (`08.md` §5).
2. Optionally note the Empyrean reading of *sommo smalto* (`08.md` §8) and the astronomical reason the four stars are hidden (`08.md` §6).

---

### Status (2026-12-25)

Applied commentary fixes to `08.md`:
- **§5 (`67～84行`)**: Clarified that the Pisan Visconti of Gallura (Guelf) and the Milanese Visconti (Ghibelline) were unrelated, distinct families rather than different branches.
- **§5 (`67～84行`)**: Harmonized *dritto zelo* wording from `正しい熱情` to `正しい憤り` to match `08.txt` l. 83.
- **§6 (`85～93行`)**: Added the astronomical explanation for why the four stars are hidden behind the steep mountain wall (south pole ~32° above the horizon), and bridged `四枢要徳（四元徳）` with `07.md` §2.
- **§8 (`109～120行`)**: Noted the alternative Empyrean reading for *sommo smalto* (l. 114).
- **§9 (`121～132行`)**: Added cross-reference to *Purg.* xvi. 94–112 alongside Boniface VIII for *capo reo* (l. 131).

**Remaining (`08.txt`, untouched per scope)**: minor nuances at l. 3 (`のように`), l. 13 (`Te lucis ante` translated), l. 58 (`いや` for *Oh!*), and l. 108 (`歩調をそろえる` for flight).

## Canto 9

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/010-canto-09.md`)

Targets:
- [09.txt](09.txt)
- [09.md](09.md)

### Translation (`09.txt`)

#### Issues
- **ll. 121–129 «「この二つの鍵のどちらか一つでも役目を果たさず、 / 鍵穴の中で正しく回らない時はいつでも、 / 天使は私たちに言った。この入り口は開かない。 … ただし、人々が私の足もとにひれ伏すならば」、と。»**: **Broken quotation nesting.** The narrator tag `天使は私たちに言った。` (`diss' elli a noi,`) sits unquoted *inside* the open `「...」` speech! Close `」` before `天使は` and reopen `「` before `この入り口は開かない。`.
- **ll. 55–57 «一人の女が来て、言った。「私はルチアです。 / 眠っているこの人を、私に抱き取らせてください。 / そうして、その道のりを楽にしてあげましょう」。»**: **Nested `「...」` inside Virgil's open `「...」` speech** (which runs from l. 47 to l. 63). Should use double corner brackets `『…』`, consistent with l. 90 (`『あそこへ行きなさい。そこに門があります』と」。`) in the same canto.
- **l. 1 «老いたティトノスの恋人は、»**: Translating *concubina* as `恋人` ("lover") — the exact same word used for *dolce amico* in l. 3 (`愛しい恋人の腕を離れて`) — flattens the crucial distinction between Tithonus's *wife* (the solar Aurora) and his *concubine/mistress* (the spurious lunar dawn) behind the debate in `09.md` §1. `側室` / `愛妾` / `妾` (or a footnote if softening) preserves the point.
- **l. 18 «その見る幻において、ほとんど神のようになる時刻に、»**: *divina* here means "divining / prophetic" (Okey: "almost prophetic"), though `神のようになる` captures the etymological resonance. Minor.
- **ll. 137–138 «タルペイアの扉も、善良なあの人が取り除かれた時には、 / メテッルスが――そのため、そこは後に空しく痩せ細った。»**: Awkwardly splits *il buono / Metello* into `善良なあの人` followed by `メテッルスが――`, preserving Italian syntax at the cost of Japanese fluency. Minor.
- **l. 140 «すると「神よ、私たちはあなたを讃えます」が、»**: Translates *Te Deum laudamus*, while `09.md` §11 refers to `「テ・デウム」` and quotes the Latin. Minor.
- **Cross-canto quotation punctuation**: Places `。` **outside** `」` (`」。`) everywhere in this canto (ll. 27, 57, 63, 87, 90, 93, 108, 129, 132), reversing the convention of Cantos 7, 8, and 11 (`。」`).

#### Variant readings (no problem; recorded for reference)
- **l. 52 «先立つ»**: Base text `procede`. Oelsner reads `precede` (same sense).
- **l. 58 «高貴な魂たち»**: Base text `l'altre genti forme`. Oelsner reads `gentil forme` (same sense).

#### Good points
- **l. 90 «『あそこへ行きなさい。そこに門があります』と」。»**: Properly uses `『…』` for embedded speech inside a quote.
- **l. 97 «暗い紫黒色»**: Accurate rendering of *perso* (consistent with Dante's definition in *Conv.* iv. 20).
- **l. 139 «私はその最初の響きに、注意を向けた。»**: Carefully avoids suggesting Dante looked back at the gate (reinforced by `09.md` §11).
- Clear, dignified treatment of the three steps, seven P's, and gold and silver keys.

### Commentary (`09.md`)

#### Line ranges and gaps
- All sections (1–145) are contiguous, and all quote blocks fall within their section headings and match `09.txt` verbatim.
- **§1 (`1～12行`)** and **§6 (`73～93行`)**: Properly fixed relative to `en/09.md` (which misplaced ll. 10–12 and ll. 85–93).

#### Content
- **ll. 1–3 (*concubina*)**: Mentions the "lunar dawn" interpretation, **but omits the reason** why Aurora is called *concubina* (Oelsner: the solar Aurora is Tithonus's true wife, making the lunar dawn a spurious "mistress").
- **ll. 13–18 (first of three Purgatory dreams)**: Omits noting that this is the first of three pre-dawn prophetic dreams in *Purgatorio* (Cantos 9, 19, 27), each introduced by *Nell' ora* and forecasting what immediately follows (stressed by Oelsner).
- **ll. 13–15 (swallow / Procne and Philomela)**: Well included (unlike `en/09.md` and `eo/09.md`), noting the variant traditions.
- **ll. 19–33 (eagle symbolism)**: Covers Jupiter, Empire, and the sphere of fire, though omits the medieval Bestiary legend of the eagle renewing its youth in the fire and fountain (baptismal regeneration, Oelsner). Minor.
- **ll. 115–116 (ash-colored robe of the angel)**: Not discussed (Oelsner interprets it as the humility of the confessor). Minor.
- **Cross-canto editorial note**: Includes `以下、引用の日本語訳は文脈に即した私訳です。` (present in `09.md`, `11.md`, `12.md`, absent in `07.md`, `08.md`, `10.md`). Minor consistency point.

#### Consistent with the references
- Lunar-dawn vs. alternate-location debate; *di quel d'Adamo*
- Eagle, Ganymede, and the sphere of fire
- Achilles transported to Scyros by Thetis (Statius, *Achilleid*)
- St. Lucia and *Inf.* ii
- Three steps (white marble, cracked dark stone, blood-red porphyry) as contrition, confession, and satisfaction, with interpretive latitude noted
- Seven P's (*peccatum*), gold and silver keys, Peter's preference for mercy
- Metellus and the Tarpeian treasury (Lucan), the *Te Deum* and organ simile

#### Priority
1. Fix the broken quote boundary at `09.txt` ll. 121–123 (`天使は私たちに言った。` inside open `「...」`) and nested `「...」` at ll. 55–57 (change to `『...』`).
2. Explain *concubina* (spurious lunar dawn vs. solar wife) and the three-dream pattern (Cantos 9, 19, 27) in `09.md`; consider distinguishing *concubina* from *dolce amico* in `09.txt` ll. 1–3.
3. Standardize `。」` vs. `」。` convention across cantos.

---

### Status (2026-12-25)

Applied commentary fixes to `09.md`:
- **§1 (`1～12行`)**: Explained the *concubina* crux (l. 1) — solar Aurora as Tithonus's true wife vs. the lunar aurora as a spurious "concubine/mistress" — noting that the quote translation uses `恋人` and distinguishing it from *dolce amico* (l. 3).
- **§2 (`13～18行`)**: Added the structural pattern of the three pre-dawn prophetic dreams in *Purgatorio* (Cantos 9, 19, and 27), each introduced by *Ne l'ora* and foreshadowing immediately following events.
- **§3 (`19～33行`)**: Added the medieval Bestiary legend of the eagle renewing its youth in the sphere of fire and fountain (baptismal regeneration).
- **§9 (`115～129行`)**: Added a note on the ash-colored robe of the angel (ll. 115–116) as symbolizing the humility of the confessor.

**Remaining (`09.txt`, untouched per scope)**: broken quote nesting at ll. 121–123 (`天使は私たちに言った。` inside open `「...」`), nested `「...」` at ll. 55–57 (should be `『...』`), distinguishing *concubina* from *dolce amico* at ll. 1–3, and standardizing `。」` vs. `」。` punctuation.

## Canto 10

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/011-canto-10.md`)

Targets:
- [10.txt](10.txt)
- [10.md](10.md)

### Translation (`10.txt`)

#### Issues
- **l. 30 «垂直にそびえるには、いくらか傾斜の足りない岩壁に。»**: *che dritto di salita aveva manco* is a celebrated crux. `10.txt` follows the modern reading that the wall sloped back slightly ("less than vertical", *manco* = lacking straightness/verticality) rather than Oelsner/Okey's traditional reading ("being upright, lacked means of ascent" from variant `dritta, di salita`). While defensible under modern Italian commentary (e.g., Petrocchi), the Japanese wording is slightly awkward and `10.md` §3 gives no explanation of the crux, which may confuse readers expecting a sheer cliff.
- **ll. 14–16 «私たちが抜け出すよりも先に、欠けた月は、 / 再び横たわろうと、自分の寝床へ帰り着いた、 / 私たちが、あの針の穴のような狭い道を抜け出すよりも。»**: Unnecessary repetition of `私たちが…抜け出すよりも` in both l. 14 and l. 16. Tighten by removing the redundant clause on l. 14 or l. 16. Minor.
- **ll. 80–81 «そして金地の鷲は、 / 彼らの頭上で、風に揺れ動いているようだった。»**: For *l'aguglie ne l'oro*, `金地の鷲` depicts eagles painted/embroidered on a golden banner, fitting `al vento si movieno` smoothly (Oelsner instead envisions metal gold-bronze eagles whose wings seemed to stir). Minor interpretive choice.
- **ll. 40, 44 «「めでたし」», «「ご覧ください、私は神のはしためです」»**: Translates the Latin *Ave!* and *Ecce ancilla Deï*, while `10.md` §4 quotes both in Latin. Minor.
- **Mixed quotation punctuation inside a single dialogue (ll. 84–93)**: Places `。` inside `」` on ll. 84, 86, 93 (`おります。」`, `まで。」`, `のだ。」`) but outside `」` on ll. 88–90 (`？」。`, `だろう」。`, `？」。`). Standardize!

#### Variant readings (no problem; recorded for reference)
- **l. 103 «満足していた»**: Base text `contenti`. Oelsner reads `intenti` ("intent").

#### Good points
- **l. 128 «あなたがたは、いわば未完成の虫にすぎず、»**: Properly preserves *quasi* (`いわば`), unlike `en/10.txt`.
- **l. 131 «持送りとして»**: Precise architectural term for *per mensola*.
- **l. 139 «泣きながら「もう耐えられない」と言っているようだった。»**: Natural, forceful rendering.
- Vivid, well-paced dialogue between Trajan and the widow (ll. 82–93).

### Commentary (`10.md`)

#### Line ranges and gaps
- All sections (1–139) are contiguous, and all quote blocks fall within their section headings and match `10.txt` verbatim.
- **§5 (`46～69行`)** and **§10 (`121～129行`)**: Properly place Michal (ll. 67–69) with David and *antomata* (ll. 127–129) with the worm/butterfly passage (both misaligned in `en/10.md`).

#### Content
- **ll. 13–16 (the waning moon)**: Mentions the setting moon in §2, but does **not** explain the time of day it indicates (roughly three hours after sunrise on the morning of the second day in Purgatory, Oelsner).
- **l. 30 (*dritto di salita aveva manco*)**: Does not explain the textual/interpretive crux behind `10.txt`'s "lacking verticality" translation vs. the traditional "upright, lacking means of ascent" reading.
- **ll. 34–45 (Mary as first example)**: Mentions that Mary is placed first on this terrace, without explicitly noting that the *first* example of the opposing virtue on *every one* of the seven terraces is drawn from Mary's life (Oelsner). Minor.
- **ll. 80–81 (Roman eagles)**: Does not discuss the eagles/standards (banners vs. metal eagles, Oelsner). Minor.
- **Terminology**: Calls *contrappasso* `対位法的刑罰、コントラパッソ` here vs. `対位罰` in `11.md` §3. Minor.

#### Consistent with the references
- Gate disused through *malo amor*, and prohibition on looking back
- Winding cleft rock (*arte* = practical skill) and terrace width (three human lengths)
- Polycletus and God's art surpassing both human art and nature
- Annunciation (*Luke* i), David/Uzzah/Michal (2 *Sam.* vi)
- Trajan legend, Gregory's victory, and cross-reference to *Par.* xx
- *Visibile parlare*, angelic butterfly, and corbel figures

#### Priority
1. Add explanation of the waning-moon time indication (ll. 13–16) and the l. 30 crux in `10.md`.
2. Standardize the mixed `。」` / `」。` punctuation in `10.txt` ll. 84–93 and trim the repeated clause in ll. 14–16.

---

### Status (2026-12-25)

Applied commentary fixes to `10.md`:
- **§2 (`7～27行`)**: Added explanation of the waning-moon setting hour (ll. 13–16), placing the poets' emergence on the first terrace at ~9 a.m. (~3 hours after sunrise on the second morning in Purgatory), noting lunar retardation and both the Temple Classics (~3.5 days after Friday morning full moon) and ~5-day estimates.
- **§3 (`28～33行`)**: Added canonical quote block for ll. 28–30 and explained the classic crux of l. 30 (*che dritto di salita aveva manco*), contrasting the modern reading adopted in `10.txt` (sloping back / lacking verticality) with the traditional *dritta, di salita* reading (upright, lacking means of ascent) and the "right/possibility of ascent" gloss.
- **§4 (`34～45行`)**: Explicitly noted that on all seven terraces of Purgatory the first example of the opposing virtue is drawn from the life of the Virgin Mary.
- **§6 (`70～93行`)**: Noted the interpretive choice for *aguglie ne l'oro* (ll. 80–81: golden banners vs. metal gold-bronze eagles).
- **§9 (`115～120行`)**: Bridged *contrappasso* terminology as `対位法的刑罰、コントラパッソ（対位罰）` to align with `11.md` §3.

**Remaining (`10.txt`, untouched per scope)**: mixed `。」` / `」。` punctuation in ll. 84–93 and repeated clause in ll. 14–16.

## Canto 11

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/012-canto-11.md`)

Targets:
- [11.txt](11.txt)
- [11.md](11.md)

### Translation (`11.txt`)

#### Issues
- **l. 105 «まだ「まんま」「おかね」という幼児言葉さえ卒業しないうちに死んだ場合よりも、»**:
  - **Nested quotation brackets**: Uses `「まんま」「おかね」` inside Oderisi's unclosed `「...」` speech (ll. 82–117); change to `『まんま』『おかね』`.
  - **Minor redundancy**: Repeats `死んだ場合より` from l. 104 (`幼くして死んだ場合より…まだ…卒業しないうちに死んだ場合よりも`). Tighten the comparative phrasing.
- **ll. 46–47 «これに答えて返ってきた彼らの言葉が、 / 私の従う方の言葉に答えたその声が、»**: Awkward double phrasing of `答えて` / `答えた` across consecutive lines for *Le lor parole, che rendero a queste / che dette avea colui cu' io seguiva*. Minor.
- **l. 13 «日々のマンナ»**: Uses `マンナ`, whereas `11.md` §1 writes `マナ`. Minor spelling inconsistency.
- **ll. 61–62 «古い血筋と、輝かしい行いを重ねた / 祖先たちが、私をこれほど傲慢にしてしまった。»**: Slightly subordinates `l'opere leggiadre` as a modifier of `maggior` instead of a coordinate subject with `L'antico sangue`. Minor.

#### Variant readings (no problem; recorded for reference)
- **l. 30 «この世の曇り»**: Base text `la caligine del mondo` (singular). Oelsner reads `le caligini`.
- **l. 103 «どれほど大きな名が残るだろう»**: Base text `voce`. Oelsner reads `fama` (same sense).
- **l. 129 «この山の下方にとどまり、ここまで登って来られないのなら»**: Base text `qua giù … qua sù`. Oelsner reads `laggiù … quassù`.

#### Good points
- Faithful, moving paraphrase of the Lord's Prayer (ll. 1–24), keeping *buona ramogna* (`よき幸い`, l. 25) and *s'adona* (`力を失ってしまう`, l. 19) clear and natural.
- **l. 82 «もっと晴れやかに微笑むのは、»**: Captures *più ridon le carte* vividly.
- **l. 105 «「まんま」「おかね」»**: Apt, idiomatic rendering of *'pappo' e 'dindi'*.
- **l. 117 «草を若々しく地から芽吹かせる、あの太陽なのだ。»**: Clearly identifies *quei* as the sun.
- Consistent quotation punctuation (`。」`, period inside `」`) throughout the canto.

### Commentary (`11.md`)

#### Line ranges and gaps
- All sections (1–142) are contiguous, and all quote blocks fall within their section headings and match `11.txt` verbatim.
- **§3 (`25～36行`)**, **§4 (`37～72行`)**, and **§7 (`103～117行`)**: Properly fixed relative to `en/11.md` (no misplaced quotes, Omberto's final lines sit inside §4, and the color-of-grass image ll. 115–117 is explained in §7).

#### Content
- **ll. 97–99 (the two Guidos)**: Gives the standard consensus (Guinizzelli, Cavalcanti, Dante), without noting the alternative reading reported by Oelsner (Guittone of Arezzo and Guinizzelli, with Dante's self-placement argued on both sides). Minor.
- **l. 105 (*pappo* and *dindi*)**: Does not briefly gloss the Tuscan nursery words (bread and money). Minor.
- **l. 13 (`マナ` vs. `マンナ`)**: Align spelling with `11.txt`.
- **ll. 112–114 (Montaperti / Florence)**: Mentions Montaperti (1260) and Colle (1269), though omits Provenzano's post-Montaperti advocacy for destroying Florence (*Inf.* x. 85–93) and the explicit contrast between Florence as *superba* then and *putta* now. Minor.
- **ll. 22–24 ("those left behind")**: Reads *color che dietro a noi restaro* straightforwardly as the living on earth; Oelsner's Argument notes it could also include souls in Ante-Purgatory. Minor.

#### Consistent with the references
- Lord's Prayer paraphrase, *primi effetti* as angels, manna, last petition for those left behind
- Reciprocal prayer for the dead
- Omberto Aldobrandeschi (d. 1259 at Campagnatico) and Eve as "common mother"
- Oderisi of Gubbio and Franco Bolognese; Cimabue and Giotto
- Fame as wind, thousand years vs. slowest celestial sphere (precession of the fixed stars)
- Provenzan Salvani, Montaperti (1260), Colle (1269), begging in the Campo for Charles's prisoner, and Dante's exile (1302)

#### Priority
1. Fix nested `「」` at `11.txt` l. 105 (`『まんま』『おかね』`) and tighten the redundant wording in ll. 104–105 and ll. 46–47.
2. Harmonize `マンナ` / `マナ` (l. 13) and optionally note the Guittone alternative for ll. 97–99 in `11.md`.

---

### Status (2026-12-25)

Applied commentary fixes to `11.md`:
- **§1 (`1～18行`)**: Harmonized `マナ` to `マンナ` to match `11.txt` l. 13.
- **§2 (`19～24行`)**: Noted that *color che dietro a noi restaro* (l. 24) may also include souls still in Ante-Purgatory.
- **§6 (`91～102行`)**: Added the alternative reading of *l'uno e l'altro Guido* (ll. 97–99) involving Guittone d'Arezzo and Guido Guinizzelli (adopted in Temple Classics' Argument) alongside the standard Guinizzelli/Cavalcanti/Dante consensus, summarizing arguments on both sides.
- **§7 (`103～117行`)**: Glossed the Tuscan nursery words *pappo* (`まんま` = *pane*) and *dindi* (`おかね` = *danari*) at l. 105.
- **§8 (`118～132行`)**: Added Provenzan Salvani's post-Montaperti advocacy for destroying Florence (*Inf.* x. 85–93) and the explicit *superba* vs. *putta* contrast at ll. 113–114.

**Remaining (`11.txt`, untouched per scope)**: nested `「まんま」「おかね」` inside open speech at l. 105 (should be `『まんま』『おかね』`), repeated phrasing in ll. 104–105 and ll. 46–47.

## Canto 12

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/013-canto-12.md`)

Targets:
- [12.txt](12.txt)
- [12.md](12.md)

### Translation (`12.txt`)

#### Issues
- **l. 46 «ロボアム» vs. `12.md` §4 «レハブアム»**: **Name mismatch between translation and commentary** (`ロボアム` follows Italian *Roboàm*, while `12.md` uses the Japanese biblical form `レハブアム` without cross-referencing). Similarly, `12.txt` l. 31 has `テュンブライオス` and `パラス`, while `12.md` §3's table writes `アポロン、アテナ` without noting the correspondence.
- **l. 3 «優しい導き手» vs. `12.md` §1 «「優しい教育者」»**: `12.txt` translates *il dolce pedagogo* as `優しい導き手`, while `12.md` §1 quotes it as `「優しい教育者」`. Minor mismatch with the commentary.
- **l. 90 «またたいて見える明けの明星のようだった。»**: *par tremolando mattutina stella* has no definite article; as Oelsner notes, Venus ("the morning star") is a planet and does not twinkle, so "a star at morn" (`朝の星` / `明けの星`) is more accurate astronomically. Minor.
- **l. 98 «そこで私の額を翼でそっと打ち、»**: Adds `そっと` ("gently"), slightly softening *batté*. Very minor.
- **l. 110 «「心の貧しい者は幸い」と歌う声が»**: Translates the Latin *Beati pauperes spiritu!* (and `12.md` §12 does not quote the Latin either). Minor.
- **Cross-canto quotation punctuation**: Like Canto 9, places `。` **outside** `」` (`」。`) everywhere in this canto (ll. 15, 57, 84, 96, 120, 126), reversing Cantos 7, 8, and 11 (`。」`).

#### Variant readings (no problem; recorded for reference)
- **l. 5 «ここでは翼も櫂も使って、»**: Base text `con l'ali e coi remi`. Oelsner reads `con la vela` ("with sail").
- **l. 19 «しばしば人は再び涙を流す»**: Base text `si ripiagne`. Oelsner reads `se ne piagne`.
- **l. 48 «誰も追っていないのに、»**: Base text `sanza ch'altri il cacci`. Oelsner reads `prima che altri il cacci` ("ere chase be given").
- **l. 94 «招き»**: Base text `invito`. Oelsner reads `annunzio` ("announcement").

#### Good points
- **l. 102 «ルバコンテ橋の向こうの、見事に治められたあの町を――»**: Clearly locates Florence *across* the Rubaconte bridge (unlike `en/12.txt`'s misleading "above Rubaconte").
- **ll. 25–63**: Faithfully preserves the V-O-M anaphora structure (*Vedea* × 4, *O* × 4, *Mostrava* × 4, then *Vedeva / o / mostrava* in ll. 61–63).
- **l. 84**: No capitalization issue (cf. `en/12.txt`).
- Vivid rendering of Tomyris's taunt (l. 57), the San Miniato simile (ll. 100–105), and Dante feeling his brow at the end (ll. 127–136).

### Commentary (`12.md`)

#### Line ranges and gaps
- All sections (1–136) are contiguous, and all quote blocks fall within their section headings and match `12.txt` verbatim.
- **§2 (`10～24行`)**, **§4 (`37～48行`)**, and **§12 (`109～120行`)**: Properly fixed relative to `en/12.md` (covering the tomb comparison, Rehoboam, and the Hell vs. Purgatory gate contrast in the right sections).

#### Content
- **Names (`ロボアム`/`レハブアム`, `テュンブライオス`/`アポロン`, `パラス`/`アテナ`) and `優しい導き手`/`優しい教育者`**: Add brief cross-references or harmonize between `12.txt` and `12.md`.
- **l. 90 (*mattutina stella*)**: Does not note Oelsner's point that a planet does not twinkle ("a star at morn"). Minor.
- **l. 110 (*voci*)**: Does not mention the minor textual question noted by Oelsner (why plural *voci* sings the Beatitude here while the angel alone sings it on the other terraces). Minor.
- **Editorial consistency**: Uses `拙訳` in the introductory note (vs. `私訳` in `09.md`/`11.md`, absent in `07.md`/`08.md`/`10.md`). Minor.

#### Consistent with the references
- Oderisi and the yoke comparison
- All thirteen examples of punished pride (Lucifer / *Luke* 10:18, Briareus, Giants, Nimrod, Niobe, Saul, Arachne, Rehoboam, Alcmaeon/Eriphyle, Sennacherib, Tomyris/Cyrus, Holofernes, Troy)
- V-O-M acrostic (*uomo* = "man") clearly laid out in a table
- Sixth handmaiden as noon; angel of humility erasing the first P
- San Miniato, ironical "well-governed" Florence, false records (*quaderno*) and salt-barrel measure (*doga*)
- *Beati pauperes spiritu* and lighter ascent as remaining P's fade

#### Priority
1. Cross-reference or harmonize `ロボアム`/`レハブアム`, `テュンブライオス`/`アポロン`, `パラス`/`アテナ`, and `優しい導き手`/`優しい教育者` between `12.txt` and `12.md`.
2. Standardize `。」` vs. `」。` convention across cantos (and `私訳`/`拙訳` intro notes).
3. Optionally note `mattutina stella` (l. 90) and *voci* (l. 110) in `12.md`.

### Status (2026-12-25)

Applied commentary fixes to `12.md`:
- **Intro**: Harmonized `拙訳` to `試訳`.
- **§1 (`1～9行`)**: Harmonized `「優しい教育者」` to `「優しい導き手」（原語 *il dolce pedagogo*、「優しい教育者」の意）` to match `12.txt` l. 3.
- **§3 (`25～36行`)**: Bridged `テュンブライオス（アポロン）` and `パラス（アテナ）` in the summary table and added a brief gloss for both epithets matching `12.txt` l. 31.
- **§4 (`37～48行`)**: Bridged `ロボアム（レハブアム）` to harmonize `12.txt` l. 46 (*Roboàm*) with the Japanese biblical name.
- **§9 (`88～96行`)**: Noted Oelsner's astronomical point on *mattutina stella* (l. 90: Venus is a planet and does not twinkle, hence strictly "a star at morn").
- **§12 (`109～120行`)**: Included the Latin *Beati pauperes spiritu* alongside the Japanese translation and noted the minor textual question regarding plural *voci* (l. 110) compared to the single angel on other terraces.

**Remaining (`12.txt`, untouched per scope)**: cross-canto `。」` vs. `」。` punctuation standardization and minor `明けの明星` / `そっと` nuances.

## Canto 13

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/014-canto-13.md`)

Targets:
- [13.txt](13.txt)
- [13.md](13.md)

### Translation (`13.txt`)

#### Issues
- **l. 29 «彼らには葡萄酒がありません»**: the Latin *Vinum non habent* is translated into Japanese (while `13.md` quotes the Latin). Minor.
- **l. 133 «私もいずれ、ここで視力を奪われるでしょう»** for *Li occhi … mi fieno ancor qui tolti*: slightly strong ("deprived of eyesight"), though l. 134（「ただし短い間です」）immediately clarifies that the blinding is temporary. Minor.
- **l. 150 «私についてよい知らせを伝えてください»** for *che a' miei propinqui tu ben mi rinfami*: *rinfami* specifically means "restore my good name/reputation" (Okey: "restore my fame among my kinsfolk"), stronger than generic "good news". Minor.
- **l. 90 «心の流れ»** for *de la mente il fiume*: defensible for *mente*, though Okey has "stream of memory" (referring to memory/consciousness cleansed of guilt). Minor.

#### Variant readings (no problem; recorded for reference)
- **l. 8 «岩壁も道も、何の飾りもないままに見え、»**: base text *parsi … parsi* ("shows itself"); Oelsner reads *par sì … par sì*.
- **l. 20 «ほかに逆らうべき理由がないかぎり、»**: base text *ponta* ("presses/urges"); Oelsner reads *pronta*.
- **l. 107 «ここで罪深かった生涯を償い、»**: base text *rimendo* ("I mend"); Oelsner reads *rimondo* ("do cleanse", Okey).
- **l. 128 «ピエル・ペッティナイオ»**: matches base text *Pier Pettinaio* (Oelsner prints *Pier Pettinagno*).

#### Good points
- **l. 57 «深い悲しみに、目から涙を絞り出されたからだ。»**: vivid and faithful rendering of *per li occhi fui di grave dolor munto*.
- **l. 94–96**: *cittadina d'una vera città … in Italia peregrina* rendered cleanly as 「ただ一つの真の都の市民…この世の旅人としてイタリアで暮らした」.
- **l. 109–111**: preserves the contrast between *savia* and *Sapìa*.
- Multi-tercet speeches keep `「` / `」` balanced without premature splits. All quoted lines in `13.md` match `13.txt` verbatim.

### Commentary (`13.md`)

#### Line ranges and gaps
- All quote blocks fall inside their section line ranges (no silent drops in `templates/build.py`).
- **§1 (`1～15行`)**: omits any discussion of Virgil waiting for directions and pivoting on his right side toward the sun (ll. 10–15).
- **§3 (`22～45行`) / §4 (`46～72行`)**: §3 properly includes the whip and bridle (ll. 37–42) in range, but leaves ll. 43–45 (Virgil pointing out the seated souls along the cliff) undiscussed. Better split as `22～42行` and `43～72行`.
- **§4 (`46～72行`)**: discusses the blind beggars (ll. 61–66) and litany (ll. 49–51) without quoting those lines.
- **§5 (`73～84行`)**: discusses Dante's scruple (ll. 73–75) and Virgil's brief reply (ll. 76–78), but passes over ll. 79–84 (Virgil walking on the outer unguarded edge; the souls pressing tears through the wire seam).
- **§6 (`85～108行`)**: passes over Dante's opening prayer (*de la mente il fiume*, ll. 85–90) and the expectant shade lifting its chin like a blind man (ll. 100–102).
- **§8 (`124～132行`)**: leaves Sapia's question back to Dante (ll. 130–132, noticing his unsewn eyes and breathing speech) undiscussed; `124～129行` and `130～144行` would fit better.

#### Content
- **ll. 115–120 (Colle)**: does not mention that the Battle of Colle (1269) is where **Provenzano Salvani** (met on the terrace below, xi. 121 ff.) was killed, nor does it even name the **Florentines** as Siena's opponents (calling them only 「敵軍」).
- **l. 150 (`ben mi rinfami`)**: echoes `13.txt`'s soft 「よい知らせ」 rather than explaining *rinfami* as restoring Sapia's good reputation/fame among her kin.
- **l. 154 (`li ammiragli`)**: notes the term is debated and reads it as mocking Sienese daydreaming of future admirals, but omits the early commentators' concrete explanation reported by Oelsner: contractors/directors of the harbor dredging works, many of whom died in the unhealthy marshy site.

#### Consistent with the references
- *Ombra* as carved figures (contrast with Terrace 1), *livido* and envy
- Sun as rational/higher light with the caveat of *ponta*
- Cana (*Vinum non habent*), Orestes and Pylades, love of enemies
- The whip and the bridle, the Litany of the Saints, haircloth, sewn eyelids and the wild hawk
- The true city and earthly pilgrimage, *savia*/Sapìa wordplay, the blackbird proverb
- Pier Pettinaio (combseller, late repentance shortened by charity)
- Dante's fear of the terrace of pride, Talamone (1303) and the Diana

#### Priority
1. Link the Battle of Colle (ll. 115–120) to Provenzano Salvani (*Purg.* xi. 121 ff.) and name the Florentines.
2. Add the harbor-contractor reading of *ammiragli* (l. 154) and clarify *rinfami* (l. 150).
3. Adjust section ranges/gaps (§1 ll. 10–15, §3/§4 split at 42/43, §5 ll. 79–84, §8 ll. 130–132).

---

### Status (2026-12-25)

- **Applied in `astra/purgatorio/13.md`**:
  - Adjusted section boundaries: §3 `22～45行` → `22～42行`, §4 `46～72行` → `43～72行`, §8 `124～132行` → `124～129行`, §9 `133～144行` → `130～144行` (tiling `1..154`, all quote blocks inside `[X, Y]`).
  - Added missing narrative details for ll. 10–15 (§1: Virgil pivoting on his right side toward the sun), ll. 43–45 (§4: seated souls along the cliff), ll. 79–84 (§5: Virgil walking on the unguarded outer edge and tears through the wire seam), ll. 85–90 & 100–102 (§6: opening prayer *de la mente il fiume* and shade lifting its chin), and ll. 130–132 (§9: Sapia noticing Dante's unsewn eyes and breathing speech).
  - Linked the Battle of Colle di Val d'Elsa (1269, ll. 115–120) to **Provenzano Salvani** (*Purg.* xi. 121 ff.) and named the **Florentines** as Siena's enemy.
  - Clarified *ben mi rinfami* (l. 150) as restoring Sapia's good reputation among her kin, and added the early commentators' alternative reading of *li ammiragli* (l. 154) as harbor-dredging contractors/directors alongside the mocking admiral reading.
- **Deferred (translation `13.txt` / cross-canto)**:
  - Translation wording notes in `13.txt` (l. 29 Latin *Vinum non habent*, l. 90 *de la mente il fiume*, l. 133 temporary blinding phrasing, l. 150 *ben mi rinfami*).

## Canto 14

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/015-canto-14.md`)

Targets:
- [14.txt](14.txt)
- [14.md](14.md)

### Translation (`14.txt`)

#### Issues
- **l. 62 «年経た野獣のように»** for *come antica belva*: understandable and faithful to *belva* ("wild beast"), though Okey glosses it as "worn-out cattle" led to slaughter. Minor.
- **l. 22 «私の知恵で正しく捉えているならば»** for *accarno con lo 'ntelletto*: mildly softens the hunting metaphor (*accarnare*, "sink teeth into / lay firm hold of"). Minor.
- **l. 37–38 «敵ででもあるかのように追い払われ、蛇のように、すべての者から逃れられている。»** for *per nimica si fuga / da tutti come biscia*: slightly awkward passive 「逃れられている」 (trying to capture both "put to flight" and "fled from"). Minor.
- **l. 112 «なぜお前も逃げ去らないのか»** for *ché non fuggi via*: minor added 「も」 ("too") with no exact Italian counterpart, though contextually smooth.

#### Variant readings (no problem; recorded for reference)
- **l. 141 «前ではなく、右へと一歩踏み出した。»**: base text *in destro* ("to the right"); Oelsner reads *indietro* ("a step back").
- **l. 58 «あなたの孫が、»** for *tuo nepote*: Italian *nepote* covers both "grandson" and "nephew"; Japanese rightly matches Okey/Oelsner ("grandson", Fulcieri da Calboli), unlike English `14.txt` ("nephew").

#### Good points
- **l. 70** `l'assanni` rendered vividly as 「牙をむこうとも」.
- **l. 87** `là 'v' è mestier di consorte divieto` translated clearly as 「他者の分け前を拒まねばならないものに」 (though see Canto 15 l. 45 for the echo mismatch).
- **l. 109** `le donne e ' cavalier, li affanni e li agi` faithfully rendered.
- Long speeches (Guido, ll. 29–66 and 77–126) are properly kept unbroken without premature `」` / `「` splits. All quoted lines in `14.md` match `14.txt` verbatim.

### Commentary (`14.md`)

#### Line ranges and gaps
- All quote blocks fall inside their section line ranges (no silent drops in `templates/build.py`).
- **§2 (`16～27行`) / §3 (`28～42行`)**: §2 discusses Guido's refusal to guess Dante's intent ("I know not") and declaration that the valley's name should perish (ll. 28–30), which lie in §3. Better split as `16～30行` and `31～42行`.
- **§5 (`55～72行`)**: properly includes ll. 64–72 in range (unlike English `14.md`), though ll. 64–66 are summarized rather than quoted.
- **§10 (`127～141行`)**: skips ll. 127–129 (knowing they are on the right path from the spirits' silence) and does not discuss l. 141 (*in destro*).
- **§3 (`28～42行`)**: skips ll. 31–36 (Falterona, Pelorus/Cape Faro separated from the Apennines, and the evaporation cycle returning water to the sea).

#### Content
- **ll. 64–66 («あの悲しい森» / *la trista selva*)**: does not explain that the "dismal forest" represents **Florence** (Oelsner: *selva* = Florence).
- **l. 58 (Fulcieri)**: uses 「孫」 accurately, without a brief note that Italian *nepote* can mean either "grandson" or "nephew".
- **ll. 97–123 (families and towns of Romagna)**: explains Bernardin di Fosco (l. 102) and Maghinardo Pagani (l. 118, standard Italian form マギナルド・パガーニ; Oelsner writes *Mainardo Pagano*), **but** leaves most of the roster unidentified:
  - **Guido di Carpigna** (l. 98), **Guido da Prata** (l. 104), **Ugolin d'Azzo** (l. 105), **Federigo Tignoso** (l. 106), and the **Traversari and Anastagi** (l. 107) are omitted from the commentary prose.
  - **Lizio**, **Arrigo Mainardi**, **Pier Traversaro** (ll. 97–98), and **Fabbro** (l. 100) are named with no explanation.
  - **Bertinoro / Brettinoro** (l. 112)—**Guido del Duca's own town**, renowned for hospitality, whose Ghibellines were exiled—is not mentioned at all in §9.
  - **Bagnacavallo, Castrocaro, Conio** (ll. 115–117) are quoted without identifying the counts/factions (Malavicini of Bagnacavallo; Ghibelline vs. Guelf counts).

#### Consistent with the references
- Arno from Falterona; Casentino (hogs, *galle* noted precisely as oak-galls), Arezzo (curs), Florence (wolves), Pisa (foxes); Circe
- Fulcieri da Calboli as podestà of Florence in 1303
- Envy and unshareable goods, linked forward to Canto 15
- Maghinardo Pagani ("the demon", *Inf.* xxvii) and Bernardin di Fosco
- Cain (*Gen.* 4:14) and Aglauros (Ovid, *Metam.* — avoids Oelsner's wrong citation `xiv. 139`)
- The bit (*camo*), bait, hook, and the heavens calling humanity upward

#### Priority
1. Identify the Romagna families and towns (ll. 97–123), above all **Bertinoro** (Guido's hometown), **Fabbro**, the **Traversari/Anastagi**, and **Bagnacavallo/Castrocaro/Conio**.
2. Explain *la trista selva* (l. 64) as Florence and Pelorus/the river cycle (ll. 31–36).
3. Adjust §2/§3 split (`16～30行` / `31～42行`) and cover ll. 127–129 in §10.

---

### Status (2026-12-25)

- **Applied in `astra/purgatorio/14.md`**:
  - Adjusted section boundaries: §2 `16～27行` → `16～30行`, §3 `28～42行` → `31～42行` (tiling `1..151`, all quote blocks inside `[X, Y]`).
  - Explained **Pelorus** (modern Cape Faro, NE Sicily) separated (*tronco*, l. 32) from the Apennines, Falterona (l. 31), and the evaporation/river water cycle (ll. 34–36).
  - Noted Italian *nepote* covers both grandson and nephew (l. 58) and identified *la trista selva* (l. 64) as **Florence**.
  - Identified the Romagna noblemen, families, and towns in ll. 97–126: Lizio da Valbona, Arrigo Mainardi, Pier Traversaro, Guido di Carpigna, Fabbro de' Lambertazzi, Bernardino di Fosco, Guido da Prata, Ugolin d'Azzo, Federigo Tignoso, the Traversari and Anastagi of Ravenna, **Bertinoro** (Guido's hometown), Bagnacavallo (Malavicini), Castrocaro & Conio, Pagani / Maghinardo Pagano ("the demon"), and Ugolino de' Fantolin.
  - Covered ll. 127–129 (confidence from the spirits' silence) and l. 141 (*in destro*, noting the *indietro* variant).
- **Deferred (translation `14.txt` / cross-canto)**:
  - Minor phrasing notes in `14.txt` (l. 22 *accarno*, ll. 37–38 passive, l. 62 *antica belva*, l. 112 added 「も」).

## Canto 15

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/016-canto-15.md`)

Targets:
- [15.txt](15.txt)
- [15.md](15.md)

### Translation (`15.txt`)

#### Issues
- **l. 45 «『締め出す』とか『分かち合う者』とか言っていましたが»** for *e ‘divieto’ e ‘consorte’ menzionando?*: **echo mismatch with `14.txt` l. 87**! Dante is quoting Guido's exact words from xiv. 87, where `14.txt` reads 「他者の分け前を拒まねばならないものに」 — neither 「締め出す」 nor 「分かち合う者」 matches.
- **ll. 97–101 (broken quotation marks / mixed indirect & direct speech)**: base Italian `«Se tu se' sire de la villa … o Pisistràto»` is a single direct speech. `15.txt` renders ll. 97–99 as indirect speech ending `、と。` with **no** `「`, then abruptly opens `「` at l. 100 for the second half of the same sentence. Unify into one `「…ペイシストラトスよ」` speech.
- **ll. 104–105 (swapped lines)**: l. 104（「私たちを愛する者を罰するのなら、」）translates Italian **l. 105**, and l. 105（「私たちに害を望む者には、何をすればよいのだろう」。）translates Italian **l. 104**. Smooth Japanese word order, but worth flagging because `15.md` aligns them line-by-line against the Italian.
- **l. 38 «『幸いなるかな、憐れみ深い者たち』»**: Latin *Beati misericordes* is translated (and `15.md` does not quote the Latin either). Minor.
- **l. 20 «双方が等しい角度だけ離れるように»** for *dal cader de la pietra in igual tratta*: *in igual tratta* means "in an equal space/horizontal distance", from which equal angles follow. Minor paraphrase.
- **Cross-canto style/formatting inconsistency**: `15.txt` places sentence-final `。` **outside** `」` (`…」。`, e.g., ll. 27, 33, 36, 57, 63, 81, 92, 101, 105, 123, 126, 132, 138), unlike `13.txt`/`14.txt`/`16.txt`/`18.txt` (`…。」`). It also uses hiragana `おまえ` (shared with `17.txt`) whereas `13.txt`/`14.txt`/`16.txt` use `お前` and `18.txt` uses `君`.

#### Variant readings (no problem; recorded for reference)
- **l. 59 «先ほど何も聞かずにいたときよりも。»**: base text has *che se mi fosse pria taciuto* (**3rd sg. *fosse***, impersonal passive: "if it had been kept silent to me before" / "if nothing had been said to me before"), **NOT** Oelsner's *che se mi fossi pria taciuto* ("if I had kept silent at first", Okey). The Japanese accurately follows the base Italian text! (Note: the `dante-la-el` English memo flagged `en/`'s identical reading by mistakenly judging against Oelsner's *mi fossi*.)

#### Good points
- **l. 57 «その聖なる集いには、いっそう強く愛が燃えるからだ»**: accurately makes *caritate* the subject of *arde* (unlike English `15.txt`).
- **l. 22 «跳ね返る光»**: accurately renders *luce rifratta* as reflected light.
- **l. 117 «偽りではない誤り»**: clean, crisp rendering of *non falsi errori*.
- All quoted lines in `15.md` match `15.txt` verbatim.

### Commentary (`15.md`)

#### Line ranges and gaps
- All quote blocks fall inside their section line ranges (no silent drops in `templates/build.py`).
- Unlike English `15.md`, **§11 (`115～138行`)** and **§12 (`139～145行`)** already cleanly place Virgil's explanation of his question (ll. 133–138) in §11.
- Minor: **§3 (`28～42行`)** ends at l. 42, pulling the walking transition (ll. 40–42) away from Dante's question (`43～51行`).
- **§11 (`115～138行`)** omits discussion of `mezza lega` (l. 121), the "hundred masks" (*cento larve*, l. 127), and the vivid `l'occhio che non vede / quando disanimato il corpo giace` (ll. 134–135).
- **§10 (`106～114行`)**: summarizes rather than quotes `Martira, martira!` (l. 108).

#### Content
- **ll. 1–3 (`che sempre a guisa di fanciullo scherza`)**: mentions the sun's daily/seasonal shift vaguely, without specifically identifying the **Zodiac/ecliptic** oscillating above and below the equator/horizon (Oelsner).
- **ll. 7–9 (facing west)**: notes they walk west, but does not mention Oelsner's caveat that they circle only the **northern (sunny) side** of Purgatory, not the full circumference.
- **l. 39 (`‘Godi tu che vinci!’`)**: quoted in §3 without noting its biblical allusions (*Matt.* 5:12, *Rom.* 12:21, or *Rev.* 2:7).
- **l. 45 (`divieto` / `consorte`)**: does not note that Dante is quoting Guido's exact words from *Purg.* xiv. 87.
- **ll. 97–101 and 104–105**: `15.md` reproduces `15.txt`'s broken quote mark (ll. 97–101) and swapped lines (104–105) verbatim.

#### Consistent with the references
- Three o'clock in Purgatory, midnight in Italy
- *luce rifratta* as reflection with equal angles
- *Beati misericordes* (*Matt.* 5:7), goods that shrink vs. grow when shared, mirror mutual love
- Two P's erased, five remaining
- Mary in the temple (*Luke* 2), Pisistratus (Valerius Maximus) — **and unlike English `15.md`, explicitly explains the contest of Athena and Poseidon for Athens (ll. 97–98)** — St. Stephen (*Acts* 7)
- The *non falsi errori* and the smoke of wrath

#### Priority
1. Unify `15.txt` ll. 97–101 quotation marks and align `15.txt` l. 45 with `14.txt` l. 87 (*divieto* / *consorte*).
2. Check/note the clause swap in `15.txt` ll. 104–105.
3. Explain the Zodiac oscillation (ll. 1–3), the biblical source of *Godi tu che vinci!* (l. 39), and harmonize `。」` vs `」。` punctuation.

---

### Status (2026-12-25)

- **Applied in `astra/purgatorio/15.md`**:
  - Explained the **Zodiac** (called a sphere) oscillating north and south of the equator/horizon "playing like a child" (ll. 1–3), and noted that the poets circle only the northern (sunny) side of Purgatory (ll. 7–9).
  - Added biblical references for *Godi tu che vinci!* (l. 39: *Matt.* 5:12, *Rom.* 12:21, *Rev.* 2:7).
  - Explicitly linked l. 45 (*divieto* / *consorte*) back to Guido del Duca's words in *Purg.* xiv. 87.
  - Added notes on `mezza lega` (l. 121), the "hundred masks" (*cento larve*, l. 127), and ll. 134–135 (*l'occhio che non vede / quando disanimato il corpo giace*).
- **Deferred (translation `15.txt` / cross-canto)**:
  - `15.txt` l. 45 echo alignment with `14.txt` l. 87, ll. 97–101 quotation-mark unification, ll. 104–105 line swap note, l. 20 *in igual tratta*, l. 38 Latin *Beati misericordes*, and cross-canto `。」` / `」。` and `おまえ` / `お前` / `君` harmonization.

## Canto 16

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/017-canto-16.md`)

Targets:
- [16.txt](16.txt)
- [16.md](16.md)

### Translation (`16.txt`)

#### Issues
- **l. 144 «そこには天使がいる。その前に私の姿が現れる前に。」** for *(l'angelo è ivi) prima ch'io li paia*: awkward duplicate **「前に…前に」** ("before … before"). Revise (e.g., 「（そこに天使がいるのだ）その前に姿を見せないうちに」). Minor-to-moderate stylistic defect.
- **l. 6 «また、肌にこれほどざらつく毛織物のようでもなかった。»** for *né a sentir di così aspro pelo*: *pelo* grammatically modifies *velo* (l. 4), i.e., "nor a veil of pile so harsh to the feel". Clear in sense, slightly detached from *velo*. Minor.
- **l. 101 «自分たちも欲しがる、あの善ばかりを目指すのを見て、»** for *pur a quel ben fedire ond' ella è ghiotta*: takes *ella* = the people (*la gente*), matching `en/` and `eo/` (Okey takes *ella* = the guide, *sua guida*). Valid interpretive choice.

#### Variant readings (no problem; recorded for reference)
- **l. 68 «まるで天が、すべてを、»**: base text *pur come* ("just as if"); Oelsner reads *sì come*. Same sense.

#### Good points
- **l. 19 «アニュス・デイ»**: preserves *Agnus Dei* in transliterated Latin (unlike English `16.txt`, which translates it).
- **l. 64 «悲しみに絞られて「ああ」という声になった、»**: vivid and exact rendering of *che duolo strinse in «uhi!»*.
- **l. 85–90**: sensitive rendering of *l'anima semplicetta* and *pargoleggia*.
- Consistent `。」` punctuation and unbroken long speeches (Marco's discourse, ll. 65–129). All quoted lines in `16.md` match `16.txt` verbatim.

### Commentary (`16.md`)

#### Line ranges and gaps
- All quote blocks fall inside their section line ranges (no silent drops in `templates/build.py`).
- Unlike English `16.md`, Japanese `16.md` **already** places ll. 127–132 properly in **§10 (`127～135行`)** and **§7 (`97～105行`)** cleanly covers the shepherd's bad example!
- Minor: **§10 (`127～135行`)** does not quote or discuss Dante's follow-up question on Gherardo (ll. 133–135), which is instead discussed at the start of **§11 (`136～145行`)**. Better split as `127～132行` and `133～145行`.

#### Content
- **l. 97 (`Le leggi son, ma chi pon mano ad esse?`)**: does not cross-reference *Purg.* vi. 88–90 (Justinian and the empty saddle), which Oelsner notes. Minor.
- **ll. 55–57 (`scempio … doppio`)**: mentions 「すでに別の場所で聞いてきた世の腐敗への批判」 without identifying *altrove* explicitly as **Guido del Duca in Canto 14**. Minor.
- **ll. 124–126 (Currado da Palazzo & Guido da Castel)**: identifies Gherardo da Cammino and glosses *semplice*, **but** gives no identification of Currado da Palazzo (Guelf of Brescia) or Guido da Castel (of Reggio Emilia — note: Oelsner mistakenly calls him a gentleman of Treviso, so do not copy that error).
- **l. 101 (`ond' ella è ghiotta`)**: silently adopts *ella* = the people without noting the alternate reading *ella* = the guide. Minor.
- **ll. 131–132 (Levi)**: explains the principle clearly without citing the biblical verses (*Num.* 18:20, *Deut.* 18:2, *Josh.* 13:14). Minor.

#### Consistent with the references
- Smoke as the blindness of wrath; *Agnus Dei* and the Mass prayer
- Marco Lombardo as a learned courtier of northern Italy
- Celestial influence vs. free will, the soul as a child
- Chewing the cud and the cloven hoof (*Lev.* 11), the two suns, sword and crook, *De Monarchia*
- Frederick II's conflict, the three old men, Levi, Gherardo da Cammino, and the open question on Gaia

#### Priority
1. Fix duplicate 「前に…前に」 in `16.txt` l. 144.
2. Adjust §10/§11 split (`127～132行` / `133～145行`).
3. Cross-reference *Purg.* vi. 88–90 (l. 97) and Canto 14 (ll. 55–57), and briefly identify Currado da Palazzo and Guido da Castel.

---

### Status (2026-12-25)

- **Applied in `astra/purgatorio/16.md`**:
  - Adjusted section boundaries: §10 `127～135行` → `127～132行`, §11 `136～145行` → `133～145行` (tiling `1..145`, all quote blocks inside `[X, Y]`).
  - Identified *altrove* in ll. 55–57 explicitly as Guido del Duca in Canto 14.
  - Cross-referenced *Purg.* vi. 88–90 at l. 97 (*Le leggi son, ma chi pon mano ad esse?*) and noted the alternate reading of *ella* (l. 101) = the guide.
  - Identified **Currado da Palazzo** (Guelf of Brescia) and **Guido da Castel** (of Reggio Emilia, avoiding Oelsner's Treviso error).
  - Cited the biblical verses for the Levites (*Num.* 18:20, *Deut.* 18:2, *Josh.* 13:14) at ll. 131–132.
- **Deferred (translation `16.txt` / cross-canto)**:
  - Duplicate 「前に…前に」 in `16.txt` l. 144 and minor l. 6 *pelo* detachment.

## Canto 17

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/018-canto-17.md`)

Targets:
- [17.txt](17.txt)
- [17.md](17.md)

### Translation (`17.txt`)

#### Issues
- **ll. 87–88 (premature quote close)**: base Italian ll. 85–90 are **one continuous speech** (`«L'amor del bene … nostra dimora».`) with no narrator interruption. `17.txt` prematurely closes `」。` at l. 87 and reopens `「` at l. 88. Remove `」` at l. 87 and `「` at l. 88.
- **ll. 68–69 «幸いなるかな、悪しき怒りを持たない、平和をつくる者たちは！»**: Latin *Beati pacifici* is translated (and `17.md` does not quote the Latin either). Minor.
- **Cross-canto style/formatting inconsistency**: `17.txt` places `。` **outside** `」` (`…」。`, matching `15.txt` but differing from `13`/`14`/`16`/`18`), uses exclamation marks `！` inside speeches (ll. 38, 69), and uses hiragana `おまえ` (matching `15.txt`).

#### Variant readings (no problem; recorded for reference)
- **l. 97 «第一の善へと向けられ、»**: base text *nel primo ben*; Oelsner reads *ne' primi ben*.
- **l. 107 «決して顔を背けることができないので、»**: base text *volger viso*; Oelsner reads *torcer viso*.
- **l. 111 «すべての被造物は、その第一の存在を憎むことから切り離されている。»**: base text *ogne effetto* ("every effect"); Oelsner reads *ogni affetto* ("every affection", Okey).

#### Good points
- **l. 114 «おまえたち土からできた人間のうちに»**: evocative rendering of *in vostro limo*.
- **l. 123 «他人に災いを加えずにはいられない者がいる。»**: crisp rendering of *'l male altrui impronti*.
- Clear philosophical precision throughout Virgil's discourse on love (ll. 91–139). All quoted lines in `17.md` match `17.txt` verbatim.

### Commentary (`17.md`)

#### Line ranges and gaps
- All quote blocks fall inside their section line ranges (no silent drops in `templates/build.py`).
- Unlike English `17.md`, Japanese `17.md` **already** groups nightfall and failing legs (ll. 70–75) cleanly inside **§7 (`70～90行`)**.

#### Content
- **Intro editorial inconsistency (l. 5)**: writes **「日本語訳は文脈に即した私訳です。」** ("The Japanese translation is a personal translation fitted to the context"), even though all quotes match `17.txt` verbatim. Harmonize with the other cantos.
- **ll. 19–21 (Procne)**: carefully notes the differing classical traditions and follows the nightingale identification for Procne, but does not add that this links to the swallow in *Purg.* ix. 14–15 (Philomela as the swallow, noted by Oelsner). Minor.
- **ll. 62–63 (inability to climb at night)**: does not cross-reference Sordello's explanation in *Purg.* vii. 44, 53–60. Minor.
- **l. 87**: reproduces `17.txt`'s premature `」。` close in §7's quote block.

#### Consistent with the references
- Mist clearing to the setting sun, moles, heaven-moved imagination
- Procne, Haman (*Esther* 3–7, Latin *crucifixus*), Amata and Lavinia (*Aen.* 12)
- Angel of meekness offering help unasked; *Beati pacifici* (*Matt.* 5:9) with "evil wrath"
- Nightfall rule and *acedia*
- Natural vs. rational love, self-hatred/God-hatred impossibility, and the clean summary table of all seven terraces (including prodigality alongside avarice on Terrace 5)

#### Priority
1. Remove the premature `」` / `「` split in `17.txt` ll. 87–88 (and sync in `17.md` §7).
2. Remove/revise 「私訳です」 in `17.md`'s intro and harmonize `。」` vs `」。` punctuation.
3. Optional: link Procne (ll. 19–21) to the swallow of *Purg.* ix. 14–15.

---

### Status (2026-12-25)

- **Applied in `astra/purgatorio/17.md`**:
  - Changed intro wording from `私訳` to `試訳`.
  - Linked Procne (ll. 19–21) to the swallow (*rondinella*) in *Purg.* ix. 14–15 (Philomela as swallow).
  - Cross-referenced Sordello's explanation of the inability to climb at night (*Purg.* vii. 44, 53–60) at ll. 62–63.
- **Deferred (translation `17.txt` / cross-canto)**:
  - Premature `」。` / `「` split in `17.txt` ll. 87–88 (and syncing §7's quote block once `17.txt` is updated), l. 68 Latin *Beati pacifici*, and cross-canto `。」` / `」。`, `！`, and `おまえ` / `お前` / `君` harmonization.

## Canto 18

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/019-canto-18.md`)

Targets:
- [18.txt](18.txt)
- [18.md](18.md)

### Translation (`18.txt`)

#### Issues
- **l. 83 «ピエートラはマントヴァの町にもまして名高いのだが»** for *Pietola più che villa mantoana*: matches Oelsner's literal "city of Mantua" option, though Okey translates "more renowned than any Mantuan town" (the more common modern reading, treating *villa* = village/town). Minor; acceptable.
- **l. 96 «善い意志と正しい愛が、彼らを駆り立てていた。»** for *cui buon volere e giusto amor cavalca*: clear and natural, though slightly softens the horseback metaphor *cavalca* ("bestrides/rides"). Minor.
- **Cross-canto pronoun shift**: `18.txt` has Virgil address Dante as **`君`**, whereas `13`/`14`/`16` use `お前` and `15`/`17` use `おまえ`. Minor consistency note.

#### Variant readings (no problem; recorded for reference)
- **l. 12 «あなたの論が分けて説き、描き出すことのすべてを。»**: base text *parta* ("distinguishes/divides"); Oelsner reads *porti* ("imports", Okey).
- **l. 78 «赤々と燃え続ける大きな桶のような姿で。»**: base text **`che tuttor arda`** ("that is still/continuously burning"); Oelsner reads *che tutto arda* ("all over"). **Unlike English `18.txt`, Japanese `18.txt` rightly follows the base text!**

#### Good points
- **l. 66** `accoglie e viglia` cleanly rendered as 「受け入れ、ふるい分ける」.
- **ll. 73–74** *La nobile virtù Beatrice intende / per lo libero arbitrio*: accurately handles Dante's reversed Italian idiom ("by free will Beatrice means this noble power").
- **ll. 133–138**: keeps both examples of sloth inside one unbroken speech matching the base text.
- Consistent `。」` punctuation. All quoted lines in `18.md` match `18.txt` verbatim.

### Commentary (`18.md`)

#### Line ranges and gaps
- All quote blocks fall inside their section line ranges (no silent drops in `templates/build.py`).
- Unlike English `18.md`, Japanese `18.md` **already** cleanly isolates Beatrice / free will in **§6 (`70～75行`)** and the moon/drowsiness in **§7 (`76～87行`)**.
- Minor: **§2 (`16～33行`)** omits mention of "the blind who make themselves guides" (l. 18), and **§5 (`49～69行`)** summarizes rather than quotes ll. 67–69 (philosophers leaving morality to the world).

#### Content
- **ll. 49–54 (`forma sustanzïal`, `specifica vertute`)**: neither the scholastic term **「実体的形相（forma sustanzïal）」** (the human rational soul, distinct from matter yet united with it as vital form; cf. Aquinas & Bonaventura in Oelsner) nor its **`specifica vertute`** (the possible/discursive intellect specific to humanity) is explained, even though the free-will argument rests on them. Nor does §5 unpack *prime notizie* (first principles/axioms) and *primi appetibili* (supreme good / God).
- **ll. 22–23 (`intenzione`)**: §2 paraphrases *intenzione* as 「像」 without glossing the scholastic term (mental impression of the concrete object, Albertus Magnus/Aquinas). Minor.
- **ll. 79–81 (Rome, Sardinia, Corsica)**: §7 omits the **astronomical explanation** of why the moon rises near midnight and runs along the path of the winter solstice sun (positioned in Scorpio/Sagittarius, south of east, per Oelsner).
- **l. 83 (Pietola)**: (1) spelling mismatch — `18.txt` writes **「ピエートラ」**, whereas `18.md` §7 prose writes **「ピエトラ」**; (2) omits identifying Pietola with the ancient **Andes**, Virgil's birthplace.
- **l. 118 (Abbot of San Zeno)**: notes carefully that his identity is uncertain (cautious modern stance), though mentioning the commonly proposed candidate **Gherardo II** (d. 1187, cited by Oelsner) would add context. Minor.
- **ll. 101–102 (Caesar)**: correctly identifies Marseille and Lleida (Ilerda), omits the year (49 B.C.) and Brutus left to finish the siege. Minor.

#### Consistent with the references
- Perception, inclination, desire; wax and imprint; reason and faith
- Innate tendencies (the bee) and the threshold of assent
- Mary (*Luke* 1:39) and Caesar at Marseille/Ilerda; Bacchic rivers Ismenus and Asopus
- The Abbot of San Zeno, Barbarossa and Milan (1162), Alberto (d. 1301) and Giuseppe della Scala
- The Israelites dying before the Jordan; the Trojans left in Sicily (*Aen.* 5); thoughtful caveat on medieval disdain for disability/illegitimacy
- Smooth transition foreshadowing the Siren dream of Canto 19

#### Priority
1. Explain **「実体的形相」**, **`specifica vertute`**, *prime notizie*, and *primi appetibili* (ll. 49–57).
2. Explain the moon's Zodiac position (ll. 79–81), identify Pietola as ancient **Andes** (l. 83), and harmonize 「ピエートラ」 / 「ピエトラ」.
3. Optional: add *intenzione* gloss (ll. 22–23), mention Gherardo II as candidate for the abbot (l. 118), and note the `君` / `お前` / `おまえ` pronoun shift across cantos.

### Status (2026-12-25)

- **Applied in `astra/purgatorio/18.md`**:
  - Glosses added for "the blind who make themselves guides" (l. 18) and scholastic *intenzione* (ll. 22–23, Albertus Magnus / Aquinas).
  - Explained scholastic terms in ll. 49–57: *forma sustanzïal* (実体的形相: rational soul), *specifica vertute* (固有の力: possible/discursive intellect), *prime notizie* (first principles/axioms), and *primi appetibili* (supreme good / God).
  - Added the astronomical explanation of the waning gibbous moon rising near midnight along the winter-solstice solar path (ll. 76–81; Scorpio per Benvenuto / Sagittarius by modern calculation).
  - Harmonized `ピエトラ` → `ピエートラ` (matching `18.txt` l. 83) and identified Pietola as ancient **Andes**, Virgil's birthplace.
  - Added Caesar's year (49 B.C.) and Brutus left at Marseille (ll. 101–102), and noted **Gherardo II** (d. 1187) as the commonly proposed candidate for the Abbot of San Zeno (l. 118).
- **Deferred (translation `18.txt` / cross-canto)**:
  - Minor phrasing notes in `18.txt` (l. 83 *villa mantoana*, l. 96 *cavalca*) and cross-canto `君` / `お前` / `おまえ` pronoun shift.

## Canto 19

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/020-canto-19.md`)

Targets:
- [19.txt](19.txt)
- [19.md](19.md)

### Translation (`19.txt`)

#### Issues

No major mistranslations found, though there is one premature speech split and several minor phrasing/marking issues:

- **ll. 138–139 «私がなぜこう言うか、よく分かるはずだ。」 / «もう行きなさい。これ以上、とどまってほしくはない。»**: premature quote split inside Adrian V's continuous speech. In the base Italian, `«Drizza le gambe...` (l. 133) runs uninterrupted through `...m'è rimasa».` (l. 145) with no closing/reopening guillemets between ll. 138 and 139. Remove `」` at l. 138 and `「` at l. 139 (and update the quoted line in `19.md` §11 to match).
- **l. 63 «大いなる天の輪とともに動かす、永遠の王なのだ。」** for *lo rege etterno con le rote magne*: l. 62 already renders *gira* as `それを回しているのは、`, so adding `動かす` in l. 63 awkwardly doubles the verb. More directly, *con le rote magne* modifies *gira* ("spins with the great wheels/spheres").
- **l. 84 «話し声を頼りに、姿の見えないその者を見定め、»** for *nel parlare avvisai l'altro nascosto*: takes *l'altro nascosto* as the hidden speaker rather than "the other hidden thing" (i.e., what the words implied about passing free through a terrace without its penalty, which Okey/Oelsner favor). A legitimate scholarly choice, but `19.md` does not discuss the ambiguity.
- **l. 100 «シエストリとキアーヴェリの間を流れ下る»**: transliteration mismatch with `19.md` §8 (`セストリとキアーヴァリ`). Harmonize one way or the other.
- **ll. 50, 73, 99, 137 (Latin phrases)**: *Qui lugent*, *Adhaesit pavimento anima mea*, *scias quod ego fui successor Petri*, and *Neque nubent* are all translated into plain Japanese with nothing marking them as Latin. In particular, `19.md` §7 explicitly refers to `魂たちの唱えるラテン語`, which a reader of `19.txt` cannot see, and l. 99's Latin carries the weight of official papal speech.
- **l. 116 «回心した魂たち»** for *l'anime converse*: Okey translates "down-turned souls". Both senses are known in scholarship; worth noting.
- **l. 34 «私が目を開けると、»** for *Io mossi li occhi*: strictly "I moved/turned my eyes" (Okey: "turned"), though natural after waking. Minor.
- **ll. 10–11 «太陽が力を与えるように、 / 夜の冷えにこわばった手足へ力を与えるように、»**: slight stylistic repetition of `力を与えるように` across two consecutive lines. Minor.
- **l. 27 «あの女を打ち負かすため»** for *per far colei confusa*: slightly martial; "to put her to confusion / confound / shame her" is closer to *far ... confusa*. Minor.
- **l. 137 `『…』` vs Cantos 20/22/23**: `19.txt` correctly uses `『…』` for the nested quote inside Adrian's speech, and uses `。」` (period inside `」`) consistently across the canto (unlike Cantos 20–21, which use `」。`).

#### Variant readings (no problem; recorded for reference)

- **l. 34 «善き師»**: *'l buon maestro*. Oelsner reads *Virgilio*.
- **l. 85 «わが師の目へと、自分の目を向けた。»**: *volsi li occhi a li occhi al segnor mio*. Oelsner's text omits the first *li occhi* ("turned mine eyes then to my Lord", Okey).

#### Good points

- Correctly maintains `19.txt` l. 137's nested quotation marks (`『彼らはめとることもない』`).
- All section quote blocks in `19.md` match `19.txt` verbatim.
- `19.txt` l. 22 accurately leaves the Siren's boast intact without distorting it to match Homer.

### Commentary (`19.md`)

#### Line ranges and gaps

- All 11 section ranges (`1–6`, `7–18`, `19–24`, `25–33`, `34–51`, `52–69`, `70–90`, `91–114`, `115–126`, `127–138`, `139–145`) are contiguous, cover all 145 lines, and contain every quote block within its declared range. Unlike older versions, both the falcon (ll. 64–66) and Adrian's eye/hands exposition (ll. 118–126) sit inside the correct sections (§6 and §9).
- **Gap in §7 (`70～90行`)**: ll. 76–90 are neither quoted nor discussed. In particular, **ll. 79–84** (*dal giacer sicuri* and *avvisai l'altro nascosto*) are passed over completely; Oelsner stresses that this is the first indication in *Purgatorio* that souls may pass through a terrace without enduring its penalty (preparing for Statius in Cantos 21–22).

#### Content

- **Proper-noun inconsistencies**: §8 writes `セストリとキアーヴァリ` (vs `19.txt` l. 100 `シエストリとキアーヴェリ`), and calls the pope **`ハドリアヌス五世`** here, whereas `20.md` §1 writes **`アドリアヌス五世`**.
- **§11 l. 139 quote**: carries over the premature opening `「` from `19.txt`.
- **§1 (dream count / morning time)**: does not note that this is the *second* of the three dreams of *Purgatorio* (or, in §5, that l. 39 marks the morning of the third day in Purgatory). Minor.
- **§3 (Ulysses, l. 22)**: notes the discrepancy with the *Odyssey* well, but does not name Cicero, *De Finibus* v. 18 (the source Dr Moore / Oelsner propose). Minor.
- **§4 (the holy lady, l. 26)**: notes Beatrice/Lucia/grace/virtue; Oelsner specifically reads her as the light of reason cooperating with Virgil. Fine as a difference of consensus.
- **§8 (Adrian V)**: accurate on 1276 and the month-long reign (could add exact dates, July 12 – August 18, 1276, and papal use of Latin in l. 99). Minor.
- **§10 (Revelation)**: mentions the scene without citing the verses (Rev. 19:10; 22:9). Minor.

#### Consistent with the references

- *Fortuna Maior*, cold of earth and Saturn
- The Siren symbolizing the three upper terraces; the falcon lure
- Fourth Beatitude (*Matt.* 5:4) and *Ps.* 118/119:25
- Adrian V (Ottobuono Fieschi), Lavagna, the papal mantle
- *Neque nubent* (*Matt.* 22:30) and the *conservo* echo of Revelation
- Alagia, wife of Moroello Malaspina, and the indirect request for prayers

#### Priority

1. Fix the premature speech split in `19.txt` ll. 138–139 (and the carried-over `「` in `19.md` §11).
2. Add discussion of ll. 79–84 in `19.md` §7 (passing free through a terrace without its penalty, and the ambiguity of *l'altro nascosto*).
3. Harmonize proper-noun transliterations (`シエストリ`/`セストリ`, `キアーヴェリ`/`キアーヴァリ`, and `ハドリアヌス五世`/`アドリアヌス五世` with `20.md`), and smooth l. 63's doubled verb.

---

### Status (2026-12-25)

Commentary fixes applied to `19.md`:
- Bridged proper-noun transliterations in prose to match `19.txt` and `20.md`: `ハドリアヌス五世（アドリアヌス五世）` (intro and §8), `シエストリ（セストリ）とキアーヴェリ（キアーヴァリ）` (§8), keeping `環道` consistent throughout.
- Added the canonical quote block for ll. 76–84 in §7 and explained Virgil's question, keeping right hands toward the outer edge, *dal giacer sicuri* (first hint in *Purgatorio* that souls may pass through a terrace without enduring its penalty, anticipating Statius in Cantos 21–22), and the ambiguity of *l'altro nascosto* (l. 84).
- Added concise reference notes: second of the three dreams (§1), Cicero *De Finibus* v. 18 on Ulysses (§3), morning of the third day in Purgatory at l. 39 (§5), Latin text of *Adhaesit pavimento anima mea* (l. 73, §7) and papal Latin *scias quod ego fui successor Petri* with exact reign dates July 12 – August 18, 1276 (§8), *l'anime converse* alternate reading "down-turned souls" (§9), and *Rev.* 19:10; 22:9 (§10).
- Structural check passed: 11 contiguous sections (`1–145`), fullwidth `～` (U+FF5E), all quotes inside declared ranges and matching `19.txt` verbatim.

Remaining (`19.txt` not modified per task scope):
- Premature quote split at ll. 138–139 (and the carried-over `「` in §11's canonical quote block), doubled verb at l. 63, unmarked Latin phrases (ll. 50, 73, 99, 137), and minor phrasing notes (ll. 10–11, 27, 34).

## Canto 20

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/021-canto-20.md`)

Targets:
- [20.txt](20.txt)
- [20.md](20.md)

### Translation (`20.txt`)

#### Issues

No major mistranslations found, though there are two nested quotation-mark errors and minor consistency/style issues:

- **l. 93 «その貪欲な帆を、「神殿」へ向けるのを見る。»**: nested `「…」` inside Hugh Capet's speech (which opened at l. 40 `「あなたに話そう…`). The base Italian has no quotes around `nel Tempio`; remove the brackets or use `『神殿』`.
- **ll. 116–117 «そして最後には、ここでこう叫ばれる。「クラッススよ、 / 知っているおまえが教えてくれ、金はどんな味がするのか」。»**: nested `「…」` inside Hugh Capet's continuous speech. The base Italian uses inner quotes (`“Crasso, ... l'oro?”`); use `『クラッススよ、…』` instead (as `19.txt` l. 137 does).
- **ll. 103, 112 (name mismatches with `20.md`)**: `20.txt` writes `ピュグマリオン` (l. 103) and `サッピラ` (l. 112), whereas `20.md` §10's table writes `ピグマリオン` and `サフィラ`. Harmonize both pairs.
- **l. 73 «彼は武器も持たず、ただ一本の槍だけを携えて出てくる、»** for *Sanz' arme n'esce*: literal rendering; Okey has "without an army" (Charles of Valois entered Florence with 500 horsemen, Oelsner). Acceptable in verse, but needs clarification in `20.md` §6.
- **l. 136 «いと高きところには、神に栄光あれ」** for *‘Glorïa in excelsis’ tutti ‘Deo’*: smoothly rejoins the split Latin phrase into natural Japanese (a good choice over keeping the Italian break), but leaves no indication that the original is Latin (while `20.md` §11 refers to `「グロリア」`).
- **Period placement with `」`**: `20.txt` uses `」。` (outside the closing bracket), matching `21.txt` but differing from `19.txt`, `22.txt`, and `23.txt` (which all use `。」`).

#### Variant readings (no problem; recorded for reference)

- **l. 100 «私たちのあらゆる祈りに、応答として添えられる、»**: *tanto è risposto a tutte nostre prece*.
- **l. 119 «私たちを駆り立てる熱意に応じて、 / あるときは足を速め、あるときは緩めるように。»**: *ch'ad ir ci sprona*. Oelsner reads *a dir* ("to speak", Okey).
- **l. 139 «私たちは、身じろぎもせず、驚きに心を奪われて立っていた、»**: *No' istavamo*. Oelsner reads *Noi ci restammo*.

#### Good points

- Joins the split *Gloria in excelsis Deo* (l. 136) into smooth Japanese.
- All quoted lines in `20.md` match `20.txt` verbatim.
- Preserves the triple ironic refrain `償いのためとでもいうように` (*per ammenda*, ll. 65, 67, 69).

### Commentary (`20.md`)

#### Line ranges and gaps

- All 12 section ranges (`1–9`, `10–15`, `16–42`, `43–60`, `61–69`, `70–78`, `79–84`, `85–96`, `97–102`, `103–123`, `124–144`, `145–151`) are contiguous, cover all 151 lines, and contain every quote block within its declared range.
- **Minor placement note (§9 vs §10)**: Hugh's explanation of why he appeared to be speaking alone (ll. 118–123) is discussed briefly in §9 (`97～102行`) rather than in §10 (`103～123行`), where it falls.

#### Content

- **Cross-canto name mismatch**: §1 writes **`アドリアヌス五世`**, whereas `19.md` §8 writes **`ハドリアヌス五世`**.
- **Transliteration mismatch**: §10 table has `ピグマリオン` and `サフィラ` vs `20.txt` `ピュグマリオン` (l. 103) and `サッピラ` (l. 112).
- **Introductory line**: `訳は文脈を重視した私訳です。` appears only in `20.md` among Cantos 19–23. Minor editorial inconsistency.
- **l. 54 (the grey-robed survivor)**: Oelsner notes that Dante wrongly calls the last Carolingian (Charles, Duke of Lorraine) a monk (*renduto in panni bigi*), likely confusing him with Childeric III, the last Merovingian (deposed 752). `20.md` §4 mentions the butcher legend and the Hugh Capet / Hugh the Great conflation, but misses l. 54.
- **l. 76 (*non terra*)**: does not mention the wordplay on Charles of Valois's nickname *Senzaterra* ("Lackland"), nor clarify in §6 that `武器も持たず` (*Sanz' arme*, l. 73) means without a major army (he brought 500 horsemen).
- **l. 108 (Midas)**: does not note Oelsner's puzzle over why Dante calls the golden-touch wish laughable (rather than the ass's ears). Minor.
- **l. 88–90 (Anagni)**: accurate that Boniface VIII was not literally killed at Anagni (could optionally name Sciarra Colonna alongside Guillaume de Nogaret). Minor.

#### Consistent with the references

- She-wolf and awaited deliverer (*veltro* parallel)
- Mary, Fabricius, St. Nicholas
- Hugh Capet, Flemish towns and the Battle of Courtrai (1302), butcher legend and historical conflations
- Charles of Anjou, Provence dowry, Conradin, Thomas Aquinas rumor
- Charles of Valois, Charles II ("the Lame") and daughter Beatrice
- Anagni, Philip the Fair as new Pilate, the Templars
- All seven night-time examples of avarice
- Delos, Latona, Apollo and Diana, *Gloria in excelsis Deo* and the shepherds

#### Priority

1. Fix the nested `「…」` marks in `20.txt` ll. 93 and 116–117 (use `『…』` or remove brackets in l. 93).
2. Harmonize `ピュグマリオン`/`ピグマリオン`, `サッピラ`/`サフィラ`, and `アドリアヌス五世`/`ハドリアヌス五世` (with `19.md`), and standardize `」。`/`。」` across cantos.
3. Add brief notes in `20.md` on l. 54 (Charles of Lorraine / Childeric III), l. 73 (500 horsemen), and l. 76 (*Senzaterra*).

---

### Status (2026-12-25)

Commentary fixes applied to `20.md`:
- Harmonized names in prose with `20.txt` and `19.md`: `ハドリアヌス五世（アドリアヌス五世）` (§1), `ピュグマリオン` and `サッピラ` (§10 table); removed the stray `訳は文脈を重視した私訳です。` intro sentence for cross-canto uniformity.
- Added the canonical quote block for ll. 52–54 in §4 and explained Hugh Capet's historical confusion at l. 54 (Charles, Duke of Lorraine, imprisoned in 991, confused with Childeric III, the last Merovingian, deposed in 752 and consigned to a monastery).
- Clarified Charles of Valois in §6 (ll. 71–76): *Sanz' arme* (l. 73) means without a major army (he brought some nobles and 500 horsemen into Florence on Nov. 1, 1301), and *non terra* (l. 76) plays on his nickname *Senzaterra* ("Lackland" / 無地公・欠地公). (Note: *Senzaterra* refers to Charles of Valois, not Charles II of Naples, who appears at l. 79.)
- Named Sciarra Colonna alongside Guillaume de Nogaret (§8), moved the explanation of ll. 118–123 (why Hugh appeared to speak alone) from §9 to §10, added a note on Midas's golden-touch wish being called laughable (l. 108, §10), and noted the split Latin phrase `'Glorïa in excelsis' tutti 'Deo'` (l. 136, §11).
- Structural check passed: 12 contiguous sections (`1–151`), fullwidth `～` (U+FF5E), all quotes inside declared ranges and matching `20.txt` verbatim.

Remaining (`20.txt` not modified per task scope):
- Nested `「…」` marks at l. 93 and ll. 116–117, and cross-canto period-in-bracket standardization (`」。` vs `。」`).

## Canto 21

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/022-canto-21.md`)

Targets:
- [21.txt](21.txt)
- [21.md](21.md)

### Translation (`21.txt`)

#### Issues

No major mistranslations found:

- **l. 11 «横たわる群れを踏まぬよう、足もとに気を配りながら。»** for *dal piè guardando la turba che giace*: takes it as guarding the crowd from his feet. Okey has "gazing at its feet on the prostrate crowd". Both readings are recognized.
- **ll. 100–101 «そして、地上で生きる時代が同じであったなら、 / ウェルギリウスと同じ時代であったなら、»**: slight stylistic repetition of `同じであったなら` across the enjambment. Minor.
- **l. 15 «その挨拶にふさわしい身振りを返した。»** for *rendéli 'l cenno*: faithful to Italian *cenno*. Note that early commentators (cited by Oelsner) take it to refer to the liturgical reply *Et cum spiritu tuo*; good context for `21.md` rather than a flaw in `21.txt`.
- **Period placement with `」`**: `21.txt` uses `」。` (outside the closing bracket), matching `20.txt` but differing from `19.txt`, `22.txt`, and `23.txt` (`。」`).

#### Variant readings (no problem; recorded for reference)

- **l. 34 «教えてほしい»**: *dimmi* (singular). Oelsner reads *dinne* ("tell us").
- **l. 35 «山全体が一斉に»**: *tutto ad una*. Oelsner reads *tutti ad una*.
- **l. 77 «ここであなたがたを捕らえる網»**: *'mpiglia*. Oelsner reads *piglia*.
- **ll. 125–126 «歌うための力を»**: *forte a cantar*. Oelsner reads *forza a cantar*.

#### Good points

- Correctly uses `『アエネーイス』` (l. 97) inside Statius' speech and clearly glosses Iris (`タウマスの娘である虹`, l. 50).
- Clear, exact rendering of the subtle *voglia* vs *talento* passage (ll. 64–66).
- All quoted lines in `21.md` match `21.txt` verbatim.

### Commentary (`21.md`)

#### Line ranges and gaps

- All 9 section ranges (`1–6`, `7–15`, `16–39`, `40–60`, `61–81`, `82–93`, `94–102`, `103–129`, `130–136`) are contiguous, cover all 136 lines, and contain every quote block within its declared range. Unlike older versions, clouds/wind (ll. 49–57) and the two wills / 500 years (ll. 64–72) are inside the right sections.

#### Content

- **Quote mismatch between `21.md` prose and `21.txt` l. 13**: §2 paraphrases Statius' greeting as **`「兄弟たちよ、神があなたがたに平和を与えたまわんことを」`**, whereas `21.txt` l. 13 translates it as **`「わが兄弟たちよ、神があなたがたに平安を授けてくださるように」`**. Align the wording.
- **l. 85 («最も長く残り、最も誉れをもたらす名»)**: quoted in §6, yet **never explained**. It is the name of *poet* (Oelsner).
- **l. 1 (the natural thirst)**: does not mention the opening of Dante's *Convivio*, quoting Aristotle's *Metaphysics* i. 1 ("all men naturally desire to know"), which Oelsner highlights as the starting point.
- **ll. 22–24 (the angel's marks)**: not discussed in §3 (Virgil proves from the P's on Dante's brow that he is destined to reign with the good). Minor.
- **l. 15, l. 27, l. 44, l. 50**: minor omissions—*Et cum spiritu tuo* (early commentators on l. 15), naming Clotho/Lachesis (ll. 25–27), glossing `di quel che 'l ciel da sé in sé riceve` (l. 44, a soul returning to heaven), and naming Iris (l. 50, though `21.txt` already glosses `虹`).

#### Consistent with the references

- Samaritan woman (*John* 4) and Emmaus (*Luke* 24)
- Virgil's eternal exile; the Fates' thread
- No weather above the three steps; earthquake from free will
- Titus (AD 70), *Thebaid* and *Achilleid*, Toulouse vs Naples (rhetorician Lucius Statius)
- *Aeneid* as mother and nurse, "one sun", the uncontrollable smile, *vanitate* and the *Aeneid* embrace echo

#### Priority

1. Explain l. 85 ("the name of poet") in `21.md` §6 and mention the *Convivio*/Aristotle opening for l. 1 in §1.
2. Align `21.md` §2's wording of Statius' greeting with `21.txt` l. 13.
3. Briefly note ll. 22–24 (the angel's P's) in §3, and standardize `」。`/`。」` across cantos.

---

### Status (2026-12-25)

Commentary fixes applied to `21.md`:
- Aligned Statius's greeting quote in §2 verbatim with `21.txt` l. 13 (`「わが兄弟たちよ、神があなたがたに平安を授けてくださるように」`), and added the early commentators' liturgical reply note (*Et cum spiritu tuo*, l. 15).
- Added the opening reference to Aristotle's *Metaphysics* i. 1 as quoted in Dante's *Convivio* i. 1 (§1, l. 1).
- Explicitly explained l. 85 ("the name that lasts longest and honours most" = the name of poet, §6).
- Added concise glosses for the angel's marks / P's (ll. 22–24) and Clotho/Lachesis (ll. 25–27) in §3, and for the soul returning to heaven (l. 44) and Iris (l. 50) in §4.
- Structural check passed: 9 contiguous sections (`1–136`), fullwidth `～` (U+FF5E), all quotes inside declared ranges and matching `21.txt` verbatim.

Remaining (`21.txt` not modified per task scope):
- Minor repetition of `同じであったなら` at ll. 100–101 and cross-canto period-in-bracket standardization (`」。` vs `。」`).

## Canto 22

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/023-canto-22.md`)

Targets:
- [22.txt](22.txt)
- [22.md](22.md)

### Translation (`22.txt`)

#### Issues

No major mistranslations found, though there are two nested quotation-mark errors and one awkward relative-clause syntax:

- **ll. 13–15 «だから、私たちのいるところへ降りてきた時から、 / 地獄のリンボへ、ユウェナリスが、 / そして、あなたの愛情を私に知らせてくれた時から、»** for *onde da l'ora che tra noi discese / nel limbo de lo 'nferno Giovenale, / che la tua affezion mi fé palese*: awkward Japanese syntax. *che* in l. 15 is a relative pronoun modifying *Giovenale* ("who made thy affection manifest to me"), not a second temporal clause. Repeating `時から` and inserting `そして、` fractures the sentence.
- **ll. 40–41 «「なぜおまえは、黄金への聖なる飢えよ、 / 人間たちの欲望を治めないのか」と。»**: nested `「…」` inside Statius' speech (opened at l. 27 `「あなたの言葉は…`). Base Italian uses single quotes `‘…’`; use `『…』`.
- **ll. 70–72 «「時代は新たになる。 / 正義と、人類の最初の時代が帰ってくる。 / そして新たな子孫が天から降りてくる」と。»**: nested `「…」` inside Statius' speech (opened at l. 64 `「初めて私を…`). Base Italian uses single quotes `‘…’`; use `『…』`.
- **l. 6 «「渇く」という語だけを添えて、»** for *con ‘sitiunt’, sanz' altro*: Latin *sitiunt* is translated with no marker, while `22.md` §1 explicitly refers to `ラテン語の sitiunt――「渇く」`. Minor.
- **l. 110 «アンティゴネ»**: minor macron mismatch with `22.md` §7 (`アンティゴネー`).
- **l. 141 «この食べ物を、あなたがたは口にできない。»** for *Di questo cibo avrete caro*: literally "of this food you shall have scarcity/dearth". Understandable paraphrase, slightly loses the idiom. Minor.

#### Variant readings (no problem; recorded for reference)

- **l. 38 «あなたが、あのくだりで叫ぶのを聞いた時に、»**: *chiame*. Oelsner reads *esclame*.
- **l. 66 «そして初めて、神へ向かう道を照らしてくれたのも、あなたでした。»**: *e prima appresso Dio*. Oelsner reads *poi* ("then didst light me on to God", Okey).

#### Good points

- Clear, accurate translation of the difficult *auri sacra fames* lines (ll. 40–41) and *giostre grame* (l. 42).
- Uses `。」` consistently throughout the canto, and all quoted lines in `22.md` match `22.txt` verbatim.

### Commentary (`22.md`)

#### Line ranges and gaps

- All 11 section ranges (`1–9`, `10–24`, `25–36`, `37–54`, `55–81`, `82–93`, `94–114`, `115–129`, `130–141`, `142–147`, `148–154`) are contiguous, cover all 154 lines, and contain every quote block within its declared range. Unlike older versions, Juvenal (ll. 13–18) sits inside §2 and opposite sins purged together (ll. 49–54) sits inside §4.

#### Content

- **ll. 46–48 (the shorn hair)**: §4 notes that people die unaware that prodigality is a sin, but does **not** explain `髪を刈られた姿でよみがえる` (*coi crini scemi*) or cross-reference *Inf.* vii. 56–57.
- **ll. 97–108 (the ancient poets)**: §7 introduces Homer, Parnassus, and the Muses, but does **not** introduce Terence, Caecilius, Plautus, Varro, Persius, Euripides, Antiphon, Simonides, or Agathon, and omits the well-known conjecture *Vario* (Varius Rufus) for *Varro* (Oelsner). Also leaves *ランギアの泉を教えたあの女* (Hypsipyle, l. 112), Deiphyle, Thetis, and Deidamia unnamed.
- **Macron mismatch**: §7 writes `アンティゴネー` vs `22.txt` l. 110 `アンティゴネ`.
- **Minor allusions not glossed in §5**: Jocasta's "twofold sorrow" (Eteocles and Polynices, l. 56), Clio as Muse of History (l. 58), and "the Fisherman" = St. Peter (l. 63). Minor.
- **§10 (Roman women, ll. 145–146)**: accurate; could optionally cite Valerius Maximus (via Aquinas) as Oelsner does. Minor.

#### Consistent with the references

- Split Beatitude (*Matt.* 5:6, *sitiunt*)
- Virgil's l. 10 contrasted with Francesca's *Inf.* v
- Prodigality and opposite sins purged together; *auri sacra fames* (*Aen.* iii. 56–57)
- Fourth Eclogue, the lantern-bearer simile, Domitian, secret baptism, 400+ years of sloth
- Homer, Limbo, Manto's contradiction with *Inf.* xx
- The four handmaids / fifth at the pole = past 10 a.m.
- The inverted tree; Mary at Cana, Roman women, Daniel, Golden Age, John the Baptist

#### Priority

1. Fix the two nested `「…」` quotes in `22.txt` ll. 40–41 and 70–72 (use `『…』`), and smooth the fractured relative clause in ll. 13–15.
2. Explain the shorn hair (l. 46 / *Inf.* vii. 56–57) in `22.md` §4 and introduce the poets (plus the *Vario* conjecture) and Hypsipyle in §7.
3. Harmonize `アンティゴネ`/`アンティゴネー`.

---

### Status (2026-12-25)

Commentary fixes applied to `22.md`:
- Harmonized `アンティゴネー` to `アンティゴネ` (§7) to match `22.txt` l. 110.
- Added the canonical quote block for ll. 46–48 in §4 and explained the prodigals rising with shorn hair (*coi crini scemi*, l. 46) with a cross-reference to *Inf.* vii. 56–57.
- Added brief glosses in §5 for Jocasta's "twofold sorrow" (Eteocles and Polynices, l. 56), Clio as Muse of History (l. 58), and "the Fisherman" = St. Peter (l. 63).
- Added canonical quote blocks for ll. 97–99 and ll. 106–114 in §7, and briefly identified the Roman and Greek poets/dramatists in Limbo (Terence, Caecilius, Plautus, Varro with the *Vario* / Lucius Varius Rufus conjecture at l. 98, Persius, Euripides, Antiphon, Simonides, Agathon) as well as Statius's heroines (Antigone, Ismene, Deiphyle, Argia, Hypsipyle "who showed Langia" at l. 112 with *Inf.* xviii. 91–95 / *Purg.* xxvi. 94–95, Thetis, and Deidamia).
- Cited Valerius Maximus (via Thomas Aquinas) for the ancient Roman women abstaining from wine (§10).
- Structural check passed: 11 contiguous sections (`1–154`), fullwidth `～` (U+FF5E), all quotes inside declared ranges and matching `22.txt` verbatim.

Remaining (`22.txt` not modified per task scope):
- Nested `「…」` marks at ll. 40–41 and ll. 70–72, awkward relative-clause syntax at ll. 13–15, unmarked Latin *sitiunt* at l. 6, and minor idiom softening at l. 141.

## Canto 23

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/024-canto-23.md`)

Targets:
- [23.txt](23.txt)
- [23.md](23.md)

### Translation (`23.txt`)

#### Issues

Two genuine quote-bracket bugs (one breaks syntax around a narrator tag, the other unbalances quote depth through the end of the canto) and one nested quote:

- **ll. 56–57 «今また、劣らぬ悲しみで私に涙を催させると、 / 私は彼に答えた。これほど変わり果てたのを見れば。»**: **critical punctuation/syntax bug.** In the base Italian, `«La faccia tua... non minor doglia», / rispuos' io lui, «veggendola sì torta.` separates Dante's speech around the narrator tag. `23.txt` omits **`」`** after `催させる` in l. 56 AND omits **`「`** before `これほど変わり果てたのを見れば` in l. 57, swallowing `私は彼に答えた。` inside Dante's direct speech. Fix: `...涙を催させる」と、 / 私は彼に答えた。「これほど変わり果てたのを見れば。`
- **ll. 111–112 «今は子守歌にあやされている子の。 / 「ああ、兄弟よ、もう私に君のことを隠さないでくれ！»**: **spurious opening `「` causing unbalanced quotes through EOF.** In the base Italian, Forese's speech runs continuously from l. 85 (`Ond' elli a me: «Sì tosto...`) through l. 114 (`...dove 'l sol veli».`). Because l. 111 has no closing `」`, the `「` at l. 112 pushes nesting depth to 2, leaving l. 85's opening `「` unclosed at the end of the canto (l. 133). Fix: remove the spurious `「` at the start of l. 112.
- **l. 74 «キリストを、喜んで「エリ」と叫ぶに至らせた意志、»**: nested `「エリ」` inside Forese's speech (opened at l. 61 `「永遠なる…`). Base Italian uses single quotes `‘Elì’`; use `『エリ』`.
- **l. 11 «「主よ、私の唇を」と、»** for *‘Labïa mëa, Domine’*: Latin is translated with no marker, while `23.md` §2 quotes the Latin text. Minor.
- **ll. 110–111 «彼女は悲嘆に沈むだろう、頬にひげが生える前に、 / 今は子守歌にあやされている子の。»**: slightly awkward inverted modifier order mirroring the Italian syntax. Intelligible, minor.

#### Variant readings (no problem; recorded for reference)

- **l. 47 «変わり果てた顔立ちの中に、»**: *cangiata*. Oelsner reads *cambiata*. Same sense.
- **l. 80 «ようやく訪れたのだとすれば、»**: *sovvenisse*. Oelsner reads *sorvenisse*.

#### Good points

- Correctly translates *pomo* as **`果実`** in both l. 34 and l. 68 (avoiding the "apple" error).
- Correctly translates *lieto* (l. 74) as **`喜んで`** (matching `23.md` §7's point that joy and pain coincide).
- Uses `。」` consistently, and all quoted lines in `23.md` match `23.txt` verbatim.

### Commentary (`23.md`)

#### Line ranges and gaps

- All 11 section ranges (`1–9`, `10–21`, `22–30`, `31–39`, `40–60`, `61–69`, `70–84`, `85–93`, `94–114`, `115–126`, `127–133`) are contiguous, cover all 133 lines, and contain every quote block within its declared range.
- **Boundary mismatch (§7 `70～84行` / §8 `85～93行`)**: Dante's question about Forese's five-year timeline and Antipurgatory (ll. 76–84) is neither quoted nor discussed in §7; it is summarized at the start of §8. Adjust the boundary to `70–75` and `76–93`.
- **Minor omission in §9 (`94～114行`)**: ll. 112–114 (Forese pointing out that the whole throng is staring at Dante's shadow) are passed over without mention.

#### Content

- **ll. 119–121 (the full moon)**: §10 explains "the sister of that one" as the moon (Apollo/Diana) and notes it dates the journey, but does **not** cross-reference *Inf.* xx. 127–129 (the exact earlier full-moon reference stressed by Oelsner).
- **l. 11 (*Ps.* 50/51)**: identifies the psalm well; could optionally specify verse 15 (Vulgate 17) and the liturgical opening of the offices (*Domine labia mea aperies*). Minor.
- **l. 74 (*Eli*)**: could optionally cite *Matt.* 27:46 / *Mark* 15:34. Minor.
- **l. 48 (Forese's family)**: does not mention his nickname *Bicci Novello* or his siblings Corso and Piccarda (who appear in Canto 24 and *Par.* 3). Minor.

#### Consistent with the references

- *Labia mea, Domine* (*Ps.* 50/51)
- Erysichthon (*Met.* viii) and Mary of Jerusalem (Josephus, *De Bello Jud.* vi. 3), plus *diè di becco*
- The *omo* face pattern
- Forese Donati (d. 1296), Nella's prayers, and the *tenzone* atonement reading
- Barbagia and the Florentine women
- "Eli", the shared past, Virgil leading to Beatrice, and Statius

#### Priority

1. Fix the missing `」`/`「` around `私は彼に答えた。` in `23.txt` ll. 56–57.
2. Remove the spurious `「` at `23.txt` l. 112 (fixing the unbalanced quote depth through EOF), and change `「エリ」` in l. 74 to `『エリ』`.
3. Adjust `23.md` §7/§8 boundaries to `70–75` / `76–93`, and add the *Inf.* xx. 127–129 cross-reference for the full moon in §10.

### Status (2026-12-25)

Commentary fixes applied to `23.md`:
- Adjusted §7/§8 boundaries from `70～84` / `85～93` to `70～75` / `76～93`, and added the canonical quote block for ll. 76–84 at the start of §8.
- Added the cross-reference to *Inf.* xx. 127–129 for the full moon in the dark wood (approx. five days earlier in the journey's chronology) in §10 (ll. 119–121), bridging `23.txt`'s `一昨日` (*l'altr' ier*).
- Added concise notes for *Ps.* 50:17 / 51:15 and its Divine Office opening *Domine labia mea aperies* (§2), Forese's nickname *Bicci Novello* and siblings Corso and Piccarda (§5), *Matt.* 27:46 / *Mark* 15:34 for "Eli" (§7), and ll. 112–114 where the crowd stares at Dante's shadow (§9).
- Structural check passed: 11 contiguous sections (`1–133`), fullwidth `～` (U+FF5E), all quotes inside declared ranges and matching `23.txt` verbatim.

Remaining (`23.txt` not modified per task scope):
- Critical missing `」`/`「` around `私は彼に答えた。` at ll. 56–57, spurious opening `「` at l. 112 causing unbalanced quotes through EOF, nested `「エリ」` at l. 74, unmarked Latin at l. 11, and minor inverted modifier order at ll. 110–111.

## Canto 24

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/025-canto-24.md`)

Targets:
- [24.txt](24.txt)
- [24.md](24.md)

### Translation (`24.txt`)

#### Issues
- **ll. 43–44 «「ある女がすでに生まれている。まだ既婚の女の被り物は着けていないと、 / 彼は語り始めた。その女のおかげで、お前は好きになるだろう、»**: missing closing `」` and reopening `「` around the narrator tag *cominciò el* (`彼は語り始めた。`). As written, `彼は語り始めた。` sits inside the direct quotation and `着けていないと、` reads as an awkward indirect quote inside the speech. Read `…着けていない」と / 彼は語り始めた。「その女のおかげで…`.
- **ll. 48–49 «…明らかにするだろう。」 / 「だが教えてくれ。»**: Bonagiunta's continuous speech is closed at l. 48 and reopened at l. 49 with no intervening narration. The base Italian (`dante-corpus`) also closes `»` at l. 48 without reopening `«` at l. 49 (Oelsner keeps the speech open across ll. 43–51), so the Japanese reproduces the corpus break as a speaker-switch-looking split. Better kept open across ll. 43–51.
- **l. 30 «あの司教杖で多くの民を養った者が。»**: for *col rocco*. Flattens the specific Ravenna detail (the rook-shaped ornament on the pastoral staff of the Archbishops of Ravenna) and writes `司教杖` (bishop's staff) whereas `24.md` §3 calls Boniface `大司教` (archbishop). Also ll. 28–29 (`私は、飢えのために空しく歯を動かしているのを見た、 / ウバルディーノ・ダ・ラ・ピーラとボニファーツィオが、`) has slightly bumpy inverted syntax ending on `が、`.
- **l. 154 «いつも正しいだけを飢え求める者たちは。»**: for *esurïendo sempre quanto è giusto!*. Missing a noun after `正しい` (e.g., `正しい分だけを` or `正しい程度だけを`).
- **Punctuation consistency**: `24.txt` places periods inside `」` (`。」`) consistently, which differs from `25.txt` and `26.txt` (`」。`, except `26.txt` l. 93). Also l. 88 uses `うちに」、` (comma outside quote) vs. l. 19 `「こちらは」と彼は指で示した。「ボナジュンタだ、` (period after `示した` where Italian has a comma).

#### Variant readings (no problem; recorded for reference)
- **l. 61 «さらに踏み込んで違いを見ようとしても、»**: *a gradire oltre*. Oelsner reads *a guardar oltre* ("to search farther", Okey). The Japanese follows the sense of "looking further for differences" rather than explicitly rendering *gradire* (often glossed in modern editions as seeking further favour/pleasure or proceeding by steps).
- **l. 8 «その魂が上へ登るのは»**: *Ella sen va sù*. Unlike `en/` ("She") and `eo/` ("Ŝi"), the Japanese cleanly avoids a misleading feminine pronoun for Statius by making the antecedent (*quell'ombra*) explicit.
- **l. 59 «内で語り聞かせる者のあとを»**: *di retro al dittator*. Cleanly avoids the modern political overtone of "dictator" in `en/`.

#### Good points
- Avoids both major traps from `en/` (l. 8 Statius's gender and l. 59 *dittator*).
- Clear, natural rendering of ll. 16–18 (*munta / nostra sembianza via per la dïeta*), l. 108 (*vani*), l. 150 (glossing *ambrosïa* as `神々の食物`), and l. 153 (*fuma*).

### Commentary (`24.md`)

#### Line ranges and gaps
- All section line ranges (`1～12`, `13～18`, `19～33`, `34～48`, `49～63`, `64～81`, `82～90`, `91～105`, `106～120`, `121～132`, `133～154`) are contiguous, and every quote block falls inside its section heading's range. Unlike `en/`, §5 (`49～63`) already includes Bonagiunta's closing lines on the two styles (ll. 61–63).

#### Content
- **ll. 8–9**: `24.md` §1 does not quote or explain that *ella* / `その魂` is Statius, delaying his ascent for Virgil's sake (Oelsner on xix. 84).
- **ll. 28–33 (Ubaldino della Pila, Bonifazio, Marchese)**: §3 briefly names them (better than `en/`'s total omission), but provides no biographical/contextual notes and does not explain *rocco* (l. 30, the rook-shaped top of the Archbishop of Ravenna's pastoral staff).
- **l. 59 (`dittator`)**: §5 refers to `内なる「口述者」である愛`, whereas `24.txt` l. 59 uses `内で語り聞かせる者` (minor terminology discrepancy).
- **ll. 61–62**: §5 stops quoting at l. 60 and does not touch *a gradire oltre* / *non vede più da l'uno a l'altro stilo*.

#### Consistent with the references
- Piccarda (Par. 3), Martin IV (Tours, Bolsena eels, Vernaccia), Gentucca and the *benda*
- The Notary (Jacopo da Lentini), Guittone, *Donne ch'avete intelletto d'amore*, *dolce stil novo*
- Corso Donati (d. 1308), Forese's speed vs. Corso's dragged death
- The second tree and Eve, Centaurs (Ixion/cloud, Theseus), Gideon (Judges 7), the Beatitude (Matt. 5:6)

#### Priority
1. Fix the missing `」`/`「` around `彼は語り始めた。` in `24.txt` ll. 43–44 (and decide whether to merge ll. 48–49 into one speech).
2. Add a brief note in `24.md` §1 identifying `その魂` (ll. 8–9) as Statius delaying for Virgil, and in §3 explaining *rocco* (and updating `24.txt` l. 30 `司教杖`).
3. Polish `24.txt` l. 154 (`正しいだけを` -> `正しい分だけを` / `正しい程度だけを`).

### Status (2026-12-25)
- Applied commentary fixes to `24.md`:
  - §1: Added canonical quote block for ll. 7–9 and identified *ella* / `その魂` as Statius delaying his ascent for Virgil's sake (explaining the feminine Italian pronoun antecedent *ombra*).
  - §3: Added canonical quote block for ll. 28–33 and brief historical notes for Ubaldino dalla Pila, Archbishop Bonifazio Fieschi of Ravenna (explaining *rocco* as the rook-shaped pastoral staff ornament and bridging `24.txt`'s `司教杖`), and Messer Marchese degli Argugliosi of Forlì.
  - §5: Bridged `甘美な新しい文体` with `清新体` (for consistency with Canto 26), aligned `内で語り聞かせる者（*dittator*、「口述者」）` with `24.txt` l. 59, and noted Bonagiunta's closing lines (ll. 61–62, including the *a gradire* / *a guardar* variant).
- Pending (`24.txt`, not modified): quote delimiters around `彼は語り始めた。` (ll. 43–44) and speech break at ll. 48–49, `司教杖` nuance (l. 30), and `正しいだけを` -> `正しい分だけを` (l. 154).

## Canto 25

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/026-canto-25.md`)

Targets:
- [25.txt](25.txt)
- [25.md](25.md)

### Translation (`25.txt`)

#### Issues
- No major errors found.
- **ll. 116–117 «私は炎を恐れ、 / こちら側では火を、あちら側では下への転落を恐れていた。»**: redundant repetition of `炎を恐れ、` immediately followed by `こちら側では火を、`. Tighten to e.g. `私は恐れていた、 / こちら側では火を、あちら側では下への転落を。`.
- **ll. 24–25 «…あるまい」と彼は言った。 / 「また、おまえたちが身じろぎすると、»**: premature closing/reopening of Virgil's continuous speech (ll. 22–30) with no speaker change. The base Italian closes `»` at l. 24 without reopening `«` at l. 25, so this follows the corpus quirk, though keeping the continuation clear as one speech reads more smoothly (or adding `続けた。` if split).
- **ll. 94–96 «そのように、そこでは周りの空気が姿を整え、 / その空気に形を刻みつける、 / そこにとどまった魂が、自らの力によって。»**: grammatically intelligible (unlike `en/`'s broken sentence), but shifts the subject mid-sentence from `周りの空気が` (l. 94) to the inverted `魂が` (l. 96), which reads slightly bumpily on first pass.
- **ll. 70–71 «喜ばしく向き直り、 / …働きを喜んで、»**: minor repetition of `喜ばしく` / `喜んで` in consecutive lines.
- **l. 31 «永遠の真理を»**: for *la veduta etterna*. Slight interpretive paraphrase of "the eternal things he has seen / eternal vision" (clear, though slightly looser).
- **l. 133 «女たちと / 夫たちの名»**: for *donne … e mariti*; `妻たちと` would pair more naturally with `夫たちの`.
- **ll. 121, 128**: Latin (*Summae Deus clementiae*, *Virum non cognosco*) is translated into Japanese only (`25.md` §10 restores both in its quote blocks).
- **Punctuation consistency**: `25.txt` places periods outside `」` (`」。`) consistently, unlike `24.txt`, `27.txt`, and `28.txt` (`。」`). Also l. 31 uses `」、` followed by `。` before `「` on l. 32.

#### Variant readings (no problem; recorded for reference)
- **l. 36 «それは、おまえの言う『どうして』を照らす光となるだろう。»**: *ti fiero*. Oelsner reads *ti fieno*. Same sense.
- **l. 37 «渇いた血管に / 飲み取られることなく»**: *che poi non si beve*. Oelsner reads *mai* ("never"). The temporal *poi* is left implicit.
- **l. 56 «海の海綿のように。»**: *come spungo marino*. Oelsner reads *fungo marino* ("sea-fungus", Okey).
- **l. 106 «欲望が私たちを苦しめる»**: *ci affliggono*. Okey has "prick us".
- **l. 131 «エリケ»**: *Elice*. Standard Japanese transliteration (English uses "Helice").

#### Good points
- Cleanly solves the ll. 94–96 syntax that breaks in `en/` and `eo/`.
- Faithful scholastic precision on *fante* (l. 61), *sé in sé rigira* (l. 75), *in atto* (l. 84), and *la piaga da sezzo si ricuscia* (l. 139).

### Commentary (`25.md`)

#### Line ranges and gaps
- All section line ranges (`1～9`, `10～18`, `19～36`, `37～60`, `61～69`, `70～78`, `79～87`, `88～108`, `109～120`, `121～135`, `136～139`) are contiguous, and every quote block falls inside its section heading's range. Unlike `en/`, §3 (`19～36`) properly includes the call to Statius (ll. 28–33).

#### Content
- **l. 121 (the hymn)**: §10 quotes the Latin line `‘Summae Deus clementïae’` in the block quote (better than `en/`), but in prose refers only to `このラテン語の典礼賛歌`, without explaining its liturgical history (e.g., Oelsner's note on Urban VIII's 1631 revision to *Summae parens clementiae* and verse 3).
- **l. 128 (Mary)**: identifies Luke's Annunciation, though without the exact chapter/verse (`ルカによる福音書` 1:34).
- **Minor omissions vs. Oelsner**: Bestiaries' stork symbolism of obedience (ll. 10–12), Averroës's circle analogy for self-consciousness (l. 75), and Albertus Magnus on being in space by *circumscription* (l. 88).

#### Consistent with the references
- 2 p.m. astronomical time; Meleager and the mirror
- Aristotelian generation, the three souls, Averroës and the possible intellect
- Memory, intelligence, and will after death; Acheron and the Tiber
- Rainbow and flame; *Summae Deus clementiae*, Mary (Luke 1:34), Diana/Callisto (with appropriate caution regarding violence), chaste marriage
- Strong thematic link between embryonic formative power and aerial shade, and between opening food (*alimento*) and closing nourishment (*pasti*)

#### Priority
1. Remove the redundant `炎を恐れ、` in `25.txt` l. 116.
2. Add a short note in `25.md` §10 on the hymn's liturgical history/stanza (and cite Luke 1:34).
3. Optional polish: `25.txt` ll. 70–71 repetition, ll. 94–96 subject ordering, and l. 24–25 quote continuity.

### Status (2026-12-25)
- Applied commentary fixes to `25.md`:
  - §10: Expanded the note on *Summae Deus clementïae* (l. 121) to identify it as the traditional Saturday Matins hymn, note Pope Urban VIII's 1631–1632 Breviary revision (*Summae Parens clementiae*), and cite the third stanza's prayer for purity against lust (distinguishing the pre-1632 *caritatis ignibus* wording from the revised *flammis adure congruis... luxu remoto pessimo*).
  - §10: Added the exact scripture citation `『ルカによる福音書』（1章34節）` for *Virum non cognosco* (l. 128).
- Pending (`25.txt`, not modified): redundant `炎を恐れ、` (l. 116), optional polish on ll. 24–25 quote continuity, ll. 70–71 repetition, and ll. 94–96 subject ordering.

## Canto 26

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/027-canto-26.md`)

Targets:
- [26.txt](26.txt)
- [26.md](26.md)

### Translation (`26.txt`)

#### Issues
- **ll. 73–75 «「幸いなるあなた、私たちの境涯について / はじめに私に尋ねた魂が、ふたたび語り出した、 / よりよい死を迎えるための経験を積むとは。»**: missing `」` and `「` around the narrator tag *ricominciò colei che pria m'inchiese,* (`はじめに私に尋ねた魂が、ふたたび語り出した、`)! As written, the third-person narration sits inside Guido's direct quotation, and l. 76 continues his speech with no opening `「`. Should read `…境涯について」 / はじめに私に尋ねた魂が、ふたたび語り出した、 / 「よりよい死を迎えるための経験を積むとは。`.
- **l. 93 «最期に至る前に、心から悔いたからです。」»**: places `。` inside `」`, contradicting every other closing quotation in `26.txt` (ll. 24, 66, 111, 114, 132, 147 all place `。` outside `」`).
- **ll. 115–117 «「私があなたに示すこの人、 / この指で」と言って、前方の一つの魂を指した、 / 「この人こそ、母語の言葉を鍛える、より優れた匠でした。»**: ends the narrative interruption in l. 116 with a comma (`指した、`) before opening a new quote, and repeats `この人`.
- **ll. 140–147**: Arnaut's Occitan is translated smoothly into Japanese with nothing in `26.txt` marking the language shift (`26.md` §10 explains it well).
- **l. 126 «ついに真実が、幾人もの詩人を通じて彼を打ち負かすまでは。»**: *fin che l'ha vinto il ver con più persone*. Agrees with `en/` and `el/` ("more than one poet"). Note Okey's alternative reading "with most persons" (`eo/` agrees with Okey); both are debated scholarly readings.

#### Variant readings (no problem; recorded for reference)
- **l. 36 «おそらく、道筋やめぐり合わせを尋ね合うために。»**: *a spïar*. Oelsner reads *ad espiar*.
- **l. 75 «よりよい死を迎えるための経験を»**: *per morir meglio*. Oelsner reads *per viver meglio* ("for a holier life", Okey). Follows the base Italian cleanly.
- **l. 144 «私の待ち望む歓喜を見ています。»**: *lo joi*. Oelsner reads *lo jorn* ("the day", Okey). Follows the base Italian cleanly.

#### Good points
- Neutral `魂` for *colei* (l. 74) avoids a misleading feminine pronoun.
- `男女のあいだのものでした` (l. 82, for *ermafrodito*) is immediately clear to modern readers while `26.md` §5 quotes and explains the Italian term.
- Clean, evocative rendering of Arnaut's Occitan (ll. 140–147) and *affina* (l. 148).

### Commentary (`26.md`)

#### Line ranges and gaps
- All section line ranges (`1～15`, `16～27`, `28～51`, `52～75`, `76～90`, `91～105`, `106～114`, `115～126`, `127～138`, `139～148`) are contiguous, and every quote block falls inside its section heading's range. Unlike `en/`, the *ermafrodito* discussion (ll. 82–84) is properly placed inside §5 (`76～90`).

#### Content
- **ll. 76–78 (Caesar called "Regina")**: §5 refers to `カエサルが「女王」と呼ばれたという古代の逸話`, but does not explain the allusion to Nicomedes of Bithynia (Suetonius, *Caesar* 49; Uguccione da Pisa's *Magnae Derivationes*).
- **ll. 43–48 (the cranes)**: §3 briefly mentions cranes flying in opposite directions, without explaining the Rhipean mountains / desert sands (minor).
- **l. 59 (`donna è di sopra`)**: §4 carefully notes `通常ベアトリーチェを指すと解されます`, without mentioning the alternative identification with the Virgin Mary (Oelsner; minor).
- **ll. 94–96 (Lycurgus / Hypsipyle)**: §6 identifies Lycurgus and Hypsipyle, without naming the two sons (Thoas and Euneos) or citing Statius's *Thebaid* (minor).
- **ll. 118–119 (`prose di romanzi`)**: §8 wisely notes Arnaut probably wrote no prose romances; adding Oelsner's gloss (that Dante contrasts southern Occitan lyric with northern *langue d'oïl* romance) would sharpen the point.
- **Terminology consistency**: §6 writes `「清新体」、いわゆる dolce stil novo`, whereas `24.md` uses `「甘美な新しい文体」` without mentioning `清新体` (minor cross-canto inconsistency).

#### Consistent with the references
- Shadow reddening the flames; thirst redirected to truth; brief kiss and ants
- Sodom and Gomorrah, Pasiphaë, *ermafrodito* explained carefully
- Guinizzelli as poetic father; Lethe; Arnaut Daniel, Giraut de Bornelh (*quel di Lemosì*), Guittone
- The Paternoster in the cloister where Christ is abbot; Occitan language switch and *affina*

#### Priority
1. Fix the missing `」`/`「` around the narrator tag in `26.txt` ll. 73–75.
2. Explain Nicomedes of Bithynia in `26.md` §5 (ll. 76–78).
3. Normalize `26.txt` l. 93 (`。」` -> `」。`) and l. 116 (`指した、` -> `指した。` or tighter phrasing).

### Status (2026-12-25)
- Applied commentary fixes to `26.md`:
  - §5: Explained the allusion to King Nicomedes IV of Bithynia behind Caesar's Gallic triumph "Regina" taunt (ll. 76–78), citing Suetonius (*Divus Iulius* 49) and Uguccione da Pisa's *Magnae Derivationes*.
  - §6: Bridged `清新体` with `第24歌の「甘美な新しい文体」` for cross-canto consistency.
  - §8: Sharpened the `prose di romanzi` note (ll. 118–119) by contrasting southern Occitan lyric with northern French (*langue d'oïl*) prose romance (*De Vulgari Eloquentia* I.10).
- Pending (`26.txt`, not modified): quote delimiters around the narrator tag in ll. 73–75, period placement in l. 93 (`。」` -> `」。`), and l. 116 comma (`指した、`).

## Canto 27

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/028-canto-27.md`)

Targets:
- [27.txt](27.txt)
- [27.md](27.md)

### Translation (`27.txt`)

#### Issues
- No major errors found.
- **ll. 132–133 «お前は険しい道を抜け、狭い道を抜けたのだ。」 / 「お前の額を照らす太陽を見なさい。»**: unnecessary quote split with no intervening narration. The base Italian has neither `»` at l. 132 nor `«` at l. 133; this is one continuous speech by Virgil. Remove `」` at l. 132 and `「` at l. 133.
- **ll. 24–25 «…守れないことがあろう。」 / 「確かに信じなさい。»**: similar quote split inside Virgil's continuous speech (ll. 20–32). Here the base Italian closes `»` at l. 24 without reopening `«` at l. 25, so the split mirrors the corpus text, but keeping it open reads more naturally in Japanese.
- **ll. 8, 58**: Latin (*Beati mundo corde*, *Venite, benedicti Patris mei*) is translated into Japanese only (`27.md` §§2 and 6 quote the Latin).
- **l. 142 «王冠と司教冠をもって戴冠する。»**: slight tautology (`冠をもって戴冠する`), though solemn and faithful to *corono e mitrio*.
- **l. 24 / punctuation style**: rhetorical questions end in `。` rather than `？` (`守れないことがあろう。`, l. 44 `のか。`), consistent with the translation's house style across cantos; periods are consistently inside `」` (`。」`).

#### Variant readings (no problem; recorded for reference)
- **l. 32 «安心して入りなさい。»**: *entra sicuro*. Oelsner reads *oltre sicuro* ("onward come securely", Okey).
- **ll. 74–75 «さらに登る力も / 意欲も、私たちから奪っていたからだ。»**: *la possa del salir più e 'l diletto*. Oelsner reads *più che il diletto* ("the power, rather than the desire", Okey). Follows the base Italian cleanly.
- **l. 81 «安らかに休んでいる山羊たちのように、»**: *di posa serve*. Oelsner reads *poggiato serve*. Follows the base Italian cleanly.

#### Good points
- Clean, rhythmic rendering of the astronomical opening (ll. 1–5), Pyramus and Thisbe simile (ll. 37–42), Leah's song (ll. 100–108), and Virgil's farewell speech (ll. 127–142).
- `27.txt` l. 98 `野を` (*per una landa*) handles the setting smoothly.

### Commentary (`27.md`)

#### Line ranges and gaps
- All section line ranges (`1～6`, `7～15`, `16～33`, `34～45`, `46～57`, `58～69`, `70～93`, `94～108`, `109～123`, `124～138`, `139～142`) are contiguous, and every quote block falls inside its section heading's range.

#### Content
- **l. 6 (the last P and the wall of fire)**: Not mentioned. Oelsner supposes this angel strikes off the seventh and final P, and sees the terrace flame as doubling for the wall of fire around Eden (through which even Statius must pass). Since `24.md` §11 mentioned removing the P for gluttony, the omission here is noticeable.
- **l. 142 (crown and mitre)**: §11 explains the secular and ecclesiastical imagery as self-governance, but omits Oelsner's key citation of *De Monarchia* iii (5): in the state of innocence man would have needed neither Empire nor Church, which explains why Virgil can declare Dante both king and bishop of himself.
- **ll. 43–45 (Virgil's smile)**: §4 notes the smile as warm and human, but does not note Oelsner's point that Dante reacts to Beatrice's name with earthly love while Virgil appeals to a higher reality, giving the smile a touch of gentle pathos.
- **ll. 130 & 132 (*arte* pun)**: Not explained in §10 (unlike `en/`), though the two senses (`技` vs. `狭い`) are invisible in Japanese.
- **l. 97 (the three dreams)**: §8 discusses Leah and Rachel clearly, but does not mention that this is the third and final prophetic dream of *Purgatorio* (Cantos 9, 19, 27). Exact scripture refs (Matt. 5:8, 25:34) and a gloss on *Citerea* (Cythera, l. 95) could also be added (minor).

#### Consistent with the references
- Jerusalem/Ebro/Ganges geography and Purgatory sunset
- Matt. 5:8 (*Beati mundo corde*), Geryon, Pyramus and Thisbe, Matt. 25:34 (*Venite, benedicti Patris mei*)
- Goats and shepherds, night halting ascent, Leah and Rachel (Active and Contemplative Life)
- Temporal and eternal fire; Virgil's final speech

#### Priority
1. Add the *De Monarchia* iii.5 basis for *corono e mitrio* (l. 142) in `27.md` §11.
2. Add a note on the final P and Eden's wall of fire (l. 6) in `27.md` §1 or §2.
3. Remove the unnecessary quote split at `27.txt` ll. 132–133 (and consider keeping ll. 24–25 open as well).
4. Add a brief note on the *arte* wordplay (ll. 130/132) and Virgil's smile (ll. 43–45).

### Status (2026-12-25)
- Applied commentary fixes to `27.md`:
  - §1: Noted the removal of the seventh and final *P* (lust) by the angel at l. 6 and that the flame doubles as the wall of fire around Eden (through which even Statius must pass).
  - §§2 & 6: Added exact scripture citations (*Matt.* 5:8 and *Matt.* 25:34).
  - §4: Added canonical quote block for ll. 43–45 and explained the gentle earthly-vs-heavenly irony and pathos of Virgil's smile comparing Dante to a child won over by an apple.
  - §10: Explained the *arte* wordplay between l. 130 (*con ingegno e con arte*, "skill/art") and l. 132 (*fuor se' de l'arte*, "narrow/strait").
  - §11: Explained the dual imperial/spiritual reading of *te sovra te corono e mitrio* (l. 142) with reference to *De Monarchia* iii.5 (modern critical edition iii.4.14).
- Pending (`27.txt`, not modified): quote split at ll. 132–133 (and optional ll. 24–25).

## Canto 28

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/029-canto-28.md`)

Targets:
- [28.txt](28.txt)
- [28.md](28.md)

### Translation (`28.txt`)

#### Issues
- No major errors found.
- **ll. 97–99 «下の世界で生じる大気の乱れが、 / 水と大地から立ちのぼる蒸気による乱れが、 / 熱を追って、昇れるかぎり高く昇る、その蒸気による乱れが、»**: `乱れが` is repeated three times across three lines. Accurate in meaning, but wordy; tightening into one smooth clause would improve readability.
- **l. 20 «キアッシ» vs. `28.md` §1 «クラッセ»**: minor form inconsistency between the Italian form *Chiassi* in the translation and the Latin/modern form *Classis/Classe* in the commentary without bridging the two.
- **l. 80 «『デレクタスティ』の詩編»**: transliterated rather than translated; explained clearly in `28.md` §5.
- **Punctuation quirks**: `28.txt` places trailing commas *inside* closing quotes in ll. 46 (`進んできてください、」`), 76 (`笑っていることに、」`), and 85 (`「この水と、」私は言った、`), unlike `24.txt` (l. 88 `うちに」、`) and `25.txt` (l. 31 `解き明かすことを」、`). Also uses `。」` (inside) vs. `25.txt`/`26.txt` (`」。`).

#### Variant readings (no problem; recorded for reference)
- **l. 67 «彼女は向こう岸にまっすぐ立ち、微笑んでいた、»**: *da l'altra riva dritta*. Takes *dritta* as modifying *ella* ("upright") rather than *riva* ("the right bank opposite", Okey). Both readings are well attested.
- **l. 68 «その手で、色とりどりの花々を扱いながら、»**: *trattando più color*. Oelsner reads *traendo* ("gathering", Okey). Follows the base Italian cleanly.
- **l. 112 «すると、ほかの土地は»**: *l'altra terra*. Cleanly avoids `en/`'s misleading "the other earth".

#### Good points
- Smooth, musical rendering of the divine forest opening (ll. 1–21), Proserpina (ll. 49–51), and the closing exchange on the Golden Age (ll. 139–148).
- Faithful rendering of *arr'* (`保証`, l. 93), *si serra* (clarified as `門で閉ざされるところ`, l. 102), and *l'altra terra* (l. 112).

### Commentary (`28.md`)

#### Line ranges and gaps
- All section line ranges (`1～24`, `25～39`, `40～63`, `64～75`, `76～84`, `85～96`, `97～108`, `109～120`, `121～138`, `139～144`, `145～148`) are contiguous, and every quote block falls inside its section heading's range. Unlike `en/`, the Fall (ll. 94–96), the seeds (ll. 112–120), and Lethe/Eunoë (ll. 130–133) are all placed in matching sections.

#### Content
- **l. 40 (Matelda)**: §3 rightly urges caution against reducing her to a single allegory or historical figure, but does not mention the traditional identification with Countess Matilda of Tuscany (*Grancontessa*, 1046–1115) favored by Oelsner and early commentators.
- **l. 20 (Chiassi / Classe)**: §1 writes `クラッセ` without noting that `28.txt` translates `キアッシ` (*Chiassi*).
- **ll. 64–66 (Venus and Adonis)**: §4 mentions Venus struck by Cupid's arrow accidentally, without naming Adonis (minor).
- **ll. 130–132 (*non adopra*)**: §9 explains the paired necessity of Lethe and Eunoë well, without noting Oelsner's subtlety (reconciling this passage with Canto 33's immediate effect of Lethe by sifting evil memories from incidental good). Minor.
- **l. 80 (*Delectasti*)**: gives both Vulgate Ps. 91 and modern Ps. 92 (could add verse 4).

#### Consistent with the references
- *Inf.* 1 dark wood vs. divine forest; Classe pine wood, *bordone*, Aeolus
- Transparent dark Lethe; Proserpina and *primavera*; Venus; Xerxes and Leander (unlike `en/`, Xerxes is clearly explained)
- *Delectasti*; cross-reference to Statius in Canto 21; Primum Mobile air motion and plant *virtute*
- Lethe and Eunoë; Golden Age with *forse*; Virgil's and Statius's closing smile (with sensitive note on their differing fates)

#### Priority
1. Tighten the threefold `乱れが` repetition in `28.txt` ll. 97–99 and normalize the `、」` punctuation in ll. 46, 76, and 85.
2. Bridge `キアッシ` (`28.txt` l. 20) and `クラッセ` (`28.md` §1).
3. Briefly note the traditional Countess Matilda of Tuscany candidate in `28.md` §3 (and Adonis in §4).

### Status (2026-12-25)
- Applied commentary fixes to `28.md`:
  - §1: Bridged `キアッシ（原文 *Chiassi*、ラテン語・現代イタリア語ではクラッセ）` to match `28.txt` l. 20.
  - §3: Added the traditional identification of Matelda with Countess Matilda of Tuscany (*Grancontessa*, 1046–1115) alongside noting other proposed candidates (such as Mechthild of Magdeburg and figures from the *Vita Nuova*).
  - §4: Named Adonis (Ovid, *Metamorphoses* x) in the Venus/Cupid arrow comparison (ll. 64–66).
  - §5: Added verse 4 to the Psalm 92 citation (`とりわけ4節`).
- Pending (`28.txt`, not modified): threefold `乱れが` repetition (ll. 97–99) and `、」` comma placement (ll. 46, 76, 85).

## Canto 29

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/030-canto-29.md`)

Targets:
- [29.txt](29.txt)
- [29.md](29.md)

### Translation (`29.txt`)

#### Issues

No major errors found.

- **ll. 3, 51, 85–87**: the Latin/liturgical passages (*Beati quorum tecta sunt peccata*, *Osanna*, *Benedicta tue*) are translated into Japanese, so the switch into Latin is no longer visible in the verse alone. `29.md` quotes the Italian/Latin originals for ll. 3 and 85–87 and identifies their biblical sources.
- **l. 2 `«彼女は、それまでの言葉に続けてこう唱えた。»`** for *continüò col fin di sue parole*: literally "continued with the end of her words" (attaching Ps. 31 directly to the close of her Canto 28 speech). The rendering conveys the continuity cleanly; very minor.
- **l. 52 `«その美しい燭台の上には、炎が輝いていた。»`** for *Di sopra fiammeggiava il bello arnese*: *arnese* is a collective term ("the fair apparatus/array"); specifying `燭台` is a helpful gloss that stays faithful in sense.
- **ll. 103–104 `«その書の中に見いだすのと同じ姿で、／ここにもいた。»`**: omits an explicit subject (`それらは` / `四体の生き物は`), though it is clear from l. 100. Very minor.
- **ll. 115–116 `«ローマが、これほど美しい車で、／アフリカヌスやアウグストゥスを喜ばせたことがないばかりか、»`**: accurately renders *Non che Roma … rallegrasse … ma*, avoiding the ambiguity of English "Not that".
- Multi-tercet speech quotes (ll. 61–63, 85–87) are preserved as single continuous `「...」` blocks without premature splits.

#### Variant readings (no problem; recorded for reference)

- **l. 62 `«心を燃やし»`**: *sì ne l'affetto*. Oelsner prints *nell' aspetto* ("only for the vision", Okey). Follows the base text.
- **l. 67 `«水は、私の左側でその光を受け»`**: *imprendëa*. Oelsner prints *splendeva* ("Bright shone", Okey). Follows the base text.
- **l. 75 `«引き延ばされた旗のように見えた。»`**: *tratti pennelli* is a well-known crux ("trailing pennants" vs. "brush-strokes"). "Pennants" (`旗`) fits l. 79 *ostendali*.

#### Good points

- Clean, idiomatic Japanese handling of *Non che … ma* (ll. 115–117) and of the Aristotelian phrase `共通の知覚対象` (*obietto comun*, l. 47).
- Clear rendering of *tra la mezzana e le tre e tre liste* (l. 110).

### Commentary (`29.md`)

#### Line ranges and gaps

- All quoted blocks fall inside their section headings' line ranges (including ll. 55–57 inside §5 `43～66行`, fixing the out-of-range placement seen in the English memo).
- **§2 `10～24行` / §3 `25～30行`**: §2 discusses the east turn (ll. 10–12), Matelda's call (ll. 13–15), the light (ll. 16–21), and the melody (ll. 22–23a), but leaves *buon zelo* and the reproof of Eve (ll. 23b–24) unmentioned; those belong conceptually to §3 (`23～30行` would match better).
- **§4 `31～42行`**: ll. 31–36 (walking amid the "first-fruits" as the glow deepens into fire and chant) are passed over between §3 and the invocation of the Muses (ll. 37–42).
- **§5 `43～66行`**: ll. 58–60 (the bride simile) and ll. 64–66 (the white-clad followers) are not discussed here (white garments appear later in §7).
- **§6 `67～81行`**: ll. 67–69 (the mirror-like stream reflecting Dante's left flank) are not discussed.

#### Content

- **l. 75 (*tratti pennelli*)**: the commentary does not mention the crux between "pennants" and "paintbrushes".
- **l. 93 (green leaves of the four creatures)**: hope (Oelsner, citing 1 *Tim.* 1:1) is not mentioned. Minor.
- **ll. 109–111 (the wings between the bands)**: explained generally as harmony with the order of the Holy Spirit; Oelsner also quotes Butler's reading of mercy and justice/truth (*Pss.* 36 and 57). Optional addition.
- **l. 131 (purple robes of the cardinal virtues)**: not explained (Oelsner links purple to the Empire, cf. Canto 32.58–59).
- **l. 136 (Luke as physician)**: notes the tradition that Luke was a physician; Oelsner cites *Col.* 4:14 specifically. Very minor.

#### Consistent with the references

- Ps. 31/32, Eve's veil, Helicon (mountain and springs) and Urania
- Aristotelian common sensibles (*obietto comun*), seven candlesticks and seven gifts of the Holy Spirit, *Osanna*
- Delia, rainbow, ten paces = Ten Commandments
- 24 elders (Old Testament books via Jerome), four creatures (Ezekiel's four wings vs. John's six, Argus), chariot and griffin (two natures of Christ, *Song of Songs* white/ruddy)
- Scipio Africanus, Augustus, Phaethon (*Metamorphoses*)
- Three theological virtues (with 1 *Cor.* 13), four cardinal virtues (Prudence with three eyes)
- Luke (*Acts*), Paul (sword of martyrdom / *Eph.* 6), four Catholic Epistles, John asleep (*Revelation*), rose crowns vs. lilies

#### Priority

1. Optional minor additions: note the green leaves (l. 93), purple robes (l. 131), and the *tratti pennelli* crux (l. 75).
2. Minor boundary refinement: §2 ending at l. 22/23a vs. §3 starting at l. 23b.

---

### Status (2026-12-25)

Applied commentary fixes to `29.md` (`29.txt` and `MEMO.md` left untouched per scope rules; no quote blocks modified):
- Refined §2/§3 boundaries from `10～24行` / `25～30行` to `10～22行` / `23～30行` and noted *buon zelo* and the reproof of Eve (ll. 23–24) at the start of §3.
- Filled minor narrative gaps: the intensifying glow and chant (ll. 31–36) in §4, the bride simile (ll. 58–60) and white-clad followers (ll. 64–66) in §5, and the mirror-like river reflecting Dante's left side (ll. 67–69) in §6.
- Added the *tratti pennelli* interpretive crux (trailing pennants vs. paintbrushes/brush-strokes, l. 75) in §6.
- Added the traditional reading of the green leaves on the four beasts as **hope** (l. 93, cf. 1 *Tim.* 1:1) in §8.
- Added the reading of the cardinal virtues' purple robes (l. 131) as **charity** directing and perfecting them (alongside the imperial-purple link, cf. Canto 32.58–59), and aligned `勇気` → `剛毅` in §12 for consistency with Cantos 31–33.
- Cited *Col.* 4:14 for Luke as physician (l. 136) in §13.
- Verified: 14 sequential sections tiling `1..154` with fullwidth `～`, zero `〜` (U+301C), and all 105 quoted lines strictly within their section bounds.

## Canto 30

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/031-canto-30.md`)

Targets:
- [30.txt](30.txt)
- [30.md](30.md)

### Translation (`30.txt`)

#### Issues

No major errors found.

- **ll. 11, 17, 19, 21, 83–84**: all Latin passages (*Veni, sponsa, de Libano*, *ad vocem tanti senis*, *Benedictus qui venis!*, *Manibus, oh, date lilïa plenis!*, *In te, Domine, speravi* / *pedes meos*) are translated into Japanese, so the switch of language—and especially Virgil's own Latin line quoted at the moment he vanishes—is no longer visible in `30.txt` alone. `30.md` §2 quotes and explains the masculine *Benedictus* and the *Æneid* quote.
- **l. 19 `«来たるあなたに祝福あれ！»`**: the masculine Latin *Benedictus* addressed to Beatrice cannot be seen in the Japanese translation (though `30.md` §2 explicitly comments on it while printing the Latin line). Minor.
- **l. 115 `«この者は、その若いころ、»`** for *ne la sua vita nova*: a legitimate choice, though Oelsner argues for "new life" (the new life into which love led him, citing Dante da Majano) rather than "early life". `30.md` §7 explains both `若い時代` and the echo of the *Vita Nuova*.
- Multi-tercet speeches—especially Beatrice's continuous discourse in ll. 103–145—are properly kept inside a single pair of `「...」` without premature splits.

#### Variant readings (no problem; recorded for reference)

- **l. 72 `«後に控えさせている者のように»`**: *dietro reserva*. Oelsner prints *di retro serva*. No difference in sense.
- **l. 73 `«よくこちらを見なさい。»`**: *Guardaci ben!* Oelsner prints *Guardami ben* ("Look at me well", Okey). Follows the base text.
- **l. 95 `«それはまるで、…と言うようで、»`**: *par che se detto avesser*. Oelsner prints *più che se* ("more than if", Okey). Follows the base text.

#### Good points

- Natural reordering in ll. 40–42 (`それを感じるやいなや`) and clear neutral rendering of *altrui* (l. 126 `ほかのものに身を委ねました`), preserving the interpretive openness noted in `30.md`.
- Effectively distinguishes Dido's flame (*Æn.* iv) from Dante's love and tears for Virgil from tears of repentance.

### Commentary (`30.md`)

#### Line ranges and gaps

- All quoted blocks fall inside their section headings' line ranges.
- **§6 `82～105行` / §7 `106～117行`**: ll. 100–105 (Beatrice turning to the angels who "watch in the everlasting day") are not discussed in §6; they are introduced at the start of §7 (`ベアトリーチェは天使たちに向かって語りますが…神の永遠の光の中にいる天使たちは、事情をすでに理解しています`). Moving ll. 100–105 into §7 (`82～99行` / `100～117行`) would align headings and prose.
- **ll. 13–15 (the last trump) and ll. 58–60 (the admiral)**: neither simile is discussed.
- **l. 42 (first meeting before boyhood ended)**: Dante's ninth year (age 9, *Vita Nuova* ii) is not mentioned. Minor.
- **l. 52 (*quantunque perdeo l'antica matre*)**: the reference to Eve and the lost delights of Eden is passed over. Minor.

#### Content

- **l. 63 ("of necessity")**: notes that Dante explains the necessity of recording his own name, but omits the rule of *Conv.* i. 2 (a rhetorician may not speak of himself without necessary cause, cited by Oelsner).
- **l. 89 (`影を失う国`)**: Africa (where the sun reaches the zenith twice a year so vertical bodies cast no shadow, Antonelli/Oelsner) is not explained.
- **ll. 126–132 (*diessi altrui*)**: keeps the referent open (`別の女性たち、世俗的な欲望、知的な迷い`), which is appropriately cautious, though Oelsner's specific cross-references—Forese Donati (Canto 23) and the *donna gentile* (Philosophy in *Conv.* ii. 13)—are missing.
- **l. 134 (*in sogno*)**: mentions dreams generally without citing the final vision of the *Vita Nuova* (§ xl / ch. 39).
- **l. 19 (`男性形のラテン語が残されていることも含め`)**: accurate about the original Italian/Latin quoted right above it, though worth remembering readers consulting only `30.txt` cannot see the masculine form.

#### Consistent with the references

- Seven candlesticks and Empyrean ("first heaven"), *Song of Songs* 4:8, *Benedictus qui venis*, *Æn.* vi. 884
- White, green, red (theological virtues), Minerva's olive
- *Æn.* iv. 23 (Dido), sole occurrence of Dante's name in the *Commedia*, Ps. 30/31 (*In te, Domine, speravi*), Apennine snow
- *virtüalmente*, *vita nova*, 1290 / "second age" (*Conv.* iv. 24), false images of good, *Inf.* ii, Lethe and *scotto*

#### Priority

1. Add the missing context for the *donna gentile* / Forese (ll. 126–132) and the *Vita Nuova* dream (l. 134).
2. Discuss the two skipped similes (ll. 13–15, 58–60) and explain "the land that loses shadow" (l. 89) and *Conv.* i. 2 (l. 63).
3. Adjust the §6/§7 boundary to `82～99行` / `100～117行`.

---

### Status (2026-12-25)

Applied commentary fixes to `30.md` (`30.txt` and `MEMO.md` left untouched per scope rules; no quote blocks modified):
- Added the Last Judgment Resurrection simile (ll. 13–18) in §2 and clarified that the masculine *Benedictus qui venis!* comment refers to the Latin original quoted above (l. 19).
- Noted Dante's ninth year (*Vita Nuova* ii, l. 42) and Eve / lost delights of Eden (*l'antica matre*, l. 52) in §4.
- Added *Convivio* i. 2 on the rhetorical rule against naming oneself without necessity (l. 63) and the admiral simile (ll. 58–60) in §5.
- Refined §6/§7 boundaries from `82～105行` / `106～117行` to `82～99行` / `100～117行`.
- Explained "the land that loses shadow" (l. 89) as equatorial Africa, where vertical bodies cast no shadow twice a year, in §6.
- Expanded the *diessi altrui* note (ll. 126–132) in §8 with both the *donna gentile* / Philosophy (*Convivio* ii. 13) and the moral/worldly lapse linked to Forese Donati (Canto 23).
- Added the *Vita Nuova* dream/final vision reference (§39/§40 and §42 *mirabile visione*) for `in sogno` (l. 134) in §9.
- Verified: 10 sequential sections tiling `1..145` with fullwidth `～`, zero `〜` (U+301C), and all 73 quoted lines strictly within their section bounds.

## Canto 31

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/032-canto-31.md`)

Targets:
- [31.txt](31.txt)
- [31.md](31.md)

### Translation (`31.txt`)

#### Issues

- **l. 55 `«移ろいゆくものの最初の矢を受けたとき、あなたはこそ、»`**: ungrammatical Japanese particle stacking (`あなたはこそ`). Should be `あなたこそ、` (also copied verbatim into `31.md` §4).
- **l. 5 `«言いなさい、これが真実かどうかを。»`** for *dì, dì se questo è vero*: drops the emphatic repetition of *dì, dì*. Minor.
- **l. 98 `«われを清めたまえ»`** for *Asperges me*: translates the Latin into Japanese (as an imperative, losing the language shift, though `31.md` §8 prints `"Asperges me"` and cites Ps. 50/51).
- **ll. 143–145 `«あなたが現れたままの姿を描こうとするならば。…覆いを解いて姿を現したときの姿を。»`**: repeats `姿` closely in ll. 143 and 145, and renders *t'adombra* (l. 144, "overshadows/mirrors thee") as `あなたを包む`, softening the visual/theological echo slightly. Minor.
- Multi-tercet speeches (ll. 22–30, 34–36, 37–63, 106–111, 115–117) and interrupted quotes (ll. 1–6, 133–138) match the Italian `«...»` boundaries cleanly with no premature splits.

#### Variant readings (no problem; recorded for reference)

- **l. 51 `«今は土に散った、»`**: *so' 'n terra sparte*. Okey translates more freely ("scattered to dust"). Follows the base text.
- **l. 60 `«ほかの目新しいものであれ。»`**: *altra novità*. Oelsner prints *vanità* ("other vain thing", Okey). Follows the base text.
- **l. 96 `«小舟のように軽やかに、»`**: *lieve come scola*. Oelsner prints *spola* ("as a shuttle", Okey). Follows the base text.

#### Good points

- **l. 42 `«砥石の輪は、刃を鈍らせる向きに回るのです。»`**: explicitly translates *rota* as a grindstone, clearer than English `31.txt`.
- **l. 61**: clarifies *due o tre* [colpi] cleanly as `二度三度と矢を待つものです`.
- **l. 81**: exact theological terminology (`二つの本性を、一つの位格に備えた獣`).

### Commentary (`31.md`)

#### Line ranges and gaps

- All quoted blocks fall inside their section headings' line ranges (no out-of-range ll. 40–42 quote, unlike the English memo).
- **§1 `1～15行` / §2 `16～33行`**: Dante's faint `«sì»` (ll. 13–15) is discussed in §2 (`この直前、ダンテはようやく「はい」と答えます`), not §1. Likewise, Beatrice's questions in ll. 22–30 (ditches/chains and allurements) are summarized in §3 (`34～48行`) rather than §2. Better boundaries: `1～12行` / `13～21行` / `22～48行` (or note ll. 10–12 in §1).
- **§5 `58～66行` / §6 `67～84行`**: the simile of ashamed children (ll. 64–66) is introduced at the opening of §6 rather than in §5.
- **§6 `67～84行` / §7 `85～96行`**: ll. 82–84 (Beatrice surpassing her former self) are covered in §7, and Matelda's rescue/skiff simile (`Tiemmi, tiemmi!`, ll. 91–96) is not discussed in either §7 or §8.

#### Content

- **Intro line (`以下、引用の日本語訳は文脈に即した私訳です。`)**: inconsistent with the other four cantos (none carry this note), and the quoted passages match `31.txt` verbatim (including the typo `あなたはこそ` in l. 55).
- **ll. 43–45 (the Sirens)**: passed over without comment in §3. Minor.
- **ll. 70–72 (Iarbas and the uprooted oak)**: neither King Iarbas of Libya (*Æn.* iv. 196) nor the oak simile is explained.
- **l. 77 (`quelle prime creature`)**: not identified as the angels.
- **l. 116 (*li smeraldi*)**: Beatrice's eyes called "emeralds" (for their brightness, Oelsner) and l. 117 (*Vita Nuova* xxi) are not explained.
- **ll. 128–129 (the food that sates yet makes thirsty)**: nicely linked to biblical wisdom literature, though without the exact citation (*Ecclus.*/*Sirach* 24:21).
- **Minor cross-canto terminology**: §9 calls the cardinal virtues `賢慮・正義・剛毅・節制` (same as `33.md` §1), whereas `29.md` §12 uses `勇気` instead of `剛毅`.

#### Consistent with the references

- Confession and the grindstone, present things, first arrow, *pargoletta* left open, *Prov.* 1:17
- Beard as mark of adulthood, griffin (one person, two natures), *Asperges me* (Ps. 50/51)
- Nymphs and stars (linking back to Canto 1), eyes vs. smile (*seconda bellezza*), Parnassus, *Wisdom* 7:26 (`永遠の光の輝き`, an apt addition beyond Oelsner)
- Effective contrast with *Inf.* v's swoon (§7) and note that Matelda is not yet named in this canto (§8)

#### Priority

1. Fix **`あなたはこそ`** → **`あなたこそ`** in `31.txt` l. 55 and `31.md` §4.
2. Add explanations for Iarbas (ll. 70–72), the angels (*prime creature*, l. 77), and the emeralds (l. 116).
3. Refine §1–§2–§3 boundaries (`1～12` / `13～21` / `22～48`) and remove/standardize the intro line about `私訳`.

---

### Status (2026-12-25)

Applied commentary fixes to `31.md` (`31.txt` and `MEMO.md` left untouched per scope rules; quote blocks kept verbatim, including `31.txt` l. 55 `あなたはこそ`, which still awaits a `.txt` fix):
- Changed `私訳` → `試訳` in the introduction line.
- Refined §1/§2/§3 boundaries to `1～12行` / `13～21行` / `22～48行` (covering Dante's faltering voice and Lethe reminder in ll. 7–12 in §1) and §5/§6 boundaries to `58～63行` / `64～84行`.
- Mentioned the Sirens (ll. 43–45) in §3.
- Added the oak uprooted by the northern wind or the wind from the "land of Iarbas" (Libya/southern Africa, *Æn.* iv. 196, ll. 70–72) and identified *quelle prime creature* as the **angels** (l. 77) in §6.
- Added Matelda's rescue of Dante in Lethe like a light skiff (*Tiemmi, tiemmi!*, ll. 91–96) in §7.
- Explained *li smeraldi* (l. 116) as Beatrice's bright emerald-like eyes and cited *Vita Nuova* xxi (l. 117) in §9.
- Cited *Ecclus.* (*Sirach*) 24:21 [Vulgate 24:29] ("they that eat me shall yet be hungry") for ll. 128–129 in §11.
- Verified: 12 sequential sections tiling `1..145` with fullwidth `～`, zero `〜` (U+301C), and all 76 quoted lines strictly within their section bounds.

## Canto 32

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/033-canto-32.md`)

Targets:
- [32.txt](32.txt)
- [32.md](32.md)

### Translation (`32.txt`)

#### Issues

- **l. 105 `«あちらの世へ戻ったら、必ず書き記しなさい»`** for *ritornato di là, fa che tu scrive*: **major/clear mistranslation in nuance**. Spoken from Eden, *di là* means the world of the living ("when returned yonder", Okey). In Japanese, `あちらの世` strongly connotes the afterlife/world of the dead, contradicting `32.md` §6 (`地上へ帰り`). Suggest `あちらの世界へ戻ったら` / `地上の世へ戻ったら` / `現世へ戻ったら`.
- **ll. 136–137 `«残った部分は、土がしぶとく生い茂る、／雑草に覆われるように、あの羽に――»`** for *Quel che rimase, come da gramigna / vivace terra, da la piuma*: **broken/inverted Japanese syntax**. `土がしぶとく生い茂る、雑草` makes "soil" the subject of "grows lushly" and modifies "weeds". The Italian means "as vigorous/fertile earth is covered by couch-grass/weeds" (e.g., `肥沃な土がしぶとい雑草に覆われるように、`).
- **l. 6 `«…引き寄せていたのだ！――。»`**: awkward stacked punctuation (`！――。`) mirroring the Italian `—;`. Minor.
- **ll. 64–67**: `«…あれほど高くついた眼たちが。／手本を見ながら描く画家のように、»` splits the conditional clause with a full stop (`。`) after the nominal fragment `眼たちが。`, making the connection to `私も…描くだろう` choppy. Minor.
- **l. 72 `«起きなさい、何をしているのです！»`**: Latin *Surgi* (Christ's word, *Matt.* 17:7) is translated without marking. Minor.
- **l. 159–160 `«ついには森そのものが、私の眼から覆い隠した、»`**: shifts the subject from the giant (*di lui / fece scudo*) to the forest itself, softening the agency slightly though preserving the sense. Very minor.
- Multi-tercet speeches (ll. 43–45, 86–90, 100–105) are preserved as single continuous `「...」` blocks without premature splits.

#### Variant readings (no problem; recorded for reference)

- **l. 23 `«先を行く者たちが、»`**: *procedeva*. Oelsner prints *precedeva* ("in the van", Okey). Follows the base text.
- **l. 39 `«葉やほかの茂みが失われた樹を。»`**: *di foglie e d'altra fronda*. Oelsner prints *di fiori* ("of flowers", Okey). Follows the base text.
- **l. 66 `«見張り続けることが、»`**: *pur vegghiar*. Oelsner prints *più vegghiar* ("whose longer vigil", Okey). Follows the base text.
- **l. 94 `«まことの大地の上に»`**: *in su la terra vera* is a crux ("true earth" vs. "bare earth", Okey). Legitimate choice.

#### Good points

- **l. 48 `«こうして、すべての正義の種は守られる»`**: renders *d'ogne giusto* accurately as "all righteousness" (better than English `32.txt`).
- **l. 129**: clean rendering of *O navicella mia, com' mal se' carca!*

### Commentary (`32.md`)

#### Line ranges and gaps

- All quoted blocks fall inside their section headings' line ranges (the major shifts seen in the English memo for §1–§3 and §5–§8 have been fixed).
- **§4 `49～63行` / §5 `64～93行`**: ll. 61–63 (the incomprehensible hymn that induces sleep) are not discussed in §4; they are referenced only at the opening of §5 (`ダンテも聖なる歌を聞くうちに眠ります`). Better `49～60行` / `61～93行`.
- **§6 `94～111行` / §7 `112～117行`**: ll. 109–111 (the lightning simile introducing the Eagle) are not discussed in §6 and belong with §7 (`94～108行` / `109～117行`).

#### Content

- **ll. 40–42 (height of the trees of India)**: Virgil, *Georg.* ii. 122–124 (cited by Oelsner) is not mentioned. Minor.
- **ll. 52–57 (spring under Aries, behind Pisces / `celeste lasca`)**: the astronomical image is not explained.
- **ll. 58–60 (the colour between rose and violet)**: interprets it as Christ's blood/passion; Oelsner additionally reads it as the purple of the Empire (cf. Canto 29.131).
- **ll. 73–75 (the apple tree, `林檎の樹`)**: does not state that the tree represents Christ (*Song of Songs* 2:3), without which the Transfiguration simile loses its opening anchor.
- **ll. 136–141 (the second covering of feathers)**: notes that the eagle's feathers cover the damaged car like weeds, but omits Oelsner/Butler's historical reading (further gifts of territory by Pippin and Charlemagne).
- **l. 105 clash**: `32.md` §6 correctly interprets Dante's mission as returning to earth (`地上へ帰り`), clashing slightly with `あちらの世` in the quoted `32.txt` l. 105.

#### Consistent with the references

- Ten years' thirst, griffin's unruffled feathers, Adam and the tree of knowledge/justice
- Wood of the chariot-pole tied to the tree (Tree/Cross legend), Argus and Syrinx, Transfiguration (Moses, Elias)
- Heavenly Rome, Eagle (persecutions), Fox (heresies), Eagle's second descent (Donation of Constantine — accurately noted as a medieval forgery accepted in Dante's time)
- Dragon (carefully left open: Satan/schism/Islam), seven heads and ten horns (*Rev.* 17, seven capital sins), harlot and giant (Boniface VIII / Philip IV), Anagni (1303) and Avignon (1309)

#### Priority

1. Fix **`あちらの世へ戻ったら`** (l. 105) and **`土がしぶとく生い茂る、雑草に覆われるように`** (ll. 136–137) in `32.txt` (and update the quote of l. 105 in `32.md` §6).
2. Explain the apple tree = Christ (*Song of Songs* 2:3, ll. 73–75) and the spring/Aries image (ll. 52–57).
3. Clean up the `！――。` punctuation in `32.txt` l. 6 and adjust §4/§5 (`49～60` / `61～93`) and §6/§7 (`94～108` / `109～117`).

---

### Status (2026-12-25)

Applied commentary fixes to `32.md` (`32.txt` and `MEMO.md` left untouched per scope rules; quote blocks kept verbatim, including `32.txt` l. 105 `あちらの世`, while ll. 6, 105, and 136–137 still await `.txt` fixes):
- Cited Virgil, *Georgics* ii. 122–124 for the height of the trees of India (ll. 40–42) in §3.
- Refined §4/§5 boundaries from `49～63行` / `64～93行` to `49～60行` / `61～93行` and §6/§7 boundaries from `94～111行` / `112～117行` to `94～108行` / `109～117行`.
- Added the astronomical spring simile of the sun in Aries following Pisces (*celeste lasca*, ll. 52–57) and noted the imperial-purple reading of the blossom hue (ll. 58–60, cf. Canto 29.131) in §4.
- Explained that the **apple tree** (*melo*, ll. 73–75) symbolizes **Christ** (*Song of Songs* 2:3), anchoring the Transfiguration simile, in §5.
- Added the lightning simile introducing the Eagle (ll. 109–111) at the opening of §7.
- Added the historical reading of the second overgrowth of eagle's feathers (ll. 136–141) as further grants of territory and wealth by **Pippin and Charlemagne** following the Donation of Constantine (Butler/Oelsner) in §10.
- Verified: 13 sequential sections tiling `1..160` with fullwidth `～`, zero `〜` (U+301C), and all 79 quoted lines strictly within their section bounds.

## Canto 33

References:
- Temple Classics, Okey / Oelsner (`dante-la-el`: `texts/en-purgatorio/034-canto-33.md`)

Targets:
- [33.txt](33.txt)
- [33.md](33.md)

### Translation (`33.txt`)

#### Issues

- **ll. 136–137 `«読者よ、もし私に、もっと余地があったなら、／書き続けるための余地が、せめてその一端でも歌っただろう、»`**: **broken Japanese syntax**. Repeating `余地が` as a trailing phrase right before `せめてその一端でも歌っただろう` makes `余地` ("space") appear to be the subject of "would have sung". Suggest e.g. `読者よ、もし私に書き続けるためのもっと長い余地があったなら、私はせめてその一端でも歌っただろう、` (or setting off the apposition with a dash).
- **ll. 1, 10–12**: Latin passages (*Deus, venerunt gentes*, *Modicum, et non videbitis me*) are translated into Japanese. In ll. 10–12 the shift between Christ's Latin words and Beatrice's Italian address *sorelle mie dilette* disappears in `33.txt` (though `33.md` §2 explains it).
- **ll. 67–69 `«…むなしい思いが。／また、それらを喜ぶ心が、…»`**: the period (`。`) after l. 68 cuts off the inverted subject of the *se* conditional awkwardly before the second subject (`また、…`) and the main clause at ll. 70–72. Changing l. 68's `。` to `、` improves flow. Minor.
- **l. 43 `«一人の「五百十と五」が、»`**: minor typographical point—Japanese normally uses double brackets `『...』` for quotes nested inside `「...」`.
- **ll. 143–144 `«若い木々のように…新しい葉によって、新たに蘇った»`**: conveys the sense well, though using `若い` then `新しい` / `新たに` slightly softens the Italian triple repetition (*novelle / rinovellate / novella*). Very minor.
- Beatrice's long speech (ll. 31–78) and interrupted speeches (ll. 19–21, 85–90, 94–102) match the Italian `«...»` boundaries accurately without premature splits.

#### Variant readings (no problem; recorded for reference)

- **l. 74 `«石となり、石となったうえに染められている»`**: *impetrato*. Oelsner prints *impietrato*. No difference in sense.

#### Good points

- Clean, readable handling of the prophecy (DXV, Naiads) and of the *Lethe* paradox (ll. 94–102).
- `33.txt` l. 36 (`スープ`) matches the literal term, explained cleanly in `33.md` §4.

### Commentary (`33.md`)

#### Line ranges and gaps

- All quoted blocks fall inside their section headings' line ranges (the out-of-range ll. 52–54 quote seen in the English memo is fixed).
- **§2 `10～15行`**: ll. 13–15 (placing the seven virtues ahead and beckoning Dante, Matelda, and Statius behind) are not discussed in §2. Minor.
- **§8 `67～84行`**: the wax-and-seal simile (ll. 79–81) is passed over without discussion. Minor.

#### Content

- **l. 37 (the eagle without an heir)**: omits Oelsner's cross-reference to *Conv.* iv. 3 (Frederick II as "last Emperor of the Romans").
- **l. 43 (DXV / 515)**: omits any link to the *Veltro* prophecy of *Inf.* i.
- **ll. 62–63 (5,000+ years)**: cites *Par.* xxvi well, without Eusebius's breakdown (930 on earth + 4,302 in Limbo = 5,232 years). Very minor.
- **ll. 64–66 (height and inverted crown)**: clearly explained (unlike the English memo); omits only Oelsner's cross-reference to the trees of the gluttons in Canto 22.
- **l. 85 (*quella scuola*)**: thoughtfully balanced on philosophy/secular learning vs. not rejecting reason, though it omits Oelsner's specific argument that the "school" refers to **Virgil's** guidance (*Purg.* xxi. 33) rather than secular philosophy (Witte's view).
- **ll. 103–111 (noon and the shade like Alpine woods over cold streams)**: not discussed.
- **l. 112 (Euphrates and Tigris)**: links them to *Genesis*, omitting Oelsner's reference to Boethius (*De Cons. Phil.* v. metr. 1), who makes both rivers issue from one source.
- **l. 119 (Matelda)**: **does not note that this is the first and only time Matelda is named in the entire *Commedia***, even though earlier commentaries (Cantos 29–32) already use her name.

#### Consistent with the references

- Ps. 78/79, *John* 16:16, *Rev.* 17:8, the sops (*suppe*)
- The eagle and Constantine's gift, DXV / *dux*, Themis, Sphinx, and the medieval Ovid reading *Naiades* (for *Laiades*)
- Tree "twice despoiled" (Adam and the giant — covered cleanly, unlike the English memo), five thousand years, Elsa, Pyramus, pilgrim's palm-wreathed staff
- Primum Mobile (*ciel che più alto festina*), *Isa.* 55, Lethe's proof-by-forgetting paradox
- Lethe and Eunoë, bridle of art, triple *novella* echo, *stelle* closing all three canticles

#### Priority

1. Fix the broken syntax in `33.txt` ll. 136–137 (`書き続けるための余地が…歌っただろう`).
2. Add the note that **Matelda is named here for the first and only time** (l. 119), plus the skipped noon/Alpine-shade passage (ll. 103–111) and Boethius (l. 112).
3. Optional scholarly additions: the *Veltro* link (l. 43), *Conv.* iv. 3 / Frederick II (l. 37), and Oelsner's reading of *quella scuola* as Virgil's school (l. 85).

### Status (2026-12-25)

Applied commentary fixes to `33.md` (`33.txt` and `MEMO.md` left untouched per scope rules; quote blocks kept verbatim; `33.txt` ll. 68 and 136–137 still await `.txt` fixes):
- Noted the seven virtues walking ahead and Dante, Matelda, and Statius following behind (ll. 13–15) in §2.
- Added *Convivio* iv. 3 calling **Frederick II** the "last Emperor of the Romans" to explain the heirless eagle (l. 37) in §4.
- Linked the **DXV / 515** prophecy (l. 43) to the ***Veltro*** prophecy of *Inf.* i in §5.
- Cross-referenced the inverted tree of the gluttons in Canto 22 (ll. 64–66) in §7 and noted the wax-and-seal simile (ll. 79–81) in §8.
- Added **Oelsner's reading** of *quella scuola* (l. 85) as **Virgil's school / human reason** (*Purg.* xxi. 33) alongside Witte's philosophical reading in §9.
- Added the noon and Alpine-shade simile (ll. 103–111), cited **Boethius**, *De Cons. Phil.* v. m. 1, for Euphrates and Tigris rising from one fountain (l. 112), and explicitly noted that **l. 119 is the first and only time Matelda is named in the entire *Commedia*** in §11.
- Verified: 12 sequential sections tiling `1..145` with fullwidth `～`, zero `〜` (U+301C), and all 73 quoted lines strictly within their section bounds.
