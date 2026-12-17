# Sátni FST North Sámi voices

Optional North Sámi audio for [Sátni FST](https://github.com/sombyduodji/satni-fst): the voices Biret, Máhtte and Sunná.
The app downloads only what the user asks for (a voice pack or a word pack) and keeps it on the device.
Finnish, Norwegian and English word audio is in [satni-audio](https://github.com/sombyduodji/satni-audio).

- `s/mahtte/`, `s/sunna/`: North Sámi words and phrases of the app's word lists, named
  `<first 10 hex digits of the MD5 of the North Sámi text>.ogg`; `s/packs.json` gives the number of clips and bytes
  and, in `"v"`, the version (first 6 hex digits of the MD5) of each clip
- `s/words/biret/`, `s/words/mahtte/`, `s/words/sunna/`: extra North Sámi word pack, the most frequent dictionary
  headwords that have no clip in the app or in `s/mahtte`, `s/sunna`, offered as Top 5,000 / 10,000 / 20,000 / 30,000
  packs (`"t"`: clips and bytes up to each rank); `s/words.json` is its index,
  `{"<voice>": {"n": <clips>, "bytes": <bytes>, "t": {"<rank limit>": [<clips>, <bytes>]}, "upto": <rank>, "w": {"<word>": ["<file>", <seconds>, <rank>, <version>]}}}`
  (`<file>`: first 10 hex digits of the MD5 of the word, `<rank>`: frequency rank from North Sámi corpus counts,
  `<version>`: first 6 hex digits of the MD5 of the clip file; `"upto"`: every word up to this rank has been processed,
  so a pack is complete when `upto` reaches its limit). Each clip was checked with a North Sámi wav2vec2 speech
  recogniser (Aalto University, Apache 2.0); clips with no speech recognised were left out

## Voices

Biret, Máhtte and Sunná are Divvun's and Giellatekno's speech synthesis voices (UiT The Arctic University of Norway),
generated with their public API, which they allow to be used and bundled freely. The headwords come from the GiellaLT
dictionaries (CC BY 4.0).

## Licence

The clips are output of Divvun's and Giellatekno's speech synthesis, shared with their permission; credit: Divvun and
Giellatekno, UiT The Arctic University of Norway. The index files are licensed under [CC BY 4.0](LICENSE).
