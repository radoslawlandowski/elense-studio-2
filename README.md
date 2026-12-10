# Elense Studio — strona firmy

Landing page firmy programistycznej Elense Studio pod adresem https://elensestudio.com.

Czysty HTML i CSS, bez frameworka i bez kroku budowania. Wszystko, co trafia na serwer, leży w `public/`.

## Struktura

| Plik | Co zawiera |
|---|---|
| `public/index.html` | Treść strony (sekcje: hero, usługi, dlaczego Elense, jak pracujemy, technologie, kontakt) |
| `public/styles.css` | Wygląd strony; kolory i fonty marki są w bloku `:root` na początku pliku |
| `public/404.html` | Strona „nie znaleziono” |
| `public/_headers` | Nagłówki bezpieczeństwa i cache dla Cloudflare Pages |
| `public/assets/` | Znak (liść z ukośnikiem, SVG), favicony, obrazek do udostępniania linku (og-image) |

E-mail kontaktowy (`kontakt@elensestudio.com`) występuje w `index.html` w trzech miejscach oraz w danych `application/ld+json` w nagłówku.

## Podgląd lokalny

```bash
python3 -m http.server 8765 --directory public
```

Strona: http://127.0.0.1:8765

## Wdrożenie

Push na gałąź `main` uruchamia GitHub Actions (`.github/workflows/deploy.yml`), które wgrywają `public/` do projektu Cloudflare Pages `elense-studio`. Przy pierwszym uruchomieniu workflow sam zakłada ten projekt.

Wymagane sekrety repozytorium (**Settings → Secrets and variables → Actions**):

- `CLOUDFLARE_API_TOKEN` — token API z uprawnieniem **Account → Cloudflare Pages → Edit**,
- `CLOUDFLARE_ACCOUNT_ID` — identyfikator konta Cloudflare (panel Cloudflare, strona konta).

## Domena

- Domena `elensestudio.com` jest zarejestrowana w OVH.
- DNS obsługuje Cloudflare: w OVH ustawione są serwery nazw Cloudflare.
- Poczta zostaje w OVH: rekordy MX (`mx1/mx2/mx3.mail.ovh.net`) i SPF są przepisane do strefy w Cloudflare.
- W projekcie Pages podpięte są domeny `elensestudio.com` i `www.elensestudio.com`. Certyfikaty HTTPS wystawia Cloudflare automatycznie.

## Marka

Kierunek „Las”: głęboka zieleń `#146B4A`, ciemny las `#0F2A20`, szałwia `#E8EFE9`, mięta `#8FE3B5`, piasek `#F1D49A`. Nagłówki szeryfowe, tekst bezszeryfowy (fonty systemowe). Znak to liść przecięty ukośnikiem jak w kodzie (`public/assets/elense-mark.svg`); wersja na ciemne tło to `elense-mark-light.svg`.
