# Review Memo

Review notes on the AI-generated Japanese translation (`astra/inferno/*.txt`) and commentary (`astra/inferno/*.md`) of all 34 cantos, made on 2026-12-26 after the four commentaries (English, Greek, Esperanto and Japanese) were merged into the same content and the translations aligned with them (`dante-la-el` b1f5236e, `dante-commentary` a0744b0). The two were read against each other, against the other three languages, against the base text, and against Carlyle and Oelsner (Temple Classics), which are in `dante-la-el` (`texts/en/` and `texts/en-oelsner/`). This memo replaces the one written before the merge. The translation and the commentary were fixed by these notes on 2026-12-26: each canto with findings ends with a status of what was applied and what was not. The findings describe the text before the fixes.

Points shared with the English are written fully in the English memo, `dante-la-el/commentary/en/inferno/MEMO.md`; “See the English memo” below refers to the same canto there. Each point still gives the file, the line, the present wording and a suggestion here.

This memo has 35 points: 3 high (the meaning is wrong or reversed), 2 medium (likely to mislead, or the translation and the commentary contradict each other), and 30 low (wording, spelling, punctuation, or a choice between possible readings). “l.” is a line of the poem; “line” is a line of the commentary file. Present wording is in `code` type. The cross-canto points at the end are not counted. Readings that are only a different choice, and points that agree with the references, are not listed one by one.

Not verified: The notes of the two references were read for all cantos, but their English translations only where the text was in doubt.

Note: the reference editions are 100+ years old, so scholarly consensus may have shifted. A difference from them is not necessarily an error.

Base text: the translations are made from the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), not from the text printed in the references. Where the readings differ (see `dante-la-el/glossary/variants.tsv`), the translation is judged by the base text. The following also come from the base text and are not listed as errors: a period or comma after `?` / `!` and a closing quotation mark (`?».`, `?”,`), a lowercase letter after `?` or `!` within a sentence, `!;` (Inf. xxxiv. 66), and `—:` (Inf. xxi. 15).

## Canto 1

References:
- Carlyle (`dante-la-el`: `texts/en/007-canto-01.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/002-canto-01.md`)

Targets:
- [01.txt](01.txt)
- [01.md](01.md)

### Translation (`01.txt`)

- No issues found.

### Commentary (`01.md`)

- **line 56** `古くから注釈者の間で議論されてきたこの一行は` (Low). The old reading of *fermo* in l. 30 is not mentioned. Oelsner takes *'l piè fermo* as the right foot (a slanting climb to the left), and Carlyle mentions this as a possibility. The commentary gives only the weight-bearing foot and the allegory. Optional. See the English memo. Suggested: add a short clause on this reading in all four languages.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **line 56**: with the same clause as the English.

## Canto 2

References:
- Carlyle (`dante-la-el`: `texts/en/008-canto-02.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/003-canto-02.md`)

Targets:
- [02.txt](02.txt)
- [02.md](02.md)

### Translation (`02.txt`)

- **l. 16** `けれども、` (Low). *Però* reads “but” here and “therefore” in the other three languages. *Però* here is the medieval “therefore” (*perciò*), and the argument runs on from Aeneas: so it is not unfitting that God was gracious to him. English, Greek and Esperanto have Therefore / Γι’ αυτό / Tial. Carlyle and Oelsner both print “But”, so the adversative has a precedent. Suggested: 「それゆえ、あらゆる悪に敵対する方が、」
- **l. 116** `こちらへ向けた` (Low). *volse* is taken as “turned towards me”. *li occhi lucenti lagrimando volse* does not say which way she turned her eyes. Carlyle and Oelsner have “she turned away her bright eyes weeping”; English, Greek and Esperanto leave the direction open. Commentary §9 gives both readings and says that the translation takes this one, so it is a choice and no error. Suggested: 「輝く目を、涙を浮かべながらそらした。」, or 「…涙を浮かべながらめぐらせた。」 to leave the direction open, with 「試訳のように」 in the commentary changed to match.

### Commentary (`02.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: l. 16.

Not applied:
- **l. 116**: a choice between two possible readings, which commentary §9 explains and names as that of the translation; `PLAN.md` gives this line as an example of a reading to respect.

## Canto 3

References:
- Carlyle (`dante-la-el`: `texts/en/009-canto-03.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/004-canto-03.md`)

Targets:
- [03.txt](03.txt)
- [03.md](03.md)

### Translation (`03.txt`)

- **l. 34** `この惨めな嘆き――` (Low). “Lament” for *modo*. *Questo misero modo* is “this wretched state”. The rendering is drawn from the question about the laments in l. 33, and it then doubles with 「このありさまにあるのは」 in l. 35. Suggested: 「この惨めなありさまに――」

### Commentary (`03.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 34**: as 「この惨めなありさまに／身を置いているのは、」 (ll. 34–35), so that 「ありさま」 is not said twice.

## Canto 4

References:
- Carlyle (`dante-la-el`: `texts/en/010-canto-04.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/005-canto-04.md`)

Targets:
- [04.txt](04.txt)
- [04.md](04.md)

### Translation (`04.txt`)

- No issues found.

### Commentary (`04.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 5

References:
- Carlyle (`dante-la-el`: `texts/en/011-canto-05.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/006-canto-05.md`)

Targets:
- [05.txt](05.txt)
- [05.md](05.md)

### Translation (`05.txt`)

- No issues found.

### Commentary (`05.md`)

- **line 134** `仲介者にちなんで「ガレオット」と呼び` (Low). Galehaut is not named. The English explains the name (“after Galehaut, the intermediary who…”), and so do the Greek and the Esperanto. Only the Japanese leaves out who the go-between was. Suggested: 「仲介者ガレオー（Galehaut）にちなんで」
- **line 104** `第9圏にある血縁者への裏切り` (Low). Two ways of writing circle numbers in one sentence. The same sentence has 「第二圏」 and 「第9圏」. Suggested: 「第九圏」

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: line 104.
- **line 134**: applied; the queen is now named too (王妃グィネヴィア).

## Canto 6

References:
- Carlyle (`dante-la-el`: `texts/en/012-canto-06.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/007-canto-06.md`)

Targets:
- [06.txt](06.txt)
- [06.md](06.md)

### Translation (`06.txt`)

- No issues found.

### Commentary (`06.md`)

- **line 44** `呑み込むことしか眼中にになく` (Low). Typing error, doubled 「に」. The particle is doubled. Suggested: 「眼中になく」

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: line 44.

## Canto 7

References:
- Carlyle (`dante-la-el`: `texts/en/013-canto-07.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/008-canto-07.md`)

Targets:
- [07.txt](07.txt)
- [07.md](07.md)

### Translation (`07.txt`)

- **l. 52** `むなしい考えを集めているものだ` (Low). *Vano pensiero aduni* reads awkwardly. After the change made in the merge the sentence is hard to follow (“you gather a vain thought”). Suggested: 「むなしいことを考えている。」

### Commentary (`07.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 52**: as 「それはむなしい考えというものだ。」

## Canto 8

References:
- Carlyle (`dante-la-el`: `texts/en/014-canto-08.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/009-canto-08.md`)

Targets:
- [08.txt](08.txt)
- [08.md](08.md)

### Translation (`08.txt`)

- **l. 125** `もっと奥深くない門で`; `08.md` **line 115** `「もっと奥深くない門」` (Low). “A not more inner gate” is hard to follow. *a men segreta porta* is “at a gate less hidden than this one”. The commentary quotes the same words. Suggested: 「これほど奥まってはいない門で」, in both files.

### Commentary (`08.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: l. 125, line 115.

## Canto 9

References:
- Carlyle (`dante-la-el`: `texts/en/015-canto-09.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/010-canto-09.md`)

Targets:
- [09.txt](09.txt)
- [09.md](09.md)

### Translation (`09.txt`)

- No issues found.

### Commentary (`09.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 10

References:
- Carlyle (`dante-la-el`: `texts/en/016-canto-10.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/011-canto-10.md`)

Targets:
- [10.txt](10.txt)
- [10.md](10.md)

### Translation (`10.txt`)

- **l. 63** `あなたのグイドが軽んじた方のもとへ` (Low). The four languages read l. 63 differently. The English takes *cui* as Virgil, the Greek and the Japanese as Beatrice, and the Esperanto leaves «kiun» without a word to refer to. The commentary gives both readings, so this is a matter of agreement between the languages. See the English memo. Suggested: keep if Beatrice is chosen for all four.

### Commentary (`10.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 63**: kept, since Beatrice was chosen for all four; English and Esperanto were changed.

## Canto 11

References:
- Carlyle (`dante-la-el`: `texts/en/017-canto-11.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/012-canto-11.md`)

Targets:
- [11.txt](11.txt)
- [11.md](11.md)

### Translation (`11.txt`)

- **l. 82** `無抑制`, **l. 83** `無抑制`; `11.md` **lines 84, 91, 121** `無抑制` (Low). *incontenenza* has another word in canto 8. The commentary of canto 8 speaks of 「無節制の罪」 for the same notion. Suggested: use one word in both cantos.
- **l. 22** `あらゆる悪意は`, **l. 82** `悪徳` (Low). *malizia* is 「悪意」 in l. 22 and 「悪徳」 in l. 82. The English has “malice” in both places. L. 82 can be read as Aristotle's term and kept apart on purpose, but commentary §8 does not say so. Suggested: use one word, or explain the difference in §8.

### Commentary (`11.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 82, l. 83, lines 84, 91, 121**: 「無節制」, the word of cantos 5, 8 and 13.
- **l. 22, l. 82**: 「悪意」 in both lines and in line 91.

## Canto 12

References:
- Carlyle (`dante-la-el`: `texts/en/018-canto-12.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/013-canto-12.md`)

Targets:
- [12.txt](12.txt)
- [12.md](12.md)

### Translation (`12.txt`)

- No issues found.

### Commentary (`12.md`)

- **line 23** `統御なき怒りが持ち主自身の内側から食い破る性質` (Low). Wrong particle. 「持ち主自身の内側から食い破る」 leaves the verb without its object. Suggested: 「統御なき怒りが持ち主自身を内側から食い破る性質」

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: line 23.

## Canto 13

References:
- Carlyle (`dante-la-el`: `texts/en/019-canto-13.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/014-canto-13.md`)

Targets:
- [13.txt](13.txt)
- [13.md](13.md)

### Translation (`13.txt`)

- **l. 108** `その身体に仇なした魂の`; `13.md` **line 92** `それぞれ苦しむ魂の宿る茨の木に吊るします` (Medium). Translation and commentary read *molesta* in opposite ways. L. 108 can be “the soul that tormented it [the body]” (Lombardi) or “its tormented soul” (Carlyle). The translation has the first, the commentary the second. English and Esperanto have the second in both files. Either reading is possible, but the two files should agree. Shared by Greek and Japanese. Suggested: change the translation to “its tormented soul”, or change the commentary to the reading of the translation.

### Commentary (`13.md`)

- No issues found.

### Priority

1. Medium: l. 108. Translation and commentary read *molesta* in opposite ways

### Status (2026-12-26)

Applied:
- **l. 108, line 92**: in the commentary: line 92 now has the reading of the translation and gives 「苦しむその魂」 beside it, as all four commentaries do. The translation was kept.

## Canto 14

References:
- Carlyle (`dante-la-el`: `texts/en/020-canto-14.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/015-canto-14.md`)

Targets:
- [14.txt](14.txt)
- [14.md](14.md)

### Translation (`14.txt`)

- **l. 5** `第二の環道が第三の環道と` (Low). Translation and commentary use different words for the ring. See the cross-canto points at the end. The translation has 「環道」, the commentary 「環」. Suggested: use one word.

### Commentary (`14.md`)

- **line 75** `石でできた川底と両岸がその上に降る炎をことごとく消し` (Low). The stream, not its stone bed, quenches the flames. In l. 90 (*che sovra sé tutte fiammelle ammorta*) the stream quenches the flames, and canto 15, ll. 2–3, says that its vapour does so. The same in all four commentaries. See the English memo. Suggested: make the stream (小川) the subject of 「消し」.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 5**: 「環」.
- **line 75**: with 「流れそのもの」 as the subject.

## Canto 15

References:
- Carlyle (`dante-la-el`: `texts/en/021-canto-15.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/016-canto-15.md`)

Targets:
- [15.txt](15.txt)
- [15.md](15.md)

### Translation (`15.txt`)

- **l. 73** `敷き藁にするがよい` (Low). *strame* as “litter”; the other three have “fodder”. Carlyle has “litter”, the English “fodder”, the Greek «τροφή» and the Esperanto «furaĝo». Both readings are possible, so this is a matter of agreement between the languages. Suggested: choose one reading for all four.

### Commentary (`15.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 73**: 「飼い葉」, the reading of the other three.

## Canto 16

References:
- Carlyle (`dante-la-el`: `texts/en/022-canto-16.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/017-canto-16.md`)

Targets:
- [16.txt](16.txt)
- [16.md](16.md)

### Translation (`16.txt`)

- No issues found.

### Commentary (`16.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 17

References:
- Carlyle (`dante-la-el`: `texts/en/023-canto-17.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/018-canto-17.md`)

Targets:
- [17.txt](17.txt)
- [17.md](17.md)

### Translation (`17.txt`)

- No issues found.

### Commentary (`17.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 18

References:
- Carlyle (`dante-la-el`: `texts/en/024-canto-18.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/019-canto-18.md`)

Targets:
- [18.txt](18.txt)
- [18.md](18.md)

### Translation (`18.txt`)

- No issues found.

### Commentary (`18.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 19

References:
- Carlyle (`dante-la-el`: `texts/en/025-canto-19.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/020-canto-19.md`)

Targets:
- [19.txt](19.txt)
- [19.md](19.md)

### Translation (`19.txt`)

- **l. 131** `険しい岩の上に` (Low). *per* is read as place here and as cause in Greek and Esperanto. English and Japanese read *per lo scoglio* as place, Greek and Esperanto as cause. Both are possible; this is no error. See the English memo. Suggested: to make the four agree, give the crag as the reason for the gentleness.

### Commentary (`19.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 131**: 「その岩は荒れて険しく、／山羊にさえ通るのが難しい場所だったからだ。」 (ll. 131–132).

## Canto 20

References:
- Carlyle (`dante-la-el`: `texts/en/026-canto-20.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/021-canto-20.md`)

Targets:
- [20.txt](20.txt)
- [20.md](20.md)

### Translation (`20.txt`)

- **l. 81** `水が乏しくなることもある` (High). *grama* means “unhealthy” here, not “short of water”. *suol di state talor essere grama* is said of the marsh, which is unwholesome in summer (Carlyle's note: malaria and fevers). English “foul”, Greek «νοσηρή», Esperanto «malsaniga». Suggested: 「夏には時として、瘴気に満ちることもある。」

### Commentary (`20.md`)

- **line 133** `旅の暦における土曜日の夜明けが近いことを告げます` (Low). At the setting of the moon it is dawn, not the approach of dawn. Carlyle and Oelsner put the hour at or shortly after sunrise, not before it. The same in all four commentaries. See the English memo. Suggested: 「旅の暦における土曜日の日の出を告げます」.

### Priority

1. High: l. 81. *grama* means “unhealthy” here, not “short of water”

### Status (2026-12-26)

Applied:
- As suggested: l. 81; line 133.

Also changed:
- l. 128 and line 139 said that the moon “helped” Dante; *non ti nocque* is “did not harm you”, so they now have 「害をなさなかった」 (the point on l. 128 in the Greek memo).

## Canto 21

References:
- Carlyle (`dante-la-el`: `texts/en/027-canto-21.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/022-canto-21.md`)

Targets:
- [21.txt](21.txt)
- [21.md](21.md)

### Translation (`21.txt`)

- No issues found.

### Commentary (`21.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 22

References:
- Carlyle (`dante-la-el`: `texts/en/028-canto-22.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/023-canto-22.md`)

Targets:
- [22.txt](22.txt)
- [22.md](22.md)

### Translation (`22.txt`)

- No issues found.

### Commentary (`22.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 23

References:
- Carlyle (`dante-la-el`: `texts/en/029-canto-23.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/024-canto-23.md`)

Targets:
- [23.txt](23.txt)
- [23.md](23.md)

### Translation (`23.txt`)

- **l. 42** `肌着一枚のままでいることさえ構わない` (High). The mother does not stop even to put on a shift. *non s'arresta … tanto che solo una camiscia vesta*: *tanto* goes with *non s'arresta*, “does not stop even long enough to put on a shift”. The English translation has this sense, and so do the English, Greek and Esperanto commentaries. The translation says that she does not mind being in only a shift. Suggested: 「肌着一枚を身につける間さえ惜しむように。」
- **l. 114** `修道士カタラーノは、その様子に気づき、`, **l. 115** `彼は私に言った。` (Low). The subject is given twice. Two subjects for one verb. Suggested: l. 115 「私に言った。」

### Commentary (`23.md`)

- **line 34** `火事に気づいて肌着一枚のまま子を抱えて逃げ出す母親` (Low). The commentary has the same mother in only a shift. The English commentary has “without pausing even to put on a shift”. This goes with the point on l. 42 above. Suggested: 「肌着を着る間も惜しんで」

### Priority

1. High: l. 42. The mother does not stop even to put on a shift

### Status (2026-12-26)

Applied:
- As suggested: l. 42; l. 114, l. 115; line 34.

## Canto 24

References:
- Carlyle (`dante-la-el`: `texts/en/030-canto-24.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/025-canto-24.md`)

Targets:
- [24.txt](24.txt)
- [24.md](24.md)

### Translation (`24.txt`)

- **l. 125** `私生児の俺には似合いだった`; `24.md` **line 109** `私生児をほのめかす「ラバ」` (Low). The commentary quotes a “mule” that the translation does not have. The commentary says that Vanni Fucci calls himself a mule; the translation has only the bastard. Suggested: 「ラバ同然の俺には」 in l. 125, or give *mul* in the commentary as the Italian word.

### Commentary (`24.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 125, line 109**: as 「ラバの俺には」.

## Canto 25

References:
- Carlyle (`dante-la-el`: `texts/en/031-canto-25.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/026-canto-25.md`)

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
- Carlyle (`dante-la-el`: `texts/en/032-canto-26.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/027-canto-26.md`)

Targets:
- [26.txt](26.txt)
- [26.md](26.md)

### Translation (`26.txt`)

- **l. 114** `残されていない目覚めの時を、`, **l. 115** `まだあるこの時に、` (Medium). A corrected line no longer fits the line before it. The verb that took 「目覚めの時を」 as its object was removed from l. 115 in the merge, and the sentence now hangs. Suggested: l. 114 「これほどわずかしか残されていない、」, l. 115 「われわれの感覚の目覚めの時に、」
- **l. 57** `かつて神の怒りを招いたように` (Low). The four languages read *vanno come a l'ira* differently. In *così insieme / a la vendetta vanno come a l'ira* Ulysses and Diomedes go together to punishment as they went to wrath, their own: English “as they went to wrath”, Esperanto «kiel al la kolero», and Carlyle and Oelsner “as erst in wrath”. Greek and Japanese have them provoke wrath, in the Japanese that of God. All four commentaries give both readings, so this is a choice and no error, but the four texts should agree. English and Esperanto need no change. Suggested: 「かつて怒りにおいてもそうであったように、罰へと向かうのだ。」

### Commentary (`26.md`)

- **line 88** `セビリア、セウタを過ぎてジブラルタル海峡に至ります` (Low). Seville and Ceuta come before the strait. In the poem they reach the strait (l. 107) and then leave Seville on the right and Ceuta on the left (ll. 110–111). The same in all four commentaries. See the English memo. Suggested: take the two cities out of the list, and name them after the strait.
- **line 18** `その直後に橋の崩落や大火がフィレンツェを襲うきっかけとなった枢機卿` (Low). The cardinal is made the cause of the disasters. The English gives only the order of events (“shortly before a bridge collapse and devastating fire struck the city”). The Japanese says that he brought them about. Suggested: 「…聖務停止命令を下し、その直後に橋の崩落と大火がフィレンツェを襲った、枢機卿ニッコロ・ダ・プラート」

### Priority

1. Medium: ll. 114–115. A corrected line no longer fits the line before it

### Status (2026-12-26)

Applied:
- As suggested: l. 114, l. 115.
- **l. 57**: as 「かつて怒りに向かったように、罰へと向かっているのだ。」
- **line 88**: as in the English.
- **line 18**: applied; the bridge and the fire now stand in brackets after the cardinal's name.

## Canto 27

References:
- Carlyle (`dante-la-el`: `texts/en/033-canto-27.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/028-canto-27.md`)

Targets:
- [27.txt](27.txt)
- [27.md](27.md)

### Translation (`27.txt`)

- No issues found.

### Commentary (`27.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 28

References:
- Carlyle (`dante-la-el`: `texts/en/034-canto-28.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/029-canto-28.md`)

Targets:
- [28.txt](28.txt)
- [28.md](28.md)

### Translation (`28.txt`)

- **l. 21** `この第九の谷の`, **l. 53** `堀の中で` (Low). Two lines have another word for the ditch. Everywhere else it is 「濠」. Suggested: 「濠」 in both lines.

### Commentary (`28.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: l. 21, l. 53.

## Canto 29

References:
- Carlyle (`dante-la-el`: `texts/en/035-canto-29.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/030-canto-29.md`)

Targets:
- [29.txt](29.txt)
- [29.md](29.md)

### Translation (`29.txt`)

- **l. 48** `病院の病人たちを` (Low). “Sicknesses” has become “the sick”. *i mali* are the diseases, gathered into one ditch. English “ailments”, Greek «οι αρρώστιες». Shared by Esperanto and Japanese. Suggested: 「病のすべてを」

### Commentary (`29.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **l. 48**: as 「病という病を」.

## Canto 30

References:
- Carlyle (`dante-la-el`: `texts/en/036-canto-30.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/031-canto-30.md`)

Targets:
- [30.txt](30.txt)
- [30.md](30.md)

### Translation (`30.txt`)

- No issues found.

### Commentary (`30.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 31

References:
- Carlyle (`dante-la-el`: `texts/en/037-canto-31.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/032-canto-31.md`)

Targets:
- [31.txt](31.txt)
- [31.md](31.md)

### Translation (`31.txt`)

- No issues found.

### Commentary (`31.md`)

- **line 94** `約5.5～6メートル` (Low). The measure of the five ells has no source. Five Flemish ells of the usual length (about 0.69 m) are about 3.4 m, and the references give no figure. The same in all four commentaries. To be checked. See the English memo. Suggested: leave out the figure (“a long measure for cloth”), or give one that has a source.

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- **line 94**: the figure was replaced by 「フランドルで布を測るのに用いられた長い尺度」.

## Canto 32

References:
- Carlyle (`dante-la-el`: `texts/en/038-canto-32.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/033-canto-32.md`)

Targets:
- [32.txt](32.txt)
- [32.md](32.md)

### Translation (`32.txt`)

- No issues found.

### Commentary (`32.md`)

- **line 29** `炎を動き奪う冷気へと置き換える` (Low). A particle is missing. 「炎を動き奪う冷気へ」 lacks 「を」. Suggested: 「炎を、動きを奪う冷気へと置き換える」
- **line 61** `自らをカミッチョン・デ・パッツィと明かした彼は` (Low). Camiscion's own crime is not told. The commentary does not say what the speaker himself did: he killed his kinsman Ubertino (notes of both references). The same in all four commentaries. See the English memo. Suggested: add a clause saying that he killed his kinsman Ubertino (the Japanese had it before the merge).

### Priority

- Low-priority points only.

### Status (2026-12-26)

Applied:
- As suggested: line 29; line 61.

## Canto 33

References:
- Carlyle (`dante-la-el`: `texts/en/039-canto-33.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/034-canto-33.md`)

Targets:
- [33.txt](33.txt)
- [33.md](33.md)

### Translation (`33.txt`)

- **l. 116** `解き放たなければ、`, **l. 117** `行く羽目になろうとも。」`; `33.md` **line 121** `お前を解き放たなければ、この氷の底へ行く羽目になろうとも` (High). The oath has become “even if I must”. *s'io non ti disbrigo, / al fondo de la ghiaccia ir mi convegna* is an oath: “if I do not free you, may I have to go to the bottom of the ice”. The Japanese now says “even though I have to go”, which does not follow from the condition and leaves the sentence unfinished. The commentary quotes the same words. Suggested: l. 117 「この氷の底へ行く羽目になってもよい。」, and the same in the commentary.
- **l. 59** `それを私が食べたい一心でしたと思い、`, **l. 60** `飢えのためだと思い、` (Low). Two corrections were both put in. The two lines render *per voglia / di manicar* twice. Suggested: l. 59 「すると子どもたちは、私が食べたい一心で」, l. 60 「そうしたのだと思い、すぐに立ち上がって、」

### Commentary (`33.md`)

- No issues found.

### Priority

1. High: ll. 116–117. The oath has become “even if I must”

### Status (2026-12-26)

Applied:
- As suggested: l. 116, l. 117, line 121; l. 59, l. 60.

## Canto 34

References:
- Carlyle (`dante-la-el`: `texts/en/040-canto-34.md`)
- Oelsner, Temple Classics (`dante-la-el`: `texts/en-oelsner/035-canto-34.md`)

Targets:
- [34.txt](34.txt)
- [34.md](34.md)

### Translation (`34.txt`)

- No issues found.

### Commentary (`34.md`)

- No issues found.

### Priority

- Nothing to do.

## Cross-canto points

Matters of consistency between cantos. `PLAN.md` leaves the check across cantos until all 100 are merged, so they are only listed here.

- ***contrapasso***: `コントラパッソ` wherever the word occurs in cantos 5–24 and in canto 28, `コントラッパッソ` in cantos 25–27 and 29–34. Resolved 2026-12-27: unified to `コントラパッソ` across all cantos.
- **Guelphs and Ghibellines**: `教皇派` / `皇帝派` in cantos 6 and 10 (`皇帝派` also in 27), `グエルフィ` / `ギベッリーニ` in cantos 10, 16 and 23, `ゲルフィ` in canto 10, `ゲルフ派` / `ギベリン派` in cantos 28, 32 and 33. Resolved 2026-12-27: unified to `グエルフ（派）` / `ギベリン（派）` across all three canticles per `en-paradiso/PROPER_NAMES.tsv` (with parenthetical `（教皇派）` / `（皇帝派）` glosses at first occurrences).
- **Names**: `アバーティ` (32) and `アッバーティ` (25); `マンフレディ` (33) and `マンフレーディ` (28); Pope Sylvester is `シルウェステル` (19) and `シルウェストロ` (27). The names in the translation were compared with `dante-la-el/translations/ja/en-oelsner/PROPER_NAMES.tsv`, and none that is in the table differs from it. Resolved 2026-12-27: unified to `アバーティ` (Italian *Abati*), `マンフレーディ` (`en-purgatorio/PROPER_NAMES.tsv`) and `シルウェストロ` (`en-oelsner/PROPER_NAMES.tsv`).
- **Closing quotation mark and full stop in the translation**: `」。` in canto 32 only (12 places), `。」` in the other 33 cantos. Resolved 2026-12-27: unified to `。」` (dropping redundant `。` after `？」`/`！」`) in all cantos (both translation and commentary); nested `「喜びの兄弟会」` in 23:103 changed to `『喜びの兄弟会』`.
- **Address and first person in the translation**: *Maestro* is `師よ`, but `先生` in cantos 5, 6, 20, 21, 23, 31 and 33. The first person plural is `私たち`, but `われわれ` in cantos 8, 21, 26, 31 and others. Resolved 2026-12-27: unified *Maestro*/*dottore* to `師よ` / `我が師` / `あなたの師` (and `Inf` 5 commentary) across all cantos, and `われわれ`/`我々` to `私たち` across all three canticles; `おまえ` also unified to `お前` across *Inferno* and *Purgatorio*.
- **Leprosy**: `らい病` (27) and `癩` (29). Resolved 2026-12-27: unified to `らい病` in canto 29 (commentary and translation).
