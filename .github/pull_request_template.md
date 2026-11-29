## Was und warum

Kurz: was sich ändert und welches Problem es löst. Annahmen nennen.

Closes #

## Geprüft

Was lief wo (lokal, CI, Hand). Ein Repo-Check ist kein Build, ein Build kein Test mit Menschen.

- [ ] `bash .factory/standards/pruefen.sh .` (Befunde unten, falls welche)
- [ ] Tests:
- [ ] Bei einem Fix: Test, der auf dem alten Stand scheitert (Meldung zitieren)

## Verträge und Grenzen

- [ ] Kein Format, keine API und kein Schema geändert
- [ ] Geändert, Schema/OpenAPI im selben PR angepasst, Leser geprüft
- [ ] Neue Sperre oder Regel: Grund und Ablaufdatum genannt

## Rückweg

`git revert` genügt | Sonst: wie.
