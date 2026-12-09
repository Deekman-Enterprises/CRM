# Deekman CRM — versie voor klanten (white-label)

Elk bedrijf dat inlogt ziet **zijn eigen logo, naam, kleuren en lettertype**, en alleen **zijn eigen gegevens**.
Deekman beheert alle bedrijven via het tabblad **Beheer**.

- Adres: **https://crm.deekmanenterprises.com/** (één adres voor iedereen)
- Hosting: GitHub Pages (repo `Deekman-Enterprises/crm`)
- Database + inloggen: een **nieuw, apart Supabase-project** `crm`
- AI (Puls AI) en mail via de Edge Function **`Crm`**

## Bestanden

| Bestand | Waar |
|---|---|
| `index.html`, `CNAME`, `README.md` | GitHub-repo (hoofdmap) |
| `config.js` | **Direct op GitHub aanmaken** (zie stap 7) |
| `supabase/schema.sql` | Supabase → SQL Editor |
| `supabase/functions/crm/index.ts` | Supabase → Edge Functions → `Crm` |

## Installeren (ongeveer 30 minuten)

**1. Supabase-project.** Maak in je organisatie Deekman-Enterprises een nieuw project `crm` aan, regio Europa.
Gebruik bewust een apart project: de inlogmail is per project, en die moet "CRM" zeggen en niet "Leerpuls".
Kijk even in Supabase wat een extra project kost op je abonnement.

**2. Database.** Ga naar SQL Editor → New query, plak `supabase/schema.sql` en klik op Run.
Dit maakt alle tabellen en de beveiliging aan, plus het bedrijf **Deekman Enterprise**, met `info@deekmanenterprises.com` als eigenaar en als Deekman-beheerder.

**3. Inlogmail met code.** Ga naar Authentication → Emails → Templates → **Magic Link**.
- Onderwerp: `Je inlogcode voor het CRM`
- Inhoud:
```html
<h2>Je inlogcode</h2>
<p>Gebruik deze code om in te loggen bij het CRM:</p>
<p style="font-size:28px;font-weight:bold;letter-spacing:4px">{{ .Token }}</p>
<p>De code is 1 uur geldig. Heb je niet geprobeerd in te loggen? Dan kun je deze mail negeren.</p>
```

**4. Mail via Resend.** Ga naar Authentication → Emails → **SMTP Settings** en zet Custom SMTP aan:
host `smtp.resend.com`, poort `465`, gebruiker `resend`, wachtwoord = je Resend API-key,
afzender `noreply@deekmanenterprises.com`, naam `CRM`. Zonder deze stap stuurt Supabase maar een paar mails per uur.

**5. Adres.** Ga naar Authentication → URL Configuration en zet de Site URL op `https://crm.deekmanenterprises.com/`.

**6. Edge Function.** Ga naar Edge Functions → Deploy a new function → Via editor. Noem hem **`Crm`**,
plak `supabase/functions/crm/index.ts`, zet **Verify JWT uit** (de functie controleert de inlog zelf) en klik op Deploy.
Zet daarna bij Edge Functions → **Secrets**:
- `ANTHROPIC_API_KEY`: maak in de Anthropic Console een nieuwe key "CRM" (bereik: werkruimte)
- `RESEND_API_KEY`: je Resend-key (mag dezelfde zijn als voor de andere apps)
- optioneel: `AI_MODEL` (standaard `claude-sonnet-5-5`), `AI_MODEL_SNEL` (standaard `claude-haiku-5-5`), `MAIL_FROM_ADRES` (standaard `noreply@deekmanenterprises.com`), `APP_URL`

**7. GitHub.** Maak de repo `Deekman-Enterprises/crm` aan en upload `index.html`, `CNAME` en `README.md`.
Maak `config.js` aan met **Add file → Create new file** en vul de Project URL en de publishable key in
(Supabase → Project Settings → API Keys). Zet Pages aan via Settings → Pages: branch `main`, map `/ (root)`.

**8. DNS (Squarespace).** Maak een CNAME-record `crm` → `deekman-enterprises.github.io`.
Vul daarna in GitHub Pages bij Custom domain `crm.deekmanenterprises.com` in en zet Enforce HTTPS aan zodra dat kan.

**9. Testen.**
1. Log in met `info@deekmanenterprises.com`. Je komt in het CRM van Deekman Enterprise, in de Deekman-huisstijl.
2. Ga naar **Beheer → Nieuw bedrijf**. Maak een testbedrijf aan met je Gmail-adres als eigenaar.
3. Log in een privévenster in met dat Gmail-adres. Je ziet nu het testbedrijf, en daar alleen de gegevens van dat bedrijf.
4. Ga naar **Instellingen** en upload een logo, kies kleuren en een lettertype. Na opslaan ziet het hele team de nieuwe huisstijl.

## Hoe het werkt

- **Huisstijl per bedrijf:** logo (bucket `logos`), naam, hoofdkleur (menu, koppen, kopbalken), accentkleur (knoppen en de hartslaglijn) en lettertype (14 keuzes).
  De app berekent zelf leesbare tekstkleuren, ook bij een lichte hoofdkleur.
  - "Licht vlak achter het logo" is bedoeld voor een logo met donkere letters: het menu toont dan een wit vlak achter het logo.
  - Zonder dat vinkje staat het logo op de offerte op een blok in de hoofdkleur, zodat een licht logo ook op wit papier leesbaar blijft.
- **Ook in de huisstijl van het bedrijf:**
  - offertes (scherm en PDF): logo, naam, adres, contactgegevens, en KvK, btw en IBAN in de voettekst
  - mails: afzendernaam, en antwoorden gaan naar het eigen mailadres van het bedrijf
  - het browsertabblad (naam en icoon)
  - het inlogscherm: dat onthoudt op dit apparaat bij welk bedrijf je hoort ("Welkom terug bij …")
- **Diensten en producten** stelt elk bedrijf zelf in. Puls AI gebruikt de omschrijving "Wat doet je bedrijf?".
- **Rollen:**
  - eigenaar: alles, ook eigenaren aanwijzen
  - beheerder: huisstijl, gegevens, team en automatiseringen
  - medewerker: alleen de eigen relaties
  - Deekman-beheerder (tabel `platform_admins`): alle bedrijven, via Beheer en de keuzelijst bovenin het menu
- **Beveiliging:** Row Level Security op database-niveau. Een bedrijf kan nooit gegevens van een ander bedrijf lezen of wijzigen.
  - Een gepauzeerd bedrijf kan niet meer inloggen. De gegevens blijven bewaard.
  - Alleen Deekman kan een bedrijf pauzeren of de limieten aanpassen.
  - Binnen een bedrijf zit het "medewerker ziet alleen eigen relaties" in de app, niet in de database.
- **Limieten per bedrijf per dag:** 150 AI-acties en 100 mails (aan te passen in Beheer of in de tabel `bedrijven`).
  Deekman-beheerders hebben geen limiet.
- **Gegevens:** alles staat in de tabel `crm_docs` (per bedrijf, met per soort een `col`: relaties, taken, offertes, activiteiten, instellingen).
  De app werkt live bij via Supabase Realtime.

## Bijwerken
Meestal hoef je alleen een nieuwe `index.html` te uploaden. Overschrijf `config.js` nooit.


