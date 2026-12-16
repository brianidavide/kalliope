# The rights holder is a person, not a company (16 December 2026)

The owner of Kalliope has said that the rights belong to him, Davide Briani, a person. Three Italian texts that named the company
SANSEVIERIA OÜ as the one behind Kalliope now name him. The licence itself does not change: it is still «SANSEVIERIA 1.1», and
SANSEVIERIA OÜ is still the company that signs commercial permissions (that sentence, `st.licenze.testo`, is unchanged; do not touch
it). The owner has approved this work and wants it done by you, whole, now. Do not stop to ask; finish every language of `LANGS`.

In `website/lingue/LANG.po` three entries are marked `#, fuzzy`, with the old translation in `msgstr` and the old Italian in `#|`:

1. `piede.testo`, the footer of every page: «… Prodotto da SANSEVIERIA OÜ.» became «… Prodotto da Davide Briani.»
2. `st.d.chi.a`, the answer to «Chi c'è dietro?» on the page «Stato e limiti»: «SANSEVIERIA OÜ; gli autori sono nel file NOTICE del
   codice.» became «Davide Briani, che ne ha i diritti; gli altri autori sono nel file NOTICE del codice.» The rest is unchanged.
3. `programma.modali.sansevieria-ou-licenza-sansevieria`, a line in the program's «Informazioni»: «© SANSEVIERIA OÜ. Licenza
   SANSEVIERIA 1.1.» became «© Davide Briani. Licenza SANSEVIERIA 1.1.» (The key keeps its old name on purpose.)

Rules:
- Change only what the Italian changed. Keep the rest of your existing translation word for word.
- A person now stands where a company stood. Where your language marks it (a word like «company» before the name, verb or participle
  agreement, case endings, the word order of «by X»), make the sentence right for a man named Davide Briani.
- Write the name «Davide Briani» in Latin letters in every language, as it is, never transliterated, never declined in a way that
  changes its letters; in Arabic and Urdu keep it as a Latin-letter run inside the sentence, as the existing translation does with
  «SANSEVIERIA». «SANSEVIERIA 1.1» and «NOTICE» stay as they are.
- Keep `{{kalliope.version}}`, `{{kalliope.date}}` and any tag exactly.
- «che ne ha i diritti» means «who holds its rights» (copyright), in plain words for everyone, not legal jargon.
- Do not describe Kalliope by illnesses, and keep the existing tone.

Then remove the `fuzzy` flag and the `#|` lines of those three entries only. Touch nothing else in the `.po`. No git. Then run
`python3 -I tools/translations.py check LANG --complete` for each language and fix what it reports. End with one line per language:
the code and the new `piede.testo` ending (the words after «1.1»).
