# Review Memo

Review notes on the AI-generated Japanese translation (`astra/purgatorio/*.txt`) and commentary (`astra/purgatorio/*.md`) of all 33 cantos, made on 2026-12-27 after the four commentaries (English, Greek, Esperanto and Japanese) were merged into the same content and the translations aligned with them (`dante-la-el` 6419d0e, `dante-commentary` 344c1ca). The two were read against each other, against the other three languages, against the base text, and, where a line was in doubt, against Okey's translation and Oelsner's notes (Temple Classics), which are in `dante-la-el` (`texts/en-purgatorio/`). This memo replaces the one written before the merge. The translation and the commentary were fixed by these notes on 2026-12-27: each canto with findings ends with a status of what was applied and what was not. The findings describe the text before the fixes.

Points shared with the English are written fully in the English memo, `dante-la-el/commentary/en/purgatorio/MEMO.md`; “See the English memo” below refers to the same canto there. Each point still gives the file, the line, the present wording and a suggestion here.

This memo has 45 points: 2 high (the meaning is wrong or reversed), 7 medium (likely to mislead, or the translation and the commentary contradict each other), and 36 low (wording, spelling, punctuation, or a choice between possible readings). “l.” is a line of the poem; “line” is a line of the commentary file. Present wording is in `code` type. The cross-canto points at the end are not counted. A few points still open in the old memo are carried over and marked so; its other open points are resolved by the merge or are accepted choices.

The fixes are complete: 41 of the 45 points are settled, and 4 are left as they are on purpose, with the reason in the status of the canto (canto 15, l. 59; canto 22, l. 6; canto 26, l. 120; canto 30, l. 115). The points across cantos at the end stay open until the check across all 100 cantos.

Not verified: The translation of all cantos was read twice, line by line, against the base text; the commentary was read twice in full only for cantos 1–6, and once for cantos 7–33. Dante's *Convivio* itself was not opened (see canto 16).

Note: the reference edition is 100+ years old, so scholarly consensus may have shifted. A difference from it is not necessarily an error.

Base text: the translations are made from the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), not from the text printed in the reference. Where the readings differ (see `dante-la-el/glossary/variants.tsv`), the translation is judged by the base text. The following also come from the base text and are not listed as errors: a period or comma after `?` / `!` and a closing quotation mark (`?».`, `?”,`), and a lowercase letter after `?` or `!` within a sentence.

## Canto 1

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/002-canto-01.md`)

Targets:
- [01.txt](01.txt)
- [01.md](01.md)

### Translation (`01.txt`)

- **l. 92** `心を取り入る言葉はいらない`, `01.md` **line 101** `心を取り入る言葉はいらない` (Low). Not an expression in use. *lusinghe* is flattery. 「取り入る」 does not take 「心を」. The commentary quotes the same words. Suggested: 「機嫌を取る言葉はいらない」 in both places.

### Commentary (`01.md`)

- **line 58** `北斗七星（カルロの車）` (Low). “Charles” is not in the text. The Italian is only *il Carro* (l. 30), the Wain. “Charles's wain” is not in the other three commentaries either. Suggested: 「北斗七星（原語 *Carro*「荷車」）」

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 92 and line 101.
- **line 58**: as 「荷車の星（*Carro*、北斗七星）」.

## Canto 2

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/003-canto-02.md`)

Targets:
- [02.txt](02.txt)
- [02.md](02.md)

### Translation (`02.txt`)

- No issues found.

### Commentary (`02.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 3

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/004-canto-03.md`)

Targets:
- [03.txt](03.txt)
- [03.md](03.md)

### Translation (`03.txt`)

- **l. 40** `そして、おまえたちがむなしく願い求めるのを見た者たちも、` (Medium). The wrong people desire in vain. *disïar vedeste sanza frutto / tai che …*: “you saw such men desire without fruit”, that is, Aristotle, Plato and the others. As written, it is 「おまえたち」, mankind, that desires in vain. Suggested: l. 40 「そしておまえたちは、むなしく願い求める者たちを見たではないか、」, with ll. 41–42 to follow from it.

### Commentary (`03.md`)

- **line 16** `「彼なしでどうして山を登れただろう」` (Low). The quoted words are not in the translation. Ll. 5–6 have 「彼なしで、どうして私は先へ進めただろう。／誰が私を、山の上へと導いてくれただろう。」; the quotation runs the two together. Suggested: 「彼なしで、どうして私は先へ進めただろう」, or no quotation marks.
- **line 25** `ウェスペロ` (Low). Latin reading of an Italian word. The word of the text (l. 25) is the Italian *Vespero*. Suggested: 「ヴェスペロ」

### Priority

1. Medium: l. 40. The wrong people desire in vain

### Status (2026-12-27)

Applied:
- As suggested: line 16, line 25.
- **l. 40**: as 「そしておまえたちは、むなしく願い求める者たちを見てきた、／すべてが見えるものなら、望みを満たされていたはずの者たちを。」 (ll. 40–41); l. 42 stays as it was.

## Canto 4

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/005-canto-04.md`)

Targets:
- [04.txt](04.txt)
- [04.md](04.md)

### Translation (`04.txt`)

- **l. 105** `休み込む` (Low). Not an expression in use. 「休み込む」 is not a Japanese verb. *a star si pone* is to settle down to rest. Suggested: 「人が怠け心から座り込むときのような姿で。」
- **l. 111** `あれほどではないでしょう」` (Low). The full stop is missing. The sentence ends here (base text *serocchia».*). The other speeches of this canto close with 「」。」 or 「。」」; see the cross-canto points. Suggested: 「…あれほどではないでしょう。」」

### Commentary (`04.md`)

- **line 105** `太陽が左の肩の方から戦車を進めるわけが、よく分かったかい？` (Low). The quoted words differ from the translation. The quotation stands for ll. 119–120, which speak of how the sun drives, not why (*come 'l sole*). Suggested: 「太陽がどんなふうに左の肩の方から戦車を進めるか、よく分かったかい？」

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 105, l. 111, line 105.

## Canto 5

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/006-canto-05.md`)

Targets:
- [05.txt](05.txt)
- [05.md](05.md)

### Translation (`05.txt`)

- No issues found.

### Commentary (`05.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 6

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/007-canto-06.md`)

Targets:
- [06.txt](06.txt)
- [06.md](06.md)

### Translation (`06.txt`)

- **l. 15** `追われて逃げる途中に溺れた` (Low). The four languages read *correndo in caccia* differently. Greek and Japanese have Guccio de' Tarlati pursued, English and Esperanto pursuing. Both are accepted. Carried over from the old memo. See the English memo. Suggested: one reading for the four translations; for the other sense 「追撃の途中に溺れた」

### Commentary (`06.md`)

- **line 66** `重臣ブラカッツ` (Low). Blacatz is not a retainer. He was a lord of Provence (English “Baron Blacatz”). 「重臣」 is a high vassal who serves a lord. Suggested: 「領主ブラカッツ」

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: line 66.
- **l. 15**: as 「追撃のさなかを駆けていて溺れた」. The four translations now have the same wording, which leaves open, as the Italian does, who was chasing whom; the commentary gives both accounts.

## Canto 7

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/008-canto-07.md`)

Targets:
- [07.txt](07.txt)
- [07.md](07.md)

### Translation (`07.txt`)

- **l. 102** `色欲と怠惰にむさぼられている` (Medium). “Fed” has become “devoured”. *cui lussuria e ozio pasce* is “whom lust and idleness feed”, as in the other three languages. 「むさぼられる」 is to be eaten up. Before the merge the line had 「養われている」, which was right. Suggested: 「色欲と怠惰に養われている。」 or 「色欲と怠惰を糧にしている。」

### Commentary (`07.md`)

- **line 18** `目下の者がすがる場所` (Low). The quoted words are not in the translation. L. 15 has 「目下の者がすがるその膝を」. Suggested: 「目下の者がすがるその膝」, or no quotation marks.
- **line 20** `ラテン人の栄光` (Low). The quoted words are not in the translation. L. 16 has 「ラテンの民の栄光」. Suggested: 「ラテンの民の栄光」
- **line 127** `慈悲からの免除` (Low). “Exemption from mercy” says the opposite. The sense wanted is that crowns do not free anyone from needing mercy. See the English memo. Suggested: 「慈悲を必要としない特権」
- **line 129** `より高き女王の前にひざまずき` (Low). The kings do not kneel. In l. 83 they sit on the grass and sing. See the English memo. Suggested: 「より高き女王の前に頭を垂れ」

### Priority

1. Medium: l. 102. “Fed” has become “devoured”

### Status (2026-12-27)

Applied:
- As suggested: l. 102, line 20, line 129.
- **line 18**: only the words 「目下の者がすがる」 are quoted now, and the knees are given as the usual explanation, as in the other languages.
- **line 127**: as 「王冠や血統が道徳的な善さも、慈悲を必要としない特権ももたらさない」.

Also changed:
- line 83 has 「色欲と怠惰に養われる」, as in l. 102.

## Canto 8

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/009-canto-08.md`)

Targets:
- [08.txt](08.txt)
- [08.md](08.md)

### Translation (`08.txt`)

- **l. 45** `おまえたちに会えば` (Low). Sordello changes his address. In canto 7 (ll. 3 and 89) he says 「あなたがた」 to the two poets, and he knows by now who Virgil is. Suggested: 「あなたがたに会えば」

### Commentary (`08.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 45.

## Canto 9

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/010-canto-09.md`)

Targets:
- [09.txt](09.txt)
- [09.md](09.md)

### Translation (`09.txt`)

- No issues found.

### Commentary (`09.md`)

- **line 18** `谷間に集まった五人` (Low). The five include Dante. L. 12 is “where all five of us were already sitting”; only four are named here. The same in all four commentaries. See the English memo. Suggested: 「谷間に集まった四人――…――のかたわらで」

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- **line 18**: as 「五人――自身とウェルギリウス、…――が座っていた谷間の草の上に」.

## Canto 10

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/011-canto-10.md`)

Targets:
- [10.txt](10.txt)
- [10.md](10.md)

### Translation (`10.txt`)

- No issues found.

### Commentary (`10.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 11

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/012-canto-11.md`)

Targets:
- [11.txt](11.txt)
- [11.md](11.md)

### Translation (`11.txt`)

- No issues found.

### Commentary (`11.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 12

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/013-canto-12.md`)

Targets:
- [12.txt](12.txt)
- [12.md](12.md)

### Translation (`12.txt`)

- No issues found.

### Commentary (`12.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 13

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/014-canto-13.md`)

Targets:
- [13.txt](13.txt)
- [13.md](13.md)

### Translation (`13.txt`)

- **l. 143** `この死すべき足を`, **l. 144** `もう一度あの世で運んでほしいのなら` (High). The living world has become the world of the dead. *s'tu vuo' ch'i' mova / di là per te ancor li mortai piedi*: *di là* is “over there” as seen from Purgatory, the world of the living (Okey: “yonder”). 「あの世」 in Japanese is the world after death, so the sense is reversed. L. 126 of canto 11 has 「あちらの世」 for the same words. Suggested: l. 144 「もう一度あちらの世で運んでほしいのなら」, or 「もう一度生者の世で…」
- **l. 68** `今ここで語っている魂たちにも` (Medium). The souls seem to be the ones who speak. *l'ombre quivi, ond' ïo parlo ora*: the shades there, of whom I am now speaking. Suggested: 「私がいま語っている、そこの魂たちにも、」

### Commentary (`13.md`)

- **line 121** `彼女はいまも煉獄前域の外で負債を待ち続けていたはずです` (Medium). The wrong place, and a debt that is waited for. The English is “she would still be waiting outside in Ante-Purgatory to pay her debt”. 「煉獄前域の外」 is outside Ante-Purgatory. Suggested: 「彼女はいまも門の外の前煉獄で、負い目を償える時を待ち続けていたはずです」
- **line 121** `日本語訳では「櫛売りのペテロ」とも` (Low). A leftover translator's note. It is in none of the other three commentaries, and l. 128 of the translation has 「ピエル・ペッティナイオ」. Suggested: 「（1289年没）」
- **line 147** `預言の形` (Low). The word for foretelling. It is a prediction of what is to happen; the commentaries of cantos 8 and 11 have 「予言」 for this. Suggested: 「予言の形」

### Priority

1. High: ll. 143–144. The living world has become the world of the dead
2. Medium: l. 68. The souls seem to be the ones who speak
3. Medium: `13.md` line 121. The wrong place, and a debt that is waited for

### Status (2026-12-27)

Applied:
- As suggested: ll. 143–144 (「あちらの世」, as in canto 11, l. 126), l. 68, line 121 (both points), line 147.

## Canto 14

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/015-canto-14.md`)

Targets:
- [14.txt](14.txt)
- [14.md](14.md)

### Translation (`14.txt`)

- **l. 71** `こちらを向いて聞きながら` (Low). The wrong direction. *l'altr' anima, che volta / stava a udir*: the other soul is turned to the speaker, Guido, and not to the narrator. Suggested: 「そちらを向いて聞きながら、」

### Commentary (`14.md`)

- **line 38** `現ファロ岬` (Low). The four languages give different modern names for the cape. Both names are in use. See the English memo. Suggested: one name in all four languages.
- **line 131** `ファエンツァ包囲戦を防衛` (Low). The words do not go together. One defends the town, not the siege. Suggested: 「1240年、皇帝フリードリヒ2世に包囲されたファエンツァを守って名を揚げた人物です」

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: line 131 (with 「英雄」 kept).
- **l. 71**: as 「語る者の方を向いて聞きながら」, which names whom the soul faces.
- **line 38**: as 「現ペロロ岬」; “Capo Peloro” in all four languages, which is close to the *Peloro* of the text.

## Canto 15

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/016-canto-15.md`)

Targets:
- [15.txt](15.txt)
- [15.md](15.md)

### Translation (`15.txt`)

- **l. 59** `先ほど何も聞かずにいたときよりも` (Low). The less usual reading of *mi fosse … taciuto*. Mostly taken as “if I had kept silent before”. The commentary (line 66) gives both, so this is a choice. See the English memo. Suggested: 「先ほど自分が黙っていた場合よりも。」

### Commentary (`15.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Not applied:
- **l. 59**: the verse. The four translations have the same accepted reading, which the merge chose, and the commentary gives the other one.

Also changed:
- line 66 no longer says that this reading is the literal one; it says that the other, with *fosse* as an old first person, is the more usual.

## Canto 16

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/017-canto-16.md`)

Targets:
- [16.txt](16.txt)
- [16.md](16.md)

### Translation (`16.txt`)

- No issues found.

### Commentary (`16.md`)

- **line 132** `『饗宴』第4巻16章でも寛大さを称えられる` (Medium). *Convivio* does not praise his generosity. The passage speaks of nobility against mere fame. The same in all four commentaries. See the English memo. Suggested: 「寛大さで知られ、『饗宴』第4巻16章では真の高貴さの例として名を挙げられる」

### Priority

1. Medium: `16.md` line 132. *Convivio* does not praise his generosity

### Status (2026-12-27)

Applied:
- **line 132**: with the clause that Dante names him there where he distinguishes true nobility from mere renown. The passage (*Convivio* IV.xvi.6) was checked in Toynbee's dictionary (Princeton Dante Project).

## Canto 17

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/018-canto-17.md`)

Targets:
- [17.txt](17.txt)
- [17.md](17.md)

### Translation (`17.txt`)

- **l. 25** `深い想像のうちへ` (Low). “Deep” for *alta*. The Esperanto was changed from “deep” to “high” in the merge. *alta fantasia* comes back in the last canto of *Paradiso* (xxxiii. 142), so “high” is worth keeping. Suggested: 「次に、高き想像のうちへ降り注いだのは、」

### Commentary (`17.md`)

- **line 105** `他者の悪を愛する`, **line 110** `愛される悪は隣人の悪であり`, **line 137** `隣人の悪へ向かう愛` (Low). The neighbour's evil can be the evil that he does. L. 113 of the translation has 「隣人に降りかかる悪」, and the English commentary “harm”. Suggested: 「他者に降りかかる悪を愛する」, 「愛される悪は隣人に降りかかる悪であり」, 「隣人に降りかかる悪へ向かう愛」

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 25, lines 105, 110 and 137.

## Canto 18

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/019-canto-18.md`)

Targets:
- [18.txt](18.txt)
- [18.md](18.md)

### Translation (`18.txt`)

- **l. 17** `君にも明らかになるだろう`, **l. 22** `君たちの認識する力は`, **l. 23** `君たちの内に`, **l. 27** `君たちの内で`, **l. 34** `いまや君にも分かるだろう`, **l. 58** `君たちの内にある`, **l. 62** `君たちには`, **l. 71** `君たちの内に`, **l. 72** `君たちの内にある` (Medium). Virgil calls Dante 「君」 in this canto only. The merge made his 「おまえ」 into 「お前」 in cantos 15 and 17, and the same conversation goes on here. The change of address reads as a change of tone between master and pupil. Suggested: 「お前にも」, 「お前たちの」 and so on in all nine lines.
- **l. 83** `マントヴァの町にもまして` (Low). The less usual reading of *villa mantoana*. Mostly read as “any Mantuan town”. The same in all four translations. A choice. See the English memo. Suggested: 「ピエトーラはマントヴァのどの村にもまして…」

### Commentary (`18.md`)

- No issues found.

### Priority

1. Medium: ll. 17, 22, 23, 27, 34, 58, 62, 71 and 72. Virgil calls Dante 「君」 in this canto only

### Status (2026-12-27)

Applied:
- As suggested: ll. 17, 22, 23, 27, 34, 58, 62, 71 and 72. 「君たち」 in l. 108 is said to the crowd and stays.
- **l. 83**: as 「マントヴァのどの村にもまして」; “village” in the four translations.

## Canto 19

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/020-canto-19.md`)

Targets:
- [19.txt](19.txt)
- [19.md](19.md)

### Translation (`19.txt`)

- **l. 10** `太陽が力を与えるように`, **l. 11** `夜の冷えにこわばった手足へ力を与えるように` (Low). The same phrase twice. *conforta* stands only once in *come 'l sol conforta / le fredde membra che la notte aggrava*. Suggested: 「太陽が力づけるように、」 / 「夜の重みにこわばった、冷えた手足を、」
- **l. 34** `私が目を開けると` (Low). “Opened” for *mossi*. *Io mossi li occhi*: he turned his eyes. The English and the Greek were corrected in the merge. Suggested: 「私が目を向けると、」

### Commentary (`19.md`)

- **line 90** `「私はペテロの後継者であったと知れ」` (Low). The quoted words differ from the translation. They render the Latin *scias quod ego fui successor Petri*, for which l. 99 has 「知っておいてほしい、私はペテロの後継者であった。」 Suggested: the words of l. 99.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 34, line 90.
- **ll. 10–11**: as 「太陽が力づけるように、／夜に重くこわばった、冷えた手足を、」.

## Canto 20

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/021-canto-20.md`)

Targets:
- [20.txt](20.txt)
- [20.md](20.md)

### Translation (`20.txt`)

- **l. 39** `あの世の生の道のりを` (High). Dante's life on earth has become the life after death. *lo cammin corto / di quella vita ch'al termine vola* is the short way that is left of the life that flies to its end, Dante's own on earth. 「あの世の生」 is the life after death, so the sense is reversed. The other three languages have only “that life”, which is right. Suggested: 「終わりへと飛び去ってゆく、この世の生の道のりを。」

### Commentary (`20.md`)

- No issues found.

### Priority

1. High: l. 39. Dante's life on earth has become the life after death

### Status (2026-12-27)

Applied:
- As suggested: l. 39.

## Canto 21

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/022-canto-21.md`)

Targets:
- [21.txt](21.txt)
- [21.md](21.md)

### Translation (`21.txt`)

- **l. 56** `地中に風が閉じこめられるために、`, **l. 57** `どんな仕組みであれ` (Low). The wind seems to be the reason why it does not shake. *per vento che 'n terra si nasconda, / non so come, qua sù non tremò mai*: up here it never shook from wind hidden in the earth. *non so come* is “I do not know how”. Suggested: 「だが、地中に隠れた風によって、」 / 「どうしてかは知らぬが、ここから上が震えたことは一度もない。」

### Commentary (`21.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 56–57.

## Canto 22

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/023-canto-22.md`)

Targets:
- [22.txt](22.txt)
- [22.md](22.md)

### Translation (`22.txt`)

- **l. 6** `「渇く」という語だけを添えて` (Low). The Latin word of the text is translated. *con 'sitiunt', sanz' altro*: the word is Latin in the base text. The English keeps it, and all four commentaries have it (line 16). See the point on Latin at the end. Suggested: 「シティウント」 as elsewhere for short Latin words, or as it is.
- **l. 27** `私にはうれしい愛情のしるしだ。`, **l. 54** `罪のためだったのだ。` (Low). Statius drops the polite form in ll. 27–54. From the end of canto 21 (l. 133) he knows that he is speaking to Virgil and uses です・ます, and again from l. 64. Only this speech is in the plain form. Suggested: the polite form in the whole speech.

### Commentary (`22.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- **ll. 27–54**: the polite form in the whole speech (ll. 27, 29, 31, 32, 34–36, 42–44, 46, 48, 49, 51 and 54).

Not applied:
- **l. 6**: whether to keep the Latin words of the text is one decision for the canticle; left for the pass across cantos (see the point on Latin at the end).

## Canto 23

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/024-canto-23.md`)

Targets:
- [23.txt](23.txt)
- [23.md](23.md)

### Translation (`23.txt`)

- **l. 119** `まん丸になって`, **l. 120** `君たちに姿を見せた、あの者の妹の時に。` (Low). 「あの者の妹の時に」 is hard to follow. *quando tonda / vi si mostrò la suora di colui*: when the sister of that one (the moon) showed herself round to you. Suggested: 「私の先を行くこの方が、一昨日、あの者の妹が」 / 「まん丸な姿を君たちに見せた時に。」

### Commentary (`23.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- **ll. 119–120**: as 「私の先を行くこの方だ。一昨日、まん丸な姿を／君たちに見せた時のことだ、あの者の妹が。」

## Canto 24

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/025-canto-24.md`)

Targets:
- [24.txt](24.txt)
- [24.md](24.md)

### Translation (`24.txt`)

- **l. 8** `遅れているのでしょう`, **l. 10** `教えてください`, **l. 11** `教えてください`, **l. 75** `またお前に会えるのだろう`, **l. 89** `お前には明らかになるだろう`, **l. 91** `お前はもう、ここに残ってくれ`, **l. 93** `お前と肩を並べて` (Low). The two friends change their tone. In canto 23 Dante and Forese speak plainly and say 「君」 to each other. In the same conversation Dante now uses the polite form, and Forese says 「お前」. Suggested: the plain form and 「君」, as in canto 23.

### Commentary (`24.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 8, 10, 11, 75, 89, 91 and 93.

Also changed:
- ll. 78 and 81, also said by Dante to Forese, are in the plain form too.

## Canto 25

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/026-canto-25.md`)

Targets:
- [25.txt](25.txt)
- [25.md](25.md)

### Translation (`25.txt`)

- No issues found.

### Commentary (`25.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 26

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/027-canto-26.md`)

Targets:
- [26.txt](26.txt)
- [26.md](26.md)

### Translation (`26.txt`)

- **l. 120** `リモージュのあの人`, `26.md` **line 135** `リモージュの人物` (Low). The town in place of the land. *quel di Lemosì* is the man of the Limousin; the other three translations have the land. 「リモージュ」 follows the table of proper names (*Limoges*) and Okey, so this is a choice. Suggested: 「リムーザンのあの人」, or as it is.
- **l. 126** `幾人もの詩人を通じて彼を打ち負かすまでは` (Low). The four languages read *con più persone* differently. English, Greek and Japanese take *più persone* as the poets who surpassed Guittone, Esperanto (with Okey) as those who accept the truth. Both are accepted. Carried over from the old memo. See the English memo. Suggested: one reading for the four translations.

### Commentary (`26.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- **l. 126**: no change in Japanese. The Esperanto was brought to the reading of the other three, the poets who surpassed Guittone.

Not applied:
- **l. 120, line 135**: 「リモージュ」 is the form of the table of proper names, which `PLAN.md` tells to follow.

## Canto 27

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/028-canto-27.md`)

Targets:
- [27.txt](27.txt)
- [27.md](27.md)

### Translation (`27.txt`)

- **l. 106** `その美しい目で見ることを願い` (Medium). Rachel wants to see her own eyes. *Ell' è d'i suoi belli occhi veder vaga*: she is eager to look at her beautiful eyes, in the mirror of ll. 104–105. The other three languages have this, the Esperanto since the merge. “To see with her eyes” is also known, so the other reading is possible. Suggested: 「彼女は、自分の美しい目を見ることを願い、」

### Commentary (`27.md`)

- No issues found.

### Priority

1. Medium: l. 106. Rachel wants to see her own eyes

### Status (2026-12-27)

Applied:
- As suggested: l. 106.

## Canto 28

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/029-canto-28.md`)

Targets:
- [28.txt](28.txt)
- [28.md](28.md)

### Translation (`28.txt`)

- No issues found.

### Commentary (`28.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 29

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/030-canto-29.md`)

Targets:
- [29.txt](29.txt)
- [29.md](29.md)

### Translation (`29.txt`)

- No issues found.

### Commentary (`29.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 30

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/031-canto-30.md`)

Targets:
- [30.txt](30.txt)
- [30.md](30.md)

### Translation (`30.txt`)

- **l. 115** `その若いころ` (Low). *vita nova* as “early life”. Oelsner prefers “new life”. A choice; the same in all four translations. See the English memo. Suggested: 「この者は、その新しい生において、」, or as it is.

### Commentary (`30.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Not applied:
- **l. 115**: the four translations agree with the commentary, which takes *vita nova* as the youthful life and points to the title of the book.

## Canto 31

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/032-canto-31.md`)

Targets:
- [31.txt](31.txt)
- [31.md](31.md)

### Translation (`31.txt`)

- No issues found.

### Commentary (`31.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 32

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/033-canto-32.md`)

Targets:
- [32.txt](32.txt)
- [32.md](32.md)

### Translation (`32.txt`)

- No issues found.

### Commentary (`32.md`)

- **line 131** `その贈り物が善意から差し出された可能性を認めています`, **line 148** `おそらく健全な善意から` (Low). L. 138 is used for two donations. Line 131 applies it to the Donation of Constantine, line 148 to the later gifts of Pippin and Charlemagne. The same in all four commentaries. See the English memo. Suggested: change line 131 to agree with line 148.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- **lines 131, 148**: line 131 now speaks of “such feathers” and not of the gift, so that it agrees with line 148, which stays as it was.

## Canto 33

References:
- Okey / Oelsner, Temple Classics (`dante-la-el`: `texts/en-purgatorio/034-canto-33.md`)

Targets:
- [33.txt](33.txt)
- [33.md](33.md)

### Translation (`33.txt`)

- No issues found.

### Commentary (`33.md`)

- No issues found.

### Priority

- Nothing to do.

## Cross-canto points

Matters of consistency between cantos. `PLAN.md` leaves the check across cantos until all 100 are merged, so they are only listed here. All are low.

- **Closing quotation mark and full stop in the translation**: 「」。」 in cantos 3 (9 places), 4 (8) and 6 (5); 「。」」 in all the others, as in the *Inferno* outside canto 32. Resolved 2026-12-27: unified to `。」` (dropping redundant `。` after `！」`/`？」`) in all cantos (both translation and commentary).
- **Sung words and thoughts in the narration of the translation**: 「…」, except 『…』 in 15:38–39 and 15:82. Suggested: 「…」 there too. Resolved 2026-12-27: changed to `「…」` in 15:38–39 and 15:82.
- **Nested quotations in the translation**: 3:37 has 「…」 inside a speech in 「…」 (「そうであるという事実（quia）」). The other cantos have 『…』 inside. *Inferno* 23:103 is the same. Resolved 2026-12-27: changed to `『…』` in 3:37 and *Inferno* 23:103.
- **Ante-Purgatory**: 「前煉獄」, except 「煉獄前域」 in the commentaries of cantos 9 (line 3) and 13 (line 121, fixed 2026-12-27). Suggested: 「前煉獄」. Resolved 2026-12-27: changed to `前煉獄` in canto 9 (line 3).
- **Charles of Anjou**: 「シャルル・ダンジュー」 in cantos 3 and 20 and in the *Inferno*, 「アンジューのシャルル」 in cantos 7 and 11, 「アンジュー家のシャルル」 in canto 16. Suggested: 「シャルル・ダンジュー」. Resolved 2026-12-27: unified Charles I of Anjou to `シャルル・ダンジュー` in cantos 7, 11 and 16 (Charles II and Charles Martel in *Paradiso* kept distinct as `アンジューのシャルル2世` and `アンジューのシャルル・マルテル`).
- **Latin**: most of the Latin of the base text is translated in the verse, and some words are kept, not in the same places in the four languages. The Japanese has katakana for *Miserere* (5:24), *Salve, Regina* (7:82), *Te lucis ante* (8:13), *Te Deum laudamus* (9:140), *Vinum non habent* (13:29), *Agnus Dei* (16:19) and *Delectasti* (28:80), and translates *sitiunt* (22:6), *Labia mea* (23:11) and the Beatitudes. Open since the old memo; see the English memo. Resolved 2026-12-27: confirmed as the cross-language rule (liturgical/psalm incipits kept in katakana, *quia* glossed in 3:37, ordinary verses translated; other languages aligned to match).
- **Pope Boniface VIII**: 「ボニファティウス8世」 in canto 2 and in the *Inferno*, 「ボニファーチョ8世」 in the commentaries of cantos 8, 20 and 32. 「ボニファーチョ」 in canto 24 is another man, the archbishop of Ravenna, so the first form for the pope would also keep the two apart. Resolved 2026-12-27: unified Pope Boniface VIII to `ボニファティウス8世` in cantos 8, 20 and 32; Archbishop Bonifazio in canto 24 kept as `ボニファーチョ`.
- **Pride**: 「傲慢」 in cantos 1, 3, 7, 9, 10, 12 and 13 and in the *Inferno*, 「高慢」 in the commentaries of cantos 11, 15, 17 and 28 (the translation of canto 11 has 「傲慢」). Suggested: 「傲慢」. Resolved 2026-12-27: unified all pride occurrences (`高慢` -> `傲慢`) across all three canticles (commentary and translation).
- **Psalms**: 「詩編」 and 「第N編」 in cantos 2, 5, 19, 23, 28 and 29; 「詩篇」 and 「第N篇」 in cantos 10, 30 (lines 103 and 145), 31 (line 102) and 33 (line 12) and in the *Inferno*. Resolved 2026-12-27: unified all biblical Psalms references to `詩編` / `第N編` across all three canticles (literary `キリスト教的詩篇` in *Inferno* 2 and 31 kept).
- **Commentators**: 「注釈者」 in cantos 4–21 and in the *Inferno*, 「註釈者」 in cantos 22 and 25–29, 「注釈家」 in cantos 30 and 33. Suggested: 「注釈者」. Resolved 2026-12-27: unified to `注釈者` across all three canticles.
- **Limbo**: 「リンボ」 in cantos 3, 7, 21 and 22, 「辺獄」 in canto 1. The *Inferno* has mostly 「辺獄」. Resolved 2026-12-27: unified to `辺獄` across all three canticles (commentary and translation), keeping `辺獄（リンボ）` only at introductory mentions (*Inferno* 2 and 4, *Purgatorio* 7, *Paradiso* 19).
- **“You” in the translation**: 「おまえ」 in cantos 1, 3, 6, 8, 9 and 12, 「お前」 in cantos 2, 4, 5, 13–17, 19, 20, 22, 24, 25, 27 and 32. For 「君」 in canto 18 see there. Suggested: 「お前」. Resolved 2026-12-27: unified `おまえ` to `お前` across all three canticles (both translation and commentary); *Maestro* `先生` also unified to `師よ` / `我が師` (`あなたご自身` in 3:63 matching Italian *tu*).
- **Foretelling**: 「予言」 and 「預言」 are both used for predictions, in cantos 24 and 33 within one canto. Suggested: 「予言」 for a prediction, 「預言」 for the prophets of the Bible. Resolved 2026-12-27: unified predictions, prophetic dreams and *vaticinia ex eventu* to `予言` across *Purgatorio* and *Paradiso*, keeping `預言` for biblical prophets and scriptural oracles.
