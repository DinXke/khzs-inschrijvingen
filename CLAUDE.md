# KHZS Leden: instructies voor Claude

Deze repo (`DinXke/khzs-leden`, vroeger `khzs-inschrijvingen`) bevat de ledenapp van de Hasseltse Zwemvereniging Spartacus: de **WordPress-plugin KHZS Leden** (`wordpress/khzs-leden/`). Modules: *Inschrijvingen* (wedstrijden, rollen, ploegen, stappenplan na registratie, AVG), *Trainers* (planning, aanwezigheid, uren, verloning, aanwezigheid van zwemmers) en *Communicatie* (kanalen, threads, aankondigingen), plus de websitekalender (The Events Calendar).

- **Lees eerst `wordpress/OVERDRACHT.md`**: daar staan de beslissingen, de stand van zaken en de volgende stappen. Lees daarna `wordpress/README.md`.
- Testsite: `wordpress/tests/testsite.sh`. Tests: `KHZS_URL=http://localhost:8080 python3 wordpress/tests/test_e2e.py` (152). Zip: `wordpress/bouw.sh`.
- Release: versie verhogen in `khzs-leden.php` (`Version:` én `VERSIE`), mergen, tag `plugin-vX.Y.Z` pushen; `.github/workflows/plugin-release.yml` maakt de release en de sites updaten zichzelf. Werk op een branch en merge naar `main` alleen na akkoord.
- Demo: https://khzs.be/leden-demo/ (`wordpress/demo/`), volgt `main` automatisch. Accounts `demo`, `ouder`, `zwemmer`, `trainer`, `bestuur` (wachtwoord = gebruikersnaam).
- Documentatie (`docs/`): bronteksten in `docs/bronnen/*.md`, schermen via `docs/demo_screenshots.py`, PDF's via `docs/build.py`. Werk ze bij als een functie verandert.
- De vroegere Django-app (`inschrijvingen.khzs.be`) is uit de repo gehaald; ze staat nog in de git-geschiedenis (tag `django-laatste`).

Conventies:
- Alles in het Nederlands (Vlaams): code, namen, commentaar en teksten in de app.
- De plugin gebruikt geen externe PHP-bibliotheken. Houd dat zo: veel WordPress-hosting heeft geen Composer.
