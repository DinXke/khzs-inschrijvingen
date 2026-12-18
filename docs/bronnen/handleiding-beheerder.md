# Handleiding beheerder

De **beheerder** zorgt voor het technische beheer: backups, instellingen, updates en rollen. Hij of zij heeft alle rechten van het sportsecretariaat en het bestuur.

De app **KHZS Leden** is een plugin op de website van de club en staat op **https://www.khzs.be/leden/**. Naast de inschrijvingen voor wedstrijden heeft ze de modules *Trainers* en *Communicatie* en zet ze de wedstrijden op de kalender van de website.

## 1. Account

- Elke WordPress-beheerder van de website is ook beheerder in de app. Andere accounts zijn gewone WordPress-gebruikers met een rol in de app.
- Je wachtwoord wijzig je zoals bij elk WordPress-account (in wp-admin bij je profiel, of met *Wachtwoord vergeten* op de aanmeldpagina).
- Iemand anders beheerder maken: **Gebruikers** → **+ rol** → *Beheerder*. Enkel een beheerder kan dat.

## 2. Rollen

Een account kan meerdere rollen hebben; de rechten tellen samen. Leden vragen rollen aan in het stappenplan of via *Mijn rollen*; het bestuur, het sportsecretariaat en de beheerder keuren goed (zie *Handleiding bestuur*).

| Rol | Kan |
|---|---|
| Zwemmer, ouder | Eigen zwemmers beheren, zwemmers delen met een tweede account (koppelcode), ploeg kiezen, deelname kiezen, inschrijven tot de deadline, berichten. Ziet geen bedragen |
| Trainer competitie | Inschrijvingen nakijken en aanpassen, deelname weigeren, uitslagen importeren, info per wedstrijd, alle ploegen, trainingen, aanwezigheid, berichten |
| Trainer zwemschool | Ploegen van de zwemschool, trainingen, aanwezigheid, berichten; geen wedstrijden |
| Bestuurder | Gebruikers en rollen, ploegen, trainers opvolgen, trainingen beheren, kanalen en aankondigingen |
| Sportsecretaris | Alles van de trainer competitie + wedstrijden opladen, instellingen, export, gebruikers en rollen, ploegen, trainingen beheren |
| Beheerder | Alles + backups, instellingen in wp-admin, beheerders aanstellen, penningmeester aanduiden |

**Penningmeester** is geen rol maar een vlag die de beheerder zet bij *Gebruikers* of op het WordPress-profiel. De penningmeester ziet **Verloning**.

## 3. Backup

Menu **Backup**:

- **Nu backup maken**: een zip met alle gegevens van de app (rollen, ploegen, zwemmers, tijden, wedstrijden, inschrijvingen, meldingen, trainingen en berichten) en de opgeladen bestanden.
- Elke nacht om 02:30 volgt automatisch een backup (30 dagen bewaard).
- **Downloaden**: klik op de bestandsnaam. Bewaar regelmatig een kopie buiten de website.
- **Terugzetten**: kies een bewaarde backup of upload een zip, en typ `HERSTEL`. Alle huidige gegevens worden vervangen. Daarvoor maakt de app eerst nog een veiligheidsbackup.

> De backup bevat de gegevens van de app, niet de WordPress-accounts zelf. Neem daarom ook een backup van de hele website (bij de hosting of met een backupplugin).

![pc backup](../screenshots/beheerder-backup.png)

## 4. Instellingen

In wp-admin, onder **Instellingen → KHZS Leden**:

- welke **modules** aanstaan (Inschrijvingen, Trainers, Communicatie);
- clubnaam en clubcode, het adres van de app en eventueel een **eigen domein** (bv. `leden.khzs.be`);
- of leden zelf mogen registreren, en de installatiemelding van de app;
- de link naar de **webshop** (leeg = geen knop);
- de gegevens voor de **privacyverklaring** en de versie ervan;
- de stand van de **websitekalender** met de knop *Nu alles synchroniseren*;
- wanneer de geplande taken (backup, herinneringen, opkuis) de volgende keer lopen.

Na een wijziging aan het adres van de app sla je de **permalinks** opnieuw op (*Instellingen → Permalinks → Wijzigingen opslaan*). Gebruikt de website een cacheplugin (zoals WP Super Cache), sluit `/leden/` dan uit van de cache.

## 5. Updates

De plugin haalt nieuwe versies zelf op van GitHub. WordPress toont ze zoals bij elke andere plugin, onder **Dashboard → Updates** en in de pluginlijst.

1. Ga naar **Plugins** en zoek *KHZS Leden*.
2. Klik op **Automatische updates inschakelen**. Dan installeert WordPress elke nieuwe versie vanzelf.
3. Wil je meteen kijken of er een nieuwe versie is? Klik op **Op updates controleren**.

## 6. Privacy (AVG)

- De **privacyverklaring** is een sjabloon: vul de gegevens van de club in (juridische naam, adres, ondernemingsnummer, contactadres) en laat de tekst juridisch nakijken.
- Verander je de inhoud, zet dan een **nieuwe versie**. Alle leden krijgen dan een melding om ze opnieuw te lezen en te bevestigen.
- Leden downloaden hun gegevens en verwijderen hun account zelf onder **Mijn gegevens**. Trainers met uren of vergoedingen worden *afgesloten* in plaats van verwijderd, voor de bewaarplicht van de boekhouding.
- De dagelijkse **opkuis** wist oude meldingen en aanvragen (365 dagen), pushabonnementen van accounts die een jaar niet aanmeldden, verlopen koppelcodes, berichten ouder dan 2 jaar (behalve vastgepinde) en, na de bewaarplicht van de boekhouding, afgesloten trainersaccounts.
- De app zet enkel strikt noodzakelijke cookies: geen cookiebanner nodig voor de app zelf. Voor de rest van de website kan dat anders zijn.
