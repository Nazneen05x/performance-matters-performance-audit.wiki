
> Bekijk hier de audit mobile resultaten: https://pagespeed.web.dev/analysis/https-www-hva-nl/nkqyg61yph?form_factor=mobile

# CODE/DESIGN REVIEW 21 APRIL - Feedback/onderzoek 🚀:

## **Wat is LCP?**

LCP staat voor Largest Contentful Paint. Hiermee wordt aangegeven hoe lang het duurt voordat het grootste element op een pagina aan de bezoeker wordt getoond. Het kan hierbij gaan om een tekstblok, maar ook om een afbeelding of video.

LCP heeft voornamelijk betrekking op het gedeelte van de website boven de zogeheten vouw. Met de vouw bedoelen we het deel dat zichtbaar is zonder te scrollen. Het draait dus om het gedeelte dat direct in beeld komt wanneer je een site bezoekt.

Wanneer je naar op een computer, tablet of smartphone beneden scrolt moet er meestal nieuwe inhoud worden geladen. Dit heeft echter geen effect op de LCP. Het draait namelijk alleen om de tijd die het kost voordat de hoofdinhoud van een pagina geladen is.

> Bron: https://insideweb.nl/alles-wat-jij-moet-weten-over-largest-contentful-paint-lcp/

# METRICS 🔥

## Verbeteringen 📊:

## FCP - LCP:

**Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen:**

Fonts (lettertypes) zijn zware bestanden, het heeft meer tijd nodig om te laden. Sommige browsers verbergen de tekst, wanneer de browser bezig is met het laden van de lettertypes. Daarom moet je de `CSS-functie: font-display` gebruiken om zo te zorgen dat de tekst blijft.

## CLS:

**Afbeeldingselementen hebben geen expliciete width en height:**

Gebruik width en heigt om verschuivingen en vertraging te verminderen.

## Overige:

**Lever afbeeldingen in moderne indelingen:**

Gebruik webP en avif afbeeldingsformaten, deze afbeeldingen hebben lage resolutie (GB). Deze afbeeldingsformaten laden sneller en minder dataverbuik.

## Belangrijk maar weet niet wat het betekent.

<img width="700" alt="Scherm­afbeelding 2023-04-21 om 08 25 27" src="https://user-images.githubusercontent.com/112861261/233557923-45a854c0-3b54-4a33-8a1b-ba92c05daef3.png">

<img width="700" alt="Scherm­afbeelding 2023-04-21 om 08 25 43" src="https://user-images.githubusercontent.com/112861261/233557964-5124d671-cdf8-445a-ae11-2440ee97091c.png">

<img width="700" alt="Scherm­afbeelding 2023-04-21 om 08 25 08" src="https://user-images.githubusercontent.com/112861261/233557884-63c9d552-b3c9-4695-9920-de7c3c1ff570.png">


## Largest Contentful Paint (LCP)

<img width="550" alt="Scherm­afbeelding 2023-04-20 om 10 36 56" src="https://user-images.githubusercontent.com/112861261/233309345-ce62a247-5d48-47f8-80e6-7250e0a18ced.png">


## Cumulative Layout Shift (CLS)
<img width="550" alt="Scherm­afbeelding 2023-04-20 om 10 37 49" src="https://user-images.githubusercontent.com/112861261/233309594-36cff0a4-8a99-41ef-a773-061f2103e4e0.png">

## First Contentful Paint (FCP)
<img width="550" alt="Scherm­afbeelding 2023-04-20 om 10 35 45" src="https://user-images.githubusercontent.com/112861261/233309078-40da1df7-1e52-4462-9e42-7ae385f00779.png">

## Speed Index (SI)

<img width="550" alt="Scherm­afbeelding 2023-04-20 om 10 38 52" src="https://user-images.githubusercontent.com/112861261/233309868-b497a5f0-1932-4f10-8581-c1dc2b3e54bb.png">


## Total Blocking Time (TBT)

<img width="550" alt="Scherm­afbeelding 2023-04-20 om 10 39 12" src="https://user-images.githubusercontent.com/112861261/233309982-e7042831-2e6b-43da-8a25-873692af6060.png">

<img width="700" alt="Scherm­afbeelding 2023-04-20 om 15 13 49" src="https://user-images.githubusercontent.com/112861261/233377248-68d030b6-a6a5-4c81-9065-eafff35f0e8e.png">



# OPPORTUNITIES EN DIAGNOSTICS 📊

<img width="700" alt="Scherm­afbeelding 2023-04-20 om 09 38 48" src="https://user-images.githubusercontent.com/112861261/233294859-9eb866a0-0712-438c-bec8-2cd1ca18d78b.png">

## AANBEVELINGEN 🗃️
<img width="800" alt="Scherm­afbeelding 2023-04-20 om 10 18 44" src="https://user-images.githubusercontent.com/112861261/233304708-ca13bcb1-6c1b-4fa3-a1d2-ad8c0602db05.png">


## DIAGNOSTISCHE GEGEVENS 📈
<img width="800" alt="Scherm­afbeelding 2023-04-20 om 10 18 59" src="https://user-images.githubusercontent.com/112861261/233304782-14afa85b-a942-4d5b-8bac-31b18a1756d0.png">


