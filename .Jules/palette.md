## 2025-05-15 - Localizzazione e Accessibilità della Griglia Turni
**Learning:** In un'app gestionale localizzata (italiano), i termini tecnici come "Undo/Redo" risultano meno intuitivi di "Annulla/Ripristina". Inoltre, le descrizioni per gli screen reader devono essere colloquiali (es. "Lunedì 1 Gennaio") anziché tecniche (ISO 8601) per una migliore UX accessibile.
**Action:** Usare sempre `toLocaleDateString` per le date negli `aria-label` e localizzare i comandi comuni aggiungendo hint per le scorciatoie da tastiera.
