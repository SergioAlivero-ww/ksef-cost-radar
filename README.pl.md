# Radar Kosztów (KSeF)

**Cotygodniowy raport kosztów dla małej firmy, budowany automatycznie z faktur zakupowych w KSeF.**

W każdy poniedziałek o 8:00 właściciel dostaje jednego maila: ile firma wydała w zeszłym tygodniu, jak to wygląda na tle typowego tygodnia i co odstaje, i przez co. Bez nowej aplikacji, bez logowania, bez arkuszy.

![Radar Kosztów](cover.jpg)

> Wszystkie zrzuty pokazują dane testowe. 🇬🇧 [English version](README.md)

## Problem

Właściciel małej firmy z branży hotelarskiej liczył koszty ręcznie w zeszycie, ok. godziny dziennie. Przekroczenia budżetu wychodziły dopiero po zamknięciu miesiąca.

Od 2026 r. większość faktur zakupowych w Polsce przechodzi przez KSeF, z każdą pozycją w XML. Dane już są. Nikt nie ma czasu ich czytać.

## Co robi

W każdy poniedziałek o 5:00:

1. **Loguje się do API KSeF** i pobiera faktury zakupowe, które trafiły do KSeF w zeszłym tygodniu (pon–niedz, czas polski).
2. **Czyta XML** (FA(3)) i rozbija faktury na pozycje. Obsługuje korekty, waluty i faktury od brutto, wszystko liczy w złotych netto.
3. **Nadaje kategorie** (żywność, chemia, pranie, opłaty stałe, inne). Znane pozycje bierze z pamięci, do AI idą tylko nowe.
4. **Liczy tydzień** zwykłym kodem: sumy kategorii, porównanie z typowym tygodniem (mediana 4 tygodni) i alerty z wyjaśnieniem „przez co”: która pozycja, od którego dostawcy, ile więcej.
5. **Wysyła raport najpierw do nas do zatwierdzenia.** O 8:00 idzie do klienta: mail, krótki Telegram i link do strony z pełnym raportem. Jeśli nikt nie kliknie, idzie sam.

Na stronie klient może oznaczyć dowolną fakturę jako „Nie wliczaj” (np. zakup prywatny). Sumy, porównania i alerty przeliczają się od razu, także dla wcześniejszych tygodni.

![Demo](demo.gif)

## Najważniejsze decyzje techniczne

- **AI robi jedną rzecz:** nadaje kategorię nowym pozycjom. Nie liczy, nie pisze treści, nie widzi kwot. Przed modelem jest pamięć, po nim walidacja. Przy awarii AI raport i tak wychodzi na czas.
- **Prywatność od początku:** model dostaje numer i nazwę pozycji, bez NIP-ów, nazw dostawców i kwot. Token KSeF tylko do odczytu, klient odbiera go w każdej chwili.
- **Człowiek sprawdza każdy raport, ale nie blokuje:** o 5:00 raport przychodzi do nas z przyciskami „Wysyłaj o 8:00” i „Wstrzymaj”. Brak decyzji oznacza, że raport idzie sam.
- **Można uruchomić dwa razy:** faktury rozpoznawane po numerze KSeF, wysłany tydzień rozpoznawany, zapis dopiero po wysyłce.
- **Te same liczby wszędzie:** mail i strona liczą tą samą logiką, wynik zgodny co do grosza.
- **Głośne błędy:** pusty tydzień, awaria KSeF, AI, Telegrama, raport bez zatwierdzenia. Każdy przypadek ma swoją obsługę i sygnał do zespołu.

## Technologie

n8n Cloud (3 workflow, 20 node'ów Code w JavaScripcie), API KSeF v2, OpenAI API, Google Sheets, Gmail, Telegram Bot API, statyczna strona HTML/CSS/JS z webhookami n8n jako API.

Schemat działania i więcej szczegółów: [README po angielsku](README.md).

## Chcesz zobaczyć więcej?

Radar Kosztów to produkt komercyjny AmberLabs, więc workflow i kod nie są publiczne. Jeśli chcesz pełne case study techniczne albo pokaz systemu na żywo, napisz.

## Autor

**Serhii Likhachov**, współzałożyciel techniczny AmberLabs (Gdańsk). Pomagamy małym firmom rozwiązywać realne problemy nowoczesną technologią, w tym AI.

- LinkedIn: [linkedin.com/in/serhiilikhachov](https://www.linkedin.com/in/serhiilikhachov/)
- Portfolio: [serhii-likhachov-portfolio.netlify.app](https://serhii-likhachov-portfolio.netlify.app)
