# Review Memo

Review notes on the AI-generated Japanese translation (`astra/paradiso/*.txt`) and commentary (`astra/paradiso/*.md`) of all 33 cantos, made on 2026-12-27 after the four commentaries (English, Greek, Esperanto and Japanese) were merged into the same content and the translations aligned with them (`dante-la-el` 66ca1a22, `dante-commentary` acfa18f). The two were read against each other, against the other three languages, against the base text, and, where a line was in doubt, against Wicksteed's translation and the notes of Wicksteed and Oelsner (Temple Classics), which are in `dante-la-el` (`texts/en-paradiso/`). This memo replaces the one written before the merge. The translation and the commentary were fixed by these notes on 2026-12-27: each canto with findings ends with a status of what was applied. The findings describe the text before the fixes.

Points shared with the English are written fully in the English memo, `dante-la-el/commentary/en/paradiso/MEMO.md`; “See the English memo” below refers to the same canto there. Each point still gives the file, the line, the present wording and a suggestion here.

This memo has 33 points: 6 medium (likely to mislead, or the translation and the commentary contradict each other), and 27 low (wording, spelling, punctuation, or a choice between possible readings). None is high (the meaning is wrong or reversed). “l.” is a line of the poem; “line” is a line of the commentary file. Present wording is in `code` type, with “/” for a line break. A point that runs through several cantos is written once, in the first of them or in the one where it stands most often, with all its places. The cross-canto points at the end are not counted. Of the points still open in the old memo none is carried over: they are resolved by the merge or are accepted choices.

The fixes are complete: all 33 points are applied, some of them in another wording than the suggested one, as the status of the canto says. The points across cantos at the end stay open until the check across all 100 cantos.

Not verified: The translation of all cantos was read twice, line by line, against the base text; the commentary was read once in full. Works that the commentaries cite but `dante-la-el` does not contain (the Vulgate, Dante's *Convivio*) were not opened.

Note: the reference edition is 100+ years old, so scholarly consensus may have shifted. A difference from it is not necessarily an error.

Base text: the translations are made from the Italian of [dante-corpus](https://github.com/7shi/dante-corpus) (Project Gutenberg ebook 1000), not from the text printed in the reference. Where the readings differ (see `dante-la-el/glossary/variants.tsv`), the translation is judged by the base text. The following also come from the base text and are not listed as errors: a period or comma after `?` / `!` and a closing quotation mark (`?».`, `?”,`), and a lowercase letter after `?` or `!` within a sentence.

## Canto 1

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/002-canto-01.md`)

Targets:
- [01.txt](01.txt)
- [01.md](01.md)

### Translation (`01.txt`)

- No issues found.

### Commentary (`01.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 2

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/003-canto-02.md`)

Targets:
- [02.txt](02.txt)
- [02.md](02.md)

### Translation (`02.txt`)

- No issues found.

### Commentary (`02.md`)

- **line 36** `通常の知覚を追いつかぬほど瞬間的な上昇` (Low). Wrong particle. 「知覚」 is what cannot keep up, so it needs 「が」. Suggested: 「通常の知覚が追いつかぬほど瞬間的な上昇」.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: line 36.

## Canto 3

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/004-canto-03.md`)

Targets:
- [03.txt](03.txt)
- [03.md](03.md)

### Translation (`03.txt`)

- **l. 15** `それに劣らず弱く、私たちの瞳に映るほどである` (Low). The comparison is turned round. *che perla in bianca fronte / non vien men forte a le nostre pupille*: the reflection is so faint that even a pearl on a white brow does not strike the eye *less* strongly. The present wording says that the pearl is no less weak. Suggested: 「それはあまりに淡く、白い額に置かれた真珠でさえ、 / それより弱く私たちの瞳に映ることはないほどである。」

### Commentary (`03.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 14–15.

## Canto 4

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/005-canto-04.md`)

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
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/006-canto-05.md`)

Targets:
- [05.txt](05.txt)
- [05.md](05.md)

### Translation (`05.txt`)

- **l. 119** `だから、もしあなたが望むなら`, **l. 120** `思う存分その望みを満たしなさい` (Low). Justinian speaks in another tone than in the next canto. The spirit of ll. 115–120 is Justinian, who in canto 6 speaks plain 「だ・である」 and calls Dante 「お前」. Here he has 「あなた」 and 「です・ます」. Suggested: 「お前」 and plain forms in ll. 115–120.

### Commentary (`05.md`)

- **line 147** `彼女たちがここに現れるからといって`, **line 156** `彼女たちの本質的な至福の欠けを補うのではなく` (Low). The souls are called “she”. The souls of Mercury are not women (Justinian and Romeo are named). The word fits only the Moon. The other three languages have a neutral pronoun. Suggested: 「彼らがここに現れるからといって」, 「彼らの本質的な至福の欠けを補うのではなく」.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 119–120 (「お前」, plain forms), lines 147 and 156.

## Canto 6

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/007-canto-06.md`)

Targets:
- [06.txt](06.txt)
- [06.md](06.md)

### Translation (`06.txt`)

- **l. 59** `アラル川` (Low). The name reads as the Aral. *Era* is the Saône (Latin *Arar*). The form is that of the name table (`Arar`), but the reader thinks of the Aral Sea. The English has “the Saône”, the Greek «ο Σον», the Esperanto «Saono». Suggested: 「ソーヌ川」 (and in the table, if it is to be followed).
- **l. 94** `ロンバルディアの牙`, **commentary, line 122** `「ロンバルディアの牙」` (Low). The Lombards are the people, not the region. *il dente longobardo* is the Longobard kingdom that Charlemagne defeated in 774. The commentary itself explains it as 「ランゴバルド王国」. 「ロンバルディア」 is the form of the name table (`Lombard`). Suggested: 「ランゴバルドの牙」 in both places.

### Commentary (`06.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 59 (「ソーヌ川」), l. 94 and line 122 (「ランゴバルドの牙」).

Not changed:
- the name table of `dante-la-el` (`translations/ja/en-paradiso/PROPER_NAMES.tsv`) keeps 「アラル川」 for `Arar` and 「ロンバルディア」 for `Lombard`. It goes with the Japanese translation of the Temple Classics edition in the same folder, and the names here need not follow it.

## Canto 7

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/008-canto-07.md`)

Targets:
- [07.txt](07.txt)
- [07.md](07.md)

### Translation (`07.txt`)

- **l. 27** `自らを罪に落とし、その子孫すべてをも罪に落とした。`, **l. 63** `なぜこの方法が最もふさわしかったのかを語ろう。`, **l. 142** `しかし、あなたがたの生命を` (Medium). The level of speech changes in the middle of Beatrice's speech. The speech runs from l. 19 to l. 148. It begins in 「です・ます」 (ll. 21–24 「のですね」, 「解きましょう」, 「授けるでしょう」), as Beatrice speaks in cantos 1–5, 8, 14, 17, 18, 21–25, 28 and 30, and goes on in 「だ・である」 from l. 25 to the end. The sentences that end in the plain form are at ll. 27, 36, 38, 42, 46–48, 54, 63, 66, 68–73, 75, 78, 80–81, 87, 93, 98, 102, 111, 114, 132, 135–136, 141 and 144. Same kind: 27:106–148 and 29:10–145. Suggested: 「です・ます」 from l. 25 to l. 148 (Dante's words quoted in ll. 55–57 and 124–129 already have it).
- **l. 37** `だが、それ自体としては、やはり追放されていた、` (Low). “Through itself” is read as “in itself”. *ma per sé stessa pur fu ella sbandita*: human nature was banished through itself alone, that is by its own fault, as ll. 38–39 explain. The English and the Greek have it so. Suggested: 「だが、ただ自らのせいで、追放されたのです、」 (with the level of speech of the point above).

### Commentary (`07.md`)

- No issues found.

### Priority

1. l. 27 (medium): the level of speech changes in the middle of Beatrice's speech.

### Status (2026-12-27)

Applied:
- **l. 27 and after**: 「です・ます」 from l. 25 to l. 148; also 「しかし」 for 「だが」 at the head of a sentence (ll. 22, 37, 43, 52 and 106), which goes with it. Dante's words quoted in the speech stay as they were.
- **l. 37**: as 「しかし、ただ自らのせいで、追放されたのです、」.

## Canto 8

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/009-canto-08.md`)

Targets:
- [08.txt](08.txt)
- [08.md](08.md)

### Translation (`08.txt`)

- No issues found.

### Commentary (`08.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 9

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/010-canto-09.md`)

Targets:
- [09.txt](09.txt)
- [09.md](09.md)

### Translation (`09.txt`)

- **l. 73** `あなたの見る働きは神のうちに入っている`, **l. 75** `その姿を隠すことはできない` (Low). Dante changes the level of speech inside one speech. Plain form in ll. 73–75, 「です・ます」 in ll. 79–81, to the same Folco. Suggested: 「入っています」, 「できません」.

### Commentary (`09.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 73 and 75.

## Canto 10

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/011-canto-10.md`)

Targets:
- [10.txt](10.txt)
- [10.md](10.md)

### Translation (`10.txt`)

- **l. 85** `君の内に幾重にも増して`, **canto 11, l. 21** `あなたの思いと、それがどこから生じるのか`, **canto 13, l. 37** `あなたは考えている` (Low). Thomas calls Dante by two different words. 「君」 in canto 10 (ll. 85–93), 「あなた」 in cantos 11 and 13. The speaker, the listener and the plain level of speech are the same. Suggested: one word in the three cantos; 「君」 occurs nowhere else in this use, so 「あなた」 changes the fewest lines.
- **l. 107** `かのペテロであり`, **commentary, line 142** `ペテロ・ロンバルドゥス` (Low). Peter Lombard has the name of the apostle. In the verse, where no surname follows, 「ペテロ」 is read as St Peter. The other Peters of the canticle have 「ピエトロ」 (Damiani, Ispano, Mangiadore). The commentary mixes the Japanese Bible form with a Latin surname. Suggested: 「かのピエトロであり」; in the commentary 「ピエトロ・ロンバルド（ペトルス・ロンバルドゥス）」.

### Commentary (`10.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 85, 86, 88, 89, 91, 93 and 123 (「あなた」), l. 107, line 142.

Also changed:
- l. 133 has 「あなた」 too, which the point did not name. The 「君」 of ll. 22 and 25 is said to the reader and stays.

## Canto 11

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/012-canto-11.md`)

Targets:
- [11.txt](11.txt)
- [11.md](11.md)

### Translation (`11.txt`)

- **l. 119** `ペトロ` (Low). Another form of the name. St Peter is 「ペテロ」 everywhere else in the canticle, in the verse and in the commentary. Suggested: 「ペテロ」.
- **l. 21** `あなたの思いと、それがどこから生じるのか`. See canto 10.

### Commentary (`11.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 119. L. 21 stays, since 「あなた」 is the word chosen (canto 10).

## Canto 12

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/013-canto-12.md`)

Targets:
- [12.txt](12.txt)
- [12.md](12.md)

### Translation (`12.txt`)

- **l. 52** `カラオラ`, **commentary, line 46** `カラオラ――信仰の擁護者の出生地`, **commentary, line 51** `カラオラ（カラローガ）とは` (Medium). The name of another town. *Calaroga* is Caleruega in Castile, where Dominic was born. 「カラオラ」 is Calahorra, a different town of Spain (so in the name table, `Calahorra`). The commentary explains the right place under the wrong name. Suggested: 「カラローガ」 in the verse and in the heading; in line 51 「カラローガとは、…カレルエガのことです」.
- **l. 63** `そこで両者は、互いを救う贈り物を交わした。`, **l. 70** `彼はドミニコと名づけられた。`, **l. 85** `彼は短い年月のうちに、偉大な学者となった。`, **l. 105** `その若木たちは、いっそう生き生きと育っている。` (Low). Bonaventure changes the level of speech. He begins and ends in 「です・ます」 (ll. 32–60, 75, 109–111), with plain sentences in between. Suggested: 「です・ます」 in ll. 63–105.

### Commentary (`12.md`)

- No issues found.

### Priority

1. l. 52 (medium): the name of another town.

### Status (2026-12-27)

Applied:
- As suggested: l. 52 and lines 46 and 51 (「カラローガ」), ll. 63, 70, 85 and 105, with ll. 95, 96 and 101.

Also changed:
- ll. 34, 41, 43 and 55 have the polite form too, so that the whole speech has it. The name table keeps 「カラオラ」 for `Calahorra` (see canto 6).

## Canto 13

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/014-canto-13.md`)

Targets:
- [13.txt](13.txt)
- [13.md](13.md)

### Translation (`13.txt`)

- **l. 37** `あなたは考えている`. See canto 10.

### Commentary (`13.md`)

- No issues found.

### Priority

- Nothing to do beyond the point named above.

### Status (2026-12-27)

L. 37 stays, since 「あなた」 is the word chosen (canto 10).

## Canto 14

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/015-canto-14.md`)

Targets:
- [14.txt](14.txt)
- [14.md](14.md)

### Translation (`14.txt`)

- No issues found.

### Commentary (`14.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 15

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/016-canto-15.md`)

Targets:
- [15.txt](15.txt)
- [15.md](15.md)

### Translation (`15.txt`)

- **l. 3** `邪な意志に欲望が溶け入るのとは反対に` (Medium). The simile is turned into a contrast. *come cupidità fa ne la iniqua*: right love melts into good will *just as* cupidity melts into the wicked will. The contrast is between the two loves, not in the manner. The other three languages have “as”. Suggested: 「邪な意志に欲望が溶け入るように、」.

### Commentary (`15.md`)

- **line 61** `情報の交換以上のもだからです` (Low). A character is missing. Typing slip. Suggested: 「情報の交換以上のものだからです」.

### Priority

1. l. 3 (medium): the simile is turned into a contrast.

### Status (2026-12-27)

Applied:
- As suggested: line 61.
- **l. 3**: as 「善意に満ちた意志が―― / 邪な意志には欲望が溶け入るように―― / あの甘美な竪琴を沈黙させ、」 (ll. 2–4), since 「…ように、あの甘美な竪琴を沈黙させ」 would tie the simile to the silence.

## Canto 16

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/017-canto-16.md`)

Targets:
- [16.txt](16.txt)
- [16.md](16.md)

### Translation (`16.txt`)

- **l. 23** `あなたの祖先`, **l. 24** `あなたの幼い時代` (Low). The marked “you” is dropped after three times. Dante's *voi* is the point of ll. 10–18 and of the commentary. The Japanese renders it with 「あなたさま」 in ll. 16–18, but *vostri* and *vostra* in ll. 23–24 have 「あなた」. Suggested: 「あなたさまの祖先」, 「あなたさまの幼い時代」.

### Commentary (`16.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 23 and 24.

## Canto 17

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/018-canto-17.md`)

Targets:
- [17.txt](17.txt)
- [17.md](17.md)

### Translation (`17.txt`)

- **l. 38** `外へは及ばないものですが`, **l. 39** `描かれています`, **l. 40** `帯びるわけではありません`, **l. 42** `同じです` (Low). Cacciaguida changes the level of speech for two terzine. The rest of his speeches in cantos 15–18, and l. 44 of this one, are plain, with 「お前」. Suggested: 「及ばないが」, 「描かれている」, 「帯びるわけではない」, 「同じだ」; and 「お前たちの物質世界」 in l. 38.

### Commentary (`17.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 38, 39, 40 and 42.

## Canto 18

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/019-canto-18.md`)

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
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/020-canto-19.md`)

Targets:
- [19.txt](19.txt)
- [19.md](19.md)

### Translation (`19.txt`)

- No issues found.

### Commentary (`19.md`)

- **line 115** `その歌の調べが理解できないダンテにとってそうであるように、永遠の裁きも死すべき人間には理解できない` (Low). The comparison is not completed. 「そうである」 has nothing to refer to. The English is “as its notes are to Dante, who does not understand them, so eternal judgment is to mortals”. Suggested: 「その歌の調べがダンテに理解できないのと同じように、永遠の裁きも死すべき人間には理解できない」.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: line 115.

## Canto 20

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/021-canto-20.md`)

Targets:
- [20.txt](20.txt)
- [20.md](20.md)

### Translation (`20.txt`)

- No issues found.

### Commentary (`20.md`)

- No issues found.

### Priority

- Nothing to do.

## Canto 21

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/022-canto-21.md`)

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
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/023-canto-22.md`)

Targets:
- [22.txt](22.txt)
- [22.md](22.md)

### Translation (`22.txt`)

- **l. 18** `そう見えるだけだ。` (Low). One plain sentence in a polite speech. Beatrice has 「です・ます」 in the rest of ll. 7–21. Suggested: 「そう見えるだけです。」

### Commentary (`22.md`)

- **line 1**, **canto 23, line 1**, **canto 24, line 1** `寓話と背景`, **canto 25, line 67** `寓話を提供します`, **canto 28, line 1** `寓話と背景`, **canto 29, line 54** `寓話的には`, **canto 29, line 92** `道徳的寓話を提供します`, **canto 30, line 1**, **canto 31, line 1**, **canto 32, line 1**, **canto 33, line 1** `寓話と背景`, **canto 33, line 7** `単なる寓話ではありません` (Low). “Fable” for “allegory”. The English is “allegory” in all these places. 「寓話」 is a fable, as in 「イソップ寓話」 (*Inferno* 23). Cantos 4, 6, 7, 9–13, 19 and 23 and the two other canticles have 「寓意」. Suggested: 「寓意と背景」 in the titles; 「寓意」, 「寓意的には」, 「道徳的な寓意」 in the text.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: l. 18, line 1 (「寓意」, in all the places named).

## Canto 23

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/024-canto-23.md`)

Targets:
- [23.txt](23.txt)
- [23.md](23.md)

### Translation (`23.txt`)

- No issues found.

### Commentary (`23.md`)

- **line 1** `寓話と背景`. See canto 22.

### Priority

- Nothing to do beyond the point named above.

### Status (2026-12-27)

Applied:
- As suggested: line 1 (canto 22).

## Canto 24

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/025-canto-24.md`)

Targets:
- [24.txt](24.txt)
- [24.md](24.md)

### Translation (`24.txt`)

- No issues found.

### Commentary (`24.md`)

- **line 1** `寓話と背景`. See canto 22.

### Priority

- Nothing to do beyond the point named above.

### Status (2026-12-27)

Applied:
- As suggested: line 1 (canto 22).

## Canto 25

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/026-canto-25.md`)

Targets:
- [25.txt](25.txt)
- [25.md](25.md)

### Translation (`25.txt`)

- **ll. 85–86** `お前にもう一度語りかけることを望む、お前が / この徳を喜ぶように` (Low). A relative clause has become a purpose. *vuol ch'io respiri a te che ti dilette / di lei*: “to you, who delight in her”. The other three languages have the relative. Suggested: 「その愛が、この徳を喜ぶお前に、もう一度 / 語りかけることを望む。そして、私はお前の言葉を聞きたい、」.

### Commentary (`25.md`)

- **line 33** `対極にある対応物` (Low). Two words that exclude each other. The English is “counterpart”. 「対極」 is the opposite pole. Suggested: 「ダンテの天上の旅に対応するものとします」.
- **line 169** `欠けているのは彼女の不在ではなく、知覚する彼自身の現在の力なのです` (Low). Says that her absence is lacking. The English is “The failure lies in his present capacity to perceive, not in her absence”. Suggested: 「見えない原因は、彼女の不在ではなく、知覚する彼自身の力が今は足りないことにあるのです」.
- **line 67** `寓話を提供します`. See canto 22.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 85–86, lines 33 and 169, line 67 (canto 22).

## Canto 26

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/027-canto-26.md`)

Targets:
- [26.txt](26.txt)
- [26.md](26.md)

### Translation (`26.txt`)

- **l. 17** `あらゆる書きもののアルファであり、オメガである`, **l. 43** `あなたもまた、それを私に明らかにする`, **l. 63** `正しい愛の岸辺に私を置いた。` (Low). Dante changes the level of speech to John. 「です・ます」 in ll. 14–15, 25–39 and 55–60, plain in ll. 17–18, 40–45 and 63–66. Suggested: 「です・ます」 in all of Dante's answers.

### Commentary (`26.md`)

- No issues found.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 17, 34, 40, 41, 43, 44, 63 and 65 (「です・ます」 in all of Dante's answers to John).

## Canto 27

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/028-canto-27.md`)

Targets:
- [27.txt](27.txt)
- [27.md](27.md)

### Translation (`27.txt`)

- **l. 108** `ここを起点として始まる。`, **l. 120** `今や、お前にも明らかになったはずである。`, **l. 139** `お前が不思議に思わないように` (Medium). Beatrice speaks in another tone and with another “you”. She speaks to Dante in 「です・ます」 with 「あなた」 in the other cantos (cantos 28 and 30 just after), but here, ll. 106–148, in 「だ・である」 with 「お前」 (l. 120, l. 139). Same kind: 7:25–148 and 29:10–145. In ll. 121–123 「お前」 is said to greed (*Oh cupidigia*), and can stay. Suggested: 「です・ます」 in ll. 106–148, and 「あなた」 in ll. 120 and 139.

### Commentary (`27.md`)

- No issues found.

### Priority

1. l. 108 (medium): Beatrice speaks in another tone and with another “you”.

### Status (2026-12-27)

Applied:
- **l. 108 and after**: 「です・ます」 in ll. 106–148, 「あなた」 in ll. 120 and 139, and 「しかし」 for 「だが」 in l. 142. Ll. 121–123, the cry to greed, keep 「お前」 and the plain form.

## Canto 28

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/029-canto-28.md`)

Targets:
- [28.txt](28.txt)
- [28.md](28.md)

### Translation (`28.txt`)

- **l. 40** `私の導き手は、`, **l. 61** `私の導き手は`, **l. 86** `私の導き手が` (Low). Another word for *la donna mia*. *donna mia* is 「わが淑女」 or 「私の貴婦人」 in the other cantos. 「導き手」 is *guida*. Suggested: 「私の淑女」, or the form chosen for the canticle (see the cross-canto points).

### Commentary (`28.md`)

- **line 1** `寓話と背景`. See canto 22.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: line 1 (canto 22).
- **ll. 40, 61 and 86**: as 「わが淑女」, the most frequent form in the canticle.

## Canto 29

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/030-canto-29.md`)

Targets:
- [29.txt](29.txt)
- [29.md](29.md)

### Translation (`29.txt`)

- **l. 10** `私は尋ねずに語ろう`, **l. 11** `お前が聞きたいことを`, **l. 46** `いまやお前は知った`, **l. 133** `もしお前が、啓示されたことを見るなら` (Medium). Beatrice speaks in another tone and with another “you”. The whole canto (ll. 10–145) is one speech in 「だ・である」 with 「お前」 and 「お前たち」 (ll. 11, 37, 42, 46, 48, 51, 53, 56, 58, 68, 70, 73, 85, 86, 128, 133), between cantos 28 and 30, where she has 「です・ます」 and 「あなた」. Same kind: 7:25–148 and 27:106–148. Suggested: 「です・ます」 with 「あなた」 and 「あなたがた」 in ll. 10–145.

### Commentary (`29.md`)

- **line 183** `真理を自らの保身に従属させるか` (Low). “Self-protection” for “their own importance”. The English is “their own importance”. The preachers of ll. 94–117 want to shine; they are not afraid. Suggested: 「真理を自らの権威づけに従属させるか」.
- **line 54** `寓話的には`, **line 92** `道徳的寓話を提供します`. See canto 22.

### Priority

1. l. 10 (medium): Beatrice speaks in another tone and with another “you”.

### Status (2026-12-27)

Applied:
- As suggested: line 183, lines 54 and 92 (canto 22).
- **l. 10 and after**: 「です・ます」 with 「あなた」 and 「あなたがた」 in ll. 10–145, and 「しかし」 for 「だが」 at the head of a sentence (ll. 40, 70, 84, 100, 108, 118 and 127).

## Canto 30

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/031-canto-30.md`)

Targets:
- [30.txt](30.txt)
- [30.md](30.md)

### Translation (`30.txt`)

- No issues found.

### Commentary (`30.md`)

- **line 171** `穴に逆さづりにされる` (Low). The popes are not hung up. In *Inferno* XIX they are thrust headfirst into holes in the rock, with only the feet outside. Suggested: 「穴に頭から突っ込まれる」.
- **line 1** `寓話と背景`. See canto 22.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: line 171, line 1 (canto 22).

## Canto 31

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/032-canto-31.md`)

Targets:
- [31.txt](31.txt)
- [31.md](31.md)

### Translation (`31.txt`)

- **l. 81** `その足跡を残してくださった。`, **l. 85** `導き出した、` (Low). The prayer to Beatrice changes the level of speech. 「認めます」 (l. 84) and 「保ってください」 (l. 88) in the same prayer. Suggested: 「残してくださいました。」, 「導き出してくださいました、」.

### Commentary (`31.md`)

- **line 51** `部分で全体を表す換喩` (Low). The wrong figure of speech. The part for the whole is synecdoche, 「提喩」. 「換喩」 is metonymy. Suggested: 「部分で全体を表す提喩」.
- **line 1** `寓話と背景`. See canto 22.

### Priority

- Low-priority points only.

### Status (2026-12-27)

Applied:
- As suggested: ll. 81 and 85, line 51, line 1 (canto 22).

## Canto 32

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/033-canto-32.md`)

Targets:
- [32.txt](32.txt)
- [32.md](32.md)

### Translation (`32.txt`)

- **l. 84** `そのような無垢は、下界に留め置かれた。`, **commentary, line 103** `「下界」とは辺獄（リンボ）を指し` (Medium). Limbo has the word for the earth. *tale innocenza là giù si ritenne*. 「下界」 is this translation's word for the living world (24:72, 27:65), so the verse says that the children stay on earth, and only the commentary corrects it. Suggested: 「そのような無垢は、かの下のリンボに留め置かれた。」; in the commentary 「かの下のリンボ（辺獄）とは」, with the rest of the sentence adjusted.

### Commentary (`32.md`)

- **line 1** `寓話と背景`. See canto 22.

### Priority

1. l. 84 (medium): Limbo has the word for the earth.

### Status (2026-12-27)

Applied:
- As suggested: line 1 (canto 22).
- **l. 84, line 103**: as 「そのような無垢は、あの下のリンボに留め置かれた。」 and 「「あの下のリンボ」（*là giù*）とは辺獄を指し」.

## Canto 33

References:
- Wicksteed / Oelsner, Temple Classics (`dante-la-el`: `texts/en-paradiso/034-canto-33.md`)

Targets:
- [33.txt](33.txt)
- [33.md](33.md)

### Translation (`33.txt`)

- No issues found.

### Commentary (`33.md`)

- **line 1** `寓話と背景`, **line 7** `単なる寓話ではありません`. See canto 22.

### Priority

- Nothing to do beyond the point named above.

### Status (2026-12-27)

Applied:
- As suggested: lines 1 and 7 (canto 22).

## Cross-canto points

Matters of consistency between cantos. `PLAN.md` leaves the check across cantos until all 100 are merged, so they are only listed here. All are low.

- **Latin and Hebrew in the translation**: see the English memo for the list. Japanese keeps only 18:91–93; it translates 25:98 too, which the other three keep in Latin, so that the echo of l. 73 is an exact repetition. *Ave* itself has two renderings: 「アヴェ」 in 3:121 and 「めでたし」 in 16:34 and 32:95. Resolved 2026-12-27: `3:121` unified to `「めでたし、` to match 16:34 and 32:95 (and *Purgatorio* 10:40); the other three languages aligned to translate `23:128` and `25:98`, keeping `18:91–93` in Latin across all four.
- **Level of speech and “you” for each speaker**: this is behind the points of cantos 5, 7, 9, 10, 12, 17, 22, 26, 27, 29 and 31, and one table would settle them all. As it stands: Beatrice 「です・ます」 with 「あなた」 (cantos 1–5, 8, 14, 17, 18, 21–25, 28, 30), against plain forms in cantos 7, 27 and 29, the last two with 「お前」; Justinian plain (6) against 「です・ます」 (5); Piccarda, Charles Martel and Peter Damian 「です・ます」 with 「あなた」 (3, 8, 21); Cunizza, Folco and Benedict plain with 「あなた」 (9, 22); Thomas plain with 「君」 (10) or 「あなた」 (11, 13); Bonaventure mixed (12); Cacciaguida plain with 「お前」 (15–18), with four polite lines (17); the eagle, Peter, James, John, Adam and Bernard plain with 「お前」 (19, 20, 24–27, 31, 32). Resolved 2026-12-27: three consistent speaker tiers established across the canticle — polite+`あなた` (Beatrice, Piccarda, Charles Martel, Bonaventure, Peter Damian, Dante to respected figures), plain+`あなた` (Cunizza, Folco, Thomas Aquinas, Benedict), plain+`お前` (Justinian, Cacciaguida, Eagle, Peter, James, John, Adam, Bernard); remaining inconsistencies fixed in 10:22, 25 (reader `君` -> `あなた`), 16:42–138 and 18:34 (Cacciaguida `あなたがた`/`なさい` -> `お前たち`/plain), and 25:46–47 (James `言いなさい`/`あなた` -> `言え`/`お前`).
- ***donna***: 「淑女」 in cantos 2, 4, 7, 8, 14, 15, 17, 21, 22, 24, 26 and 31, 「貴婦人」 in cantos 23, 25, 32 and 33, 「導き手」 in canto 28 (see there), all for Beatrice except 23:106 and 33:13 (Mary). The possessive is 「わが」 or 「私の」. In the *Purgatorio* 「貴婦人」 stands in cantos 1, 6 and 30 and 「淑女」 in cantos 32 and 33. Suggested: one word for *la donna mia*; 「淑女」 changes the fewest lines. Resolved 2026-12-27: unified *donna* for Beatrice to `淑女` (`私の淑女` for *la donna mia*) across *Purgatorio* and *Paradiso* (plus *Purgatorio* 1 commentary); Mary (23:106, 33:13) and generic ladies (*Inferno* 5:71, *Purgatorio* 6:78) kept as `貴婦人`.
- **Limbo**: 「辺獄（リンボ）」 or both words side by side in cantos 19, 26, 31 and 32, 「辺獄」 alone in canto 20. Resolved 2026-12-27: unified to `辺獄` (commentary and 32:84 translation), keeping `辺獄（リンボ）` only at canto 19 as the canticle's first mention.
- **Pride**: 「傲慢」 in cantos 1, 9, 15 and 29, 「高慢」 in cantos 6, 16 and 19. Suggested: 「傲慢」, as in the *Inferno*. Resolved 2026-12-27: unified to `傲慢` across all cantos (commentary and translation).
- **Psalms**: 「詩編」 in cantos 22, 25, 30 and 32, 「詩篇」 in 24:136 and in the commentary of canto 20 (line 35). Resolved 2026-12-27: unified to `詩編` in 20 (line 35) and 24:136.
- **Commentators**: 「注釈者」, except 「注釈家」 in canto 5 (line 128). Resolved 2026-12-27: changed to `注釈者` in canto 5 (line 128).
