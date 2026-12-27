# H3VR2 Mod Manager

[English](README.md) | [Русский](README.ru.md) | **Polski** | [Deutsch](README.de.md) | [Español](README.es.md)

Menedżer modów do **Hot Dogs, Horseshoes & Hand Grenades 2** na PC: przez **Venture** (wersja na Quest)
albo w **RETUBED** (gra przebudowana na PC VR).
Jeden przycisk dodaje loader modów do twojej własnej kopii gry; potem dodajesz mody, włączasz je,
wyłączasz i usuwasz w jednym oknie. Bez wiersza poleceń, bez narzędzi Androida.

**Aktualna wersja: 1.3.0.1.** Pobieranie: [Releases](https://github.com/ImmortalSouull/h3vr2-mod-manager/releases) · Nexus Mods (link pojawi się tutaj, gdy strona gry zostanie zatwierdzona).
Lista zmian wszystkich wersji: [docs/CHANGELOG.md](docs/CHANGELOG.md) (po angielsku).

> Stworzony z pomocą AI (Claude) pod kierunkiem autora i przetestowany przez autora. Nie jest powiązany z twórcami
> gry, Meta ani Venture. Nie przechowujemy tu ani nie rozpowszechniamy żadnych plików gry.

![](docs/images/mm_status_pl.jpg)

![](docs/images/mm_mods_pl.jpg)

![](docs/images/mm_new_pl.jpg)

## Wydania

| Plik | Co jest w środku |
|---|---|
| `H3VR2-Mod-Manager-<ver>.zip` | Mod Manager i loader modów, **bez modów** |
| `H3VR2-Mod-Manager-prohands-<ver>.zip` | + [H3VR2: Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro) (taktyczne animacje dłoni) |
| `H3VR2-Mod-Manager-cursed-<ver>.zip` | + [H3VR2: Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) (każdy nabój, magazynek i dodatek pasuje do wszystkiego) |
| `H3VR2-Mod-Manager-h3mp2-<ver>.zip` | + [H3MP2](https://github.com/ImmortalSouull/h3mp2) (kooperacja i PvP przez sieć) i Cursed |

Każde wydanie to ten sam program i samo aktualizuje się do kolejnej wersji tego samego wydania. Później pojawi się
kolekcja ze wszystkimi naszymi modami.

## Co robi

- Sam znajduje grę, Venture i RETUBED (na dowolnym dysku). Jeśli masz oba, przy starcie pyta, gdzie grasz; możesz wybrać domyślny.
- **Zainstaluj loader**: dodaje loader modów do **twojej** kopii gry i zachowuje oryginał; **Przywróć oryginalną grę** to cofa.
- Strona modów: dodaj mod, `.qmod` dla Venture albo `.zip` dla RETUBED (przyciskiem, przeciągając albo dwuklikiem na pliku), zobacz, co to za mod i czego
  potrzebuje, włączaj i wyłączaj mody, usuwaj je. Zależności instalują się same.
- Strony ustawień naszych modów (H3MP2, Cursed, Hands of a Pro) z przełącznikami i suwakami.
- Informuje, gdy gra, Venture albo Mod Manager ma nowszą wersję, i sam się aktualizuje.
- 5 języków: English, Русский, Polski, Deutsch, Español.
- **Strona „Graj” (z H3MP2):** dołącz do serwera w swojej sieci albo kodem od znajomego i sprawdź, czy ty i znajomy macie te same mody (wyślijcie sobie linijkę tekstu; działa też między Venture i RETUBED).
- **Narzędzia:** sprawdzenie instalacji z naprawą (także tuż przed uruchomieniem gry), powrót każdego moda do jednej z 3 poprzednich wersji (strona „Mody”, przycisk „Poprzednie wersje”), dziennik wszystkich zmian, profile modów, kopia zapasowa i przywracanie zapisów gry, „Zbierz logi” w jednym pliku zip.
- Dwa style (Opcje → Styl; bez H3MP2: Narzędzia → Styl): klasyczny, z motywami i własnymi kolorami, oraz nowy, w stylu bunkra z gry. Menu na ręce w grze wygląda tak samo (z H3MP2 1.2.0 lub nowszym).
- **Katalog:** otwarty [katalog modów H3VR2](https://github.com/ImmortalSouull/h3vr2-mod-catalog) w programie: instalacja jednym kliknięciem, każdy autor może zgłosić swój mod.

## Wymagania

- Windows 10 lub 11 (okno korzysta z Microsoft Edge WebView2, który jest częścią Windows).
- Własna, kupiona kopia H3VR2, wersja gry **20261215C**, w **Venture 0.3.0** lub nowszym albo w **RETUBED** zbudowanym z tej wersji.
- **Tylko PC.** Zmodowana gra nie uruchomi się na samym Queście.

## Instalacja

1. Pobierz zip wybranego wydania z Releases (albo z Nexus Mods), rozpakuj go i uruchom `Setup.exe` ze środka.
   Windows może pokazać „nieznany wydawca”: **More info → Run anyway**. Program instaluje się w
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (bez uprawnień administratora) ze skrótami na pulpicie i w menu Start.
2. Venture: zamknij go i naciśnij **Zainstaluj loader**. W wydaniu z modem przycisk go wymienia, na przykład **Zainstaluj loader i Cursed**, i instaluje też ten mod.
   RETUBED: pozwól mu raz zbudować grę, potem naciśnij **Włącz mody** i zainstaluj mod na stronie modów.
3. Uruchom H3VR2.

Cofnięcie: strona modów → **Przywróć oryginalną grę** albo Ustawienia Windows → Aplikacje → H3VR2 Mod Manager → Odinstaluj.
Pliki gry nigdy nie opuszczają twojego PC.

## Raporty błędów (można wyłączyć)

Gdy aplikacja jest otwarta, wysyła swój log autorowi (Sentry, przechowywane w UE): co robi (instalacje, mody,
błędy), jakie strony i przyciski otwierasz (nigdy to, co wpisujesz), wersje aplikacji, gry, Venture i Windows.
Z gry wysyła też log gry z Venture: wszystkie linie naszych modów, błędy i zawieszenia gry, liczbę klatek i
awarie (gry rozegrane przy zamkniętej aplikacji idą przy jej następnym uruchomieniu).
Tymczasowo, na czas optymalizacji H3MP2, po każdej grze z nim idą też odczyty pamięci i FPS oraz ilość RAM.
Nicki, numery kont, adresy IP i ścieżki z twoją nazwą użytkownika są usuwane na twoim PC, przed wysłaniem; zamiast nich
raport ma losowy kod (Pomoc → Diagnostyka i prywatność, możesz utworzyć nowy). Nie są wysyłane żadne pliki gry, zapisy ani dane konta.
Wyłączenie: strona „Pomoc” → **Wysyłaj raporty diagnostyczne autorowi**.

## Pomoc

Log gry: `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`. Log aplikacji: strona „Pomoc” → **Logi programu**.
Problemy z aplikacją: zakładka Bugs / komentarze na Nexus Mods, GitHub Issues albo Discord **immortal_souul**.
Problemy z modami innych osób: zgłaszaj je ich autorom.

## Jak powstał (jak użyto AI)

Kod programu napisał asystent AI **Claude** (Anthropic) pod moim kierunkiem. Ja decydowałem, co ma robić i jak
wyglądać, i testowałem każdą wersję na własnym PC i w goglach. Program nie zawiera grafik, modeli, tekstur ani
dźwięków wygenerowanych przez AI.

## Licencja

© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — H3VR2 Mod Manager **nie jest open source**. Jest publikowany
tylko tutaj na GitHubie i na swojej stronie na Nexus Mods. Możesz go używać i pokazywać w filmach i na streamach
(podając nazwę programu, jego autora ImmortalSouull i stronę, z której go pobrałeś, z linkiem) oraz dodawać go do
Nexus Collections. Ponowne wrzucanie, zmienione wersje, tłumaczenia i ponowne użycie kodu wymagają mojej zgody —
Discord: **immortal_souul**. Mody innych osób należą do ich autorów. Pełne warunki: [LICENSE](LICENSE); elementy
stron trzecich: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
