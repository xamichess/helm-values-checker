# helm-values-checker — Roadmap & εκκρεμότητες

Helm plugin (Go) που ελέγχει values files απέναντι στα defaults και το προαιρετικό JSON schema ενός chart (typos, types, missing/deprecated keys). Λεπτομέρειες χρήσης: `README.md`.

Ζωντανό αρχείο: ό,τι συζητάμε (ιδέες, αποφάσεις, εκκρεμότητες) καταγράφεται εδώ και ενημερώνεται σε κάθε συνεδρία.
Ημερομηνιακές υπενθυμίσεις: Google Calendar μέσω `remind` (skill `reminders`).

## Φάσεις

| Φάση | Τι | Κατάσταση |
|---|---|---|
| 0.1–0.3 | Αρχική έκδοση, security hardening, release script, refactor chart resolver | ✅ (2026-02-20) |
| 0.4 | Helm 4 plugin.yaml (apiVersion v1) | ✅ (2026-02-20) |
| 0.5.x | Διόρθωση false positives (subchart overrides, sequence keys), nested unknown keys → warnings, fix plugin update | ✅ (2026-03-31) |
| Επόμενη | Δεν έχει οριστεί | ⏳ |

## Αποφάσεις (να μην ξαναρωτηθούν)

- Release με τοπικό script (όχι CI auto-bump του version).
- Nested unknown keys είναι warnings, όχι errors· `--strict` τα μετατρέπει σε errors.
- Το plugin update κατεβάζει binary εκτός αν είναι local dev build.
- Το security review document δεν μένει στο repo.
- Εγκατάσταση ως Helm plugin με `--verify=false` (τεκμήριο: README).

## Εκκρεμότητες χρήστη

—

## Εκκρεμότητες Claude

—
- [x] (εκτίμηση) Έλεγχος ότι υπάρχουν tests για τις πρόσφατες διορθώσεις false-positive (subchart/sequence keys). (2026-10-24, commit 451548b: `typematch_test.go`, `unknown_test.go`)

## Ιδέες / μελλοντικά

—

## Ιστορικό

- 2026-02-20: Initial release, security hardening, v0.3.x–0.4.0 (Helm 4 format)
- 2026-03-31: v0.5.0 (false positives, nested keys → warnings), v0.5.1 (plugin update fix)
- 2026-10-24: ROADMAP δημιουργήθηκε από ανασκόπηση repo/memory
- 2026-10-24: tidy — ticked έλεγχο tests false-positive (υπάρχουν από 451548b)· δεν βρέθηκε νέα deferred δουλειά σε docs/README/source
- 2026-10-24: αφαιρέθηκε το placeholder todo «δεν βρέθηκαν TODO/FIXME» (δεν ήταν εργασία)
