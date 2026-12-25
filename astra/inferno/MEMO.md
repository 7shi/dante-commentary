# Review Memo

Review notes on the AI-generated Japanese translation (`astra/inferno/*.txt`) and commentary (`astra/inferno/*.md`), checked against older scholarly editions: Carlyle (`dante-la-el`: `texts/en/`) and Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/`). See also `dante-la-el/commentary/en/inferno/MEMO.md` for shared reference context. The commentary was fixed by them on 2026-12-25: each canto ends with a status of what was applied to it and what is still open. The translation (`*.txt`) has not been changed. The findings describe the text before the fixes, with its section ranges.

Note: the reference editions are 100+ years old, so scholarly consensus may have shifted. A difference from them is not necessarily an error.

Base text: the translations are made from the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), not from the text printed in the references. Where the readings differ (see `dante-la-el/glossary/variants.tsv`), the translation is judged by the base text.

## Cross-canto points

Points that run through the whole canticle. They are matters of consistency, not errors of single lines, and mostly not repeated in the sections of the cantos.

- **Closing quotation marks in the verse (`NN.txt`)**: most cantos place the full stop inside the closing bracket (`。」`), while Cantos 8, 9, 11, 12, 17 and 32 place it outside (`」。`), and Canto 7 has both.
- **Dialogue brackets (`「」` / `『』`) in the verse**: several continuous multi-tercet speeches (`«...»` in the base text) are split across lines by an extra `」` / `「` pair (e.g. 11:76–77, 19:54–55, 24:54–55, 24:139–140, 33:147–148), a few narrator tags (`rispuos' io`, `disse 'l mio duca`, etc.) sit inside `「...」` without closing/reopening brackets (e.g. 5:16–19, 5:114–116, 10:49–50, 12:128–129, 15:49–50, 15:79–80, 21:78–79, 31:67–69, 31:91–96), and some nested speeches use outer `「...」` instead of inner `『...』` (e.g. 18:61, 27:100–127, 32:116, 33:51–69).
- **Second-person pronouns and forms of address in the verse**: Virgil addresses Dante variously as `お前` (e.g. 1, 6), `おまえ` (e.g. 2, 3), `君` (4), and `あなた` (5); Dante addresses Virgil as `師` in most cantos and `先生` in others (e.g. 5, 6, 8).
- **Spelling of names and terms**:
  - Dis: `ディーテ` in Cantos 8, 9, 11, 12 and 34, `ディース` in the commentary on 10 (`10.md`).
  - Malebolge / Malebranche: `マーレボルジェ` (`18.txt`, `21.txt`, `29.txt`, most commentaries) vs. `マレボルジェ` (`24.txt`; commentaries on 21, 26, 27, 29); `マーレブランケ` (`21.txt`, `22.txt`, `33.txt`; commentaries on 22, 23) vs. `マレブランケ` (`23.txt`; commentary on 21).
  - Ulysses: `ウリッセ` (`26.txt`, `26.md`) vs. `ユリシーズ` (`27.md`).
  - Lucifer: `ルチフェロ` (commentaries on 11, 31–34) vs. `ルチフェル` (commentaries on 8, 34).
- **Latin in the verse**: 34:1 (*Vexilla regis prodeunt inferni*) is translated into Japanese in `34.txt`, as in `en/`, `el/` and `eo/`.

### Status (2026-12-25)

Applied to the commentary:

- Dis is `ディーテ` (`ディース` changed in `10.md`); Ulysses is `ウリッセ` (`ユリシーズ` changed in `27.md`); Lucifer is `ルチフェロ` (`ルチフェル` changed in `08.md`).
- `マーレボルジェ` and `マーレブランケ` / `マレボルジェ` and `マレブランケ` in the commentaries are aligned with each canto's `.txt`.

Not applied:

- Cross-canto variation between `マーレボルジェ` and `マレボルジェ` across cantos (left for the merge).

Still open (`*.txt` is not changed):

- Closing quotation marks (`。」` vs. `」。`), dialogue bracket splits/nesting, second-person pronouns and forms of address, and the Latin of 34:1 in the verse.

## Canto 1

References:
- Carlyle (`dante-la-el`: `texts/en/007-canto-01.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/002-canto-01.md`)

Targets:
- [01.txt](01.txt)
- [01.md](01.md)

### Translation (`01.txt`)

#### Issues
- **l. 32 «一頭の獣»** (*una lonza*): omits the specific animal name (leopard/lynx/ounce) and renders it as generic "beast", even though `01.md` §6 explicitly writes `豹に似た獣` and discusses `lonza`. By contrast, *un leone* (l. 45) is `一頭の獅子` and *una lupa* (l. 49) is `一頭の雌狼`. Using `獣` also blurs *lonza* with *fiera* (l. 42) and *bestia* (ll. 58, 88, 94).
- **l. 105 «フェルトロとフェルトロの間にあるだろう。»** (*e sua nazion sarà tra feltro e feltro*): follows the base text's lowercase *feltro*, but katakana `フェルトロ` suggests the Italian place-name element (*Feltre* / *Montefeltro*) rather than the cloth ("felt", Japanese `フェルト`). Since `01.md` §11 leaves both readings open, note the cloth sense clearly or align the wording.
- **l. 117 «その一人ひとりが、第二の死を求めて叫んでいる。»** (*ch'a la seconda morte ciascun grida*): commits to "longs for annihilation". As Oelsner notes (citing Rev. xx. 14), the line can also mean "bewails the second death (= damnation)". Not an error, but the ambiguity is worth flagging in `01.md`.
- **ll. 11–12 «その時…その時には。»**: minor tautological repetition of `その時` for *a quel punto* (l. 11); `眠気に満ちていた` (*pien di sonno*) is natural, though slightly everyday compared with `眠りに満ちていた`.
- **l. 50 «満載しているように見えた。»** (*sembiava carca*): accurate literally, though `満載` sounds slightly modern/mechanical for a starved wolf. Minor.
- **l. 86 «あなただけが、私に授けてくださった方なのです、»** (*tu se' solo colui da cu' io tolsi*): turns Dante's active borrowing (*tolsi*, "took/drew") into honorific `授けてくださった` ("bestowed upon me"). Smooth Japanese, slightly softens the agency. Minor.
- **l. 42 «あの華やかなまだらの毛皮を持つ獣に対して、»** (*di quella fiera a la gaetta pelle*): follows the base text's *a la gaetta pelle*, though pairing `よい望みを抱く` (l. 41) with `〜に対して` reads slightly stiffly. Minor.
- **ll. 107–108 «カミッラ / エウリュアロス…トゥルヌス…ニソス»**: minor orthographic mix of Latin/Italian forms (`カミッラ`, `トゥルヌス`) and Greek forms (`エウリュアロス`, `ニソス`). (Also note *Cammilla* becomes `カミラ` without `ッ` in `04.txt` l. 124.)

#### Variant readings (no problem; recorded for reference)
- l. 28: base text *posato un poco* (Carlyle reads *ebbi riposato*).
- ll. 42–43: base text *a la gaetta pelle* (Oelsner / Petrocchi; Carlyle reads *la gaietta pelle*, making the skin itself a cause of hope).
- l. 48 «震えている»: base text *tremesse* (Carlyle / Petrocchi; Oelsner reads *temesse*).
- l. 102 «苦しみのうちに»: base text *con doglia* (vs. *di doglia*).
- l. 105: base text lowercase *tra feltro e feltro* (both references capitalize *Feltro e Feltro*).

#### Good points
- **l. 2 «いる自分に気づいた。»**: accurately captures the reflexive *ri-* of *ritrovai* ("came to myself"), avoiding the common flattening criticized by Oelsner.
- **l. 5 «手ごわい»** (*forte*): captures "hard to traverse/endure" cleanly.
- **l. 85 «私が拠りどころとする作者»** (*autore*): matches `01.md` §9's gloss of authority/model.
- **l. 91–93**: handles the interrupted speech cleanly (`」と、` / narrative l. 92 / `「` at l. 93).
- **l. 103 «土地も金銭も»** (*terra né peltro*): renders *peltro* clearly by sense (and `01.md` §11 notes the literal tin-alloy meaning).
- **l. 106 «低きイタリア»** (*umile Italia*): accurately reflects the geographical Latin sense (*humilem Italiam*, *Aen.* iii. 522).
- **l. 118 «苦しみを受け入れている者たち»** (*contenti / nel foco*): thoughtful paraphrase matching `01.md` §12.
- **l. 131 «あなたの知らなかった»** (*conoscesti*): correct past tense (matching Carlyle's "knewest" over Oelsner's "knowest not").
- **l. 135 «あなたがそれほど悲惨だと語る者たち»** (*cui tu fai cotanto mesti*): matches Carlyle's note.

### Commentary (`01.md`)

#### Line ranges and gaps
- All 13 section ranges (`1..3` through `130..136`) are clean and contiguous, with **no out-of-range quotes**.
- **§11 (`100..111`)**: quotes ll. 100–111, including ll. 106–111, yet gives no discussion of **l. 100** (the she-wolf's alliances, traditionally read as Papal political alliances), **l. 106** (*umile Italia*, "low-lying" vs. "humble"/ironic), **ll. 107–108** (Camilla, Euryalus, Turnus, Nisus from the *Aeneid*), or **l. 111** (*invidia prima*, the devil's envy — Wisdom ii. 24, cited by Oelsner).
- **§5 (`22..30`)**: does not discuss the famous crux of l. 30 (*'l piè fermo sempre era 'l più basso*). Minor.
- **§8 (`61..78`)**: does not quote or discuss **l. 63** (*per lungo silenzio parea fioco*, Virgil's long neglect, noted by Oelsner).
- **§12 (`112..129`)**: does not quote or discuss **l. 117** (*seconda morte* ambiguity).
- **Omissions stressed by both references**:
  - **Jeremiah v. 6** as the biblical source of the three beasts (Oelsner calls it "obvious").
  - **Political allegory of the three beasts**: leopard = Florence, lion = Royal House of France, she-wolf = Papal Curia (only the moral reading is given; note also that the references identify the leopard as "Worldly Pleasure" rather than lust).
  - *Veltro* candidates: §11 names Can Grande della Scala (good), though omits Uguccione della Faggiuola and Benedict XI mentioned in the references.

#### Content
- **§6 vs. `01.txt` l. 32**: commentary discusses `lonza` as `豹に似た獣`, whereas `01.txt` l. 32 omits the species and renders it merely as `獣`.
- **§11 «フェルトロという粗い布»**: slightly awkward Japanese phrasing, since the coarse cloth in Japanese is `フェルト` rather than `フェルトロ` (which is the Italian noun/place-name form).
- **§8 «出生時にカエサルがローマの支配者だったということではありません»**: nuance worth noting — Dante himself treated Julius Caesar as the first Roman emperor (*Convivio* iv. 4–5; *De Monarchia*), as Carlyle stresses.
- **§12 Virgil's "rebellion"**: emphasizes that Virgil died before Christ (modern consensus, matching *Inf.* iv); Carlyle's older view held that Virgil foresaw Christ (Fourth Eclogue; *Purg.* xxii. 70–72) but relied on human wisdom. Scholarly shift, not an error.
- **§13 «聖ペテロの門» (l. 134)**: identifies it as the gate of Purgatory (matches both references; some also read it as the gate of Paradise).

#### Consistent with the references
- 1300, Dante aged 35, Jubilee year
- Sun in Aries at the Creation
- Virgil's dates (70–19 BCE) and *Aeneid* vi background
- *autore* as literary authority (*Convivio* iv. 6)
- Can Grande della Scala noted among *veltro* candidates
- Beatrice as the worthier guide
- Gate of St. Peter = Purgatory

#### Priority
1. Restore the specific animal name for *lonza* in `01.txt` l. 32 (aligning with `01.md` §6).
2. Expand `01.md` §11 to cover quoted ll. 100 and 106–111 (*umile Italia*, *Aeneid* figures, *invidia prima*), and add *fioco* (l. 63) in §8 and *seconda morte* (l. 117) in §12.
3. Consider adding Jeremiah v. 6 and the political allegory of the three beasts; clarify `フェルト` vs. `フェルトロ` in l. 105 / §11.

---

### Status (2026-12-25)

Applied to the commentary:
- §6: clarified that *lonza* refers to a leopard/lynx-like spotted beast (while noting the translation uses 「一頭の獣」); added Jeremiah v. 6 as the biblical source of the three beasts; added the political allegory (Florence, Royal House of France, Papal Curia) and the "worldly pleasure" reading of the leopard.
- §8: added canonical quote block for ll. 61–63 and discussed *per lungo silenzio parea fioco* (Virgil's long neglect); added the nuance that Dante treated Julius Caesar as the first Roman emperor (*Convivio* iv. 4–5; *De Monarchia*).
- §11: explained l. 100 (the she-wolf's alliances), l. 106 (*umile Italia*, *Aen.* iii. 522), ll. 107–108 (Camilla, Euryalus, Turnus, Nisus), and l. 111 (*invidia prima*, Wisdom ii. 24); clarified `フェルト` (coarse cloth) vs. `フェルトロ` (place-name reading Feltre/Montefeltro); added Uguccione della Faggiuola and Benedict XI among *veltro* candidates.
- §12: added canonical quote block for ll. 115–117 and flagged the ambiguity of *seconda morte* (Rev. xx. 14).

Not applied:
- §5: discussion of the crux in l. 30 (*'l piè fermo sempre era 'l più basso*) (optional minor item).
- §13: note on the minority reading of *la porta di san Pietro* (l. 134) as the gate of Paradise (optional minor item).

Still open:
- the translation points above (`01.txt` is not changed): l. 32 `一頭の獣` (*lonza*), l. 105 `フェルトロ` (*feltro*), l. 117 *seconda morte* commitment, ll. 11–12 `その時` repetition, l. 50 `満載`, l. 86 `授けてくださった`, l. 42 `〜に対して`, and ll. 107–108 mixed Latin/Greek name forms (`カミッラ` vs. `04.txt` l. 124 `カミラ`).

## Canto 2

References:
- Carlyle (`dante-la-el`: `texts/en/008-canto-02.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/003-canto-02.md`)

Targets:
- [02.txt](02.txt)
- [02.md](02.md)

### Translation (`02.txt`)

#### Issues
- **l. 18 «彼が何者であり、どのような人物であったかを»** (*e 'l chi e 'l quale*): refers the phrase to Aeneas himself rather than to what was to issue *from* him (Carlyle: "who and what should come from him"; Oelsner: the founder of Rome [*il chi*] and the Empire [*il quale*]). Some modern commentators do read it of Aeneas, so it is not necessarily an error, but it departs from both references and the common reading.
- **l. 116 «輝く目を、涙を浮かべながらこちらへ向けた。»** (*li occhi lucenti lagrimando volse*): interprets *volse* as "turned **toward me**", whereas both Carlyle and Oelsner translate "turned **away** her bright eyes weeping" (in sorrow/modesty, or back toward heaven). Worth flagging as an interpretive choice (consistent with `02.md` §10).
- **l. 98 «いま、あなたを信仰する者が、»** (*il tuo fedele*): *fedele* here means "faithful servant / devotee" (of St. Lucy as patron saint); `信仰する者` slightly overstates this as religious worship directed at Lucy rather than devotion/patronage. Minor.
- **l. 108 «海さえも及ばぬ、あの激流のほとりで»** (*su la fiumana ove 'l mar non ha vanto*): `のほとりで` ("on the bank of") shifts Dante slightly off the torrent itself (*su la fiumana* = "upon/in the flood"). Minor.
- **ll. 133–134 «なんと慈悲深い方でしょう。…なんと心優しい方でしょう。»** (*Oh pietosa colei… / e te cortese*): adds exclamations of degree (`なんと〜でしょう`) not strictly in the Italian (same minor shift as EN/EL/EO).
- **l. 24 «偉大なペトロ»** (*maggior Piero*): drops the comparative nuance ("greater/greatest Peter", distinguishing the Apostle from later popes). Minor.
- **l. 57 «このような言葉を。»** (*in sua favella*): slightly loose paraphrase (literally "in her speech/tongue/language"). Minor.
- **l. 128 «太陽の光を浴びると、»** (*poi che 'l sol li 'mbianca*): smooth, though omits the visual verb "whitens/brightens". Very minor.

#### Variant readings (no problem; recorded for reference)
- l. 17 «恵みを与えた»: base text *cortese i fu* (Oelsner / Petrocchi).
- l. 45 «臆病にむしばまれている»: base text *da viltade* (Oelsner / Petrocchi; Carlyle reads *la viltade*).
- l. 60 «この世が続くかぎり»: base text *mondo* (Petrocchi; both references read *moto*, though Carlyle notes *mondo* has good authority).
- l. 76 «おお、徳高き女性よ、ただあなたによってこそ、»: follows Petrocchi/Oelsner punctuation *di virtù, sola per cui* (Carlyle punctuates *di virtù sola*).
- l. 81 «ただ望みをお告げくだされば、それで十分です。»: follows Petrocchi's *più non t'è uo' ch'aprirmi il tuo talento* (both references read *uopo aprirmi* = "no need to tell me more", reversing the surface syntax).
- l. 55 «星にもまさって»: keeps singular *la stella* neutrally (Carlyle = Sun; Oelsner = stars in general).

#### Good points
- **l. 22 «そのローマも、その帝国も»** (*la quale e 'l quale*): cleanly resolves both relative pronouns (matches Carlyle's note).
- **ll. 35, 64**: handles the Italian pleonastic *non* correctly (`なりはしないかと恐れる`, `迷い…遅すぎたのではないかと`).
- **ll. 43–126**: remarkably clean three-level nested quotation marks (`「...」` Virgil, `『...』` Beatrice/Virgil inside Limbo, `――...――` Mary and Lucia).
- **l. 102 «私は、いにしえのラケルと並んで座っていました。»**: correctly makes Beatrice the one sitting.
- **l. 142 «険しく荒れた道»** (*alto e silvestro*): `荒れた` captures *silvestro* ("wild/savage") much better than literal "wooded".

### Commentary (`02.md`)

#### Line ranges and gaps
- All 12 section ranges (`1..6` through `139..142`) are clean and contiguous, with **no out-of-range quotes**. Unlike EN `02.md`, §3 (`10..27`) properly includes ll. 25–27, and §12 (`139..142`) nicely discusses `duca, segnore, maestro` (l. 140).
- **§3 (`10..27`)**: includes ll. 25–27 in its range, though does not quote or specifically gloss *di sua vittoria e del papale ammanto* (l. 27). Minor.
- **§4 (`28..42`)**: cites 2 Cor. xii, **omits the medieval *Vision of St. Paul*** (Oelsner stresses the apocryphal descent into Hell over 2 Cor. xii. 2). Also skips the mind-changing simile (ll. 37–42). Minor.
- **§9 (`94..114`)**: nicely covers Rachel (l. 102, contemplative life) and Lucia (sight/light), but **omits**:
  - **ll. 107–108** (*la morte … su la fiumana ove 'l mar non ha vanto*), annotated by both Carlyle (rivers of Hell do not reach the sea) and Oelsner (wood = spiritual death, torrent = three beasts / stormy life).
  - **Why Dante is *il tuo fedele* (l. 98)**: notes Lucy as patron saint of eyesight generally, without linking to Dante's own eye trouble (*Vita Nuova* §40; *Convivio* iii. 9, cited by Oelsner).
  - **l. 105** (*ch'uscì per te de la volgare schiera*). Minor.

#### Content
- **§2 *alto ingegno***: read as Dante's own poetic genius (common reading; neither reference annotates it).
- **§10 *volse*** (l. 116): consistent with `02.txt` ("turned toward me"); worth double-checking against the common "turned away" rendering of Carlyle and Oelsner.

#### Consistent with the references
- Evening of the first day; double warfare (*cammino* / *pietate*)
- Aeneas, father of Silvius, *Aeneid* vi
- Rome and Empire providentially ordained for Peter's seat (balanced with *De Monarchia*)
- "Chosen vessel" (Acts ix. 15)
- *sospesi* = Limbo
- Mary, Lucia, Beatrice as Mercy, Illumination, Revelation/Grace
- Rachel as Contemplative Life (*Purg.* xxvii. 104; *Par.* xxxii. 9)
- Flower simile and the three titles (l. 140)

#### Priority
1. Review `02.txt` l. 18 (*il chi e 'l quale*) and l. 116 (*volse* "toward me" vs. "away").
2. In `02.md` §9, add discussion of ll. 107–108 (*fiumana*) and Dante's eye trouble (*il tuo fedele*, l. 98).
3. Optional: mention the *Vision of St. Paul* in §4 and nuance l. 98 `信仰する者` / l. 108 `ほとりで`.

---

### Status (2026-12-25)

Applied to the commentary:
- §3: briefly noted l. 27 (*di sua vittoria e del papale ammanto*).
- §4: cited Acts ix. 15 and added the medieval *Vision of St. Paul* alongside 2 Cor. xii.
- §9: linked *il tuo fedele* (l. 98) to Dante's own eye trouble (*Vita Nuova*; *Convivio* iii. 9); noted l. 105 (*ch'uscì per te de la volgare schiera*); added canonical quote block for ll. 106–108 and discussed *su la fiumana ove 'l mar non ha vanto*.
- §10: noted the alternative reading of *volse* (l. 116) as turning her weeping eyes away rather than toward Virgil.

Not applied:
- §4: discussion of the mind-changing simile in ll. 37–42 (optional minor item).

Still open:
- the translation points above (`02.txt` is not changed): l. 18 *il chi e 'l quale*, l. 116 *volse* ("toward me" vs. "away"), l. 98 `信仰する者` (*il tuo fedele*), l. 108 `ほとりで` (*su la fiumana*), ll. 133–134 exclamations, l. 24 `偉大なペトロ`, l. 57 `このような言葉を`, and l. 128 `太陽の光を浴びると`.

## Canto 3

References:
- Carlyle (`dante-la-el`: `texts/en/009-canto-03.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/004-canto-03.md`)

Targets:
- [03.txt](03.txt)
- [03.md](03.md)

### Translation (`03.txt`)

#### Issues
No major errors found.
- **l. 12 «その意味は私には恐ろしく思われます。»** (*il senso lor m'è duro*): narrows the ambiguity of *duro* ("hard to understand" / "painful to bear") to `恐ろしく` ("frightening"), creating a slight mismatch with `03.md` §2, which writes `門の言葉を理解しかねるダンテに` ("Dante, unable to understand the gate's words"). Minor.
- **l. 34 «この惨めな嘆き――»** (*Questo misero modo*): paraphrases *modo* ("manner/condition") as `嘆き` ("lamentation") with an added dash and resumes with `このありさまにあるのは` in l. 35. Natural Japanese, slightly interpretive. Minor.
- **l. 54 «いかなる休止も許されないかのように見えた。»** (*che d'ogne posa mi parea indegna*): paraphrases *indegna* ("unworthy of any rest" / Carlyle: "scorn all pause"); `許されない` softens the disdainful nuance slightly. Minor.
- **l. 83 «年老いた髪を白くした»** (*bianco per antico pelo*): slightly redundant phrasing (`年老いた` + `白くした`). Very minor.

#### Variant readings (no problem; recorded for reference)
- l. 30 «つむじ風が吹くときの砂のように»: base text *quando turbo spira* (Petrocchi; Carlyle *il turbo*; Oelsner *a turbo*).
- l. 31 «惑いに包まれながら»: base text *d'error* (Carlyle / Petrocchi; Oelsner reads *d'orror*, "horror").
- l. 59 «見て、それと知った»: base text *vidi e conobbi* (Oelsner / Petrocchi; Carlyle reads *Guardai, e vidi*).
- l. 114 «自らを覆っていたものすべてを地上に見るまで»: matches *vede a la terra* (both references).
- l. 134 «そこに真紅の光がひらめいた»: base text *che balenò una luce vermiglia* (Oelsner / Petrocchi; Carlyle reads *E balenò d'una luce vermiglia*).

#### Good points
- **ll. 1–9**: solemn, rhythmic gate inscription; l. 8 accurately takes *etterno* adverbially (`私も永遠に存続する`).
- **l. 14 «あらゆる恐れ»** (*ogne sospetto*): accurate and idiomatic ("apprehension/mistrust/fear").
- **ll. 37, 62 «卑劣な一群» / «卑劣な者たちの一群»** (*cattivo coro* / *setta d'i cattivi*): more accurate for *cattivo* ("base, vile, wretched") than EN's "cowardly".
- **l. 64 «一度も真に生きたことがなく»** (*che mai non fur vivi*): brings out the ethical sense cleanly (matches `03.md` §7).
- **l. 66 «大きな蠅や蜂»** (*mosconi e ... vespe*): literally accurate (horseflies and wasps).
- **l. 121–122**: cleanly closes and reopens quotation marks around Virgil's tag.
- **l. 132 «思い出すだけで、今なお私の身を汗で濡らす»** (*la mente di sudore ancor mi bagna*): natural handling of *mente* as memory.

### Commentary (`03.md`)

#### Line ranges and gaps
- All 11 section ranges (`1..9` through `133..136`) are clean and contiguous, with **no out-of-range quotes**. (The boundary issues present in EN `03.md` are all resolved here.)
- **§1 (`1..9`)**: mentions "enduring created things" before Hell (ll. 7–8), but **does not identify them** — Oelsner annotates l. 8 as first matter, the angels, and the heavens (*Par.* vii. 130 ff.).
- **§8 (`70..111`)**: does not quote or discuss **ll. 100–105** (the souls changing color, gnashing teeth, and cursing God, parents, human race, and the place/time/seed of birth) or Charon's fiery eyes and oar (ll. 97–99, 109–111). Minor.
- **§4 (`31..42`)**: optional detail — Oelsner notes the neutral angels may reflect popular tradition such as the *Voyage of St. Brandan*.
- **§6 (`52..63`)**: balanced treatment of Celestine V (1294, Boniface VIII) and Pilate; optional detail — Carlyle notes Celestine's canonization (1313) and Oelsner notes other candidates (Esau, Vieri de' Cerchi).

#### Content
- **§2 vs. `03.txt` l. 12**: prose says `門の言葉を理解しかねるダンテに`, whereas `03.txt` l. 12 translates *duro* as `恐ろしく` ("frightening"). Align one with the other.
- **§8 «もっと軽い舟» (l. 93)**: read as anticipating the angel's boat to Purgatory (standard modern consensus; Carlyle only notes *Aen.* vi. 412). Good.
- **§11 (ll. 133–136)**: prudently leaves the cause/symbolism of the earthquake and crimson light open. Fair.

#### Consistent with the references
- Power, Wisdom, Love = Holy Trinity (ll. 4–6)
- *il ben de l'intelletto* = knowledge/vision of God (l. 18)
- Neutral angels not in the Bible (ll. 38–39)
- Celestine V as traditional but uncertain identification for l. 60
- *contrapasso* of the shifting banner and insects (ll. 52–54, 64–69)
- Acheron, Charon, and the autumn-leaves simile from *Aen.* vi
- Fear turning to desire under divine justice (ll. 124–126)

#### Priority
1. Reconcile `03.txt` l. 12 (`恐ろしく`) with `03.md` §2 (`理解しかねる`) for *duro*.
2. Add the identification of the "eternal things" in `03.md` §1 (ll. 7–8; Oelsner).
3. Optional: add brief comment on ll. 100–105 (cursing God and parents) in §8.

---

### Status (2026-12-25)

Applied to the commentary:
- §1: identified the "eternal things" created before Hell (ll. 7–8) as prime matter, angels, heavens, and elements (*Par.* vii. 130 ff.).
- §2: harmonized prose with `03.txt` l. 12 `恐ろしく` and explained the dual sense of *duro* ("hard to understand" / "painful, frightening to bear").
- §4: cited the *Voyage of St. Brandan* among extra-biblical traditions behind the neutral angels.
- §8: added canonical quote block for ll. 100–105 (souls changing color, gnashing teeth, cursing God, parents, humanity, and birth) and noted Charon's fiery eyes and oar (ll. 99, 109–111).

Not applied:
- §6: Celestine V's 1313 canonization and alternative candidates such as Esau or Vieri de' Cerchi (optional minor items).

Still open:
- the translation points above (`03.txt` is not changed): l. 12 `恐ろしく` (*duro*), l. 34 `嘆き` (*modo*), l. 54 `許されない` (*indegna*), and l. 83 `年老いた髪を白くした`.

## Canto 4

References:
- Carlyle (`dante-la-el`: `texts/en/010-canto-04.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/005-canto-04.md`)

Targets:
- [04.txt](04.txt)
- [04.md](04.md)

### Translation (`04.txt`)

#### Issues
- **l. 85 «慈愛ある師は語りはじめた。「»** (*Lo buon maestro cominciò a dire:*): **stray opening quote `「` at the end of l. 85** instead of the start of l. 86 (`«Mira colui con quella spada in mano,`). Move `「` to the beginning of l. 86.
- **l. 118 «そこで、つややかな緑の草地にまっすぐ立つ私に、»** (*Colà diritto, sovra 'l verde smalto*): *colà diritto* is normally an adverbial idiom ("right there"), and *sovra 'l verde smalto* modifies *mi fuor mostrati li spiriti magni* (the spirits were shown *on* the green sward), not Dante standing on it (ll. 115–116 just placed Dante and Virgil aside on an elevated spot).
- **ll. 51–52 «彼は、私の言葉に隠された意味を悟り、 / 彼は答えた。»**: minor awkward duplication of `彼は` across consecutive lines. Drop one.
- **l. 69 «半球状に、闇を押しのけている炎を。»** (*ch'emisperio di tenebre vincia*): turns *emisperio* (direct object: "which conquered a hemisphere of darkness") into an adverbial phrase (`半球状に`). Vivid and understandable, though slightly loose syntactically. Minor.
- **l. 124 «カミラ»** (*Cammilla*): minor spelling inconsistency with `01.txt` l. 107 (`カミッラ`) and with `04.md` §10 (`カミッラ`).
- **l. 141 «トゥッリウス»** (*Tulïo*): keeps the archaic name form rather than modernizing to `キケロ` (both references have "Tully"); acceptable, but `04.md` §11 never glosses `トゥッリウス` = Cicero.
- **Cross-canto register note (informational)**: Virgil addresses Dante as `君` in `04.txt` (ll. 31, 36, 77), vs. `お前` (`01.txt`, `06.txt`), `おまえ` (`02.txt`, `03.txt`), and `あなた` (`05.txt`). Consider unifying across cantos if desired.

#### Variant readings (no problem; recorded for reference)
- l. 36 «信仰への門»: base text *porta* (Carlyle / Oelsner / Petrocchi).
- l. 68 «私が眠りから覚めてから»: base text *di qua dal sonno* (Oelsner / Petrocchi; Carlyle reads *di qua dal sommo*, "within the topmost part").
- l. 95 «あの君主»: base text singular *di quel segnor* (= Homer; Carlyle / Petrocchi; Oelsner reads plural *di quei signor*).
- l. 141 «リノス»: base text *Lino* (Oelsner / Petrocchi; Carlyle reads *Livio*, "Livy").

#### Good points
- **l. 42 «希望を持たずに、願いのうちに生きている»** (*sanza speme vivemo in disio*): crisp and faithful.
- **l. 59 «イスラエルを、その父や子らとともに、»**: accurately renders *Israèl con lo padre e co' suoi nati* (Jacob, Isaac, twelve sons).
- **l. 102 «第六の一人»**: clear and natural.
- **l. 123 «鷹のように鋭い目をした»** (*con li occhi grifagni*): vivid and exact.
- **l. 151 «何ひとつ光るもののない場所»** (*ove non è che luca*): clean rendering.

### Commentary (`04.md`)

#### Line ranges and gaps
- All 13 section ranges (`1..12` through `148..151`) are clean and contiguous, with **no out-of-range quotes**.
- **§8 (`106..111`)**: discusses the seven walls and gates (liberal arts / virtues), **but omits the traditional allegorical reading of the *bel fiumicello* (l. 108) as Eloquence** (given by both Carlyle and Oelsner).
- **§10 (`121..129`)**: does not identify **Electra** (l. 121, mother of Dardanus, founder of Troy) or **Lavinia**, nor briefly gloss the Roman women (**Lucretia, Julia, Marcia, Cornelia**). (Lucius Junius Brutus vs. Marcus Brutus IS clearly distinguished — good.)
- **§11 (`130..141`)**: does not gloss **`トゥッリウス` = Cicero** (l. 141), **Dioscorides** (ll. 139–140), or Orpheus/Linus/moral Seneca.
- **§5 (`46..63`)**: optional detail — does not mention the *Gospel of Nicodemus* as the apocryphal source for the Harrowing of Hell.

#### Content
- **§10 «カミッラ» vs. `04.txt` l. 124 «カミラ»**: minor spelling mismatch.
- **§13 «静けさから震えへ、光から闇へという転換が、次の圏への移動を告げます。»** (ll. 150–151): interpretive nuance — Carlyle notes that *l'aura che trema* (l. 150) is the rest of Limbo *outside* the noble castle, trembling with sighs (echoing l. 27), rather than Circle 2 itself.

#### Consistent with the references
- Harrowing of Hell (Adam and Old Testament patriarchs; Virgil arriving in 19 BCE)
- Limbo's grief without torment, desire without hope
- Homer's supremacy, Horace, Ovid, Lucan
- Brutus (the Elder), Saladin, Aristotle as "master of those who know"
- Avicenna (Ibn Sina) and Averroes (Ibn Rushd, "the great commentary")

#### Priority
1. Move the stray `「` from the end of `04.txt` l. 85 to the start of l. 86, and fix l. 118 (*Colà diritto, sovra 'l verde smalto*).
2. Clean up duplicate `彼は` in `04.txt` ll. 51–52 and unify `カミラ`/`カミッラ`.
3. Add Eloquence for the stream (§8), gloss `トゥッリウス` = Cicero (§11), and clarify *l'aura che trema* (§13).

---

### Status (2026-12-25)

Applied to the commentary:
- §8: added the traditional allegorical reading of the *bel fiumicello* (l. 108) as Eloquence.
- §10: identified Electra (l. 121), Lavinia (l. 126), and the four Roman women (Lucretia, Julia, Marcia, Cornelia).
- §11: added canonical quote block for ll. 139–141 and glossed `トゥッリウス` = Cicero, Dioscorides, Orpheus, Linus, and moral Seneca.
- §13: clarified l. 150 *l'aura che trema* as the outer part of Limbo trembling with sighs (echoing l. 27), before entering the darkness of Circle 2.

Not applied:
- §5: mention of the *Gospel of Nicodemus* as apocryphal source for the Harrowing of Hell (optional minor item).

Still open:
- the translation points above (`04.txt` is not changed): stray `「` at end of l. 85 (move to start of l. 86), l. 118 (*Colà diritto, sovra 'l verde smalto*), duplicate `彼は` in ll. 51–52, l. 69 `半球状に`, l. 124 `カミラ` vs. `01.txt` / `04.md` `カミッラ`, and cross-canto register (`君` vs. `お前`/`おまえ`/`あなた`).

## Canto 5

References:
- Carlyle (`dante-la-el`: `texts/en/011-canto-05.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/006-canto-05.md`)

Targets:
- [05.txt](05.txt)
- [05.md](05.md)

### Translation (`05.txt`)

#### Issues
- **ll. 16–20 «「おお、この苦しみの宿へ来る者よと、…入口の広さに欺かれるな！」» (high priority, broken quote)**: missing closing `」` after `来る者よ` on l. 16, and missing opening `「` before `どう入るのか` on l. 19. Because of this, Minos's opening quote spans across the narrative lines 17–18 (*disse Minòs a me...*).
- **ll. 112–120 «「ああ、なんということだ…導いたのか！ / …私はこう話し始めた。フランチェスカ…許したのですか。」» (high priority, broken quote)**: missing closing `」` at the end of l. 114 (ending Dante's *Oh lasso* exclamation), and missing opening `「` before `フランチェスカ` on l. 116 (beginning Dante's address to Francesca). As written, the two separate speeches merge across narrative ll. 115–116.
- **l. 82 «欲しい思いに呼ばれた鳩たちが、»** (*Quali colombe dal disio chiamate*): `欲しい思い` sounds slightly colloquial/childish for *disio* ("desire/longing"); `慕う思い` or `恋しい思い` would fit the tone better. Minor.
- **l. 83 «翼を広げて動かさず、»** (*con l'ali alzate e ferme*): renders *alzate* ("raised/held aloft", base text) as `広げて` ("spread out"), which leans closer to the variant *aperte* (Carlyle). Minor.
- **ll. 101, 104 «私の美しい身体へと捕らえました。…この人の魅力へと、…捕らえました。»** (*prese … de la bella persona* / *mi prese del costui piacer*): `〜へと捕らえました` reads slightly like translationese; `〜ゆえに／〜によって…捕らえました` or `〜に心を捕らえました` is more idiomatic. Minor.
- **Cross-canto register note (informational)**: Dante calls Virgil `先生` (l. 50, matching Francesca's `あなたの先生` in l. 123 and `06.txt` l. 103), and Virgil addresses Dante as `あなた` (l. 52). Internal consistency within Canto 5 is good.

#### Variant readings (no problem; recorded for reference)
- ll. 64–67 «ヘレネを見よ。…アキレウスを見よ、…パリスを、トリスタンを見よ。»: base text 2nd-person *vedi* (Oelsner / Petrocchi, Virgil still speaking; Carlyle reads 1st-person *vidi*).
- l. 83: base text *alzate* (Oelsner / Petrocchi; Carlyle reads *aperte*).
- l. 96 «私たちのために静まっているあいだは»: base text *ci tace* (Oelsner / Petrocchi; Carlyle reads *si tace*).

#### Good points
- **l. 34 «崩れ落ちた岩場の前に»** (*davanti a la ruina*): clear, standard modern reading.
- **l. 52–54**: properly closes and reopens quotation marks around Virgil's tag.
- **l. 104 «この人の魅力»** (*del costui piacer*): standard modern *stilnovista* reading.
- **l. 133 «恋い焦がれた微笑みの口もと»** (*il disïato riso*): poetic and immediately clear.
- **l. 137 «私たちのガレオット»**: accurate and effective.

### Commentary (`05.md`)

#### Line ranges and gaps
- All 11 section ranges (`1..15` through `139..142`) are clean and contiguous, with **no out-of-range quotes**.
- **§6 (`88..99`)**: explicitly identifies **Ravenna** and quotes ll. 97–99 (improving on EN `05.md`).
- **§9 (`121..126`)**: discusses Virgil as *il tuo dottore* (l. 123), **but omits Boethius** (*Consolation of Philosophy* II, pr. 4), the literal source of *Nessun maggior dolore* stressed by both Carlyle and Oelsner (though Oelsner agrees *dottore* is probably Virgil rather than Boethius).
- **§3 (`25..49`)**: does not discuss *la ruina* (l. 34; Carlyle links it tentatively to the earthquake at Christ's death). Minor.
- **§4 (`50..72`)**: optional detail — does not note Dante's geographical confusion in l. 60 between ancient Asian Babylon (Semiramis) and medieval Egyptian Babylon (ruled by the Sultan), pointed out by Oelsner.
- **§1 (`1..15`)**: optional detail — does not cite *Aeneid* vi. 432 for Minos.

#### Content
- Very strong literary and ethical analysis throughout (distinguishing pilgrim vs. poet, *Amor* as subject shifting to *questi* at l. 136, Paolo's silence, and the sound pattern *caddi / corpo / cade*). No factual or interpretive errors found.

#### Consistent with the references
- Minos and tail-coiling
- *Contrapasso* of the storm; subordination of reason to appetite
- Semiramis (*libito / licito*), Dido, Cleopatra, Helen, Achilles, Paris, Tristan
- Historical background of Francesca, Paolo, Gianciotto Malatesta, Ravenna, and Caina
- Lancelot romance and Galeotto (Galehaut)

#### Priority
1. Fix the two broken quotation-mark pairs in `05.txt`: ll. 16–20 and ll. 112–120.
2. Add a mention of Boethius (*Consolation of Philosophy*) alongside Virgil in `05.md` §9.
3. Optional polish in `05.txt`: l. 82 `欲しい思い`, l. 83 `広げて` vs. *alzate*, and ll. 101/104 `へと捕らえました`; optional notes on *la ruina* (l. 34) and Babylon/Cairo (l. 60) in `05.md`.

---

### Status (2026-12-25)

Applied to the commentary:
- §3: noted *la ruina* (l. 34), traditionally linked to the earthquake at Christ's death.
- §4: noted the medieval conflation of ancient Mesopotamian Babylon with Egyptian Babylon/Cairo in l. 60.
- §9: cited Boethius (*Consolation of Philosophy* II, pr. 4) as the literal source of *Nessun maggior dolore* (ll. 121–123) alongside the discussion of Virgil as *il tuo dottore*.

Not applied:
- §1: citation of *Aeneid* vi. 432 for Minos (optional minor item).

Still open:
- the translation points above (`05.txt` is not changed): broken quotation marks in ll. 16–20 and ll. 112–120 (high priority), l. 82 `欲しい思い`, l. 83 `広げて` vs. *alzate*, and ll. 101/104 `へと捕らえました`.

## Canto 6

References:
- Carlyle (`dante-la-el`: `texts/en/012-canto-06.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/007-canto-06.md`)

Targets:
- [06.txt](06.txt)
- [06.md](06.md)

### Translation (`06.txt`)

#### Issues
No major errors found.
- **l. 2 «あの姻戚の二人への»** (*d'i due cognati*): accurate literal rendering, though slightly stiff (minor).
- **l. 22 «あの巨大な怪物ケルベロス»** (*Cerbero, il gran vermo*): softens *vermo* ("worm/reptile", echoed later for Lucifer in *Inf.* xxxiv. 108) to generic `怪物`. Minor.
- **l. 42 «私が死ぬ前に、お前は生まれていたのだから。»** (*prima ch'io disfatto, fatto*): clear meaning, though loses the wordplay *disfatto / fatto* ("undone / made"). Minor.
- **l. 111 «審判後には今よりも完全な存在になるのだ。»** (*di là più che di qua essere aspetta*): clear and complete (avoids the missing-subject error in EN `06.txt`), though flattens *aspetta* ("expects/awaits to be") into a simple future statement. Very minor.

#### Variant readings (no problem; recorded for reference)
- l. 18 «皮を剝ぎ»: base text *iscoia* (Carlyle / Oelsner *scuoia*).
- l. 73 «正しい者は二人いるが»: base text *e non vi sono intesi* (both references read *ma*; Japanese `が` works naturally in either case).
- l. 88 «お前があの甘美な世界に戻ったなら»: base text *quando tu sarai* (Oelsner / Petrocchi; Carlyle reads *se tu torni mai*).
- l. 115 «プルートス»: both references print "Plutus" (Oelsner notes Dante did not clearly distinguish Pluto and Plutus; `06.md` §9 explains this well).

#### Good points
- **l. 40–41**: cleanly closes and reopens quotation marks around the narrative tag.
- **l. 65 «田舎出の党派»** (*la parte selvaggia*): matches `06.md` §4 clearly.
- **l. 69 «今は日和見を決め込んでいる者»** (*che testé piaggia*): captures the nuance of *piaggiare* accurately.
- **l. 96 «彼らに敵対する権威»** (*la nimica podesta*): faithful literal rendering, explained accurately in `06.md` §8.
- **Mutual register**: Dante and Ciacco use `お前` symmetrically, while Dante uses `先生` for Virgil (`お前` in reply) — internally consistent.

### Commentary (`06.md`)

#### Line ranges and gaps
- **§1 (`1..12`) quotes ll. 19–21 (OUT OF RANGE — critical build bug)**: the second quote block in `06.md` §1 (`> 19 Urlar li fa la pioggia come cani;` through `> 21 volgonsi spesso i miseri profani.`) falls **outside** §1's declared range (`1～12行`), inside §2's `13～33行`. Because `templates/build.py` silently drops any quote block whose lines fall outside the section heading's `X..Y` range, ll. 19–21 will be silently omitted in the rendered output. Fix by moving that quote block and its accompanying paragraph into §2 (`13～33行`, e.g., retitling §2 to include the sinners howling under the rain).
- All remaining section ranges (`2: 13..33` through `9: 112..115`) are contiguous with no out-of-range quotes.
- **§5 (`73..78`)**: states that the identity of the "two just" is uncertain (fair); Oelsner notes the traditional guess of Dante and Guido Cavalcanti. Optional detail.
- **§6 (`79..87`)**: notes Arrigo's identity is uncertain; optional detail — Oelsner mentions the old commentators' guess of Arrigo de' Fifanti (co-conspirator with Mosca).

#### Content
- **§1 prose vs. `06.txt` l. 4**: prose quotes `「新たな責め苦と、新たに責め苦を受ける者たち」`, whereas `06.txt` l. 4 actually reads `「新たな責め苦と、新たに苦しむ者たち」`. Minor wording mismatch.
- **§8 (`94..111`)**: clearly identifies *la nimica podesta* as Christ the Judge (improving on EN `06.md`).

#### Consistent with the references
- Cerberus (*Aen.* vi. 417) and earth replacing the Sibyl's honeyed cake (*Aen.* vi. 420)
- Ciacco's uncertain biography and traditional "pig" etymology
- White vs. Black Guelfs (Cerchi / Donati), "rustic faction", "three suns" (1300–1302), Boniface VIII, Charles of Valois (1301)
- Farinata (*Inf.* x), Tegghiaio and Rusticucci (*Inf.* xvi), Mosca (*Inf.* xxviii), Arrigo
- Aristotelian-scholastic principle of bodily resurrection and perfection (ll. 106–111)
- Pluto / Plutus overlap (l. 115)

#### Priority
1. Fix the out-of-range quote block in `06.md` §1 (move ll. 19–21 and its paragraph into §2, or adjust section boundaries).
2. Align the brief l. 4 quotation in `06.md` §1 prose with `06.txt` l. 4.
3. Optional: note the traditional Dante/Cavalcanti guess for l. 73 (§5) and Arrigo de' Fifanti (§6).

### Status (2026-12-25)

Applied to the commentary:
- §1/§2 (build fix): moved the out-of-range ll. 19–21 quote block and its accompanying paragraph from §1 (`1～12行`) into §2 (`13～33行`) in chronological order between ll. 13–18 and ll. 25–27, and updated §2's heading.
- §1: harmonized the brief prose quotation of l. 4 with `06.txt` (`新たな責め苦と、新たに苦しむ者たち`).
- §5: noted the traditional identification of the "two just" (l. 73) as Dante and Guido Cavalcanti.
- §6: noted the old commentators' guess of Arrigo de' Fifanti for Arrigo (l. 80).

Still open:
- the translation points above (`06.txt` is not changed): l. 2 `姻戚の二人`, l. 22 `怪物` (*vermo*), l. 42 *disfatto/fatto* wordplay, and l. 111 *aspetta*.

## Canto 7

References:
- Carlyle (`dante-la-el`: `texts/en/013-canto-07.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/008-canto-07.md`)

Targets:
- [07.txt](07.txt)
- [07.md](07.md)

### Translation (`07.txt`)

#### Issues
- **ll. 46–47 «頭を覆うものを持たない、この者たちは聖職者だった、 / すなわち髪の覆いを欠く者たちで、»**: *coperchio / piloso* is rendered twice (first vaguely as `頭を覆うものを持たない`, then glossed as `すなわち髪の覆いを欠く者たちで`), making the syntax unnecessarily redundant. Minor.
- **l. 52 «むなしい考えを抱いているな。»**: for *Vano pensiero aduni:*, the sentence-final `な` reads ambiguously in modern Japanese between an observation ("What a vain thought you entertain") and a mild prohibition ("Do not harbor a vain thought"). Minor.
- **l. 69 «その手に握っているとは»**: softens *tra branche* ("between her claws/clutches"). Minor.
- **l. 91 «これほど激しく責め立てられている者なのだ»**: drops the crucifixion image of *posta in croce* ("placed on the cross"). Minor.
- **l. 103 «暗い紫の色よりも、なお黒かった»**: for *persa*; Carlyle (citing *Conv.* iv. 20) defines *perso* as purple-black with black prevailing. Acceptable, though slightly lighter than "purple-black". Minor.
- **l. 105 «険しい道を下り始めた。»**: for *per una via diversa*; captures harshness, but drops the nuance "strange / dreadful" (compare *Inf.* 6.13). Minor.
- **l. 111 «怒りに傷ついた顔をしていた。»**: for *con sembiante offeso*; blurs an angry/indignant expression with a face passively hurt by anger. Minor.
- **Closing quotation punctuation inconsistency**: `」。` is used in ll. 6, 39, 48, 51, 66, 69, 99, while `。」` is used in ll. 12 and 126. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 6 «妨げることはできない»: *non ci torrà* (base text / Petrocchi). Carlyle reads *non ci terrà*; Oelsner reads *non ti torrà* ("hinder thee").
- l. 12 «傲慢な反逆の暴挙»: *superbo strupo*. Both old references translate "proud adultery" (citing *Ezek.* xxiii. 37 and *Rev.* xii. 7); modern scholarship treats *strupo* (metathesis of *stupro*) as "violation / rebellion".
- l. 106 «ステュクスという名の沼へと流れ込む、»: *In la palude va* (base text / Petrocchi). Both references read *Una palude fa* ("makes a Marsh").

#### Good points
- l. 20 «異様な苦しみと刑罰» nicely captures the Dantean sense of *nove*.
- l. 24 «輪になって踊らねばならない» accurately renders *riddi*.
- l. 27 «胸の力で重い物を転がしていた» and l. 128 «ぬかるみ» (*mézzo*) are exact.
- l. 123 «心の内に、倦怠の煙を抱えていた» cleanly renders *accidïoso fummo* and aligns with `07.md` §7.

### Commentary (`07.md`)

#### Line ranges and gaps
- All section line ranges (`1～15`, `16～42`, `43～60`, `61～66`, `67～96`, `97～116`, `117～126`, `127～130`) are clean, contiguous, and contain all of their quote blocks. (Unlike `en/07.md`, the §2/§3 boundary is properly aligned.)
- **l. 87 *li altri dèi*** (`ほかの神々`): not explained in §5. Carlyle cites *Conv.* ii. 5 (angelic Intelligences called "gods and goddesses" by the Gentiles). Minor gap.
- **ll. 98–99** (every star that rose when Virgil set out is now sinking — past midnight, six hours into the journey; stressed by both references): not mentioned in §6. Minor gap.
- **l. 84 *come in erba l'angue***: the Virgilian echo (*Ecl.* iii. 93 *latet anguis in herba*) is not noted in §5. Minor gap.

#### Content
- Prose matches `07.txt` throughout (including `superbo strupo` as violent rebellion in §1 and *accidïoso fummo* in §7).
- §7 gives a balanced treatment of *accidïoso*, acknowledging both traditional *acedia* and repressed/sullen anger.
- §3 accurately explains the *sconoscente* / *conoscenza* wordplay and the symbolism of closed fists vs. shorn hair at the resurrection.

#### Consistent with the references
- Unsolved meaning of *Pape Satàn* (l. 1); Plutus/Pluto overlap
- Archangel Michael (*Rev.* xii), Charybdis, Aristotelian moderation, clerical avarice
- Closed fist vs. shorn hair at resurrection (ll. 56–57)
- Fortune as minister of providence (Boethius, angelic Intelligences)
- Styx, wrathful vs. submerged sullen / *acedia*

#### Priority
1. Clean up the redundant phrasing in `07.txt` ll. 46–47 and unify closing quotation punctuation (`」。` vs `。」`).
2. Add brief notes in `07.md` on `li altri dèi` (l. 87) and the elapsed time at ll. 98–99.

---

### Status (2026-12-25)

Applied to the commentary:
- `07.md` §5: added canonical quote block for ll. 82–87 and brief notes on *come in erba l'angue* (l. 84, echoing Virgil *Ecl.* iii. 93 *latet anguis in herba*) and *li altri dèi* (l. 87, angelic Intelligences moving the celestial spheres, cf. *Conv.* ii. 5).
- `07.md` §6: added canonical quote block for ll. 97–99 and a brief note explaining the elapsed-time cue (past midnight, roughly six hours after the evening departure in *Inf.* 2).

Still open:
- `07.txt` ll. 46–47: redundant double rendering of *coperchio / piloso* (`頭を覆うものを持たない` + `すなわち髪の覆いを欠く者たちで`).
- `07.txt` l. 52: ambiguous sentence-final `な` in `むなしい考えを抱いているな。`.
- `07.txt` l. 69: `その手に握っているとは` softens *tra branche* (claws/clutches).
- `07.txt` l. 91: `これほど激しく責め立てられている者なのだ` drops the crucifixion image of *posta in croce*.
- `07.txt` l. 103: `暗い紫の色よりも、なお黒かった` slightly lightens *persa* (purple-black).
- `07.txt` l. 105: `険しい道を下り始めた。` drops the "strange / dreadful" nuance of *per una via diversa*.
- `07.txt` l. 111: `怒りに傷ついた顔をしていた。` blurs *con sembiante offeso* (angry/indignant).
- `07.txt` closing quotation punctuation inconsistency: `」。` (ll. 6, 39, 48, 51, 66, 69, 99) vs. `。」` (ll. 12, 126).

## Canto 8

References:
- Carlyle (`dante-la-el`: `texts/en/014-canto-08.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/009-canto-08.md`)

Targets:
- [08.txt](08.txt)
- [08.md](08.md)

### Translation (`08.txt`)

#### Issues
No major errors found.

- **ll. 52, 70 «先生»**: Dante addresses Virgil as `先生` here, whereas elsewhere in this batch (`07.txt`, `09.txt`, `11.txt`) he uses `わが師よ` / `師よ` for *Maestro*. Minor register shift.
- **l. 127 «死を告げる銘文»**: for *la scritta morta* ("dead / somber inscription" over the gate of the realm of the dead); `死を告げる` shifts it slightly toward "announcing death". Minor.
- **ll. 97–98 «七度にもとどまらず、»**: literal rendering of *più di sette*, which is an idiom for "many times" (not glossed in `08.md`). Minor.

#### Variant readings (no problem; recorded for reference)
- None noted.

#### Good points
- l. 62 «その激しやすいフィレンツェ人の魂は» accurately captures the old Italian sense of *bizzarro*.
- l. 81 «「降りろ」と叫んだ。「ここが入り口だ」。» handles the subject and embedded speech smoothly.
- Virgil's multi-tercet speech (ll. 44–51) stays open without premature `」`/`「` splits.

### Commentary (`08.md`)

#### Line ranges and gaps
- All section line ranges (`1～12`, `13～24`, `25～30`, `31～45`, `46～66`, `67～81`, `82～103`, `104～114`, `115～120`, `121～130`) are clean, contiguous, and contain all of their quote blocks.
- **ll. 97–98 *più di sette***: does not note that "more than seven times" is an idiom for an indefinite number (as Boccaccio / Carlyle note). Minor.

#### Content
- Prose aligns cleanly with `08.txt` (including *bizzarro* explicitly explained in §5 and `meschite` carefully contextualized in §6).
- **Cross-canto transliteration note**: `08.txt` / `08.md` use `ディーテ` (consistent with Cantos 9, 11, 12), whereas `10.md` uses `ディース`.

#### Consistent with the references
- Tower flame signals, Phlegyas (Apollo and Coronis, *Aen.* vi. 618)
- Dante's living body weighing down the boat (*Aen.* vi. 413)
- Filippo Argenti (Adimari family), *Luke* 11:27, *contrapasso* of wrath
- City of Dis and *meschite* ("mosques"), fallen angels
- Harrowing of Hell and the unbarred outer gate (ll. 124–126), coming heavenly messenger

#### Priority
1. No urgent issues. Optionally unify `Maestro` vocative register (`先生` vs `師よ`) and harmonize `ディーテ` / `ディース` across cantos (see Canto 10).

---

### Status (2026-12-25)

Applied to the commentary:
- `08.md` §6: harmonized `ルチフェル` → `ルチフェロ` (kept `冥界神ディス` as-is).
- `08.md` §7: added canonical quote block for ll. 97–99 and a brief note explaining that `七度にもとどまらず` (*più di sette*) is an idiom for "many times / countless times" rather than a literal count.

Still open:
- `08.txt` ll. 52, 70: vocative `先生` for *Maestro* differs in register from `わが師よ` / `師よ` used in neighboring cantos.
- `08.txt` l. 127: `死を告げる銘文` shifts *la scritta morta* slightly toward "announcing death" rather than "dead / somber inscription".
- `08.txt` ll. 97–98: `七度にもとどまらず` renders *più di sette* literally (now glossed in `08.md` §7).

## Canto 9

References:
- Carlyle (`dante-la-el`: `texts/en/015-canto-09.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/010-canto-09.md`)

Targets:
- [09.txt](09.txt)
- [09.md](09.md)

### Translation (`09.txt`)

#### Issues
No major errors found.

- **l. 115 «墓々があたり一面に、まだら模様を作っているように、»**: *varo* means "uneven / varied" (surface broken up by tombs); `まだら模様` ("mottled pattern") slightly flattens the 3D unevenness. Minor.
- **Closing quotation punctuation**: `09.txt` omits the trailing `。` after closing `」` throughout (e.g., ll. 9, 18, 33, 54, 57, 75, 99, 126, 131), differing from `07.txt` and `08.txt`. Minor stylistic inconsistency across cantos.

#### Variant readings (no problem; recorded for reference)
- l. 54 «テセウスの侵入を、十分に罰しておかなかったのが悪かった»: *mal non vengiammo* (base text / Petrocchi). Both old references read *mal noi vengiammo* ("Badly did we avenge").
- l. 80 «その者は歩いて、»: modern reading of *al passo* ("at a walking pace"). Both old references read "at the ferry / passage".

#### Good points
- l. 84 «ただそのわずらわしさにだけ、うんざりしているようだった。» accurately renders *angoscia* here as annoyance/discomfort.
- l. 94 «あの御意志に逆らって蹴り返すのか。» faithfully keeps the Biblical echo of *recalcitrare* (*Acts* 9:5 / 26:14).
- Multi-tercet speeches (e.g., Virgil's ll. 19–33) are properly kept open across tercets.

### Commentary (`09.md`)

#### Line ranges and gaps
- All section line ranges (`1～15`, `16～36`, `37～51`, `52～60`, `61～63`, `64～84`, `85～90`, `91～105`, `106～126`, `127～133`) are clean, contiguous, and contain all of their quote blocks. (Unlike `en/09.md`, §2/§3 properly groups Erichtho's lines 25–27 within §2's `16～36`.)

#### Content
- Prose matches `09.txt` throughout.
- §9 smoothly bridges `09.txt`'s `クアルナロ湾` / `ポーラ` with modern `クヴァルネル湾` / `プーラ`.
- §10 responsibly avoids overgeneralizing the Epicurean *contrapasso* to all heretics in Circle 6.

#### Consistent with the references
- *Tal* (l. 8) as Beatrice (agrees with Carlyle), Erichtho (*Pharsalia* vi; Dante's invention for Virgil's descent)
- Megaera, Alecto, Tisiphone, Proserpina, Medusa, Theseus and Pirithous
- Address to the reader ("sound intellects", ll. 61–63)
- Heavenly messenger, Hercules and Cerberus (*Aen.* vi. 395)
- Cemeteries at Arles and Pola (Quarnero), heresiarchs and followers

#### Priority
1. No urgent issues. Optionally harmonize sentence-final quotation punctuation (`」` vs `」。` / `。」`) across cantos.

---

### Status (2026-12-25)

Applied to the commentary:
- No commentary changes needed (`09.md` line ranges, terminology, `ディーテ`, geographical notes, and Epicurean *contrapasso* scoping are all clean and consistent with `09.txt`).

Still open:
- `09.txt` l. 115: `まだら模様` slightly flattens the 3D unevenness of *varo*.
- `09.txt` closing quotation punctuation: trailing `。` after `」` is omitted throughout (e.g. ll. 9, 18, 33, 54, 57, 75, 99, 126, 131), differing from `07.txt` and `08.txt`.

## Canto 10

References:
- Carlyle (`dante-la-el`: `texts/en/016-canto-10.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/011-canto-10.md`)

Targets:
- [10.txt](10.txt)
- [10.md](10.md)

### Translation (`10.txt`)

#### Issues
- **ll. 49–50 «「追い払われても、彼らはあらゆる場所から帰ってきましたと、 / 私は彼に答えた。一度目にも、二度目にも。»**: missing closing `」` after `帰ってきました` and missing opening `「` before `一度目にも`. As punctuated, the narrative tag `私は彼に答えた。` falls inside Dante's spoken quotation. (Compare correctly split tags at ll. 77 and 101–102.) Should be `「……帰ってきました」と、 / 私は彼に答えた、「一度目にも、二度目にも。` — this error is also copied verbatim into `10.md` §4.
- **ll. 92–93 «フィレンツェを滅ぼしてしまおうという案を、 / ただ一人、公然とあの町を守ったのは。»**: broken Japanese syntax that inverts the meaning. The particle `を` on `案を` attaches directly to `守った` (literally "defended the proposal to destroy Florence"), and `ただ一人` in l. 93 duplicates `私だけだった` in l. 91. Should be restructured (e.g., `フィレンツェを滅ぼしてしまおうと皆が認めたあの場で、 / 公然とあの町を守ったのは。`). Also copied verbatim into `10.md` §8.
- **l. 119 «フェデリーコ二世»**: Italian form in `10.txt` vs German form `フリードリヒ二世` in `10.md` §10. Minor transliteration inconsistency.

#### Variant readings (no problem; recorded for reference)
- l. 1 «ひっそりとした小道»: *secreto calle* (base text / Oelsner / Petrocchi). Carlyle reads *stretto calle* ("narrow path").
- l. 63 «おそらく、あなたのグイドが軽んじた方のもとへ。»: reads *cui* as referring to **Beatrice** (widely supported in modern scholarship), whereas both old references (and `dante-la-el` `en/10.txt`) refer *cui* to Virgil. `10.md` §5 transparently explains both readings.

#### Good points
- ll. 82, 94 cleanly render the optative *se* subjunctive constructions (`帰れるようにと願うが`, `安らぎが訪れますように`).
- l. 135 «ある谷へと通じる小道» renders *fiede* clearly and naturally.
- Multi-tercet speeches (ll. 10–18, 22–27, 94–99, 100–108, 110–114) remain cleanly open across tercets.

### Commentary (`10.md`)

#### Line ranges and gaps
- All section line ranges (`1～9`, `10～21`, `22～42`, `43～51`, `52～63`, `64～72`, `73～84`, `85～93`, `94～108`, `109～129`, `130～136`) are clean, contiguous, and contain all of their quote blocks.
- **Cross-canto / intra-canto naming inconsistencies**: intro and §1 use **`ディース`**, whereas Cantos 8, 9, 11, and 12 use **`ディーテ`**; §10 uses **`フリードリヒ二世`**, whereas `10.txt` l. 119 uses **`フェデリーコ二世`**.
- **Minor historical gaps**: does not mention that Guido Cavalcanti was Farinata's son-in-law (stressed in both Carlyle's and Oelsner's Arguments), or Cardinal Ottaviano degli Ubaldini's notorious saying ("If I have a soul, I have lost it for the Ghibellines," noted by Carlyle).

#### Content
- §4 and §8 reproduce the two quote/syntax errors from `10.txt` (ll. 49–50 and ll. 92–93).
- §5 thoughtfully presents both the Beatrice and Virgil readings of *cui* (l. 63).
- Historical dates (1248, 1260, 1300, 1302, ~1304) are accurate and well-framed.

#### Consistent with the references
- Epicurus and denial of the soul's immortality, Valley of Jehoshaphat (*Joel* iii)
- Farinata degli Uberti, Guelf expulsions (1248, 1260), Montaperti and Empoli
- Cavalcante de' Cavalcanti, Guido Cavalcanti (alive in spring 1300), *ebbe*
- Proserpina = Moon, 50 months → ~1304
- Foresight of the damned vs. ignorance of the present (ll. 100–108)
- Emperor Frederick II and Cardinal Ottaviano degli Ubaldini (ll. 119–120)
- Beatrice and Cacciaguida (*Par.* xvii) for ll. 130–132

#### Priority
1. Fix the broken syntax in `10.txt` ll. 92–93 (`案を……守ったのは`) and sync the quote in `10.md` §8.
2. Fix the missing `」`/`「` around `私は彼に答えた。` in `10.txt` ll. 49–50 and sync the quote in `10.md` §4.
3. Unify `ディース` → `ディーテ` (`10.md` intro, §1) and `フリードリヒ二世` / `フェデリーコ二世` (`10.md` §10 vs `10.txt` l. 119).

---

### Status (2026-12-25)

Applied to the commentary:
- `10.md` intro & §1: harmonized `ディース` → `ディーテ` to match Cantos 8, 9, 11, and 12.
- `10.md` §5: added the historical note that Guido Cavalcanti was Farinata's son-in-law (married to his daughter Beatrice).
- `10.md` §10: harmonized `フリードリヒ二世` with `10.txt` l. 119 as `フェデリーコ二世（神聖ローマ皇帝フリードリヒ二世）` and added Cardinal Ottaviano degli Ubaldini's traditional saying ("If I have a soul, I have lost it for the Ghibellines").

Not applied:
- `10.md` §4 (ll. 49–50) and §8 (ll. 92–93) quote blocks were left verbatim to match `10.txt` until the source translation is updated (commentary quote translations must not diverge from `10.txt`).

Still open:
- `10.txt` ll. 49–50: missing closing `」` after `帰ってきました` and opening `「` before `一度目にも` (putting `私は彼に答えた。` inside Dante's speech); sync `10.md` §4 once fixed.
- `10.txt` ll. 92–93: broken syntax (`案を……守ったのは`) inverting the meaning and duplicating `私だけだった` with `ただ一人`; sync `10.md` §8 once fixed.

## Canto 11

References:
- Carlyle (`dante-la-el`: `texts/en/017-canto-11.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/012-canto-11.md`)

Targets:
- [11.txt](11.txt)
- [11.md](11.md)

### Translation (`11.txt`)

#### Issues
- **ll. 76–77 «すると師は私に言った。「なぜそれほど、」 / 「お前の知性は、いつもの道から逸れてしまうのだ。»**: unnecessary mid-sentence `」` / `「` split caused by omitting `disse,` from l. 77. Should be kept open across the line break (`「なぜそれほど、 / お前の知性は、……`).
- **l. 22 «悪意» vs l. 82 «悪徳»**: both translate *malizia*. Contextual distinction between general malice and Aristotelian *kakia* is understandable, though worth keeping in mind. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 90 «神の報復が彼らを打ち据えるのかが»: *la divina vendetta* (base text / Petrocchi). Both old references read *la divina giustizia* ("Divine Justice").

#### Good points
- ll. 103–104 «人間の技は、できるかぎり自然に従う、 / 弟子が師に従うように。» reads smoothly and accurately (cleaner than `en/11.txt`'s awkward "that that").
- l. 44 «賭博にふけり、持てる財産を使い尽くす者も» accurately renders *biscazza e fonde*.
- ll. 58–60 cleanly enumerate all the lower-circle fraud categories.

### Commentary (`11.md`)

#### Line ranges and gaps
- All section line ranges (`1～9`, `10～21`, `22～33`, `34～39`, `40～45`, `46～51`, `52～60`, `61～66`, `67～90`, `91～96`, `97～111`, `112～115`) are clean, contiguous, and contain all of their quote blocks. (Unlike `en/11.md`, ll. 91–93 sit properly in §10's range `91～96`.)
- **§12 «「コーロ」»**: explains the Italian wind name *Coro*, whereas `11.txt` l. 114 already translates it as `北西風の方角` without keeping the name `コーロ`. Minor.
- **Minor reference gaps**: §3 omits **Cicero (*De Officiis* i. 13)** for the *forza*/*frode* distinction; §9 and §11 omit specific book/chapter citations (*Nicomachean Ethics* vii. 1, *Physics* ii. 2, *Genesis* ii. 15 / iii. 19); §12 says "dawn is near" without giving the approximate hour (~4 a.m., ~2 hours before sunrise).

#### Content
- Prose matches `11.txt` consistently (both use `ディーテ` for *Dite*).
- §1 appropriately flags the historical uncertainty surrounding Pope Anastasius II and Photinus (including possible confusion with Emperor Anastasius I).
- §3's summary table is clear and accurate.

#### Consistent with the references
- Pope Anastasius II and Photinus
- Three rings of violence (against others, self, God), Sodom and Cahors
- Simple fraud vs. treachery (single vs. double bond of love)
- Aristotle's *Nicomachean Ethics* and *Physics*, *Genesis*, usury
- Pisces and Wain (dawn approaching)

#### Priority
1. Remove the spurious mid-sentence `」` / `「` split in `11.txt` ll. 76–77.
2. Minor: align the `コーロ` gloss in `11.md` §12 with `11.txt` l. 114 (`北西風の方角`), and optionally add exact citations to Cicero / Aristotle / *Genesis*.

---

### Status (2026-12-25)

Applied to the commentary:
- `11.md` §3: added citation to Cicero, *De Officiis* i. 13 for the *forza* / *frode* distinction.
- `11.md` §9: added specific citation `（第7巻第1章）` for Aristotle's *Nicomachean Ethics*.
- `11.md` §11: added specific citations for Aristotle's *Physics* `（第2巻第2章）` and *Genesis* `（第2章15節、第3章19節）`.
- `11.md` §12: clarified `コーロ` (*Caurus*) as corresponding to `訳の「北西風の方角」` and gave the approximate hour (`夜明け前の午前4～5時頃`, roughly two hours before sunrise). Note: astronomically, Pisces (*i Pesci*) rises on the eastern horizon while the Wain (*'l Carro*) lies over *Coro* (northwest), so the commentary states that accurately.

Still open:
- `11.txt` ll. 76–77: spurious mid-sentence `」` / `「` split caused by omitting `disse,` from l. 77.
- `11.txt` l. 22 vs. l. 82: *malizia* rendered as `悪意` vs. `悪徳` (minor contextual distinction).

## Canto 12

References:
- Carlyle (`dante-la-el`: `texts/en/018-canto-12.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/013-canto-12.md`)

Targets:
- [12.txt](12.txt)
- [12.md](12.md)

### Translation (`12.txt`)

#### Issues
- **ll. 128–129 «煮えたぎる血は、しだいに浅くなっているが、 / ケンタウロスは言った。承知しておくがよい、»**: missing closing `」` after `浅くなっているが` (or before `ケンタウロスは言った`) and missing opening `「` before `承知しておくがよい`. As punctuated, the narrative tag `ケンタウロスは言った。` falls inside Nessus's spoken quotation. Should be `煮えたぎる血は、しだいに浅くなっているが」と、 / ケンタウロスは言った、「承知しておくがよい、`.
- **l. 72 «フォロス»**: transliteration mismatch with `12.md` §5, which writes **`ポロス（Folo）`**.

#### Variant readings (no problem; recorded for reference)
- l. 49 «ああ、盲目の貪欲よ、狂った怒りよ、»: *O cieca cupidigia e ira folle* (base text / Carlyle / Petrocchi). Oelsner reads *e ria e folle*.
- l. 111 «オビッツォ・ダ・エステ。»: follows the standard historical spelling *Obizzo* (consistent with `12.md` §8 `オビッツォ二世・デステ`), whereas the base Italian spells *Opizzo*.
- l. 125 «ついには足だけを煮るほどになった。»: *cocea* (base text / Oelsner / Petrocchi). Carlyle reads *copria* ("covered").

#### Good points
- l. 77–78 «その矢筈で、 / 髭を顎の両側へかき分けた。» renders *con la cocca* exactly.
- l. 119 «神の懐で、ある心臓を切り裂いた。» renders *in grembo a Dio* solemnly (better than `en/12.txt`'s "in God's lap").
- l. 120 «テムズのほとりで今も崇敬されている» accurately translates *si cola* ("is honored / revered").

### Commentary (`12.md`)

#### Line ranges and gaps
- All section line ranges (`1～11`, `12～27`, `28～45`, `46～54`, `55～75`, `76～87`, `88～99`, `100～114`, `115～123`, `124～138`, `139行`) are clean, contiguous, and contain all of their quote blocks.

#### Content
- **§5 `ポロス（Folo）`** disagrees with `12.txt` l. 72 **`フォロス`**.
- **§3 prose** loosely paraphrases ll. 38–39 as `大いなる獲物` (*la gran preda*), whereas `12.txt` translates it as `大勢の魂`. Very minor.
- Balanced handling of disputed classical identifications (`アレッサンドロ`: Alexander the Great vs. Alexander of Pherae; `ピュロス`: Neoptolemus vs. Pyrrhus of Epirus).

#### Consistent with the references
- *Slavini di Marco* (Adige south of Trent), Pasiphaë / Daedalus / Ariadne / Minotaur
- Christ's earthquake (*Matt.* xxvii. 51) and Empedocles' cosmic love/chaos
- Phlegethon, Nessus / Chiron / Pholus
- Alexander (disputed), Dionysius I, Ezzelino III, Obizzo II d'Este
- Guy de Montfort and Henry of Almain (Viterbo, 1271)
- Attila, Pyrrhus (disputed), Sextus Pompeius, Rinier da Corneto and Rinier Pazzo

#### Priority
1. Fix the missing `」`/`「` around `ケンタウロスは言った。` in `12.txt` ll. 128–129.
2. Unify `フォロス` (`12.txt` l. 72) and `ポロス（Folo）` (`12.md` §5).

### Status (2026-12-25)

Applied to the commentary:
- `12.md` §3: bridged the prose paraphrase of ll. 38–39 with `12.txt` (`大勢の魂（原文 *la gran preda*、「大いなる獲物」）`).
- `12.md` §5: harmonized `ポロス（Folo）` → `フォロス（Folo）` to match `12.txt` l. 72.

Still open:
- `12.txt` ll. 128–129: missing closing `」` before `ケンタウロスは言った。` and opening `「` before `承知しておくがよい、` (putting the narrative tag inside Nessus's quotation).

## Canto 13

References:
- Carlyle (`dante-la-el`: `texts/en/019-canto-13.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/014-canto-13.md`)

Targets:
- [13.txt](13.txt)
- [13.md](13.md)

### Translation (`13.txt`)

#### Issues
- No major errors found.
- **l. 125 «飢えた黒い雌犬どもが駆けて来て、»**: *Di rietro a loro era la selva piena / di nere cagne, bramose e correnti*. Because l. 124 already closes with «森はいっぱいになっていた、», turning *di nere cagne* into a nominative clause («〜が駆けて来て、») leaves the predicate «いっぱいになっていた» without its *di* complement («〜でいっぱいになっていた»). Minor syntactic break. Also *bramose* means "eager / ravenous" rather than strictly "hungry" (`飢えた`), though acceptable.
- **ll. 52–53 «せめて、 / 償いの代わりに、おまえの名声を新たによみがえらせるように、»**: *sì che 'n vece / d'alcun' ammenda tua fama rinfreschi*. «償いの代わりに» is a literal calque of *in vece d'alcun' ammenda* and can sound like "instead of making amends" rather than "by way of / as some amends." Minor phrasing nuance.
- **l. 11 «ストロファデス諸島» / l. 96 «ミノス»**: minor transliteration mismatches with `13.md` (`ストロパデス諸島` in §2, `ミノース` in §8). Similarly l. 133 «サント・アンドレーアのヤーコポ» vs. `ヤーコポ・ダ・サンタンドレーア` in `13.md` §10 (both forms are valid).

#### Variant readings (no problem; recorded for reference)
- l. 4 «緑の葉ではなく»: *Non fronda verde* (Petrocchi singular); both Carlyle and Oelsner print *Non frondi verdi*.
- l. 21 «私が言葉で語っただけでは、信じてもらえぬようなものを。»: *che torrien fede* (Oelsner / Petrocchi). Carlyle reads *che daran fede* ("that will confirm my speech").
- l. 32 «小枝» (*ramicel*): Oelsner / Petrocchi; Carlyle reads *ramuscel*.
- l. 108 «その身体に仇なした魂の宿る茨の木に»: *molesta* taken in the modern consensus sense ("hostile / injurious to its body," Lombardi et al.). Carlyle notes and rejects this in favor of *molestata* ("tormented"), and Oelsner likewise translates "tormented."

#### Good points
- Preserves Dante's triple-verb polyptoton in l. 25 («私は思う、彼は、私がこう信じていると思ったのだと――»).
- Multi-tercet speeches stay cleanly unified: Pier della Vigna's first speech (ll. 55–78), second speech (ll. 93–108), and the anonymous Florentine's speech (ll. 139–151) have no premature `」`/`「` breaks; inline breaks at ll. 17–18, 46–47, 79–80, and 133–134 follow the base Italian attributions accurately.
- Pier's antithesis in l. 72 («無実の私に対して、不正を行う者に私自身をしてしまった。») and the abrupt final line l. 151 («私は自分の家を、自分の絞首台にした。」) land crisply.

### Commentary (`13.md`)

#### Line ranges and gaps
- All line ranges (`1–9` through `130–151`) are clean and contiguous. Every quote block falls inside its section range and matches `13.txt` verbatim.
- No major omissions relative to Carlyle/Oelsner; the Polydorus allusion (*Aen.* iii) is properly placed in §4 (`31–57`, quoting ll. 46–51).

#### Content
- **Transliteration inconsistency**: §2 writes `ストロパデス諸島` (`13.txt` l. 11: `ストロファデス諸島`), §8 writes `ミノース` (`13.txt` l. 96: `ミノス`), and §10 writes `ヤーコポ・ダ・サンタンドレーア` (`13.txt` l. 133: `サント・アンドレーアのヤーコポ`).
- **Minor reference details (optional)**: Oelsner notes that Dante conflates Attila with **Totila** (in §11) and records the tradition that Iacopo da Santo Andrea was put to death by Ezzelino da Romano in 1239 (in §10). §11 sensibly refrains from endorsing the unconfirmed Florentine suicide candidates mentioned in Carlyle/Oelsner (Rocco de' Mozzi, Lotto degli Agli).
- Nice structural reading framing the canto between the inverted forest and the home-turned-gibbet, and noting the resonance of Pier's "two keys" with St. Peter (matching Oelsner's *Matt.* xvi. 19 note).

#### Consistent with the references
- Tuscan Maremma between Cecina and Corneto, Harpies and *Aen.* iii (Strophades, Polydorus), Pier della Vigna (Frederick II, 1249) and *Matt.* xvi. 19 key imagery, Envy as the harlot, resurrection without reunion (*contrapasso*), Lano (Pieve al Toppo, 1288) and Iacopo da Santo Andrea, anonymous Florentine suicide, Mars vs. John the Baptist, Arno bridge statue remnant, and the Attila legend.

#### Priority
1. Fix the syntactic mismatch at `13.txt` l. 125 (`〜でいっぱいになっていた` vs. `〜が駆けて来て、`).
2. Align transliterations between `13.txt` and `13.md` (`ストロファデス` / `ストロパデス`, `ミノス` / `ミノース`, and optionally `ヤーコポ`).
3. Polish `13.txt` l. 53 (`償いの代わりに` → "as some amends").

---

### Status (2026-12-25)

- **Applied in `13.md`**: Harmonized transliterations in prose with `13.txt` (`ストロパデス諸島` → `ストロファデス諸島` in §2; `ミノース` → `ミノス` in §8; bridged `ヤーコポ・ダ・サンタンドレーア（訳の「サント・アンドレーアのヤーコポ」）` in §10). Added brief historical notes on Iacopo da Santo Andrea's traditional execution by Ezzelino da Romano in 1239 (§10) and on the conflation of Attila with Ostrogoth king Totila (§11).
- **Remaining / out of scope here (`13.txt` untouched)**: Syntactic mismatch at l. 125 (`〜でいっぱいになっていた` vs. `〜が駆けて来て、`) and minor phrasing nuance at l. 53 (`償いの代わりに`) remain for the verse pass.
- **Validation**: 11 sections cleanly tiling `1～151`, 89 quoted lines verified against `13.txt` / canonical quotes, fullwidth `～` headings intact.

## Canto 14

References:
- Carlyle (`dante-la-el`: `texts/en/020-canto-14.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/015-canto-14.md`)

Targets:
- [14.txt](14.txt)
- [14.md](14.md)

### Translation (`14.txt`)

#### Issues
- No major errors found.
- **ll. 16–18 «おお神の懲罰よ、お前はどれほど恐れられるべきことか、 / これを読むすべての者に、 / 私の目に明らかに示された、このありさまを！»**: minor awkwardness from mirroring the Italian enjambment (`legge / ciò che fu manifesto`). «これを読むすべての者に» initially attaches to «恐れられるべきことか» before l. 18 supplies the object of «読む».
- **l. 9 «その地面には、どんな植物も根づくことができなかった。»**: *che dal suo letto ogne pianta rimove*. Slightly softens the active verb *rimove* ("banishes / repels"). Minor.
- **l. 40 «そのせわしない動きには、ひと時の休みもなかった、»**: omits the dance metaphor in *la tresca* (noted by Carlyle n. 160-2). Minor.
- **l. 79 «ブリカーメ»**: transliteration mismatch with `14.md` §7 (`ブルリカメ`).

#### Variant readings (no problem; recorded for reference)
- l. 3 «声もかすれていた»: *fioco* (Oelsner / Petrocchi); Carlyle reads *roco* ("hoarse").
- l. 48 «火の雨にも苦しめられていないように見える、あの男は。»: *marturi* (Petrocchi, "torment"). Both Carlyle and Oelsner read *maturi* ("ripen").
- l. 108 «銅»: *rame* (both English references translate "brass").

#### Good points
- Capaneus's speech (ll. 51–60) stays cleanly unified inside one `「...」` with inner `『頼むぞウルカヌス、助けよ、助けよ！』` at l. 57.
- The Old Man of Crete speech (ll. 94–120) flows smoothly and naturally across all 27 lines, breaking only for `diss' elli allora,` in l. 95 as in the Italian.
- Crisp handling of Alexander's Indian flames (ll. 31–39) and Phlegethon/Lethe (ll. 130–138).

### Commentary (`14.md`)

#### Line ranges and gaps
- All line ranges (`1–3` through `139–142`) are clean and contiguous. Every quote block falls inside its section range and matches `14.txt` verbatim.
- **Minor gap in §12 (`121–138`)**: quotes ll. 133–138 and explains Phlegethon and Lethe well, but skips Dante's first question (ll. 121–129) about why they had not crossed the red stream earlier — Virgil's answer about their partial circular/spiral descent to the left (`non se' ancor per tutto 'l cerchio vòlto`).
- **Minor omission in §7 (`76–93`)**: does not mention the "sinful women" (*le peccatrici*, l. 80) dividing the Bulicame streamlet (annotated by both Carlyle and Oelsner; Oelsner cites the 1469 Viterbo edict), nor the Gate of Hell echo at ll. 86–87 (*Inf.* iii).

#### Content
- **Transliteration inconsistency**: §7 writes `ブルリカメ` while `14.txt` l. 79 writes `ブリカーメ`.
- **Minor reference nuance (optional)**: Oelsner notes that Dante's immediate source for the discrepancy in Alexander's Indian flames episode (§4) was likely Albertus Magnus's *De Meteoris*.
- Balanced handling of the clay/iron foot allegory in §10 (notes the empire-vs.-papacy reading without overstating it as explicit in the text) and of Cato in §2 (distinguishes his Libyan desert march from his later role as guardian of Purgatory).

#### Consistent with the references
- Cato's march (*Pharsalia* ix), three postures (blasphemers, sodomites, usurers; cross-ref. Canto 11), Alexander's apocryphal letter on India, Capaneus (*Thebaid* x, Vulcan, Mongibello/Etna, Phlegra), Bulicame near Viterbo as a tributary of Phlegethon, Crete/Saturn/Rhea/Ida, Old Man of Crete (*Daniel* ii, Damietta to Rome, golden head without fissure), infernal rivers from tears (Acheron, Styx, Phlegethon, Cocytus), Lethe in the Earthly Paradise.

#### Priority
1. Align `ブルリカメ` (`14.md` §7) with `ブリカーメ` (`14.txt` l. 79).
2. Consider adding a brief note in §12 on the spiral/circular-descent explanation (ll. 121–129) and in §7 on *le peccatrici* at the Bulicame (l. 80).
3. Optional minor polish on `14.txt` ll. 16–18 word order.

---

### Status (2026-12-25)

- **Applied in `14.md`**: Harmonized `ブルリカメ` → `ブリカーメ` in §7. Quoted ll. 79–81 and explained *le peccatrici* ("sinful women / prostitutes," referencing the 1469 Viterbo edict) alongside the *pectatrici* ("flax-combers") variant reading, plus noted the Gate of Hell echo at ll. 86–87 (§7). Quoted ll. 121–129 in §12 and explained Dante's first question and Virgil's answer on the continuous leftward spiral descent (noting the commentators' roughly one-tenth-of-a-circle estimate per level as a geometric gloss rather than explicit in the text). Added a brief source note citing Albertus Magnus's *De Meteoris* for the Alexander episode (§4).
- **Remaining / out of scope here (`14.txt` untouched)**: Optional word-order polish at ll. 16–18 and minor lexical nuances (ll. 9, 40) remain for the verse pass.
- **Validation**: 13 sections cleanly tiling `1～142`, 72 quoted lines verified against `14.txt` / canonical quotes, fullwidth `～` headings intact.

## Canto 15

References:
- Carlyle (`dante-la-el`: `texts/en/021-canto-15.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/016-canto-15.md`)

Targets:
- [15.txt](15.txt)
- [15.md](15.md)

### Translation (`15.txt`)

#### Issues
- **ll. 49–50 «「あの上の、明るい現世にいたころ、 / 私は彼に答えた。私はある谷で道に迷いました、»**: missing closing/opening quote marks around the narrator attribution *rispuos' io lui*. As punctuated, «私は彼に答えた。» sits inside Dante's spoken quotation marks `「...」` (should close with `」` at the end of l. 49 or before `私は彼に答えた。` and reopen `「` before `私はある谷で`).
- **ll. 79–80 «「もし私の願いが、すべてかなえられていたなら、 / 私は彼に答えた。あなたはまだ、»**: same bug — *rispuos' io lui* («私は彼に答えた。») is embedded inside Dante's `「...」` speech without closing/reopening quotation marks.
- **l. 110 «フランチェスコ・ダッコルソ»**: transliteration mismatch with `15.md` §9 (`フランチェスコ・ダックルソ`).
- **l. 12 «工匠» (*lo maestro*)**: minor wording mismatch with `15.md` §1 prose, which refers to `「親方」` after quoting l. 12 as `工匠`.
- **ll. 2 / 117 (*fummo*)**: rendered `蒸気` ("vapor/steam") in l. 2 and `煙` ("smoke") in l. 117; both fit contextually, minor lexical variation.

#### Variant readings (no problem; recorded for reference)
- l. 4 «グイッザンテ» (*Guizzante*, Wissant): Oelsner / Petrocchi; Carlyle reads *Guzzante* (Cadsand).
- l. 9 «カレンターナ» (*Carentana*, Carinthia): Petrocchi; both Carlyle and Oelsner print *Chiarentana*.
- l. 29 «そして、彼の顔へと手を差し下ろしながら、»: *chinando la mano* (Petrocchi). Both references read *chinando la mia* ("my face").
- l. 72 «だが、草はその口先から遠く離れているだろう。»: *dal becco* taken as "beak" (noted as an alternative by Carlyle; both English references translate "goat").

#### Good points
- Brunetto's long prophecy (ll. 55–78) stays cleanly inside a single `「...」`.
- Natural, dignified handling of the *figliuol* / *paterna* exchange and the closing Verona footrace simile (ll. 121–124).
- Accurate rendering of *la mano* (l. 29) and smooth handling of ll. 110–113 (avoiding the awkward English word-order split of *potei ... vedervi*).

### Commentary (`15.md`)

#### Line ranges and gaps
- All line ranges (`1–12` through `121–124`) are clean and contiguous. Every quote block falls inside its section range and matches `15.txt` verbatim.
- **Gap in §8 (`88–99`)**: omits Virgil's key approval at ll. 97–99 (*Bene ascolta chi la nota*, "He listens well who notes it"), where Virgil turns back over his right cheek to commend Dante's resolve (highlighted by Carlyle, who links it to *Aen.* v. 710).
- **Gap in §6 (`61–78`)**: does not explain l. 67 *orbi* (`盲目の民`), annotated by both Carlyle (opening the gates to Attila) and Oelsner (Attila or the 1117 Pisan trick).

#### Content
- **Transliteration / word-choice mismatches**: §1 prose writes `「親方」` for *lo maestro* (`15.txt` l. 12 and §1's own quote read `工匠`); §9 writes `フランチェスコ・ダックルソ` (`15.txt` l. 110: `フランチェスコ・ダッコルソ`).
- **Bishop Andrea de' Mozzi IS identified in §9** (along with the papal style *servus servorum*), though §9 does not name **Pope Boniface VIII** (1295 translation) or give biographical detail on Francesco d'Accorso (Bologna/Oxford jurist). Also minor: §10 discusses *Li Livres dou Trésor* cleanly but does not mention Brunetto's Italian *Tesoretto* (noted by both references), and §1 does not locate Wissant/Bruges geographically.
- Thoughtful caution against reducing Brunetto to a modern schoolmaster (matching Oelsner's note on l. 23) and against conflating Dante's sin-classification with modern sexual orientation.

#### Consistent with the references
- Flemish and Paduan dikes (Chiarentana/Carentana snowmelt), Brunetto Latini (d. 1294, *Li Livres dou Trésor*), Fiesole vs. Rome founding legend, White/Black Guelfs (exile 1302), *donna* = Beatrice, Fortune's wheel, Priscian, Francesco d'Accorso, Andrea de' Mozzi (Arno/Florence to Bacchiglione/Vicenza) and *servus servorum*, Verona green-cloth race.

#### Priority
1. Fix the missing `」`/`「` quote breaks around `私は彼に答えた。` in `15.txt` ll. 49–50 and ll. 79–80.
2. Add brief discussion in `15.md` of ll. 97–99 (Virgil's *Bene ascolta chi la nota*, §8) and l. 67 (*orbi*, §6), and name Pope Boniface VIII in §9.
3. Align `ダッコルソ` / `ダックルソ` and `工匠` / `親方`.

---

### Status (2026-12-25)

- **Applied in `15.md`**: Harmonized `「親方」` → `「工匠」` (§1) and `フランチェスコ・ダックルソ` → `フランチェスコ・ダッコルソ` (§9) with `15.txt`. Added brief geographical glosses for Wissant/Bruges (§1) and biographical detail on Francesco d'Accorso (Bologna/Oxford jurist) plus named **Pope Boniface VIII** as "the servant of servants" (*servus servorum*) who translated Bishop Andrea de' Mozzi in 1295 (§9). Quoted ll. 67–69 and explained the *orbi* ("blind") proverb for Florentines (§6). Quoted ll. 97–99 and explained Virgil's commendation *Bene ascolta chi la nota* (linked to *Aen.* v. 710) (§8). Mentioned Brunetto's Italian *Tesoretto* alongside *Li Livres dou Trésor* (§10).
- **Remaining / out of scope here (`15.txt` untouched)**: Missing closing/opening `」`/`「` breaks around `私は彼に答えた。` at ll. 49–50 and ll. 79–80 remain for the verse pass.
- **Validation**: 11 sections cleanly tiling `1～124`, 75 quoted lines verified against `15.txt` / canonical quotes, fullwidth `～` headings intact.

## Canto 16

References:
- Carlyle (`dante-la-el`: `texts/en/022-canto-16.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/017-canto-16.md`)

Targets:
- [16.txt](16.txt)
- [16.md](16.md)

### Translation (`16.txt`)

#### Issues
- **l. 102 «千もの段で受け止められてもよいはずのところを。»**: *ove dovea per mille esser recetto*. Follows the minority/disputed interpretation taking *per mille* of the water ("received in a thousand steps/cascades"), whereas both Carlyle and Oelsner (following Boccaccio and the San Benedetto monastery / Guidi castle tradition) take *recetto* as a noun meaning "refuge/shelter for a thousand [monks/villagers]." Not strictly an error, but worth confirming and annotating in `16.md` §7.
- **Minor punctuation style**: `16.txt` uses `」、` (comma outside closing quote) at ll. 29, 79, and 115, whereas it uses `。」` everywhere else (consistent with Cantos 13–15 and 18).
- **l. 67 «礼節と武勇»**: minor wording mismatch with `16.md` §5 prose, which quotes *cortesia e valor* as `「礼節と武徳・力量」`.

#### Variant readings (no problem; recorded for reference)
- l. 30 «この黒く焼け、皮膚の剥げた姿»: *tinto* (Oelsner / Petrocchi). Carlyle reads *tristo* ("dreary").
- l. 70 «グリエルモ・ボルシエーレ»: *Guiglielmo* (Petrocchi; references print *Guglielmo*).
- l. 81 «思うままにこう語れるあなたは、なんと幸せなことか！»: *se sì parli* (Oelsner / Petrocchi). Carlyle reads *che sì parli*.

#### Good points
- Clean, natural rendering of the wheeling-wrestlers passage (ll. 22–27), avoiding the English version's awkward punctuation.
- Follows Oelsner's preferred sense for l. 41–42 (*la cui voce ... dovria esser gradita* → «その助言は、上の世界で重んじられてしかるべきものだ»).
- Unified multi-tercet speeches (ll. 28–45, 52–63, 64–72) with faithful inline attributions; crisp closing diver simile (ll. 133–136).

### Commentary (`16.md`)

#### Line ranges and gaps
- All line ranges (`1–12` through `130–136`) are clean and contiguous. Every quote block falls inside its section range and matches `16.txt` verbatim.
- **Gap in §7 (`91–105`)**: does not mention the famous crux at l. 102 (*ove dovea per mille esser recetto*), even though `16.txt` adopts the "thousand steps/cascades" reading rather than the monastery/village "refuge for a thousand" reading given in both references.

#### Content
- **Minor wording mismatch**: §5 prose paraphrases *cortesia e valor* as `「礼節と武徳・力量」` (`16.txt` l. 67: `礼節と武勇`).
- **Minor reference details (optional)**: §3 omits the Adimari family name for Tegghiaio Aldobrandi and the Battle of Benevento (1266) for Guido Guerra (Carlyle n. 184-4).
- Excellent restraint on the cord symbolism (§8), matching Oelsner's skepticism of Buti's Franciscan legend, and strong analysis of *ver c'ha faccia di menzogna* and *comedìa* (§10).

#### Consistent with the references
- Sodomites as violent against nature, wheeling wrestlers, Guido Guerra (Gualdrada), Tegghiaio Aldobrandi (Montaperti, 1260), Iacopo Rusticucci and his wife, Guiglielmo Borsiere, Florence's *gente nuova* and *sùbiti guadagni* (*orgoglio* and *dismisura*), Acquacheta/Montone above San Benedetto dell'Alpe, cord and leopard (disputed symbolism), first self-naming as *comedìa*, Geryon rising like a diver.

#### Priority
1. Confirm the reading of `16.txt` l. 102 (*recetto*) and add a brief note on the two interpretations in `16.md` §7.
2. Minor consistency polish on `礼節と武勇` vs. `礼節と武徳・力量`, and check `」、` at `16.txt` ll. 29, 79, 115.

---

### Status (2026-12-25)

- **Applied in `16.md`**: Harmonized `「礼節と武徳・力量」` → `「礼節と武勇」` in §5 to match `16.txt` l. 67. Quoted ll. 100–102 in §7 and annotated the *ove dovea per mille esser recetto* crux, contrasting the translation's "thousand steps/cascades" reading with the traditional monastery/Guidi settlement "refuge for a thousand" reading (Boccaccio, Carlyle, Oelsner). Added brief historical notes on Guido Guerra's service through Benevento (1266) and Tegghiaio Aldobrandi's Adimari lineage (§3).
- **Remaining / out of scope here (`16.txt` untouched)**: Minor closing-quote comma style (`」、`) at ll. 29, 79, and 115 remains for the verse pass.
- **Validation**: 11 sections cleanly tiling `1～136`, 63 quoted lines verified against `16.txt` / canonical quotes, fullwidth `～` headings intact.

## Canto 17

References:
- Carlyle (`dante-la-el`: `texts/en/023-canto-17.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/018-canto-17.md`)

Targets:
- [17.txt](17.txt)
- [17.md](17.md)

### Translation (`17.txt`)

#### Issues
- **Quotation-mark punctuation style inconsistency across batch**: `17.txt` places periods **outside** closing quotes (`」。`) in all 5 cases (ll. 30, 42, 73, 84, 99), whereas Cantos 13, 14, 15, 16, and 18 all consistently place periods **inside** closing quotes (`。」`: 13, 11, 9, 9, and 10 times respectively, zero `」。`).
- **l. 38 «お前が余すところなく知って帰れるように」、 / l. 39 «と私に言った。»**: redundant comma `、` immediately before `と私に言った。` (should be `ように」 / と私に言った。` or drop `と`). Minor.
- **l. 130 «軽やかに飛び立った場所へ、疲れて降りてゆき、»**: *discende lasso onde si move isnello*. *Onde* strictly means "from where / whence," not "to where"; the Japanese reads naturally as returning to the launch point, so this is a minor nuance only.

#### Variant readings (no problem; recorded for reference)
- l. 14 «背»: *lo dosso* (accurate; both Carlyle and Oelsner strangely translate "the neck").
- l. 62 «血のように赤い金袋»: *come sangue rossa* (Oelsner / Petrocchi). Carlyle reads *più che sangue rossa*.
- l. 89 «だが、羞恥心が私を叱りつけた、»: modern consensus reading taking *vergogna* as subject (both Carlyle and Oelsner take *le sue minacce* as Virgil's threats).
- l. 95 «別の危機の折と同じく»: *ad altro forse* (Oelsner / Petrocchi; Carlyle reads *ad altro forte*).
- l. 121 «この降下がいっそう恐ろしくなった»: *allo stoscio* (Petrocchi, "fall / plunge"). Carlyle reads *scoscio* ("precipice"); Oelsner brackets "[as regards dismounting]."

#### Good points
- Naturally avoids the English translation's gendered pronoun shift for Geryon (`あの獣`, `その顔`, `獣`).
- All proper names and technical terms match `17.md` consistently (`ゲリュオン`, `タタール人`, `トルコ人`, `アラクネ`, `ビーバー`, `ヴィタリアーノ`, `ファエトン`, `イカロス`).
- Scrovegni's speech (ll. 66–73) stays unified inside one `「...」` with inner `『...』` (ll. 72–73); vivid closing falconry simile and arrow-notch exit (ll. 127–136).

### Commentary (`17.md`)

#### Line ranges and gaps
- All line ranges (`1–15` through `127–136`) are clean and contiguous. Every quote block falls inside its section range and matches `17.txt` verbatim.

#### Content
- No factual or interpretive errors found.
- Minor optional note: Oelsner links Dante's hybrid Geryon description to *Rev.* ix. 7, 10, 19 (§1), and Carlyle notes the Pythagorean/Convivio source for Phaethon and the Milky Way (§7, which `17.md` already mentions in general terms).
- Cleanly identifies all three heraldic purses and wisely notes the uncertain identification of Vitaliano (§5) and the modern family name Giovanni Buiamonte de' Becchi (references say *de' Bicci*).

#### Consistent with the references
- Classical vs. Dantean Geryon, Tartars/Turks and Arachne, beaver fishing lore, usury as violence against art (Canto 11), dogs simile, Gianfigliazzi (blue lion on yellow), Ubriachi (white goose on red), Reginaldo degli Scrovegni (blue sow on white), Vitaliano, Giovanni Buiamonte de' Becchi, ox tongue gesture, Phaethon and the Milky Way, Icarus, falconry simile (*logoro*).

#### Priority
1. Unify `17.txt` closing-quote punctuation (`」。` → `。」` at ll. 30, 42, 73, 84, 99) to match Cantos 13–16 and 18, and remove the redundant `、` before `と` at l. 38.
2. Optional minor check on *onde* in `17.txt` l. 130.

---

### Status (2026-12-25)

- **Applied in `17.md`**: No edits required. All transliterations, section line ranges, quote blocks, and scholarly interpretations are already consistent with `17.txt` and the review memo.
- **Remaining / out of scope here (`17.txt` untouched)**: Unifying closing-quote punctuation (`」。` → `。」` at ll. 30, 42, 73, 84, 99), removing the redundant comma before `と` at l. 38, and optional review of *onde* at l. 130 remain for the verse pass.
- **Validation**: 9 sections cleanly tiling `1～136`, 59 quoted lines verified against `17.txt` / canonical quotes, fullwidth `～` headings intact.

## Canto 18

References:
- Carlyle (`dante-la-el`: `texts/en/024-canto-18.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/019-canto-18.md`)

Targets:
- [18.txt](18.txt)
- [18.md](18.md)

### Translation (`18.txt`)

#### Issues
- **l. 61 «サーヴェナ川とレーノ川の間で、「シーパ」と言う者も。»**: nested `「...」` inside Venedico's spoken quotation (`「...「シーパ」...」`). Everywhere else in the batch nested quotes use double brackets `『...』` (e.g., `14.txt` l. 57, `17.txt` ll. 72–73 and l. 111, `18.txt` ll. 134–135). Change to `『シーパ』`.
- **ll. 82–83 «そして、よき師は、私が尋ねもしないのに、 / 師は私に言った。»**: redundant subject `師は` in l. 83 (same repetition glitch as in the English edition). Minor.
- **l. 50 «ヴェネディコ・カッチャネミコ»**: transliteration mismatch with `18.md` §4 (`ヴェネディコ・カッチャネミーコ`).
- **ll. 60–61 «今、あの言葉を言い慣れた者も、これほど多くはいない、 / サーヴェナ川とレーノ川の間で、「シーパ」と言う者も。»**: slightly repetitive phrasing (`〜者も` twice across consecutive lines). Minor.

#### Variant readings (no problem; recorded for reference)
- l. 30 «定め»: *modo colto* (Oelsner / Petrocchi); Carlyle reads *modo tolto*.
- l. 55 «ギゾラベッラ»: *Ghisolabella* as one name (Petrocchi); references print *la Ghisola bella*.
- l. 66 «金づるになる女などいないぞ。»: *femmine da conio* (matches Carlyle/Oelsner's "to coin / make money of"; modern scholarship also debates *coniare* = "to deceive / dupe").
- l. 104 «鼻面で、ふうふうと荒い息を吐き、»: *col muso scuffa* (Petrocchi; references read *sbuffa*).

#### Good points
- Uses `『...』` cleanly for Thais's nested dialogue in ll. 134–135, preserving Dante's exact register and dramatic contrast.
- Accurate, unvarnished low-register diction for the second bolgia (`糞便`, `便所`, `糞`).
- Clean unified speeches for Venedico (ll. 52–63) and Virgil on Jason (ll. 83–99).

### Commentary (`18.md`)

#### Line ranges and gaps
- All line ranges (`1–18` through `127–136`) are clean and contiguous. Every quote block falls inside its section range and matches `18.txt` verbatim.
- **Gap in §4 (`40–66`)**: omits the **l. 51 *salse* pun** (*sì pungenti salse*), which both Carlyle and Oelsner explicitly annotate (a ravine near Bologna called *Salse* where bodies of criminals / those denied Christian burial were thrown).
- **Gap in §4 (`40–66`)**: does not quote or discuss the demon's interruption at **ll. 64–66** (*ruffian! qui non son femmine da conio*), which closes the Venedico episode and reinforces his avarice (also a good place to note the *coin* vs. *dupe* scholarly debate).

#### Content
- **Transliteration inconsistency**: §4 writes `ヴェネディコ・カッチャネミーコ` (`18.txt` l. 50: `ヴェネディコ・カッチャネミコ`).
- **Minor reference detail (optional)**: §2 identifies the "mount" as Monte Giordano (both references also mention the Janiculum as an alternative); §8 accurately glosses the colloquial *zucca* ("gourd/head").
- Particularly accurate handling of Thais (§9), clearly explaining Terence's *Eunuchus* (Thraso / Gnatho) and Cicero's *De Amicitia*.

#### Consistent with the references
- Malebolge geography ("evil pouches," ten ditches, central well, fortress simile), 1300 Jubilee traffic on Ponte Sant'Angelo (Boniface VIII, Castel Sant'Angelo, Monte Giordano), horned demons and *contrapasso*, Venedico Caccianemico, Ghisolabella and Obizzo II d'Este, Bologna (*sipa*, Savena and Reno), Jason (Golden Fleece, Lemnos/Hypsipyle/Thoas, Medea), flatterers in excrement, Alessio Interminei of Lucca, Thais (Terence / Gnatho and Cicero's *De Amicitia*).

#### Priority
1. Fix nested quote brackets at `18.txt` l. 61 (`「シーパ」` → `『シーパ』`) and drop the redundant `師は` at l. 83.
2. Add notes in `18.md` §4 on the l. 51 *Salse* pun and the demon's closing line (ll. 64–66, *da conio*).
3. Align `カッチャネミコ` (`18.txt` l. 50) vs. `カッチャネミーコ` (`18.md` §4).

### Status (2026-12-25)

- **Applied in `18.md`**: Harmonized `ヴェネディコ・カッチャネミーコ` → `ヴェネディコ・カッチャネミコ` in §4 to match `18.txt` l. 50. Quoted ll. 50–51 and explained the *Salse* pun (literally "pungent sauces/pickles," echoing the ravine outside Bologna where criminals' bodies were flung) (§4). Quoted ll. 64–66 and explained the demon's whip and *femmine da conio*, noting both "to make money of" (`金づるになる`) and the modern *coniare* = "to deceive/dupe" debate (§4). Added the Janiculum alternative alongside Monte Giordano (§2).
- **Remaining / out of scope here (`18.txt` untouched)**: Nested brackets `「シーパ」` → `『シーパ』` at l. 61 and redundant `師は` at l. 83 remain for the verse pass (existing quoted lines in `18.md` were left verbatim to match `18.txt` / canonical quotes).
- **Validation**: 9 sections cleanly tiling `1～136`, 68 quoted lines verified against `18.txt` / canonical quotes, fullwidth `～` headings intact.

## Canto 19

References:
- Carlyle (`dante-la-el`: `texts/en/025-canto-19.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/020-canto-19.md`)

Targets:
- [19.txt](19.txt)
- [19.md](19.md)

### Translation (`19.txt`)

#### Issues
- **ll. 54–55 `記されていたことは、数年も私を欺いたのか。」` / `「もうそれほど早く、あの富に飽きたのか、`**: premature quote split (`」` / `「`). In the base Italian text, Nicholas III's outburst is a single continuous speech across two tercets (`«Se' tu già costì ritto,` l. 52 … `e poi di farne strazio?».` l. 57). Remove the closing `」` on l. 54 and opening `「` on l. 55.
- **l. 130 `背負っていた荷`**: Italian simply says *il carco* ("the burden"), and ll. 124–125 and 127 describe Virgil holding Dante in his arms against his chest (`両腕で私を抱き上げ` / `すっかり胸に抱き寄せ`). Saying `背負っていた` ("carried on his back") clashes slightly with the preceding lines. Minor.
- **ll. 100–102 `そして、もし今なお私を制しているものが、 / あの至高の鍵への畏敬、すなわち / おまえが喜ばしい地上の生で握っていた鍵への畏敬でなければ、`**: slightly wordy/heavy syntax compared to *E se non fosse ch'ancor lo mi vieta / la reverenza de le somme chiavi*, and repeats `鍵への畏敬` twice. Minor.
- **l. 117 `最初の富める教父`**: literally mirrors *il primo ricco patre*, but in Japanese `教父` normally denotes a "Church Father" rather than a Pope (`教皇`, referring here to Sylvester I). Commentary §11 correctly identifies `教皇シルウェステル1世`, so this is clear in context, though slightly misleading on its own. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 94 `受け取らなかった`: *tolsero* (Petrocchi / base text). Both references read *chiesero* ("asked").
- ll. 130–131 `そっと下ろした、 / 優しく、あの荒れて険しい岩の上に`: takes the second *soave* adverbially (like Oelsner/modern editions; Carlyle takes it as an adjective modifying *carco*) and reads *per* spatially ("on the rough steep crag", like Oelsner, rather than the common modern causal reading "because of").

#### Good points
- Properly keeps long multi-tercet speeches open across tercets in ll. 66–87 and ll. 90–117, and cleanly uses inner `『...』` quotes in l. 62 and l. 93 (avoiding the nested double-quote slip in `en/19.txt` l. 93).
- l. 45 `脚で嘆きを訴えていた者` (*che si piangeva con la zanca*) and l. 51 `死を先延ばしにしようと` (*per che la morte cessa*) are accurate and idiomatic.
- ll. 70–72 preserve the Orsini/*orsa*/*borsa* imagery clearly (`雌熊の子` / `子熊たち` / `財産を袋に詰め、ここでは自分を袋に詰めた`).

### Commentary (`19.md`)

#### Line ranges and gaps
- All section headings (`1～6行` through `121～133行`) are contiguous with no gaps, no overlaps, no out-of-range quote blocks, and exact Italian/Japanese parity with the base text and `19.txt`.
- **§6 (`67～81行`) / §7 (`82～87行`) minor boundary mismatch**: §6 stops at l. 72 and never quotes or discusses ll. 73–81 (the earlier simoniacal popes pushed down beneath Nicholas's head and Nicholas's prediction that Boniface will displace him). That content is summarized in the opening paragraph of §7 (`82～87行`). Consider adjusting to `67～72行` / `73～87行`, or moving the summary of ll. 73–78 into §6.
- **§11 (`112～120行`) / §12 (`121～133行`) minor boundary mismatch**: ll. 118–120 (Nicholas kicking both feet in anger or conscience) sit in §11's range, but are discussed in the opening paragraph of §12. Shifting the boundary to `112～117行` / `118～133行` would match the prose cleanly.
- **§4 (`22～48行`) minor unquoted lines**: quotes only ll. 22–27 and omits ll. 28–30 (the simile of flames running across oiled surfaces), ll. 37–39 (Dante's deference to Virgil), and ll. 46–48 (Dante's initial address), though it briefly alludes to ll. 31–33.

#### Content
- No factual errors found. Unlike Carlyle's erroneous "1281", §6 gives the correct dates for Nicholas III (`1277年から1280年`, matching Oelsner).
- §8 appropriately glosses `シャルル・ダンジュー` (Charles I of Anjou) for l. 99 and distinguishes poetic accusation from verified history (it keeps the allusion concise without detailing John of Procida, Palaeologus, or the Sicilian Vespers mentioned in both references).
- §7 gives Clement V (1305, Avignon, Philip IV) and 2 Maccabees 4 (`アンティオコス4世`), though does not mention Clement's secular name (Bertrand de Got) or death year (1314) / Boniface's 11-year stay (optional).
- §10 accurately notes the transfer of the seven heads and ten horns from the beast to the woman in Revelation 17, and offers the traditional reading (seven sacraments, ten commandments, pope as husband). Note Oelsner also lists "seven virtues" as an alternative for the seven heads.
- §11 nicely explains the double meaning of *dote* (`持参金`) tying back to the bride metaphor, and notes that the Donation of Constantine was later exposed as a forgery.
- Minor cross-canto naming note: the intro calls Malebolge `悪の濠（マーレボルジェ）` (cf. `悪の嚢` in 20, `悪意の濠` in 22, `悪意の嚢` in 23).

#### Consistent with the references
- Simon Magus (*Acts* 8), Baptistery of San Giovanni and Dante's rescue incident, *propagginare* execution, Boniface VIII (d. 1303, Celestine V) and *lo scritto*, Nicholas III (Orsini, 1277–1280), Clement V (1305, Avignon, Philip IV of France), Jason in 2 Maccabees 4, Peter's keys (*Matt.* 16) and Matthias (*Acts* 1), Charles of Anjou (l. 99), Revelation 17, Donation of Constantine.

#### Priority
1. Remove the premature quote split between l. 54 and l. 55 in `19.txt`.
2. Realign section boundaries in `19.md` for §6/§7 (`67～72行` / `73～87行`) and §11/§12 (`112～117行` / `118～133行`).
3. Minor wording polish in `19.txt` (`背負っていた荷` l. 130, `教父` l. 117, heavy syntax ll. 100–102).

### Status (2026-12-25)

- **Applied (`19.md`)**:
  - Realigned §6/§7 from `67～81行` / `82～87行` to `67～72行` / `73～87行`; quoted canonical ll. 73–81 in §7 and noted Boniface VIII's ~11-year stay (1303–1314) and Clement V's secular name (Bertrand de Got).
  - Realigned §11/§12 from `112～120行` / `121～133行` to `112～117行` / `118～133行`; quoted canonical ll. 118–120 in §12.
  - §4 (`22～48行`): quoted canonical ll. 28–30 (flames running on oiled surfaces) and added brief coverage of ll. 28–30, 31–39, and 40–48.
  - §10: added the alternative traditional reading of the seven heads as "seven virtues" (`七つの徳`).
  - Verified: 12 sequential sections tiling `1..133` with fullwidth `～` (U+FF5E), all 90 quote pairs matching `19.txt` verbatim and strictly inside their section ranges. `19.txt` contains neither `マーレボルジェ` nor `マレボルジェ`; intro keeps `悪の濠（マーレボルジェ）`.
- **Remaining (`19.txt`, not modified)**:
  - Premature quote split between l. 54 and l. 55 (`」` / `「`).
  - Minor wording polish items (`教父` l. 117, `背負っていた荷` l. 130, syntax ll. 100–102).

## Canto 20

References:
- Carlyle (`dante-la-el`: `texts/en/026-canto-20.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/021-canto-20.md`)

Targets:
- [20.txt](20.txt)
- [20.md](20.md)

### Translation (`20.txt`)

#### Issues
- **l. 95 `カザローディ` vs `20.md` §9 `カザロルディ`**: `20.txt` spells *Casalodi* correctly (`カザローディ`), while `20.md` §9 has a spelling error (`カザロルディ`).
- **l. 110 `カルカンテ` vs `20.md` §10 `カルカス`**: `20.txt` transliterates Italian oblique *Calcanta* as `カルカンテ`, while `20.md` §10 uses the standard Greek form `カルカス` without bridging the two spellings.
- **l. 113 `私の崇高な悲劇の、ある箇所が`**: literally keeps `箇所` as the subject of `歌っている`; slightly stiff Japanese, though intelligible. Minor.
- **ll. 124–126 `すでに境を占め、 / 二つの半球の境で、波に触れている、 / セビーリャの下で、カインと茨が`**: mirrors the Italian delayed subject cleanly, though repeats `境` in adjacent lines (`境を占め` / `二つの半球の境で`). Minor.

#### Variant readings (no problem; recorded for reference)
- l. 28 `憐れみ` / `真の敬虔`: splits the *pietà* pun into two words (explained in `20.md` §3).
- l. 30 `憐れみの情を抱く`: *passion comporta* (Petrocchi / base text); Oelsner reads *compassion porta*.
- l. 65 `ガルダとヴァル・カモニカとペンニーノの間を潤し`: *tra Garda e Val Camonica e Pennino* (Petrocchi). Both references read *Apennino* as the subject of *si bagna*.
- l. 78 `ゴヴェルノーロ`: modern name for *Governo* (Carlyle/Oelsner).

#### Good points
- Zero premature quote splits: Virgil's long continuous speech (ll. 27–99) is properly kept open across all 73 lines, with nested `『...』` for the Thebans' cry (ll. 33–34).
- l. 128 `あの月はおまえの助けになったのだから` idiomatically conveys the litotes *non ti nocque*, matching `20.md` §12 (`助けた光`).
- l. 130 `その間にも私たちは歩いていた` accurately renders *e andavamo introcque*.

### Commentary (`20.md`)

#### Line ranges and gaps
- All section headings (`1～9行` through `124～130行`) are contiguous with no gaps, no overlaps, no out-of-range quote blocks, and exact Italian/Japanese parity with the base text and `20.txt`.
- **§3 (`25～36行`) / §4 (`37～39行`) minor mismatch**: §3 quotes only ll. 25–30 and never discusses ll. 31–36 (Amphiaraus swallowed by the earth and falling to Minos). §4 refers back to them (`原文の少し前では…`). Adjusting to `25～30行` / `31～39行` aligns prose and headings.
- **§6 (`46～54行`) / §7 (`55～60行`) minor mismatch**: ll. 52–54 describe Manto's hair covering her breasts and belong thematically with §7; neither §6 nor §7 quotes or discusses them. `46～51行` / `52～60行` fits better.
- **§9 (`82～105行`) minor omission**: skips ll. 100–105 (Dante's "extinguished coals" reply and request to see notable souls).
- **Oelsner note not included**: does not mention the famous contradiction with *Purgatorio* XXII.113, where Manto ("the daughter of Tiresias") is placed in Limbo (stressed by Oelsner). Not required in an Inferno-only commentary, but worth noting.

#### Content
- **Factual typo in §9**: `カザロルディ家のアルベルト` should be `カザローディ家のアルベルト` (*Alberto da Casalodi*; matches `20.txt` l. 95). Optional: add year `1272` and Pinamonte's family name (`ボナコルシ`).
- **Transliteration bridge in §10**: note `カルカス` corresponds to `カルカンテ` in `20.txt` l. 110. (Note §11 already bridges `ミケーレ・スコット` / `マイケル・スコット` well.)
- §8 concisely lists `司教区の境界、要塞都市ペスキエーラ` without spelling out the three bishoprics (Trent, Brescia, Verona, ll. 67–69) or Verona's defense against Brescia and Bergamo (ll. 70–71).
- §10 accurately identifies the discrepancy with *Aeneid* II.110ff. regarding Eurypylus and Calchas, and correctly explains *tragedìa* as high style.
- §12's timing (`旅の土曜日の夜明けごろ`) matches both references (Carlyle: about an hour after sunrise Saturday; Oelsner: 6.52 a.m.).
- Minor cross-canto naming note: the intro writes `悪の嚢（マーレボルジェ）` (`嚢` instead of `濠` used in 19/21/22/24).

#### Consistent with the references
- Litany processions, *pietà* pun, Amphiaraus (*Thebaid*), Tiresias (*Metam.* III), Aruns (Lucan's *Pharsalia*, Luni/Carrara), Manto and Mantua's geography (Benaco/Garda, Peschiera, Mincio, Governolo, Po) and revision of *Aeneid* X, Casalodi and Pinamonte, Eurypylus and *Aeneid* II discrepancy, Michael Scot, Guido Bonatti, Asdente of Parma, anonymous witches, Cain and the thorns (setting full moon below Seville).

#### Priority
1. Fix `カザロルディ` → `カザローディ` in `20.md` §9.
2. Bridge `カルカンテ` (`20.txt` l. 110) / `カルカス` (`20.md` §10).
3. Optionally realign §3/§4 (`25～30行` / `31～39行`) and §6/§7 (`46～51行` / `52～60行`), and mention *Purg.* XXII.113.

### Status (2026-12-25)

- **Applied (`20.md`)**:
  - Fixed §9 typo `カザロルディ` → `カザローディ` (adding year `1272` and Pinamonte's family name `ボナコルシ`), and added summary of ll. 100–105 ("extinguished coals" reply and request to see notable souls).
  - Bridged `カルカンテ（ギリシア語形カルカス）` / `カルカンテ（カルカス）` in §10 to match `20.txt` l. 110.
  - Realigned §3/§4 from `25～36行` / `37～39行` to `25～30行` / `31～39行`; quoted canonical ll. 31–36 in §4 and replaced `原文の少し前では` with direct `(35～36行)` reference.
  - Realigned §6/§7 from `46～54行` / `55～60行` to `46～51行` / `52～60行`; quoted canonical ll. 52–54 in §7, described Manto's loosened hair covering her breasts, and noted the *Purgatorio* XXII.113 Limbo discrepancy.
  - §8: spelled out the three bishoprics (Trent, Brescia, Verona; ll. 67–69) and Peschiera's defense against Brescia and Bergamo (ll. 70–71).
  - Verified: 12 sequential sections tiling `1..130` with fullwidth `～` (U+FF5E), all 73 quote pairs matching `20.txt` verbatim and strictly inside their section ranges. Intro keeps `悪の嚢（マーレボルジェ）` (`20.txt` contains neither `マーレボルジェ` nor `マレボルジェ`).
- **Remaining (`20.txt`, not modified)**:
  - Minor wording polish items (l. 113 `箇所` as subject, repeated `境` at ll. 124–126).

## Canto 21

References:
- Carlyle (`dante-la-el`: `texts/en/027-canto-21.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/022-canto-21.md`)

Targets:
- [21.txt](21.txt)
- [21.md](21.md)

### Translation (`21.txt`)

#### Issues
- **ll. 78–79 missing closing/opening quotation marks**: l. 78 reads `師のもとへ来て言った。「話して何の得になる？` (missing closing `」` for Malacoda's `«Che li approda?».`), and l. 79 begins Virgil's reply `マラコーダよ、おまえは私がここに来たのを、` with NO opening `「` (closing later with `」` on l. 80 before re-opening `「` on l. 81). Definite punctuation error!
- **l. 42 `「否」が「然り」に変わる町なのさ。」`**: uses inner `「...」` inside Malacoda's speech instead of `『...』` (unlike `19.txt` ll. 62/93 and `20.txt` ll. 33–34). Minor.
- **l. 78 `話して何の得になる？`** (*Che li approda?*): drops the singular pronoun *li* ("to him", i.e., Virgil), rendering the line generically. Intelligible, though `彼に何の得になる？` would be closer. Minor.
- **l. 16 `神の力によって`** (*per divin' arte*): slightly flattens *arte* ("art/skill") to `力`. Minor.
- **Naming mismatch with `21.md`**: `21.txt` uses `マーレボルジェ` (l. 5) and `マーレブランケ` (l. 37), while `21.md` uses `マレボルジェ` and `マレブランケ`.

#### Variant readings (no problem; recorded for reference)
- l. 40 `あそこには、こんな連中がたっぷりいる`: *che n'è ben fornita* (Petrocchi/Carlyle). Oelsner reads *ch'i' n'ho ben fornita*.
- l. 46 `瀝青まみれになって浮かび上がった`: *tornò sù convolto* (follows the common modern reading "coated/rolled in pitch" rather than "doubled up/arched back" as in Carlyle/Oelsner).
- l. 135 `煮られて苦しむ者たち`: *per li lessi dolenti* (Petrocchi / both references).
- l. 139 `尻をラッパにしていた`: direct rendering of *del cul* (bowdlerized in both references as "of his —").

#### Good points
- **l. 93 `私は、彼らが約束を守らぬのではないかと恐れた`**: accurately renders the Latinate fear construction *sì ch'io temetti ch'ei tenesser patto* ("feared lest they should not keep the pact").
- Technical Arsenal vocabulary is precise (`槙皮を詰め直す` l. 11, `小帆や大帆` l. 15).
- Malacoda's speech (ll. 106–117), his roll call (ll. 118–126), and Dante's interruptions (ll. 127–132) match the Italian `«...»` boundaries cleanly.

### Commentary (`21.md`)

#### Line ranges and gaps
- All section headings (`1～6行` through `136～139行`) are contiguous with no gaps, no overlaps, no out-of-range quote blocks, and exact Italian/Japanese parity with the base text and `21.txt`.
- **§11 (`118～135行`) unquoted lines**: quote block jumps from l. 120 to l. 130, omitting ll. 121–129 (the remaining six demons' names and Dante's plea to go without escort, though the prose summarizes Dante's skepticism).
- **Minor omissions relative to references**:
  - §4 (`37～45行`) does not mention Buti's traditional identification of the Lucchese elder as Martino Bottaio (noted in both references; not securely established by the text itself).
  - §4 does not gloss `マーレブランケ` when it first appears at l. 37 (deferred until §11).
  - §5 (`46～54行`) omits the classic wordplay/ambiguity linking *convolto* (arched back, as if bowing in prayer) to *Santo Volto* (l. 48).
  - §7 (`58～90行`) does not explain what Virgil's "another time" (*altra volta*, l. 63) refers to (his prior descent in *Inf.* IX), nor quote the fierce-dogs simile (ll. 67–71).
  - §10 (`112～117行`) omits the specific time of day (**7 a.m.**, five hours before noon, the Crucifixion hour in *Conv.* IV.23, noted by Oelsner) and does not cite *Matt.* 27:51 or *Inf.* XII.37–45 explicitly.

#### Content
- No factual errors found. The 1,266 + 34 = 1,300 calculation in §10 and the analysis of Malacoda's half-true deception in §§9–10 are lucid and accurate.
- Terminology consistency: `21.md` writes `マレボルジェ` / `マレブランケ` vs. `21.txt`'s `マーレボルジェ` / `マーレブランケ`; §2 calls *contrapasso* `対位罰（コントラパッソ）` (cf. `応報` elsewhere).

#### Consistent with the references
- Venetian Arsenal, barrators (*baratteria*), Santa Zita (Lucca) and *anzian*, Bonturo Dati (ironic exception), *Volto Santo* and Serchio, Caprona (1289), Malacoda's lie and 1,266-year Crucifixion earthquake dating, the ten Malebranche, Barbariccia's trumpet.

#### Priority
1. **Fix missing `」` / `「` at ll. 78–79 of `21.txt`.**
2. Unify `マーレボルジェ` / `マーレブランケ` spelling between `21.txt` and `21.md`.
3. Optionally note inner `『』` in `21.txt` l. 42 and add brief glosses in `21.md` (Martino Bottaio, *altra volta* / *Inf.* IX, 7 a.m. / *Conv.* IV.23, *convolto* pun).

### Status (2026-12-25)

- **Applied (`21.md`)**:
  - Harmonized `マレボルジェ` → `マーレボルジェ` (intro) and `マレブランケ` → `マーレブランケ` (§11) to match `21.txt` ll. 5 and 37.
  - §4: glossed `マーレブランケ` on first appearance (l. 37) and noted Buti's traditional (unconfirmed) identification of the Lucchese elder as Martino Bottaio.
  - §5: noted the older/ambiguous reading of `convolto` (l. 46) as arched/bowed back, creating ironic wordplay with *Santo Volto* (l. 48).
  - §7: clarified Virgil's *altra volta* (l. 63) as his prior descent (*Inf.* IX) and referenced the fierce-dogs simile (ll. 67–71).
  - §10: added citations to *Matt.* 27:51, *Inf.* XII.37–45, and *Convivio* IV.23 (placing the scene around 7 a.m.).
  - §11: quoted canonical ll. 121–129 (remaining six demons and Dante's plea to proceed unescorted).
  - Verified: 12 sequential sections tiling `1..139` with fullwidth `～` (U+FF5E), all 72 quote pairs matching `21.txt` verbatim and strictly inside their section ranges.
- **Remaining (`21.txt`, not modified)**:
  - Missing closing/opening quotation marks `」` / `「` at ll. 78–79.
  - Minor items: inner `「...」` instead of `『...』` at l. 42, omitted pronoun *li* at l. 78, `divin' arte` flattened at l. 16.

## Canto 22

References:
- Carlyle (`dante-la-el`: `texts/en/028-canto-22.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/023-canto-22.md`)

Targets:
- [22.txt](22.txt)
- [22.md](22.md)

### Translation (`22.txt`)

#### Issues
- **l. 94 `大柄な隊長`**: mistranslates *'l gran proposto* ("the great/chief provost or commander", referring to Barbariccia's office/rank — matching *decurio* l. 74 and *proposto* l. 123, and "great Marshal" in Carlyle/Oelsner) as physically "large-framed" (`大柄な`).
- **l. 60 `こいつは俺が抱え込んでいる`** (*mentr' io lo 'nforco*): conveys the embrace from l. 59 smoothly, but loses the graphic "enfork/straddle" sense of *inforco*. Minor.
- **l. 67 `そのあたりの出だった男`** (*un che fu di là vicino*): slightly vague rendering of *di là vicino* ("a neighbor of those parts", i.e., Sardinia near Italy, as Oelsner notes). Minor.
- **l. 19 `海豚` / l. 36 `獺`**: accurate, though unglossed kanji (especially `獺`) are somewhat archaic compared to `イルカ` in `22.md` §2. Minor.

#### Variant readings (no problem; recorded for reference)
- l. 123 `隊長の腕から`: *dal proposto lor* taken as Barbariccia ("their commander", modern consensus); both references render "from their purpose".
- l. 124 `自分の落ち度を痛感した`: *di colpa fu compunto* (Petrocchi/Oelsner); Carlyle reads *di colpo*.

#### Good points
- Zero premature quote splits; all speeches (including Ciampolo's interrupted l. 97–105 speech) match the Italian `«...»` markers accurately.
- l. 50 correctly makes `母` the subject of *m'avea generato d'un ribaldo*.
- l. 65 `イタリアの者` accurately renders *latino*; l. 85 `あっさり` catches *di piano*; l. 109 `策略をあり余るほど持ち合わせていた` renders *lacciuoli a gran divizia* idiomatically; l. 142 `熱さが、たちまち二匹の組み合いを引き離した` is crisp and faithful.
- Consistent `マーレブランケ` and `お前` between `22.txt` and `22.md`.

### Commentary (`22.md`)

#### Line ranges and gaps
- All section headings (`1～15行` through `133～151行`) are contiguous with no gaps, no overlaps, no out-of-range quote blocks, and exact Italian/Japanese parity with the base text and `22.txt`.
- **§7 (`91～111行`) unquoted lines**: quotes start at l. 103, omitting ll. 91–102 (Farfarello and the offer to summon Tuscans and Lombards), though the prose summarizes the offer accurately.
- **§10 (`133～151行`)**: only briefly summarizes ll. 145–150 (Barbariccia sending four demons across to rescue the pair). Minor.

#### Content
- No factual errors found. Correctly notes that "Ciampolo" is a traditional name not in Dante's text, identifies Theobald II of Navarre, and connects the canto's barratry theme to Dante's 1302 exile charges (as Oelsner notes on Canto 21 l. 58).
- Minor omissions relative to Oelsner: §6 does not mention Gomita's hanging by Nino Visconti or Michel Zanche's murder by Branca d'Oria (*Inf.* XXXIII.134–147) — though it sensibly distinguishes later tradition from certainty — nor gloss `latino` = Italian (l. 65) or the legal nuance of *di piano* (l. 85).
- Minor cross-canto naming note: intro uses `悪意の濠（マーレボルジェ）` (cf. `悪の濠` in 19/21/24, `悪の嚢` in 20, `悪意の嚢` in 23).

#### Consistent with the references
- Campaldino (1289) and Aretines, Barbariccia's "shawm", dolphin lore, frogs/otter imagery, Ciampolo (traditional name), King Theobald II of Navarre, *famiglia* = household, Friar Gomita of Gallura (Nino Visconti), Michel Zanche of Logudoro, Cagnazzo/Alichino/Calcabrina, duck and falcon.

#### Priority
1. Fix `大柄な隊長` → e.g., `偉そうな隊長` / `大隊長` / `隊長殿` for *'l gran proposto* in `22.txt` l. 94.
2. Minor polish in `22.txt` (l. 67 `そのあたりの出だった`, kanji `海豚`/`獺`).

### Status (2026-12-25)

- **Applied (`22.md`)**:
  - Confirmed `マーレボルジェ` / `マーレブランケ` already align with `22.txt` (l. 100).
  - §6: glossed `latino` = Italian (l. 65), noted the legal nuance of *di piano* (l. 85), and added traditional accounts of Gomita's hanging by Nino Visconti and Michel Zanche's murder by Branca d'Oria (*Inf.* XXXIII.134–147) while keeping the distinction between tradition and text.
  - §7: quoted canonical ll. 97–102 (offer to summon Tuscans and Lombards) and summarized Farfarello's threat and Barbariccia's rebuke (ll. 91–96).
  - §10: expanded the summary of ll. 145–150 (Barbariccia dispatching four demons to the opposite bank to rescue the pair trapped in the pitch crust).
  - Verified: 10 sequential sections tiling `1..151` with fullwidth `～` (U+FF5E), all 68 quote pairs matching `22.txt` verbatim and strictly inside their section ranges.
- **Remaining (`22.txt`, not modified)**:
  - `大柄な隊長` for *'l gran proposto* at l. 94.
  - Minor polish items at ll. 60, 67, and kanji `海豚`/`獺` (ll. 19, 36).

## Canto 23

References:
- Carlyle (`dante-la-el`: `texts/en/029-canto-23.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/024-canto-23.md`)

Targets:
- [23.txt](23.txt)
- [23.md](23.md)

### Translation (`23.txt`)

#### Issues
- **l. 141 `向こうで罪人たちを鉤にかけている、あの者は`**: **follows the references instead of the base Italian text!** The base text (`dante-corpus` / Petrocchi) reads **`di qua`** ("here, on this side"), whereas both Carlyle and Oelsner read *di là* ("yonder"). `23.txt` translates *di là* (`向こうで`). Decide whether to align with the base text (`こちらで` / `この側で`). (Same slip as `en/23.txt`.)
- **l. 120 `誰であれ、通り過ぎようとする者の重さを`**: omits **`pria`** ("first / before passing on", *qualunque passa, come pesa, pria*). Minor.
- **Naming mismatch with `23.md`**: `23.txt` l. 23 writes `マレブランケ`, while `23.md` §1 writes `マーレブランケ`.

#### Variant readings (no problem; recorded for reference)
- l. 63 `クリュニー`: *Clugnì* (Petrocchi / base text). Both references read *Cologna* ("Cologne").
- l. 109 `あなた方の苦しみは……`: *i vostri mali* ("your sufferings" vs. Carlyle/Oelsner "your evils").

#### Good points
- Zero premature quote splits; all speech markers match Italian `«...»` cleanly.
- **l. 27 `受け取っている`** accurately renders the notoriously tricky *'mpetro* ("obtain/receive", from *impetrare*, not "petrify").
- l. 7 nicely adds `「今」を表す` to clarify *mo* and *issa*; l. 47 `陸の水車小屋` (*molin terragno*), l. 58 `うわべを飾った者たち` (*gente dipinta*), l. 90 `あの重い祭服` (*la grave stola*), and l. 148 `あのいとしい足の跡` (*poste de le care piante*) are all crisp and effective.

### Commentary (`23.md`)

#### Line ranges and gaps
- All section headings (`1～9行` through `145～148行`) are contiguous with no gaps, no overlaps, no out-of-range quote blocks, and exact Italian/Japanese parity with the base text and `23.txt`.
- **§5 (`61～87行`) / §6 (`88～102行`) gap**: §5 discusses only ll. 61–67 (the cloaks, Cluny, Frederick II) and skips ll. 68–87 entirely (the painfully slow procession, Dante's request to find someone known, the Tuscan cry, waiting for the two friars with *occhio bieco*). §6 refers back to ll. 70–72 and l. 78 (`歩みは鉛のために極端に遅く…走っているように見えます`).
- **§7 (`103～114行`) / §8 (`115～132行`) mismatch and omission**: §7 omits ll. 109–114 (Dante's broken-off remark and first sight of Caiaphas writhing and blowing into his beard); §8 opens by describing the three-stake crucifixion (l. 111, inside §7's range) and omits **ll. 124–126** (Virgil's astonishment, *maravigliar*, at Caiaphas's ignominious punishment). Adjusting to `103～108行` / `109～132行` (or `109～126行` / `127～132行`) would align prose and ranges cleanly.

#### Content
- No factual errors found. **§8 accurately cites `『ヨハネによる福音書』第11章`** (John 11:50 — avoiding Oelsner's typo "John xii. 49, 50") and contextualizes the anti-Jewish trope in l. 123 thoughtfully and critically.
- §1 appropriately notes variants of Aesop's frog-and-mouse fable (Oelsner notes a version where the mouse escapes, paralleling Ciampolo).
- §10 accurately cites *John* 8:44 for `嘘の父`.
- Minor cross-canto naming note: intro uses `悪意の嚢（マーレボルジェ）` (cf. `悪の濠` in 19/21/24, `悪の嚢` in 20, `悪意の濠` in 22).

#### Consistent with the references
- Friars Minor, Aesop's frog and mouse fable, *mo* and *issa*, lead-backed glass mirror, maternal rescue, gilded lead cloaks (Cluny, Frederick II legend), Catalano dei Malavolti and Loderingo degli Andalò (Jovial Friars, 1266 *podestà*, Gardingo / Uberti), Caiaphas (*John* 11:50) and Annas, broken bridge from Christ's earthquake, Malacoda's lie exposed (*John* 8:44).

#### Priority
1. Decide l. 141 in `23.txt`: align `向こうで` with the base text's *di qua* (`こちらで`).
2. Realign §7/§8 (`103～108行` / `109～132行`) and add brief coverage of ll. 68–87 (§5) and Virgil's astonishment at ll. 124–126 (§8).
3. Unify `マレブランケ` (`23.txt`) vs. `マーレブランケ` (`23.md`).

### Status (2026-12-25)

- **Applied (`23.md`)**:
  - Harmonized `マーレブランケ` → `マレブランケ` (§1) to match `23.txt` l. 23 (`23.txt` contains neither `マーレボルジェ` nor `マレボルジェ`; intro keeps `マーレボルジェ`).
  - §5 (`61～87行`): quoted canonical ll. 70–72 and 76–78 and added prose covering ll. 68–87 (the painfully slow left-hand procession, Dante's request, Tuscan recognition, waiting and the friars' silent *occhio bieco*).
  - Realigned §7/§8 from `103～114行` / `115～132行` to `103～108行` / `109～132行`.
  - §8: quoted canonical ll. 109–114 (broken-off remark and first sight of Caiaphas writhing/blowing into his beard) and ll. 124–126 (Virgil's *maravigliar*); explained Virgil's marveling over Caiaphas as stemming from both the ignominy of the punishment and the fact that Virgil's earlier descent (*Inf.* IX.22–27, XXI.63) preceded Christ's Passion, when Caiaphas was not yet there.
  - Verified: 11 sequential sections tiling `1..148` with fullwidth `～` (U+FF5E), all 83 quote pairs matching `23.txt` verbatim and strictly inside their section ranges.
- **Remaining (`23.txt`, not modified)**:
  - l. 141 renders *di là* (`向こうで`) instead of the base Italian text's *di qua*.
  - Minor omission of *pria* at l. 120.

## Canto 24

References:
- Carlyle (`dante-la-el`: `texts/en/030-canto-24.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/025-canto-24.md`)

Targets:
- [24.txt](24.txt)
- [24.md](24.md)

### Translation (`24.txt`)

#### Issues
- **ll. 54–55 `へたり込まないかぎりは。」` / `「さらに長い階段を登らねばならぬ。`**: premature quote split (`」` / `「`). In the base Italian text, Virgil's exhortation is one continuous speech from l. 47 (`«ché, seggendo in piuma,`) through l. 57 (`or fa sì che ti vaglia».`). Remove closing `」` on l. 54 and opening `「` on l. 55.
- **ll. 139–140 `そして、その罪はかつて偽って他人に着せられた。」` / `「だが、この姿を見たことをおまえが喜ばぬように、`**: premature quote split (`」` / `「`). In the base Italian text, Vanni Fucci's speech runs continuously from l. 133 (`«Più mi duol che tu m'hai colto`) through l. 151 (`perché doler ti debbia!».`). Remove closing `」` on l. 139 and opening `「` on l. 140.
- **l. 85 `もはやリビアは、その砂漠を誇るがよいなどと思うな`**: awkward/ungrammatical Japanese syntax mixing a permissive imperative (`誇るがよい`) with a negative prohibition (`などと思うな`). Rewrite as e.g. `もはやリビアよ、その砂漠を誇るな` or `もはやリビアは、その砂漠を誇るまい`.
- **l. 6 `絵筆`** (*penna*): strictly a writer's/copyist's quill pen (matching *assempra*, "copies/transcribes", l. 4), though `絵筆` is echoed in `24.md` §1 (`画家`). Minor.
- **l. 7 `若い農夫`** (*villanello*): the diminutive conveys "humble/poor peasant" rather than specifically "young". Minor.
- **l. 2 `髪のような光を整え`** (*i crin sotto l'Aquario tempra*): `整え` slightly softens *tempra* ("tempers/warms"). Minor.
- **Naming mismatch with `24.md`**: `24.txt` l. 37 writes `マレボルジェ`, while `24.md` intro writes `マーレボルジェ`.

#### Variant readings (no problem; recorded for reference)
- l. 3 `夜がすでに一日の半分へと近づいてゆくころ`: modern consensus reading of *al mezzo dì* (equinox). Oelsner also notes Butler's *Ottimo* reading taking *mezzo dì* as "south".
- l. 70 `生きた目`: literal rendering of *li occhi vivi* (matching both references and `eo/`; `en/`/`el/` read "keen eyes").
- l. 104 `塵`: *la polver* (Petrocchi/Oelsner); Carlyle reads *la cener*.
- l. 119 `おお、神の力よ`: *Oh potenza di Dio* (Petrocchi/Oelsner); Carlyle reads *O Giustizia di Dio*.

#### Good points
- Clear, forceful pacing in Virgil's fame speech (ll. 46–57), the phoenix simile (ll. 106–111), and Vanni Fucci's self-definition (ll. 124–126 `私生児の俺には似合いだった`).
- Accurate technical/mythological vocabulary: `ヘリオトロープの石` (l. 93), `閉塞` (in `24.md` §10 for *oppilazion*, l. 114), `逃げぬよう` (l. 127, *mucci*).

### Commentary (`24.md`)

#### Line ranges and gaps
- All section headings (`1～15行` through `142～151行`) are contiguous with no gaps, no overlaps, no out-of-range quote blocks, and exact Italian/Japanese parity with the base text and `24.txt`.
- **§3 (`22～45行`) significant omission**: quotes only ll. 28–33 and completely skips **ll. 34–40** (Malebolge's overall slope toward the central well, making each inner bank shorter than the outer bank — explained by both Carlyle and illustrated by Scartazzini's diagram in Oelsner). In addition, **ll. 43–45** (Dante collapsing out of breath) are discussed at the start of **§4 (`46～60行`)**, outside §4's range.
- **§12 (`127～141行`) / §13 (`142～151行`) minor boundary mismatch**: ll. 140–141 begin Vanni Fucci's prophecy; `127～139行` / `140～151行` matches the speech break cleanly.

#### Content
- No factual errors found. **§13 wisely tracks the modern consensus date `1302年`** (Serravalle) for Moroello Malaspina's victory while noting scholarly debate over *Campo Piceno* (Carlyle gives 1304, Oelsner 1302).
- §12 gives `1292〜1293年ごろ` for the sacristy theft (San Jacopo chapel in Pistoia Cathedral); optionally mention the falsely accused Rampino de' Foresi (and Vanni della Nona in Carlyle).
- §11 explains `mul` (`ラバ` / `私生児`) clearly; optionally mention Vanni's father, Fucci de' Lazari (Carlyle).
- §1's `画家` / `絵筆` tracks `24.txt` l. 6 `絵筆` consistently (though *penna*/*assempra* is strictly a copyist's pen).

#### Consistent with the references
- Aquarius / hoar-frost simile, Virgil's exhortation on fame and "longer stair", Lucan's Libyan serpents (*Phars.* IX), heliotrope stone, phoenix (*Metam.* XV), seizure/epilepsy simile, Vanni Fucci of Pistoia (sacristy theft 1292–1293, false accusation), White/Black Guelfs (1301–1302), Moroello Malaspina and *Campo Piceno*.

#### Priority
1. **Fix `24.txt` l. 85** (`誇るがよいなどと思うな` → clean prohibition).
2. Remove the two premature quote splits in `24.txt` (ll. 54–55 and ll. 139–140).
3. Add a brief explanation of Malebolge's inward slope (ll. 34–40) in `24.md` §3, and optionally realign §3/§4 (`22～42行` / `43～60行`) and §12/§13 (`127～139行` / `140～151行`).
4. Unify `マレボルジェ` (`24.txt`) vs. `マーレボルジェ` (`24.md`).

### Status (2026-12-25)

- **Applied (`24.md`)**:
  - Harmonized `マーレボルジェ` → `マレボルジェ` (intro) to match `24.txt` l. 37.
  - §1: added a brief parenthetical noting *penna* (l. 6) strictly refers to a writer's/copyist's quill pen (matching *assempra*, l. 4), without altering the quote block.
  - Realigned §3/§4 from `22～45行` / `46～60行` to `22～42行` / `43～60行`.
  - §3: quoted canonical ll. 34–40 and explained Malebolge's inward slope toward the central well (*bassissimo pozzo*), making each inner bank shorter and lower than the outer bank (explaining how Dante completes the climb).
  - §4: quoted canonical ll. 43–45 (Dante collapsing out of breath) before ll. 46–54.
  - §11: noted early commentators identify Vanni Fucci's father as Fucci de' Lazari.
  - Realigned §12/§13 from `127～141行` / `142～151行` to `127～139行` / `140～151行`; noted early commentators' mention of Rampino de' Foresi as the falsely accused and normalized `1292〜1293` to fullwidth `～` (U+FF5E); quoted canonical ll. 140–142 in §13.
  - Verified: 13 sequential sections tiling `1..151` with fullwidth `～` (U+FF5E), all 89 quote pairs matching `24.txt` verbatim and strictly inside their section ranges.
- **Remaining (`24.txt`, not modified)**:
  - Premature quote splits at ll. 54–55 and ll. 139–140.
  - Awkward mixed syntax at l. 85 (`誇るがよいなどと思うな`).
  - Minor wording items at ll. 2 (`整え`), 6 (`絵筆`), and 7 (`若い農夫`).

## Canto 25

References:
- Carlyle (`dante-la-el`: `texts/en/031-canto-25.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/026-canto-25.md`)

Targets:
- [25.txt](25.txt)
- [25.md](25.md)

### Translation (`25.txt`)

#### Issues
No major errors found.

- **l. 33 «百発は食らったろうが、十発目にはもう何も感じなかった。»**: minor paraphrase of *gliene diè cento, e non sentì le diece* ("gave him perhaps a hundred, and he did not feel ten [of them]", i.e., he died before ten blows landed, not specifically "by the tenth"). Readable and idiomatic, though *十発も感じなかった* is slightly closer.
- **l. 137 «しゅうしゅうと音を立てながら»**: accurate for *suffolando* ("hissing"); note that `25.md` §8 refers to it slightly differently as `口笛のような音を立てて`. Minor cross-file wording drift.

#### Variant readings (no problem; recorded for reference)
- **l. 65 «紙の上を»**: renders *per lo papiro suso* as "paper", matching both Carlyle and Oelsner (modern commentators also debate *papiro* as a lamp/candle wick).
- **l. 144 «筆がいくらか乱れた»**: follows *la penna abborra* (base text / Petrocchi / Oelsner); Carlyle reads *la lingua*.

#### Good points
- Multi-tercet speeches and nested quotations are cleanly punctuated: Virgil's speech (ll. 25–33) stays open across tercets, the onlookers' cry (ll. 68–69) and Francesco's remark (ll. 140–141) stay intact, and l. 6 (`「もうそれ以上しゃべらせぬ」`) is cleanly framed.
- Both metamorphoses (ll. 49–78 and ll. 103–138) track every anatomical correspondence accurately, including *liste* (l. 73), *part... alimento* (ll. 85–86), the reciprocal limb/genital exchange (ll. 112–117), and *gote scempie* (l. 126).
- Preserves the philosophical terms *forma* / *matera* (`形` / `質料`, ll. 101–102) and the nautical image of *zavorra* (`人間の屑ども`, l. 142; unpacked as ballast in `25.md` §9).

### Commentary (`25.md`)

#### Line ranges and gaps
- All ten sections (`1～9`, `10～15`, `16～33`, `34～48`, `49～78`, `79～93`, `94～102`, `103～138`, `139～144`, `145～151`) are contiguous and cover lines 1–151 cleanly. Every quoted block falls within its section's declared line range.

#### Content
- **§1 (`1～9行`)**: Quotes `25.txt` l. 2 (`卑猥な侮辱のしるし`) and then explains `「両手でフィーケを作る」` in prose — accurate and helpful, though putting *フィーケ* directly in parentheses would make the link to the quoted line even clearer.
- **§3 (`16～33行`)**: Rightly notes that Dante reimagines Cacus as a centaur (contrary to *Aeneid* viii, where Oelsner points to *semihominis Caci*). Minor omission: does not mention that Hercules killing Cacus with a club follows Livy (i. 7) rather than Virgil's strangulation account. Also skips quoting or commenting on *l'acerbo* (l. 18).
- **§4 (`34～48行`) / §10 (`145～151行`)**: Identifies Cianfa Donati, Agnello Brunelleschi, Buoso (noting the disputed surname), Puccio Sciancato (Galigai), and Francesco de' Cavalcanti (noting Carlyle calls him Guercio de' Cavalcanti; modern consensus identifies Francesco, nicknamed *il Guercio*). Minor omission: Carlyle's Argument notes that both Black (Cianfa, Agnello) and White (Guercio, Buoso) Florentine factions are represented, and that all five are Florentine nobles — useful context only touched on indirectly here.
- **Terminology**: Intro uses `悪の嚢（マーレボルジェ）` (cf. drift across Cantos 26–29: `悪意の濠（マレボルジェ）` in 26–27, `悪意の嚢（マーレボルジェ）` in 28, `悪の濠（マレボルジェ）` in 29).

#### Consistent with the references
- Vanni Fucci's *fiche* gesture and blasphemy.
- Pistoia and the Catiline-remnant origin legend (*seme*, l. 12).
- Capaneus comparison (l. 15; *Inf.* xiv).
- Cacus (*Aeneid* viii) and placement in Bolgia 7 for fraudulent theft rather than Circle 7.
- Cianfa Donati and Agnello Brunelleschi fusion; Lucan (Sabellus and Nasidius, *Pharsalia* ix) and Ovid (Cadmus and Arethusa, *Metamorphoses* iv–v).
- Buoso (noting disputed family: Abati vs. Donati), Puccio Sciancato, Francesco de' Cavalcanti, and Gaville's vengeance.

#### Priority
1. Minor: optionally clarify in `25.md` §3 that Cacus's death by Hercules's club follows Livy rather than Virgil, and note in §10 the Black/White noble-family balance (per Carlyle's Argument).
2. Minor: tighten l. 33 slightly (*e non sentì le diece*) if desired, and align `25.md` §8's `口笛のような音` with `25.txt` l. 137's `しゅうしゅうと音`.
3. Minor (series-wide): unify the gloss for *Malebolge* across Cantos 25–29.

---

### Status (2026-12-25)

Applied to `25.md`:
- **§1**: Linked the prose gloss *フィーケ（fiche）* directly to the quoted translation at l. 2 (`卑猥な侮辱のしるし`).
- **§3**: Added canonical quote ll. 31–33 (completing Virgil's Cacus speech); glossed `l'acerbo` (l. 18); contrasted *Aeneid* viii (*semihomo*, strangulation) with Livy i. 7 and Ovid *Fasti* i (Hercules killing Cacus with a club); noted the literal sense of *e non sentì le diece* (l. 33).
- **§8**: Harmonized `口笛のような音を立てて` to `しゅうしゅうと音を立てて`, matching `25.txt` l. 137.
- **§10**: Added context on the noble origins and Black/White faction balance among the five Florentine thieves (Cianfa, Agnello vs. Buoso, Francesco, nicknamed *il Guercio*).

Deferred (`25.txt` untouched in this commentary-only pass):
- Minor paraphrase smoothing at l. 33 (*e non sentì le diece*).

## Canto 26

References:
- Carlyle (`dante-la-el`: `texts/en/032-canto-26.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/027-canto-26.md`)

Targets:
- [26.txt](26.txt)
- [26.md](26.md)

### Translation (`26.txt`)

#### Issues
No major errors found.

- **l. 14 «先ほど下るとき、岩の突起が足場となってくれたところを、»**: follows the older two-word reading *i borni* ("curbstones / projecting rocks", as in Carlyle and Oelsner), whereas the base Italian (`dante-corpus` / Petrocchi) prints one-word **`iborni`**, which modern editors frequently gloss as "pale / dim-sighted / blinded" (though *i borni* vs. *iborni* remains a famous debated crux). Worth verifying which reading the edition intends and adding a note in `26.md` §2.
- **l. 57 «かつて神の怒りを招いたように、その報いを受けている。»**: renders *come a l'ira* as provoking divine wrath ("as they once incurred God's wrath"). Both references take *ira* as the heroes' own wrath/passion against Troy ("as *erst* in wrath"). The divine-wrath reading is defensible, though interpretive.
- **ll. 41–42 «どの炎も、隠し取ったものを見せず、 / それぞれが一人の罪人を包み隠しているのだ。»**: *invola* ("steals") echoes *furto* ("theft") in l. 41; `包み隠している` softens the theft verb slightly (accurate in sense, slight loss of verbal echo).
- **ll. 114–115 «これほどわずかしか残されていない目覚めの時を、 / われわれの感覚に残されたこの時を使って、»**: minor stylistic repetition (`残されていない` / `残された`).

#### Variant readings (no problem; recorded for reference)
- **l. 14 *iborni* / *i borni***: see note above (`dante-corpus`/Petrocchi prints *iborni*; both English references print *i borni*).
- **l. 115 «われわれの感覚に»**: follows *d'i nostri sensi* (base text / Petrocchi); both Carlyle and Oelsner read *de' vostri sensi*.
- **ll. 127–128 «すでにもう一方の極の星々を、ことごとく、 / 私は夜に見ていた。»**: takes Ulysses ("I") as subject of *vedea* and *la notte* adverbially ("at night"), a standard reading in Italian commentaries (both Carlyle and Oelsner take *la notte* as subject: "Night already saw...").

#### Good points
- Ulysses's long narrative (ll. 90–142) properly stays open in `「...」` and cleanly nests the *orazion picciola* (ll. 112–120) inside `『...』` — exemplary punctuation.
- The firefly simile (ll. 25–33), Elisha/Elijah simile (ll. 34–42), Virgil's address (ll. 79–84), and closing shipwreck (ll. 136–142, including *primo canto* and *com' altrui piacque*) read smoothly and faithfully.
- Preserves the thematic link of wings (*batti l'ali*, l. 2; *de' remi facemmo ali*, l. 125) and *folle volo* (`狂おしい飛翔`, l. 125).

### Commentary (`26.md`)

#### Line ranges and gaps
- All eleven sections (`1～12`, `13～24`, `25～48`, `49～63`, `64～90`, `91～105`, `106～111`, `112～123`, `124～129`, `130～135`, `136～142`) are contiguous and cover lines 1–142 cleanly. Every quoted block falls within its section's declared line range.
- **Minor omission in §1 (`1～12行`)**: explains Prato as the neighboring town (`近隣都市プラート`), without mentioning **Cardinal Nicholas of Prato** (interdict of 1304, the 1304 Carraia bridge collapse and great fire), which **both** Carlyle and Oelsner treat as the primary/preferred reading of l. 9.
- **Minor omission in §2 (`13～24行`)**: summarizes ll. 13–18 in one clause (`岩だらけの道を登ったダンテは`) without noting the *iborni*/*i borni* textual crux at l. 14.

#### Content
- Very strong thematic reading throughout: balances the nobility of *virtute e canoscenza* against the danger of eloquence unguided by virtue and obligation.
- **§4 (`49～63行`)**: Accurately distinguishes Deidamia's grief after death (*morta*) and covers all three stratagems (Wooden Horse, Achilles/Deidamia, Palladium).
- **§7 (`106～111行`)**: Minor detail omitted — does not name Mount Abyla and Mount Calpe (from Oelsner's note on the Pillars of Hercules).
- **Terminology**: Consistently uses `ウリッセ` (matching `26.txt`), which **clashes with Canto 27's commentary (`27.md`)**, where he is called **`ユリシーズ`**. Also uses `悪意の濠（マレボルジェ）`.

#### Consistent with the references
- Invective against Florence, five Florentine thieves, and morning dreams.
- Elisha ("avenged by the bears") and Elijah's chariot (*2 Kings* ii).
- Eteocles and Polynices's divided pyre flame (*Thebaid* xii).
- Ulysses and Diomedes (Trojan Horse, Deidamia/Achilles, Palladium).
- Virgil speaking for the Greeks and Dante's lack of direct access to Greek Homer.
- Circe and Gaeta (*Aen.* vii), family triad (Telemachus, Laertes, Penelope), Pillars of Hercules, *orazion picciola*, crossing into the southern hemisphere, five lunar months, Mount Purgatory, and divine-willed shipwreck.

#### Priority
1. Medium: in `26.md` §1, mention Cardinal Nicholas of Prato (and the 1304 disasters) alongside the town-of-Prato reading of l. 9.
2. Medium (cross-canto): standardize `ウリッセ` (Canto 26) vs. `ユリシーズ` (`27.md`).
3. Minor: add a brief note on the *iborni* / *i borni* crux at l. 14 in `26.md` §2 (and check `26.txt` l. 14 against the intended base-text reading).
4. Minor: smooth the `残されていない...残された` repetition in `26.txt` ll. 114–115 and consider noting the interpretive option for *a l'ira* (l. 57).

---

### Status (2026-12-25)

Applied to `26.md`:
- **Intro**: Standardized `マレボルジェ` to `マーレボルジェ`.
- **§1**: Added Cardinal Nicholas of Prato and the 1304 Florentine disasters (interdict, Carraia bridge collapse, great fire) alongside the neighboring-town reading of Prato at l. 9.
- **§2**: Added canonical quote ll. 13–15 and a brief note on the *iborni* vs. *i borni* textual crux at l. 14.
- **§4**: Noted the alternative reading of *a l'ira* (l. 57) as the heroes' own wrath/enmity alongside the divine-wrath translation.
- **§7**: Named Mount Calpe and Mount Abyla for the Pillars of Hercules and mentioned Seville and Ceuta (ll. 110–111).

Deferred (`26.txt` untouched in this commentary-only pass):
- Checking *iborni* vs. *i borni* (l. 14), *a l'ira* (l. 57), *invola* verbal echo (l. 42), and the `残されていない…残された` repetition (ll. 114–115).

## Canto 27

References:
- Carlyle (`dante-la-el`: `texts/en/033-canto-27.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/028-canto-27.md`)

Targets:
- [27.txt](27.txt)
- [27.md](27.md)

### Translation (`27.txt`)

#### Issues
- **Nested quotation marks — five speeches inside Guido's `「...」` (ll. 61–129) mistakenly use outer `「...」` instead of inner `『...』`**:
  - **ll. 100–105** (Boniface VIII): `すると彼は重ねて言った。「心配することはない。...あの鍵が。」`
  - **ll. 108–111** (Guido quoting himself): `そして私は言った。「父よ、あなたが私を清めてくださるのなら、...勝利させるでしょう。」`
  - **ll. 114–120** (black cherub): `彼に言った。「連れていくな。...それを許さないからだ。」`
  - **ll. 122–123** (black cherub): `悪魔が私を捕らえ、こう言ったときに。「おそらく、 / 私が論理に通じているとは、思ってもいなかっただろう！」`
  - **l. 127** (Minos): `言った。「こいつは、人を隠す炎に処せられる罪人の一人だ。」`
  All five should use `『...』` (matching `27.txt` l. 21 and `26.txt` ll. 112–120), otherwise Guido's outer speech appears prematurely closed at l. 105, l. 111, etc.
- **ll. 8–9 «その声は、それを造った男自身の泣き声であった――それは当然の報いだった――、 / やすりを使ってその雄牛を仕上げた、あの男の。»**: minor awkward parenthetical dash + comma (`――、`) splitting `男` from its relative modifier `やすりを使ってその雄牛を仕上げた、あの男の`.

#### Variant readings (no problem; recorded for reference)
- **l. 117 «その髪元に取りついていた»**: literal rendering of *a' crini* ("by his hair"), matching both Carlyle and Oelsner.
- **l. 127 «人を隠す炎»**: idiomatic gloss of *foco furo* (lit. "thievish fire", explained in `27.md` §10).

#### Good points
- Line 21 properly nests Virgil's Lombard phrase in `『...』` inside Guido's `「...」`.
- The Romagna heraldic survey (ll. 40–54) reads crisply, accurately capturing *fan d'i denti succhio* (`歯を錐のように突き立てています`, l. 48) and *il lïoncel dal nido bianco* (`白い巣の小獅子`, l. 50).
- Clear rendering of the black cherub's syllogism (ll. 118–120) and Minos's eight tail-turns (ll. 124–125).

### Commentary (`27.md`)

#### Line ranges and gaps
- All eleven sections (`1～18`, `19～36`, `37～57`, `58～66`, `67～84`, `85～99`, `100～105`, `106～111`, `112～123`, `124～132`, `133～136`) are contiguous and cover lines 1–136 cleanly. Every quoted block falls within its section's declared line range.
- **Minor gaps**:
  - **§2 (`19～36行`)**: summarizes Virgil's Lombard speech as `北イタリア風の言葉` without quoting or explaining l. 21 (*Istra ten va, più non t'adizzo*) or noting Virgil's Mantuan/Lombard origin.
  - **§5 (`67～84行`)**: summarizes the nautical old-age metaphor (*calar le vele e raccoglier le sarte*, ll. 79–81) without quoting it or noting Carlyle's cross-reference to *Convivio* iv. 28 (where Dante praises Guido's retirement).
  - **§6 (`85～99行`)**: passes over **ll. 89–90** (the fall of Acre in 1291 and Christian merchants aiding the Sultan), which both Carlyle and Oelsner explain.
  - **§9 (`112～123行`)**: does not mention the parallel angel-vs.-devil contest over Guido's son Buonconte (*Purg.* v. 100 sqq., noted by Oelsner).

#### Content
- **Cross-canto name inconsistency**: calls Ulysses **`ユリシーズ`** (intro, §1, §10), whereas `26.txt` and `26.md` consistently use **`ウリッセ`**. Also uses `悪意の濠（マレボルジェ）` (cf. `悪の嚢（マーレボルジェ）` in Canto 25).
- **§3 (`37～57行`) table**: Accurate and readable. Minor nuance on **Faenza/Imola** (Maghinardo Pagani): interprets *da la state al verno* solely as temporal party-switching (`陣営を変える`), whereas Oelsner notes the geographical reading (south = Guelf Florence vs. north = Ghibelline Romagna). On **Forlì**, could briefly name Pope Martin IV / John of Appia (1282 siege).
- **§8 (`106～111行`)**: Responsibly notes that Guido's secret counsel over Palestrina (1298) is not independently verified as historical fact.
- **§10 (`124～132行`)**: Correctly clarifies that Minos's eight turns signify the **8th Circle**, not the 8th bolgia.

#### Consistent with the references
- Sicilian bull (Phalaris and Perillus).
- Romagna in 1300 (Polenta / Ravenna / Cervia; Ordelaffi / Forlì / 1282; Malatesta / Verrucchio / Montagna; Maghinardo Pagani / Faenza / Imola; Cesena).
- Guido da Montefeltro (Franciscan entry 1296, death 1298; lion vs. fox).
- Boniface VIII and the Colonna war / Palestrina (1298), Constantine and Sylvester on Mount Soracte, Celestine V's resignation.
- St. Francis vs. the black cherub's logic; Minos (eight turns = eighth circle); *foco furo*.

#### Priority
1. **High**: Fix the five nested quotation marks in `27.txt` (ll. 100–105, 108–111, 114–120, 122–123, 127) from `「...」` to `『...』`.
2. Medium (cross-canto): change `ユリシーズ` in `27.md` (intro, §1, §10) to `ウリッセ` to match Canto 26.
3. Minor: in `27.md`, add brief notes on Acre / Sultan's merchants (ll. 89–90), *Istra ten va...* (l. 21), and the geographical reading of *state/verno* (l. 51).
4. Minor: smooth the dash/comma phrasing in `27.txt` ll. 8–9.

---

### Status (2026-12-25)

Applied to `27.md`:
- **Intro / §1 / §10**: Standardized `マレボルジェ` to `マーレボルジェ` and harmonized `ユリシーズ` to `ウリッセ` (matching `26.txt` and `26.md`).
- **§2**: Added canonical quote ll. 19–21 and explained Virgil's Lombard phrase *Istra ten va, più non t'adizzo* (l. 21) and Mantuan background.
- **§3**: Updated the Romagna table to name Pope Martin IV and John of Appia for Forlì (1282) and added the geographical reading (Guelf Florence vs. Ghibelline Romagna) for *da la state al verno* (l. 51).
- **§5**: Added canonical quote ll. 79–81 and cross-referenced Dante's nautical old-age metaphor and praise of Guido in *Convivio* iv. 28.
- **§6**: Added canonical quote ll. 88–90 and explained Acre's fall (1291) and Christians trading in the Sultan's land.
- **§9**: Noted the parallel angel-vs.-devil contest over Guido's son Buonconte (*Purg.* v).

Deferred (`27.txt` untouched in this commentary-only pass):
- **High**: Fixing the five nested quotation marks inside Guido's speech (ll. 100–105, 108–111, 114–120, 122–123, 127) from `「...」` to `『...』`.
- Minor dash/comma smoothing at ll. 8–9.

## Canto 28

References:
- Carlyle (`dante-la-el`: `texts/en/034-canto-28.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/029-canto-28.md`)

Targets:
- [28.txt](28.txt)
- [28.md](28.md)

### Translation (`28.txt`)

#### Issues
No major errors found.

- **ll. 15–18 «そして、今なおその骨が寄せ集められる人々も加わったとしても、 / チェプラーノに――そこでは裏切りを働いた、 / プーリアの者が一人残らず――、そしてタリアコッツォにも、 / 老いたアラルドが、武器を取らずに勝利した、あの地にも。»**: minor syntactic awkwardness. `加わったとしても` duplicates `集まったとしても` (l. 7) and separates `骨が寄せ集められる` from its trailing locations (`チェプラーノに...タリアコッツォにも`), reading slightly like an afterthought. Could be smoothed by putting the two place names before the verb.

#### Variant readings (no problem; recorded for reference)
- **l. 10 «トロイア人との戦いや»**: follows *per li Troiani* (base text / Petrocchi / Oelsner); Carlyle reads *per li Romani* (`28.md` §2 bridges both by explaining the Romans as descendants of the Trojans).
- **l. 135 «若き王に»**: follows standard *al re giovane* (Henry the Young King, son of Henry II).

#### Good points
- **l. 107**: Correctly nests Mosca's proverb in `『やってしまえば片がつく』` inside outer `「...」` (cleaner than the English translation, which had nested double quotes).
- All multi-tercet speeches (Muhammad ll. 30–45 and ll. 55–60; Virgil ll. 46–51; Pier da Medicina ll. 70–90 and ll. 96–99; Bertran de Born ll. 130–142) open and close cleanly.
- Faithful and vivid across the harsh diction: *mezzul / lulla* (l. 22), *si trulla* (l. 24), *tristo sacco / merda* (ll. 26–27), *mazzerati* (l. 80), *sotto l'asbergo* (l. 117), *pesol* (l. 122), and *contrapasso* (`罪に照応する報い`, l. 142).

### Commentary (`28.md`)

#### Line ranges and gaps
- All twelve sections (`1～6`, `7～21`, `22～30`, `31～42`, `43～54`, `55～63`, `64～90`, `91～102`, `103～111`, `112～117`, `118～129`, `130～142`) are contiguous and cover lines 1–142 cleanly. Every quoted block falls within its section's declared line range.
- **Minor omissions**:
  - **§2 (`7～21行`)**: mentions Manfred's defeat at Ceprano without naming the battle of **Benevento (1266)**, and does not name Conradin at Tagliacozzo (1268) or Erard de Valéry's full name.
  - **§6 (`55～63行`)**: does not name Fra Dolcino's movement (Apostolic Brothers) or Margaret of Trent.
  - **§7 (`64～90行`)**: passes over the Po-valley geographical span of *Vercelli a Marcabò* (l. 75) and does not explicitly identify *la terra* (l. 86) as Rimini (though §8 links Curio to Caesar crossing the Rubicon).

#### Content
- **Transliteration mismatch**: `28.md` §2 writes **`老アラール`** (French form), whereas `28.txt` l. 18 writes **`老いたアラルド`** (Italian form).
- **§4 (`31～42行`)**: Handles Muhammad and Ali responsibly, explicitly framing the placement as medieval Latin Christian polemic rather than objective Islamic history. Correctly identifies Ali as Muhammad's cousin and son-in-law.
- **§9 (`103～111行`)**: Dates the Buondelmonte murder to **1216** (modern scholarly consensus; Carlyle's note cites Villani's traditional 1215). Recorded as a reference-date difference, not an error.
- **§12 (`130～142行`)**: Highlights the wordplay *parti'* / *partito* and rightly notes that *contrapasso* appears nowhere else in the *Comedy*.
- **Terminology**: Intro uses `悪意の嚢（マーレボルジェ）` (cf. `悪の嚢` in 25, `悪意の濠` in 26–27).

#### Consistent with the references
- *Parole sciolte* (prose) and the ineffability topos.
- Livy and Cannae rings, Robert Guiscard, Ceprano (treachery), Tagliacozzo (Alardo).
- Muhammad and Ali, Fra Dolcino (1307), Pier da Medicina, Guido del Cassero and Angiolello, Malatestino, Cattolica, and Focara's wind.
- Curio (Lucan, *Pharsalia* i), Mosca dei Lamberti / Buondelmonte, and Bertran de Born / Henry the Young King / Ahithophel (*2 Sam.* xv–xvii) / *contrapasso*.

#### Priority
1. Minor: smooth the word order and duplicate `加わったとしても` in `28.txt` ll. 15–18.
2. Minor: align `老アラール` (`28.md` §2) with `老いたアラルド` (`28.txt` l. 18).
3. Minor: optionally add Benevento (1266), Conradin (1268), and *Vercelli–Marcabò* / Rimini glosses in `28.md` §2 and §7.

---

### Status (2026-12-25)

Applied to `28.md`:
- **§2**: Named Charles of Anjou, Benevento (1266), and Conradin at Tagliacozzo (1268), and harmonized `老アラール` to `老いたアラルド（フランス名エラール・ド・ヴァレリー、老アラール）` (matching `28.txt` l. 18).
- **§6**: Named Fra Dolcino's movement (`使徒兄弟団`, Apostolic Brothers) and Margaret of Trent.
- **§7**: Glossed the Po Valley span *Vercelli a Marcabò* (l. 75) and explicitly identified *la terra* (l. 86) as Rimini.

Deferred (`28.txt` untouched in this commentary-only pass):
- Minor word-order smoothing and duplicate `加わったとしても` in ll. 15–18.

## Canto 29

References:
- Carlyle (`dante-la-el`: `texts/en/035-canto-29.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/030-canto-29.md`)

Targets:
- [29.txt](29.txt)
- [29.md](29.md)

### Translation (`29.txt`)

#### Issues
No major errors found.

- **l. 57 «ここに記された偽造者たちを罰している。»**: slight grammatical shift from the base Italian *punisce i falsador che qui registra* (active present, subject = *infallibil giustizia*: "whom she registers here [in this bolgia / on earth]", cf. Carlyle's *Dies irae* note). Using a passive participle (`記された`) is understandable but loses the active agency of Justice keeping a ledger.
- **ll. 88–89 «教えてくれ、イタリア人はいるか、この者たちの中に、 / この中にいる者たちの中に。»**: minor awkward repetition (`この者たちの中に` / `この中にいる者たちの中に`) translating *tra costoro / che son quinc' entro*.
- **l. 26 «お前を指さし、激しく脅しているのを見たし、»**: slightly compresses *minacciar forte col dito* (losing the separate phrase "with his finger", already suggested by `指さし`). Minor.
- **l. 41 «修道士たち»**: *conversi* means specifically "lay-brethren" rather than full choir monks. Very minor.
- **l. 85 «自分の皮を剥いでいる»**: *ti dismaglie* literally means "dismailest" (stripping scales/mail like chain-armor); clear in sense, minor loss of metaphor.

#### Variant readings (no problem; recorded for reference)
- **l. 131 «葡萄畑や広大な地所»**: follows *la gran fonda* (base text / Petrocchi: estate, land, purse). Both Carlyle and Oelsner read *la gran fronda* ("great forest / woodland").

#### Good points
- Correctly nests Griffolino's jesting quote in l. 113 (`『私は空中に舞い上がって飛ぶすべを知っている』`) inside outer `「...」`.
- Clean handling of interrupted speeches around `diss' io` / `rispuos' io` / `rispuose l'un` (ll. 13–15, 16–21, 31–36, 91–93, 109–111).
- Crisp rendering of the earthy similes (pans warming, l. 74; currycomb, ll. 76–78; *scardova* fish scales, ll. 83–84) and the irony of Capocchio's *brigata spendereccia* catalogue (ll. 125–132).

### Commentary (`29.md`)

#### Line ranges and gaps
- All ten sections (`1～12`, `13～39`, `40～51`, `52～57`, `58～72`, `73～99`, `100～108`, `109～120`, `121～132`, `133～139`) are contiguous and cover lines 1–139 cleanly. Every quoted block falls within its section's declared line range.
- **Minor/medium gaps**:
  - **§1 (`1～12行`)**: avoids the "Holy Saturday morning" error found in the English `29.md`, **but** leaves l. 10 (`月が私たちの足の下にある`) unspecified as to actual time of day (**early afternoon, ~1 PM on Holy Saturday**, six hours after moonset in Canto 20; Carlyle: "past mid-day", Oelsner: "about one o'clock"). Also passes over **l. 9** (`周囲が二十二マイル` — Malebolge's scale, compared with 11 miles in Canto 30).
  - **§2 (`13～39行`)**: names Geri del Bello only as `親族` without giving the relationship (Dante's father's cousin / son of Alighiero's brother Bello) or noting the tradition that his death was avenged ~30 years later.
  - **§6 (`73～99行`)**: does not comment on Virgil's mordantly ironic wish *se l'unghia ti basti / etternalmente* (ll. 89–90).
  - **§9 (`121～132行`)**: refers to `「浪費家の一団」` without naming the Italian *brigata spendereccia* (or noting Lano from *Inf.* xiii. 120).

#### Content
- **Minor prose/translation drift in §9**: glosses Caccia d'Asciano's *fonda* (l. 131) as `莫大な財産` ("vast fortune"), whereas `29.txt` translates `広大な地所` ("vast estate"). Both are acceptable senses of *fonda*.
- **§8 (`109～120行`)**: Sticks faithfully to Griffolino's own text (`冗談で`); could briefly mention the early commentators' note that he took money from Albero before being denounced to the Bishop of Siena.
- **§10 (`133～139行`)**: Responsibly distinguishes textual suggestion from unconfirmed biography regarding Dante and Capocchio's acquaintance, and clearly explains `自然のよい猿` as skill at imitation turned to fraud.
- **Terminology**: Intro uses `悪の濠（マレボルジェ）` (cf. `悪の嚢（マーレボルジェ）` in 25, `悪意の濠（マレボルジェ）` in 26–27, `悪意の嚢（マーレボルジェ）` in 28).

#### Consistent with the references
- Geri del Bello and the Sacchetti feud.
- *Chiostra* / *conversi* irony; Valdichiana (July–Sept), Maremma, and Sardinia.
- Plague of Aegina and the ant-born Myrmidons (*Metamorphoses* vii).
- Domestic/stable similes (pans, currycomb, fish scales).
- Griffolino d'Arezzo, Albero of Siena, Daedalus, Bishop of Siena, and Minos.
- Sienese *brigata spendereccia* (Stricca, Niccolò's clove usage, Caccia d'Asciano, Abbagliato).
- Capocchio (burned in Siena in 1293; "good ape of Nature").

#### Priority
1. Medium: in `29.md` §1, specify that l. 10 places the travelers in early afternoon (~1 PM) on Holy Saturday, and note l. 9's 22-mile circumference.
2. Minor: tighten the repetition in `29.txt` ll. 88–89 and consider making l. 57's *qui registra* active.
3. Minor: in `29.md` §2 and §9, add Geri's exact kinship (father's cousin), the *brigata spendereccia* name, and align `莫大な財産` with `29.txt` l. 131's `広大な地所`.
4. Minor (series-wide): unify *Malebolge* glosses across Cantos 25–29.

### Status (2026-12-25)

Applied to `29.md`:
- **Intro**: Standardized `マレボルジェ` to `マーレボルジェ`.
- **§1**: Added canonical quote ll. 7–9 and explained the 22-mile circumference of the ninth bolgia (l. 9, contrasted with 11 miles in Canto 30) and the time of day at l. 10 (early afternoon, ~1 p.m. on Holy Saturday, ~6+ hours after moonset in Canto 20).
- **§2**: Specified Geri del Bello's kinship (Dante's father's cousin / son of Alighiero's brother Bello) and the tradition of vengeance ~30 years later.
- **§4**: Noted the active sense of *qui registra* (l. 57, infallible Justice recording falsifiers).
- **§6**: Commented on the mordant irony of Virgil's wish *se l'unghia ti basti / etternalmente* (ll. 89–90).
- **§8**: Noted the early commentators' account that Griffolino took money from Albero before being denounced.
- **§9**: Named *brigata spendereccia* (noting Lano from *Inf.* xiii), harmonized `莫大な財産` to `広大な地所` (matching `29.txt` l. 131), and noted the *la gran fonda* / *la gran fronda* variant.

Deferred (`29.txt` untouched in this commentary-only pass):
- Active phrasing for *qui registra* (l. 57), repetition in ll. 88–89, and minor wording refinements at ll. 26, 41, 85.

## Canto 30

References:
- Carlyle (`dante-la-el`: `texts/en/036-canto-30.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/031-canto-30.md`)

Targets:
- [30.txt](30.txt)
- [30.md](30.md)

### Translation (`30.txt`)

#### Issues
- **l. 44 «ブオーゾ・ドナーティに自分をなりすまさせ、»**: Awkward/garbled causative syntax for *falsificare in sé Buoso Donati* ("to counterfeit Buoso Donati in his own person"). The causative `なりすまさせ` makes it sound as though Gianni made someone else (or himself) impersonate Buoso; something like `自らの身においてブオーゾ・ドナーティになりすまし、` or `自分をブオーゾ・ドナーティに偽り、` is far clearer and faithful to the Italian.
- **l. 117 «おまえの罪は、ほかのどんな悪党よりも多いのだ！»**: *alcun altro demonio* means "any other demon/devil" (`悪魔`), not merely `悪党` ("scoundrel/villain"). Weakens the hyperbolic comparison.
- **l. 83 «百年かけて一オンチャでも進めるなら、»**: Minor clarity point — *un'oncia* here is an inch (one-twelfth of a foot), not the weight unit "ounce." Without a gloss in the commentary, `一オンチャ` may puzzle Japanese readers.
- **l. 99 «激しい熱病のために、あれほど悪臭を放っているのだ。」**: Minor loss of nuance — *leppo* specifically means the acrid, greasy smoke of burning fat/oily matter (not just general `悪臭`).
- **l. 32 «あの悪鬼はジャンニ・スキッキだ。»**: Minor — *folletto* is "goblin/imp/sprite" (less heavy than `悪鬼`, though acceptable in context).

#### Variant readings (no problem; recorded for reference)
- **l. 6 (`andar carcata`)**: Follows Petrocchi/Oelsner rather than Carlyle (`venir carcata`).
- **l. 25 (`in due ombre`)**: Follows Petrocchi/Oelsner rather than Carlyle (`due ombre`).
- **l. 125 (`per tuo mal`)**: Follows Petrocchi (`自分の災いとなることを言うために`) rather than Carlyle/Oelsner (`per dir mal` / `per mal dir`, "to speak ill").
- **Quote-period style**: Uses `。」` inside closing brackets throughout (consistent with Cantos 31, 33, and 34, but inconsistent with Canto 32's `」。`).

#### Good points
- Cleanly handles l. 67 (`sempre mi stanno innanzi, e non indarno`) without the redundant pronoun seen in English.
- Accurately clarifies *l'un... l'altro* in l. 57 (`下唇を顎へ、上唇を上へと反らせるように`).
- Captures the polyptoton of *scusarmi / scusava* in ll. 140–141 and the sharp tone of the Master Adam–Sinon flyting.
- All quotation brackets across multi-tercet speeches are balanced and match the base Italian.

### Commentary (`30.md`)

#### Line ranges and gaps
- All 12 section line ranges (`1～27` through `142～148`) are contiguous with no gaps or overlaps, and every quoted block falls inside its section range and matches `30.txt` verbatim (notably, §6 covers `76～90`, so ll. 88–90 are properly in range, unlike `en/30.md`).
- **§2 (`28～48行`)**: Passes over the identities of **Capocchio** (bitten by Gianni Schicchi, l. 28) and **Griffolino d'Arezzo** (`l'Aretin`, l. 31), both carried over from Canto 29 and annotated in Carlyle and Oelsner.
- **§6 (`76～90行`)**: Repeats `一オンチャ` (l. 83) without explaining that it is a small unit of length (inch), and omits any mention of the Bolgia's measurements in ll. 86–87 (`undici miglia` circumference, `men d'un mezzo` width), which Oelsner notes as famously inconsistent with other cantos of Malebolge.

#### Content
- No factual or interpretive errors found.
- **Heading duplication**: `## 12. 結び――「低い欲望」から視線を引き上げる（142～148行）` is immediately followed by `## 結び――偽りが壊す信頼と、見る者に問われる心`, repeating `結び` back to back.
- **Cross-canto naming minor mismatch**: Uses `マエストロ・アダモ` in `30.md` §3 while `30.txt` uses `親方アダモ` and `31.md` §1 uses `アダモ親方`.
- Properly presents the scholarly debate over *Fonte Branda* (l. 78), favoring the spring near Romena while noting Siena's famous fountain.

#### Consistent with the references
- Athamas, Ino, Learchus, and Hecuba / Polyxena / Polydorus (Ovid *Metam.* IV, XIII).
- Gianni Schicchi, Buoso Donati, and the *donna della torma*; Myrrha.
- Master Adam of Brescia, Romena, Counts Guidi, the Baptist's florin, 3 carats of alloy, and burning in 1281.
- Potiphar's wife (Genesis 39) and Sinon (*Aeneid* II).
- The mirror of Narcissus (Ovid *Metam.*) and Virgil's rebuke over `bassa voglia`.

#### Priority
1. **Medium**: Fix the garbled causative syntax in `30.txt` l. 44 (`falsificare in sé Buoso Donati`).
2. **Low**: Change `悪党` to `悪魔` in `30.txt` l. 117 (`alcun altro demonio`).
3. **Low**: Gloss `一オンチャ` as a unit of length (~inch) and optionally add brief notes on Capocchio, Griffolino, and the Bolgia measurements (ll. 86–87) in `30.md`; tidy the back-to-back `結び` headings.

### Status (2026-12-25)

- **Applied (`30.md`)**:
  - Added canonical quote block for ll. 28–33 and identified Capocchio (Canto 29, burned in Siena in 1293) and Griffolino d'Arezzo (`l'Aretin`, Canto 29) in §2; glossed `folletto` (l. 32) and clarified *falsificare in sé Buoso Donati* (l. 44) in prose.
  - Harmonized `マエストロ・アダモ` to `親方アダモ` (noting Italian *maestro Adamo*) in §3 to match `30.txt`.
  - Added canonical quote block for ll. 82–87 in §6, glossed `一オンチャ` (*un'oncia*, l. 83) as a unit of length (~1 inch), and noted the geometric/proportional inconsistency between the tenth bolgia's measurements (11 miles circumference, >= half-mile width, ll. 86–87) and the ninth bolgia's 22 miles (Canto 29, l. 9).
  - Glossed `leppo` (l. 99) in §7 as acrid greasy smoke of burning fat/oil, and noted `alcun altro demonio` (l. 117) as "any other demon" in §8.
  - Removed the duplicated `結び` prefix from the §12 heading (`## 12. 「低い欲望」から視線を引き上げる（142～148行）`).
- **Still open (`30.txt` — out of scope)**:
  - **Medium**: Fix garbled causative syntax in l. 44 (`falsificare in sé Buoso Donati`).
  - **Low**: Change `悪党` to `悪魔` in l. 117 (`alcun altro demonio`); optionally refine `leppo` (l. 99) and `folletto` (l. 32).

## Canto 31

References:
- Carlyle (`dante-la-el`: `texts/en/037-canto-31.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/032-canto-31.md`)

Targets:
- [31.txt](31.txt)
- [31.md](31.md)

### Translation (`31.txt`)

#### Issues
- **ll. 67–69 «「ラフェール、マイ、アメッケ、ザビ、アルミ〔意味の通じない叫び〕 / と、その獣じみた口が叫び始めた、 / それより甘美な詩篇など、似つかわしくない口で。」»**: Two defects: (1) The closing bracket `」` is misplaced at the end of **l. 69** instead of the end of **l. 67**, enclosing the narrator's description (*cominciò a gridar la fiera bocca, / cui non si convenia più dolci salmi.*) inside Nimrod's speech. (2) An inline editorial gloss `〔意味の通じない叫び〕` is inserted directly inside the verse line; better left to commentary (`31.md` §6 already explains it).
- **ll. 91–96 «「この傲慢な者は、自分の力を試そうとした、 / 至高のユピテルに立ち向かって。 / と私の導き手は言った。それゆえ、この報いを受けているのだ。」 / 名をエフィアルテスといい、… / そのとき振り回した腕を、今はもう決して動かせない。»**: Major quotation-mark error matching the Italian's interjected *disse 'l mio duca*: l. 92 fails to close `」` before `と私の導き手は言った。`, l. 93 wrongly places `」` at the end of the line instead of opening `「` before `それゆえ、`, and consequently Virgil's continuing speech in **ll. 94–96** falls completely outside quotation marks, reading as Dante's narration. (Base IT closes `»` after l. 92, reopens `«` at l. 93, and closes `»` after l. 96.)
- **l. 86 «彼は腕を縛り上げられていた、»**: Slightly awkward passive-with-direct-object phrasing (`彼は腕を…`); `彼の腕は縛り上げられていた` (or restructuring with `左腕を前に、右腕を後ろにして縛られていた`) reads more naturally.
- **l. 61–62 «そのため、腰から下を覆う腰布のような、 / 井戸の縁から上に、巨人はそれほど大きく、»**: Slightly bumpy modifier/particle sequence; `腰から下を覆う腰布である井戸の縁から上に、` flows more smoothly.
- **l. 113 «彼はたっぷり五アッラも、»**: Minor — *cinque alle* (five Flemish ells, roughly 5.5–6 m) is transliterated without explanation in either `31.txt` or `31.md`.

#### Variant readings (no problem; recorded for reference)
- **l. 19 (`volta la testa`)**: Follows Petrocchi/Oelsner (`そちらへ顔を向けたまま`) rather than Carlyle (`alta la testa`).
- **l. 39 (`cresciemi paura`)**: Follows Petrocchi/Oelsner (`恐れは増していった`) rather than Carlyle (`giungemi paura`).
- **l. 67 (`Raphèl maì amècche zabì almi`)**: Follows Petrocchi spelling rather than Carlyle/Oelsner (`Rafel mai amech zabi almi`).
- **l. 136 (`Carisenda`)**: Follows base IT `Carisenda` (`カリゼンダ`), with `31.md` §10 noting the modern form `ガリゼンダ`.

#### Good points
- Renders ll. 42–44 (`torreggiavan di mezza la persona`) far more smoothly than the literal English version.
- Idiomatic and clear rendering of l. 132 (`ond' Ercule sentì già grande stretta` -> `かつてヘラクレスを激しく締めつけた、その手で`).
- Crisp handling of l. 14 (`contra sé la sua via seguitando`), l. 17 (`la santa gesta`), and ll. 110–111 (`la dotta`).

### Commentary (`31.md`)

#### Line ranges and gaps
- All 10 section line ranges (`1～6` through `136～145`) are contiguous with no gaps or overlaps, and every quoted block falls inside its section range and matches `31.txt` verbatim.
- **§5 (`49～66行`)**: Omits **ll. 58–66** entirely — no note on the **bronze pine cone of St. Peter's** (`pina di San Pietro`, ~7.5 ft / ~2.3 m), the *perizoma* biblical echo (Genesis 3:7, noted by Carlyle), the **three Frisians**, or the `trenta gran palmi`.
- **§7 (`82～99行`)**: Mentions Dante's wish to see **Briareus** (l. 98) but omits the classical background (*Aeneid* X.565–568, Statius *Thebaid* II.596) and the fact that Dante replaces Virgil's hundred-armed monster with a giant shaped like Ephialtes.
- **§8 (`100～114行`)**: Leaves `五アッラ` (l. 113, *cinque alle*) unexplained.
- **§9 (`115～135行`)**: Does not cite **Lucan's *Pharsalia*** (IV.588–660) as Dante's main source for Antaeus, nor briefly identify **Tityos and Typhon** (l. 124).

#### Content
- No factual or interpretive errors found, except that the broken quotation marks from `31.txt` ll. 67–69 and ll. 91–96 carry directly into §6 (`67行`) and §7 (`91～96行`).
- Cross-canto minor mismatch: §1 writes `アダモ親方` (vs. `親方アダモ` in `30.txt` and `マエストロ・アダモ` in `30.md`).
- Nice nuance in §9 warning not to conflate Virgil's flattering claim ("had you fought, the giants might have won") with the poem's own theology.

#### Consistent with the references
- Achilles' and Peleus's spear / Telephus.
- Roland's horn at Roncevaux (*Chanson de Roland*) and Charlemagne.
- Monteriggioni's towered circular wall.
- Elephants and whales vs. *argomento della mente* joined to evil will and power.
- Nimrod and the Tower of Babel (uninterpretable cry per l. 81).
- Ephialtes's chaining and Antaeus's aloofness from the Gigantomachy (Scipio, Hannibal, lions, Hercules).
- The Carisenda/Garisenda leaning tower simile and Lucifer with Judas at the bottom of Cocytus.

#### Priority
1. **High**: Fix the broken quotation brackets in `31.txt` **ll. 91–96** (and the mirrored quote in `31.md` §7) so Virgil's speech runs correctly from l. 93 through l. 96.
2. **Medium**: Move `」` from **l. 69** to the end of **l. 67** in `31.txt` (and remove the inline editorial bracket `〔意味の通じない叫び〕` from the verse line, updating `31.md` §6 accordingly).
3. **Low**: Smooth l. 86 (and optionally ll. 61–62), gloss `五アッラ`, and add brief notes in `31.md` on the pine cone of St. Peter's / Frisians (ll. 58–66), Briareus (l. 98), Lucan's *Pharsalia*, and Tityos/Typhon (l. 124).

### Status (2026-12-25)

- **Applied (`31.md`)**:
  - Harmonized `アダモ親方` to `親方アダモ` in §1 to match `30.txt` and `30.md`.
  - Added canonical quote block for ll. 58–66 in §5 with commentary on the bronze pine cone of St. Peter's (l. 59), the biblical echo of *perizoma* (Genesis 3:7, l. 61), the three tall Frisians (l. 64), and `trenta gran palmi` (l. 65).
  - Added prose notes clarifying the original quotation boundaries of l. 67 (Nimrod's cry vs. ll. 68–69 narration, and that `〔意味の通じない叫び〕` is an editorial gloss) in §6 and of ll. 91–96 (`disse 'l mio duca` parenthetical splitting Virgil's speech) in §7, without altering existing quote lines.
  - Added classical background for Briareus (l. 98: Virgil *Aeneid* X.565–568, Statius *Thebaid* II.596) and noted how Dante alters him in ll. 103–105 to resemble Ephialtes.
  - Added canonical quote block for ll. 112–114 in §8 and glossed `五アッラ` (*cinque alle*, ~5.5–6 m Flemish cloth measure).
  - Added canonical quote block for ll. 124–126 in §9, cited Lucan's *Pharsalia* IV.588–660 as the source for Antaeus and Scipio's victory at Zama, and identified Tityos and Typhon (l. 124).
- **Still open (`31.txt` — out of scope)**:
  - **High**: Fix broken quotation brackets in ll. 91–96 (and re-sync mirrored quote in `31.md` §7).
  - **Medium**: Move `」` from l. 69 to the end of l. 67 and remove the inline editorial bracket `〔意味の通じない叫び〕` (and re-sync mirrored quote in `31.md` §6).
  - **Low**: Smooth passive phrasing on l. 86 (and optionally ll. 61–62).

## Canto 32

References:
- Carlyle (`dante-la-el`: `texts/en/038-canto-32.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/033-canto-32.md`)

Targets:
- [32.txt](32.txt)
- [32.md](32.md)

### Translation (`32.txt`)

#### Issues
- **l. 116 «こう言えばいい。「私はドゥエーラの男を見た、»**: Nested quotation inside Bocca's speech (ll. 112–123) uses single corner brackets `「...」` instead of double corner brackets `『...』`. Compare l. 118 immediately below, which correctly uses `『ほかには誰がいた？』`.
- **l. 117 «罪人たちが冷やされている場所で」と。»**: Minor — `冷やされている` conveys the literal temperature but misses the idiomatic pun in *stanno freschi* ("in a sorry fix"); `32.md` §8 explains it nicely.
- **l. 60 «氷漬けにされるにふさわしい亡霊は見つかるまい。»**: Minor — flattens the darkly comic culinary wordplay of *gelatina* ("aspic/jelly"); again `32.md` §5 notes this well.
- **l. 31–33 «そして、蛙が鳴こうとして、 / … 村の女が / 落ち穂拾いの夢をしばしば見る季節の蛙のように、»**: Minor repetition (`蛙が…ように、…蛙のように`) from preserving the Italian clause order; readable, though could be tightened.

#### Variant readings (no problem; recorded for reference)
- **l. 28 (`Tambernicchi`)**, **l. 68 (`Camiscion`)**, **l. 119 (`Beccheria`)**, **l. 122 (`Tebaldello`)**: Follow Petrocchi spellings rather than Carlyle (`Tabernicch`, `Camiccion`, `Beccaria`, `Tribaldello`).
- **l. 70 (`visi cagnazzi`)**: Renders as `寒さで犬のようになった顔を` ("doglike"), matching Carlyle, Oelsner, `en/`, and `el/` (the other established reading is "livid/dark blue").
- **l. 90 (`se fossi vivo`)**: Reads ambiguous Italian *fossi* as **1st person** (`俺が生きていたとしても`, "even if I were alive", matching `eo/`). Carlyle, Oelsner, `en/`, and `el/` read **2nd person** ("if you were alive"), which pairs more directly with Dante's immediate answer in l. 91 (*Vivo son io*, `私は生きている`). Both are grammatically valid.
- **Quote-period style**: Consistently puts `」` **before** `。` (`」。`, except `！」` on l. 96), whereas Cantos 30, 31, 33, and 34 use `。」`.

#### Good points
- Faithful, vivid translation throughout — strong renderings of l. 15 (`qui` -> `この世では`), l. 30 (`ぴしりとも鳴らなかっただろう`), l. 47 (`labbra` -> `まぶたの縁`), l. 102 (`tomi` -> `のしかかろうとも`), and l. 139 (`この舌が`).
- Clear clarification of *Tanai* as `ドン川` (l. 27), matched by `タナイス川、すなわちドン川` in `32.md` §3.

### Commentary (`32.md`)

#### Line ranges and gaps
- All 9 section line ranges (`1～12` through `124～139`) are contiguous with no gaps or overlaps, and every quoted block falls inside its section range and matches `32.txt` verbatim.
- **§5 (`40～69行`)**: Omits identifying all three additional Caina traitors named by Camiscion in ll. 61–66: **Mordred** (Arthur's son pierced by his father's lance, ll. 61–62), **Focaccia de' Cancellieri** of Pistoia (l. 63), and **Sassol Mascheroni** (l. 65). Also does not mention **Camiscion de' Pazzi**'s own crime (murdering his kinsman Ubertino). Both Carlyle and Oelsner annotate all four.
- **§3 (`22～33行`)**: Does not briefly locate **Tambernicchi** and **Pietrapana** (ll. 28–29).

#### Content
- No factual errors found.
- **Minor naming inconsistencies between `32.txt` and `32.md`**:
  - `カルリン` (`32.txt` l. 69) vs. `カルリーノ` (`32.md` §5).
  - `ガネッローネ` (`32.txt` l. 122) vs. `ガヌロン` (`32.md` §8, French form, without referencing the Italian spelling).
  - `メナリッポス` (`32.txt` l. 131) vs. `メラニッポス` (`32.md` §9, Greek form).
- Note on Tebaldello's date: `32.md` §8 gives `1280年` (matches Oelsner; Carlyle gives 1282).

#### Consistent with the references
- *Rime aspre e chiocce*, `mamma o babbo`, Amphion and the Muses at Thebes.
- Cocytus, Danube and Don, `cricchi`, frog and gleaner, stork-like teeth.
- Caina, the Alberti brothers (Bisenzio valley), `gelatina`, Camiscion and Carlino de' Pazzi (1302, Piantravigne).
- Antenora / Antenor, Montaperti (1260) and Bocca degli Abati, Buoso da Duera, Tesauro de' Beccheria (1258), Gianni de' Soldanieri, Ganelon, Tebaldello (1280).
- Ugolino and Ruggieri (previewed anonymously), and Tydeus gnawing Menalippus's head (Statius *Thebaid* VIII).

#### Priority
1. **Low**: Change nested `「...」` in `32.txt` ll. 116–117 to `『...』` (matching l. 118).
2. **Low**: Reconcile minor proper-noun spelling differences (`カルリン`/`カルリーノ`, `ガネッローネ`/`ガヌロン`, `メナリッポス`/`メラニッポス`) and standardize `」。` vs `。」` across the cantos.
3. **Low**: Add brief notes in `32.md` §5 for Mordred, Focaccia, Sassol Mascheroni, and Camiscion's own crime (and optionally Tambernicchi/Pietrapana in §3).

### Status (2026-12-25)

- **Applied (`32.md`)**:
  - Briefly located Mount Pietrapana (Apuan Alps / Pania della Croce) and Mount Tambernicchi (Balkans / Slavonia–Dalmatia theories) in §3 (ll. 28–29).
  - Added canonical quote block for ll. 61–69 in §5 and identified Mordred (Arthur's lance piercing chest and shadow, ll. 61–62), Focaccia de' Cancellieri of Pistoia (l. 63), Sassol Mascheroni (l. 65), Camiscion de' Pazzi's murder of Ubertino (l. 68), and Carlino de' Pazzi (l. 69, Piantravigne 1302).
  - Harmonized proper-noun cross-references to match `32.txt`: `カルリン（カルリーノ・デ・パッツィ）` (§5), `ガネッローネ` (noting French `ガヌロン`, §8), and `メナリッポス` (noting Greek `メラニッポス`, §9).
- **Still open (`32.txt` — out of scope)**:
  - **Low**: Change nested `「...」` in ll. 116–117 to `『...』` (matching l. 118).
  - **Low**: Standardize quote-period style (`」。` vs `。」`) across Cantos 30–34; optionally tighten `蛙` repetition in ll. 31–33.

## Canto 33

References:
- Carlyle (`dante-la-el`: `texts/en/039-canto-33.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/034-canto-33.md`)

Targets:
- [33.txt](33.txt)
- [33.md](33.md)

### Translation (`33.txt`)

#### Issues
- **ll. 147–148 «ともに裏切りを働いた、その者も。」 / «「だが、もうこちらへ手を伸ばしてくれ。»**: **Premature `」` / `「` split** inside Friar Alberigo's single uninterrupted speech (ll. 142–149, continuing from *«de' Malebranche*). The base Italian has no closing `»` or reopening `«` between l. 147 (*che 'l tradimento insieme con lui fece.*) and l. 148 (*Ma distendi oggimai in qua la mano;*). Remove `」` at the end of l. 147 and `「` at the start of l. 148.
- **ll. 23, 51, 61–63, 69 — nested quotation marks**: Uses single corner brackets `「...」` inside Ugolino's outer speech (ll. 4–75): `「飢えの塔」` (l. 23), `「そんなふうに見つめて、お父さん、どうしたの？」` (l. 51), `「お父さん、…脱がせてください」` (ll. 61–63), and `「お父さん、どうして助けてくれないの？」` (l. 69). Standard Japanese typography uses `『...』` for nested quotes/titles. Also l. 63 lacks a closing period before `」` (unlike ll. 51, 69, 75).
- **l. 59–60 «それを私が欲望のためにしたと思い、 / つまり食べたいからだと思い、»**: Slightly clunky unpacking of *per voglia / di manicar*; `食べたい一心でしたと思い、` or `飢えのためだと思い、` reads more naturally.
- **l. 117 «この氷の底へ行くことになってもかまわない。»**: Slightly softens the ironic mock-oath *al fondo de la ghiaccia ir mi convegna* ("may I be forced/condemned to go to the bottom of the ice"; e.g., `行く羽目になろうとも`).
- **l. 80 «「スィ（はい）」の響く、»**: Minor — inline parenthetical gloss inside the verse line (similar to `31.txt` l. 67); `『スィ』` with the gloss in commentary would be cleaner.
- **l. 15 «なぜ私がこうしてこいつのそばにいるのか話そう。»**: Minor — slightly softens the bitter irony of *tal vicino* ("such a neighbor").

#### Variant readings (no problem; recorded for reference)
- **l. 46 (`chiavar`)**: Follows modern consensus `釘で打ち閉ざされる` ("nail shut", from *chiavo*) rather than Carlyle/Oelsner ("locked up", from *chiave*).
- **l. 74 (`due dì`)**: Follows Petrocchi/Oelsner (`二日のあいだ`) rather than Carlyle (`tre dì`).
- **l. 75 (`più che 'l dolor, poté 'l digiuno`)**: Faithfully preserves the famous ambiguity (`飢えのほうが力を持った`).
- **l. 82 (`Capraia`)** and **l. 89 (`Uguiccione`)**: Follow Petrocchi spellings rather than Oelsner (`Caprara`, `Uguccione`).

#### Good points
- Preserves the dramatic fronting of *La bocca* in l. 1 (`その口を、凶暴な食事から持ち上げた、`).
- Very crisp and accurate rendering of the crystal-visor image (ll. 97–99), the Aristotelian vapor question (l. 105), and l. 150 (`無礼であることこそが、礼節だった`).

### Commentary (`33.md`)

#### Line ranges and gaps
- All 12 section line ranges (`1～9` through `133～157`) are contiguous with no gaps or overlaps, and every quoted block falls inside its section range and matches `33.txt` verbatim.
- **§3 (`22～36行`)**: Skips commenting on the **Muda** ("mew" / moulting cage, later Tower of Hunger) and `più lune` (ll. 22–26, July 1288 to March 1289).
- **§7 (`79～90行`)**: Notes correctly that the four captives were two sons and two grandsons, but **never names Gaddo** (l. 68) or specifies which two were sons (Gaddo, Uguiccione) and which two were grandsons (Anselmuccio, Brigata/Nino).
- **§10 (`109～120行`)**: Omits the year of Alberigo's banquet murder (**1285**) and the names of the victims (Manfredo and Alberghetto).
- **§12 (`133～157行`)**: Does not mention that **Michele Zanche** appeared earlier among the barrators in Inferno Canto 22 (explaining why he goes to the Malebranche's boiling pitch, ll. 142–144).
- Optional enrichment: §7 passes over `dove 'l sì suona` (l. 80; Carlyle cites *De Vulgari Eloquentia* I.8).

#### Content
- No factual or interpretive errors found; nested `「...」` quotes from `33.txt` ll. 51 and 61–63 carry into §4 and §5.
- Strong, nuanced handling of l. 75 (primary reading vs. cannibalism ambiguity without overclaiming), the tension of Dante's invective against Pisa, and the moral tension in Dante's evasive promise to Alberigo.
- Thoughtfully notes both *1 Maccabees* 16 and Ptolemy of Egypt as sources for the name *Tolomea*.

#### Consistent with the references
- Ugolino della Gherardesca and Archbishop Ruggieri (1288–1289), Monte Pisano, Gualandi / Sismondi / Lanfranchi.
- The Tower of Hunger, the two sons and two grandsons, Pisa as "new Thebes," Capraia and Gorgona, and the castles betrayal rumor.
- Tolomea (*1 Maccabees* 16), Aristotelian wind/vapor previewing Lucifer, Fra Alberigo (Jovial Friars, "date for a fig"), Atropos, Branca Doria and Michele Zanche.
- Dante's refusal ("rudeness was courtesy") and the closing invective against Genoa.

#### Priority
1. **Medium**: Remove the premature `」` / `「` split between `33.txt` **l. 147 and l. 148** inside Friar Alberigo's continuous speech.
2. **Low**: Change nested `「...」` in `33.txt` **ll. 23, 51, 61–63, 69** (and mirrored quotes in `33.md` §§4–5) to `『...』`, and add the missing `。` on l. 63.
3. **Low**: Smooth ll. 59–60 and optionally sharpen l. 117 (`行く羽目になろうとも`) and remove inline `（はい）` from l. 80.
4. **Low**: In `33.md`, add brief notes naming Gaddo (distinguishing the two sons from two grandsons), glossing *Muda*, citing 1285 for Alberigo, and cross-referencing Michele Zanche (Canto 22).

### Status (2026-12-25)

- **Applied (`33.md`)**:
  - Specified the 1288–1289 chronology (July 1288 arrest to ~March 1289 death) in §2.
  - Added canonical quote block for ll. 22–27 in §3, explaining the *Muda* (Gualandi Tower, moulting cage / Tower of Hunger) and `più lune` (~8 months of imprisonment).
  - Added canonical quote block for ll. 67–69 in §6 naming Gaddo as the first to die on the fourth day, and in §7 explicitly distinguished the two sons (Gaddo l. 68, Uguiccione l. 89) from the two grandsons (Anselmuccio l. 50, Brigata/Nino l. 89).
  - Added note on `dove 'l sì suona` (l. 80, *De Vulgari Eloquentia* I.8) in §7.
  - Added the year (1285) and victims (Manfredo and Alberghetto) of Fra Alberigo's banquet murder in §10.
  - Cross-referenced Michele Zanche (l. 144) to Inferno Canto 22 (l. 88, barrators of the fifth bolgia) in §12.
- **Still open (`33.txt` — out of scope)**:
  - **Medium**: Remove the premature `」` / `「` split between l. 147 and l. 148 inside Fra Alberigo's uninterrupted speech.
  - **Low**: Change nested `「...」` in ll. 23, 51, 61–63, 69 (and re-sync mirrored quotes in `33.md` §§4–5) to `『...』`, and add the missing `。` on l. 63; optionally smooth ll. 59–60, sharpen l. 117, and remove inline `（はい）` from l. 80.

## Canto 34

References:
- Carlyle (`dante-la-el`: `texts/en/040-canto-34.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/035-canto-34.md`)

Targets:
- [34.txt](34.txt)
- [34.md](34.md)

### Translation (`34.txt`)

#### Issues
- **ll. 78–79 «案内者は、苦労しながら、息を詰めて、 / 師は、それまで脚のあった方へ頭を向け、»**: **Redundant double subject** (`案内者は、… / 師は、…`) mirroring the same flaw in `en/34.txt` ("my guide ... he turned"). Drop `師は、` at the start of l. 79.
- **l. 128 «その隔たりは、地獄の深さに等しかった。»**: Minor tense shift — switches to past tense `等しかった` while the surrounding lines (l. 127 `あり`, l. 129 `知れる`, l. 132 `下っている`) remain in the present (*si distende*). Also note the interpretive paraphrase `地獄の深さ` for *la tomba* (see Oelsner's minority note below).
- **ll. 3, 61, 82 — punctuation inconsistency around `、` and `」`**: l. 3 places the comma outside (`どうか」、と私の師は言った。`), whereas ll. 61 and 82 place it inside (`、」`).
- **l. 97 «宮殿の広間»**: Minor loss of specificity — *camminata* specifically denotes a heated hall with a fireplace, though `広間` matches Carlyle/Oelsner ("palace-hall").

#### Variant readings (no problem; recorded for reference)
- **l. 1 (`Vexilla regis prodeunt inferni`)**: Translates the Latin into Japanese (`地獄の王の旗が進んでくる、`), unlike Carlyle/Oelsner who retain the Latin; `34.md` §1 quotes and analyzes the Latin original.
- **l. 96 (`a mezza terza`)**: Explicitly renders as **`朝の七時半`** (following Oelsner's note, halfway between 6 and 9 AM), rather than Carlyle's ~9:00 AM (*Convivio* IV.23) or a literal phrase ("middle tierce").
- **ll. 127–128 (`la tomba`)**: Follows Carlyle's traditional reading ("as far as Hell extends"), whereas Oelsner takes *tomba* and *loco vòto* (l. 125) to mean only the cavern holding Satan's lower body.

#### Good points
- **ll. 113–114 (`quel che la gran secca / coverchia`)**: **Correctly translated** as `広大な陸地を覆う半球` ("the hemisphere that canopies the great dry land") — avoiding the reversed subject/object error flagged in `en/34.txt`!
- Clear, mathematically accurate rendering of Lucifer's proportions (ll. 30–31), *maciulla* (`麻を砕く道具`, l. 56), and *ov' elli avea le zanche* (l. 79).
- Strong closing line (`そして、そこから私たちは外へ出て、再び星々を見た。`).

### Commentary (`34.md`)

#### Line ranges and gaps
- All 12 section line ranges (`1～9` through `133～139`) are contiguous with no gaps or overlaps, and every quoted block falls inside its section range and matches `34.txt` verbatim.
- **§1 (`1～9行`)**: Quotes *Vexilla regis prodeunt*, but **does not name its author, Venantius Fortunatus** (6th century; named in Oelsner), or mention its Good Friday / Holy Week liturgical setting (Carlyle).
- **§7 (`55～69行`)**: Passes over **ll. 68–69** (`la notte risurge` — ~6 PM Saturday evening, completing 24 hours in Hell), which sets up the time jump in l. 96.
- **§9 (`94～120行`)**:
  - Does **not** gloss **`a mezza terza`** (l. 96) or note why `34.txt` specifies `朝の七時半` (Oelsner) rather than ~9:00 AM (Carlyle / *Convivio* IV.23).
  - Never **explicitly names Jerusalem** as the zenith (*colmo*, l. 114) of the northern hemisphere beneath which Christ died and opposite which Mount Purgatory stands (stressed in both Carlyle and Oelsner via Ezekiel 5:5).

#### Content
- No factual or interpretive errors found.
- Properly retains the tentative force of `おそらく` (*forse*, l. 124) in §10.
- Appropriately notes in §11 that commentators sometimes link the hidden stream (l. 130) to **Lethe**, while recognizing that Canto 34 itself does not name it.

#### Consistent with the references
- *Vexilla regis prodeunt* parody, Judecca, Dis/Lucifer's proportions, three faces (Trinity parody: Power/Wisdom/Love inverted), six batlike wings freezing Cocytus.
- Judas Iscariot, Brutus, and Cassius (Church and Roman Empire).
- Descending and turning at the center of gravity, spherical Earth cosmology, Satan's fall and Purgatory's formation, the hidden rivulet, and `stelle` closing all three canticles.

#### Priority
1. **Medium**: Drop the redundant subject `師は、` in `34.txt` **l. 79**.
2. **Low**: Smooth the present/past tense shift on `34.txt` **l. 128** (`等しい`) and make comma placement around `」` consistent (ll. 3, 61, 82).
3. **Low**: In `34.md`, add **Venantius Fortunatus** (§1), the 24-hour mark at **ll. 68–69** (§7), a note on **`a mezza terza`** (7:30 vs 9:00 AM) and explicit mention of **Jerusalem** (§9).

### Status (2026-12-25)

- **Applied (`34.md`)**:
  - Named Venantius Fortunatus (6th-century poet and bishop of Poitiers) and the Good Friday / Holy Week liturgical setting of *Vexilla regis prodeunt* in §1 (l. 1).
  - Added canonical quote block for ll. 68–69 in §7, explaining Saturday evening twilight (~6 p.m., Jerusalem time) as completing 24 hours in Hell and setting up the time jump at l. 96.
  - Added canonical quote block for ll. 94–96 in §9, glossing *a mezza terza* (`朝の七時半` following Oelsner vs. ~9:00 a.m. in Carlyle / *Convivio* IV.23).
  - Added canonical quote block for ll. 112–115 in §9, explicitly identifying Jerusalem (*Ezekiel* 5:5) as the zenith (*colmo*) of the northern hemisphere opposite Mount Purgatory.
  - Noted the two readings of *la tomba* (l. 128: entire depth of Hell vs. cavern holding Satan's lower body) in §11.
- **Still open (`34.txt` — out of scope)**:
  - **Medium**: Drop redundant double subject `師は、` in l. 79.
  - **Low**: Smooth the present/past tense shift on l. 128 (`等しかった` → `等しい`) and standardize comma placement around `」` (ll. 3, 61, 82).
