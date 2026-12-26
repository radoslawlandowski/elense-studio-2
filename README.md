# Elense Studio — strona firmy

Landing page firmy programistycznej Elense Studio pod adresem https://elensestudio.com.

Czysty HTML i CSS, bez frameworka i bez kroku budowania. Wszystko, co trafia na serwer, leży w `public/`.

## Struktura

| Plik | Co zawiera |
|---|---|
| `public/index.html` | Treść strony (sekcje: hero, usługi, projekty, dlaczego ja, jak pracuję, kontakt). Teksty w pierwszej osobie: jednoosobowa firma, właściciel przedstawia się jako Radek. Strona jest dla klientów: prostym językiem, bez technicznych słów i list technologii; w hero karta „Twój projekt” z przykładowym planem zamiast kodu. SEO: pozycjonowanie jako firma programistyczna z Gdańska (systemy dla firm), obszar działania Gdańsk, Gdynia, Sopot; dane strukturalne `ProfessionalService` w `index.html` |
| `public/projekty/*/index.html` | Strony projektów: ChcePrawko, Robimy Serwisy i TuZajęcia (adresy `/projekty/chceprawko/`, `/projekty/robimy-serwisy/`, `/projekty/tu-zajecia/`) |
| `public/styles.css` | Wygląd strony; kolory i fonty marki są w bloku `:root` na początku pliku |
| `public/404.html` | Strona „nie znaleziono” |
| `public/_headers` | Nagłówki bezpieczeństwa i cache dla Cloudflare Pages |
| `public/assets/` | Znak (retro komputer, SVG), favicony, obrazek do udostępniania linku (og-image) |
| `public/assets/projekty/` | Screenshoty projektów w WebP (600 px szerokości dla telefonu, 1440 px dla strony www) |

E-mail kontaktowy (`radek@elensestudio.com`) występuje na każdej stronie (przycisk w sekcji kontaktu i stopka), w FAQ na stronie głównej oraz w danych `application/ld+json` w `index.html`.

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

Kierunek „Las”: głęboka zieleń `#146B4A`, ciemny las `#0F2A20`, szałwia `#E8EFE9`, mięta `#8FE3B5`, piasek `#F1D49A`. Nagłówki szeryfowe, tekst bezszeryfowy (fonty systemowe). Znak to retro komputer: beżowy monitor kineskopowy ze znakiem zachęty `>_` i klawiatura (`public/assets/elense-mark.svg`); wersja na ciemne tło to `elense-mark-light.svg`, a favicon (`favicon.svg`) to ten sam komputer na zielonym kwadracie.

Pliki w `public/assets/` są trzymane w pamięci podręcznej (przeglądarki i Cloudflare) przez godzinę. Po podmianie znaku, favicony albo og-image zwiększ numer `?v=` w odwołaniach na wszystkich stronach (np. `?v=2` → `?v=3`), żeby nowa wersja pokazała się od razu. To samo dotyczy `styles.css`: Cloudflare każe przeglądarkom trzymać go do 4 godzin, więc po zmianie stylów zwiększ numer w `/styles.css?v=`.

## Projekty

Screenshoty telefonów pochodzą z materiałów do App Store w repozytoriach projektów (`apps/mobile/store/*/screenshots-ios/iphone/` w ChcePrawko, `mobile/store/screenshots-ios/iphone/` w Robimy Serwisy), przeskalowane do 600 px szerokości. Zrzuty stron www to `chceprawko.com` i `robimyserwisy.pl` w oknie 1440 px. TuZajęcia nie ma jeszcze materiałów do sklepów: zrzuty to lokalna wersja (`npm run dev` w repozytorium TuZajęcia), robione Playwrightem w oknie 390 px (telefon) i 1440 px (www) z podwójną gęstością. Akademia Kaseta to prawdziwa szkoła, a jej grupy i uczestnicy w lokalnych danych są zmyśleni, więc na zrzutach panelu jej nazwa i adres są zamienione na zmyśloną Pracownię Forma. Nowy projekt: skopiuj jeden z katalogów `public/projekty/`, dodaj kartę w sekcji `#projekty` w `index.html` i adres w `sitemap.xml`.
