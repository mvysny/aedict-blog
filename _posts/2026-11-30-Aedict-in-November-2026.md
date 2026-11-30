---
layout: post
title: Aedict in November 2026
---

November was a busy month for Aedict: four Android releases, a rewritten Aedict Online on a new
server, and a sync engine upgraded end to end. Here's all of it in one place.

# Aedict for Android

Aedict 3.53.0 came out on October 30, 3.54.0 on November 8, 3.55.0 on November 20 and 3.55.1 on
November 26. [Aedict on Google Play](https://play.google.com/store/apps/details?id=sk.baka.aedict3).

- **A fresh look**: Material 3 themes with colors derived from Aedict's blue, one consistent set of
  icons tinted to match the theme, and edge-to-edge screens on every Android version. The theme
  setting now simply reads Light or Dark.
- **A new kanji pad**, with our own handwriting recognizer, written from scratch. It copes much
  better with sloppy strokes, strokes drawn backwards and strokes drawn in the wrong order, and it's
  over ten times faster: in our tests it puts the right kanji first 99.8% of the time, even when the
  jōyō kanji is drawn sloppily. The kanji pad is now the same for everyone; the old free
  recognizer, which didn't know 184 jōyō kanji
  ([#995](https://github.com/mvysny/aedict/issues/995)), is gone. "±2 strokes" stays an Ultimate
  feature.
- **Kanji parts rebuilt** from KanjiVG and RADKFILE, and the parts that aren't kanji in Kanjidic got
  entries of their own ([#591](https://github.com/mvysny/aedict/issues/591)). Kanji frequency, JLPT
  levels and school grades now come straight from Kanjidic 2. Update Kanjidic in the Dictionary
  Manager to get all of this.
- **Rare kanji** such as 𠮟 are now searchable.
- **Romaji with a doubled vowel** also finds readings written with ー.
- **Notepad: Move Up / Move Down** within a category
  ([#726](https://github.com/mvysny/aedict/issues/726)).
- **The camera button in Kanji Search opens Google Lens**, in place of the retired Aedict OCR.
- **External dictionaries**: Jisho.org and Weblio replace Goo and Yahoo, which are gone.
- **AnkiDroid export** works again: no more crash or "null" in the exported fields, and Aedict asks
  for AnkiDroid's permission properly.
- **Dictionary downloads** no longer get cut short on Android 15, and the Dictionary Manager updates
  itself when a download finishes.
- **CSV export**: "Send to apps" works for large exports again, and "Save to disk" uses the system
  file picker, so it works on Android 13 and newer.
- **Fixed crashes**: searching without the JMDict dictionary, Nuke User Data, cancelling the custom
  font picker, and sharing text with nothing searchable in it to Aedict.
- **Smaller fixes**: the back gesture leaves Kanji Drawing's practice mode again, and kanji with no
  JLPT level show "-" instead of "null".
- **The stroke order error "Failed to load kanji"** after a dictionary update is fixed in 3.55.1;
  [the details](../Stroke-Order-Error/).

# Aedict Ultimate

Aedict Ultimate now comes three ways: €1.99 a month, with a free week to try it; €19.99 a year; or
€79.99 once, for life, with no subscription at all. Google Play shows the price in your currency.
If you already subscribe, you keep the price you have: thank you for supporting Aedict all these
years. You'll find all three in Settings → Aedict Ultimate.

# Aedict Online

[Aedict Online](https://aedict-online.eu) has been rewritten from scratch on current technology,
and the new one has replaced the old since November 9. Your account came along, with your
synchronized data and the commercial dictionaries you've activated. Everything the old Aedict
Online did is there: search, kanji search and the kanji pad (with the new recognizer), the kana
table, drawing practice, quizzes and SRS, the notepad, tags and CSV export. What's new:

- **Links to entries**: a word, a name or a kanji now has an address of its own to bookmark or
  share, such as
  [aedict-online.eu/word/1358280/食べる](https://aedict-online.eu/word/1358280/食べる).
- **Edit the notepad** as in the app: delete, move to another category, Move Up / Move Down, sort
  by reading.
- **Install it as an app** on your phone or computer, with Aedict's icon.
- Kanji show their newspaper frequency.
- Reading aloud picks a Japanese voice, and tells you when your device has none.
- Deleting your account deletes all of your data.
- A mistyped address shows "No such page" with a search box.

On November 29, Aedict Online moved to a new server; [more about the move](../Aedict-Online-New-Server/).
The aedict.eu and aedict-online.eu domains moved to a new registrar too, and aedict-online.eu can
now be reached over IPv6. Aedict Online also got this month's security updates for Java and Vaadin.

# Synchronization

- **The sync engine is upgraded** everywhere: in the app, in Aedict Online and on the sync server.
  Your notepad, SRS and tags are stored more robustly: the storage recovers better from an
  interrupted write and reclaims wasted space.
- **If sync gets stuck** on a record your Aedict is too old to understand, for example one written by
  a newer Aedict on your other device, Aedict now asks you to update it from Google Play.

# Support

Questions and bug reports now go to the [Aedict bug tracker](https://github.com/mvysny/aedict/issues),
or to `support@aedict.eu`. The aedict-users Google Group is read-only; its old threads stay
readable.

# Retired

- **The companion apps** Kanjipad Ext, KanjiDraw Practice and Aedict OCR. Aedict has its kanji pad
  built in, the animated stroke orders are an Ultimate feature of Aedict itself, and the camera
  button opens Google Lens.
- **The outdated Aedict 3.47 on the Amazon Appstore**: get Aedict from Google Play.

# Coming in the next release

Already done, and coming in Aedict 3.56:

- **The Heisig Edition setting applies everywhere**: the lessons, the frame a kanji shows, the
  search by frame number and the sorting all follow your edition of *Remembering the Kanji*, the
  3rd–5th or the 6th ([#568](https://github.com/mvysny/aedict/issues/568)).
- **Stroke orders for 172 kanji parts** that KanjiVG draws only inside other kanji, and for kanji
  such as 𠮟. Aedict will ask you to download the new stroke order file once.
- **Every kanji's info shows its radical's number**: 中 reads "丨 (2)".
- **A fix for the freezes** some of you saw in 3.55.0 while offline
  ([#1002](https://github.com/mvysny/aedict/issues/1002)).
- **Apps that call Aedict's search** get an answer instead of crashing Aedict.

Thanks to everyone who reported bugs and voted on
[which Aedict Online features you use](https://github.com/mvysny/aedict/issues/1001)! If you hit
anything, please let me know at the [Aedict bug tracker](https://github.com/mvysny/aedict/issues).
