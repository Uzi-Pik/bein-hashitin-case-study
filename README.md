# בין השיטין | Bein HaShitin

An offline Hebrew workspace for reading texts side by side and taking notes. This repo describes the project. A runnable preview is available under [Releases](https://github.com/Uzi-Pik/bein-hashitin-case-study/releases). The preview includes original sample text, not the full library or any personal notes.

## Keeping notes with the right text

A commentary and a primary text can share a chapter number without lining up passage by passage. The app distinguishes links to an exact passage, links to the same location and links that open the whole work. Work and location IDs stay the same when display names change, so saved notes can still point to the right place.

## Switching sources

One test reproduced a bug: after switching to a different work at the same location, notes from the first work still showed. The fix was checked with sample notes in both single-source and comparison views. A separate check confirmed that the full export still includes the notes hidden by the active-source view.

Projects can be saved and reopened with their note locations intact. Local Word and plain-text exports are meant for reading or editing outside the app.

<div dir="rtl" lang="he">
בין השיטין היא סביבת קריאה וכתיבה בעברית שפועלת ללא חיבור לרשת. אפשר להשוות מקורות ולשמור הערות לצד הטקסט שאליו הן שייכות. ב־[Releases](https://github.com/Uzi-Pik/bein-hashitin-case-study/releases) יש גרסה להורדה עם טקסטים מקוריים להדגמה בלבד, בלי הספרייה המלאה ובלי הערות אישיות.
</div>
