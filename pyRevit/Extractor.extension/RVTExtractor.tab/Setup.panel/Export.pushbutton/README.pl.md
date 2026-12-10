# Eksport: eksport jednym przyciskiem (Revit 2022 i nowsze)

[English](README.md) · Polski

Przycisk pyRevit, który eksportuje modele Revita natywnym Autodesk Revit Extractorem, **bez otwartego modelu** w Revicie. Wybierasz modele z folderów, opcjonalnie widoki jednego modelu, i uruchamiasz eksport. Polecenie wraca od razu, a okno statusu pokazuje postęp i wynik.

**Stan: przetestowany w Revicie 2022; eksport nie działał w Revicie 2025 na komputerze testowym; 2026 i nowsze niesprawdzone.** Zob. Weryfikacja.

## Instalacja

Sklonuj repozytorium i dodaj `<klon>\pyRevit` jako własny folder rozszerzeń w ustawieniach pyRevit, potem **Reload pyRevit**. Przycisk nazywa się `Eksport` (zakładka RevitExtractor, panel Setup). Przycisk potrzebuje `lib\` tego rozszerzenia, więc nie da się go skopiować osobno. Stare przyciski `ExportSetup` i `ExportSetupLegacy` nie są zmienione i nadal działają.

Eksport wymaga tylko Revita, pyRevit i Extractora dostarczanego z Revitem. **Node.js jest opcjonalny**: używa go wyłącznie „Otwórz w Analyzerze” z lokalnym Analyzerem.

**Znane ograniczenie:** Revit 2025 i nowsze działają na .NET 8, gdzie niektóre typy .NET wymagają dodatkowego odwołania do zestawu (`libx_dotnet.py` je dodaje). Nieprzetestowane w Revicie 2025+, dopóki właściciel tego nie potwierdzi; w Revicie 2022-2024 nic się nie zmienia.

Do lokalnego Analyzera:
1. Zainstaluj Node.js 24 lub nowszy samodzielnie albo z Company Portal. Potem uruchom Revit ponownie, aby zobaczył nowy `PATH`.
2. Jednorazowo uruchom dwuklikiem `Analyzer\Start-Analyzer.cmd`. Zainstaluje pakiety npm (wymaga Internetu) i zaufa magazynowi certyfikatów Windows, więc firmowy proxy podpisujący HTTPS działa bez dodatkowej konfiguracji; sprawdzanie certyfikatów pozostaje włączone. Jeśli `npm ci` nadal zgłasza błąd certyfikatu, poproś dział IT o firmowy certyfikat główny i uruchom `npm config set cafile "<ścieżka do root.pem>"`. Nie wyłączaj `strict-ssl`.

Bez Node.js i pakietów przycisk otwiera folder wyników i stronę internetową, po komunikacie, który można wyłączyć opcją „Nie pokazuj ponownie”.

## Użycie

1. Przy **zamkniętych modelach** kliknij **Eksport**. Przy otwartym modelu przycisk jest wyszarzony; jeśli mimo to zostanie kliknięty, pojawi się komunikat i nic nie jest czytane.
2. **Dodaj folder…** (jeden lub więcej folderów głównych, przeszukiwanych rekurencyjnie; dyski lokalne lub serwer plików). Lista wypełnia się w trakcie skanowania. Pomijane są pliki kopii zapasowych (`*.0001.rvt`), foldery `Backup` i lokalne kopie centrali. Modele zapisane w nowszym Revicie są wyszarzone; starsze można eksportować z ostrzeżeniem (eksport aktualizuje kopię). Pliki, których wersji nie da się odczytać, są wyszarzone z podpowiedzią.
3. Zaznacz modele. Pole wyszukiwania przyjmuje słowa w dowolnej kolejności lub regex; ▾ w nagłówkach Katalog i Wersja Revita filtruje. **Zaznacz wszystkie widoczne** dotyczy tylko widocznych, dostępnych wierszy.
4. Wybierz **folder wyników** (domyślnie `%USERPROFILE%\RevitExtractor`, poza OneDrive; gdy wybrany folder jest synchronizowany przez OneDrive, pojawia się ostrzeżenie; każdy eksport dostaje własny folder `export-<data>-<id>`) i zakres: **Domyślny zakres Extractora** albo **Wspólny index.json** (odrzucany przy kilku modelach, jeśli zawiera identyfikatory widoków).
5. **Eksportuj** dodaje do kolejki jeden eksport na każdy zaznaczony model. Okno **pozostaje otwarte**: zaznaczenia są czyszczone, a krótki komunikat podaje liczbę dodanych eksportów, więc możesz zaznaczyć kolejne modele i dodać je bez ponownego otwierania przycisku (ten sam model można dodać ponownie). Jeśli przekazanie się nie uda, czerwona linia błędu podaje przyczynę, a zaznaczenia zostają do ponowienia. Zamknij okno, gdy skończysz; zamknięcie nie dodaje już niczego do kolejki. **Wybierz widoki…** (zaznaczony dokładnie jeden model) czyta ten model w tle (odłączony, tylko do odczytu, worksety zamknięte, nigdy niezapisywany) i otwiera okno widoków: zaznacz widoki 2D, arkusze i widoki 3D, przełącz bazę SQLite i opcje, **Zapisz index.json…**, **Wstecz** lub **Eksportuj**.
6. **Okno statusu** pokazuje eksporty po kolei: stan, postęp i czas. Otwórz folder wyników, Otwórz w Analyzerze i Anuluj eksport działają na podświetlonym wierszu; prawy przycisk myszy na wierszu zaznacza go i oferuje Pokaż model w Eksploratorze plików oraz Pokaż folder eksportu w Eksploratorze plików. Wyczyść zakończone usuwa z listy zakończone, nieudane i anulowane eksporty; trwające i oczekujące zostają, a żadne pliki nie są usuwane. Gdy okno modeli jest otwarte, okno statusu nadal się odświeża, ale nie przyjmuje kliknięć (okno modeli jest modalne): zamknij okno modeli, aby użyć Anuluj eksport, Wyczyść zakończone lub menu wiersza. Zamknięcie okna statusu krzyżykiem minimalizuje je, dopóki eksporty czekają lub trwają. Eksporty działają dalej po zamknięciu okna i Revita; niezaczęte są odrzucane, gdy Revit się zamknie.

### Modele z chmury (ACC)

Wybierz **Chmura (ACC)** w „Modele z”, aby zobaczyć modele z chmury, które Revit już przechowuje na tym komputerze. Nic nie jest pobierane, a do zbudowania listy nie otwiera się żaden model.
1. Nazwy pochodzą z **dzienników** Revita (`%LOCALAPPDATA%\Autodesk\Revit\Autodesk Revit <rok>\Journals`) i są łączone z plikami w `...\CollaborationCache` po identyfikatorach projektu i modelu. Dlatego widać tylko modele **otwarte na tym komputerze** (bezpośrednio lub jako linki). Plik z pamięci podręcznej bez znanej nazwy nigdy nie jest pokazywany pod identyfikatorem; karta projektu je zlicza („Modele w pamięci podręcznej bez nazwy: N. Otwórz je raz w Revicie, aby je dodać.”). Jeśli żaden dziennik nie zawiera nazwy modelu z chmury, komunikat o tym informuje; użyj przycisku **Zapamiętaj model z chmury** (obok tego przycisku) przy otwartym modelu.
2. **Zaznacz projekty** do wyświetlenia; na początku żaden nie jest zaznaczony, a wybór jest zapisywany dla użytkownika. Wiersze innych projektów są wyszarzone („Poza wybranymi projektami.”). Dwa modele o tej samej nazwie w jednym projekcie: można zaznaczyć tylko nowszą kopię.
3. Każdy wiersz pokazuje **datę kopii**: czas kopii w pamięci podręcznej, czyli tak aktualnej, jak ostatnie otwarcie tego modelu na tym komputerze (nic nie jest twierdzone o wersji w chmurze). Kopie starsze niż 7 dni mają uwagę; nadal można je eksportować.
4. **Eksportuj** (i **Wybierz widoki…**) najpierw jednorazowo czyta w tle linki Revit modelu z kopii w pamięci podręcznej (wynik jest zapamiętywany, dopóki kopia się nie zmieni). Każdy eksport działa potem na **kopiach**: kolejka kopiuje model i jego linki z pamięci podręcznej do folderu `model` eksportu pod ich prawdziwymi nazwami plików, z postępem „Kopiowanie z pamięci podręcznej” w oknie statusu, a Extractor otwiera kopię. Link, którego nie ma w pamięci podręcznej, jest eksportowany bez niego, z uwagą.
5. Do pamięci podręcznej **nic nie jest zapisywane**. Po zakończeniu Extractora kopie są usuwane; zostaje `model\stage.json` (nazwy, rozmiary i daty kopii). Najpierw sprawdź wolne miejsce na dysku: kopie i własna kopia tymczasowa Extractora muszą się zmieścić.

Nieprzetestowane: wybór na poziomie folderów (dzienniki nie zawierają folderów), formaty dzienników po Revicie 2022. Zob. Weryfikacja.

Eksporty idą **po jednym**: w przetestowanej wersji Extractora drugi Extractor kończy się błędem na stałym potoku. Jeśli na komputerze działa już inny Extractor, kolejka czeka.

Ustawienia (foldery, folder wyników) są w pliku konfiguracji pyRevit, który wtedy zawiera ścieżki: nie udostępniaj go. Pamięć podręczna listy modeli to `%APPDATA%\RevitExtractor\catalog-cache.json`, także ze ścieżkami modeli. Pamięć chmury to `%APPDATA%\RevitExtractor\cloud-catalog.json`; zawiera nazwy projektów i plików klienta: nigdy jej nie udostępniaj ani nie commituj.

Cały tekst jest po angielsku i po polsku, według ustawienia języka pyRevit (domyślnie angielski).

## Weryfikacja

2026-11-11, główny komputer (Revit 2023, bez pyRevit, CPython 3):
- wszystkie testy jednostkowe: 554 OK. Oba okna działają na atrapach WPF; oba pliki XAML ładują się w prawdziwym WPF;
- skrypt integracyjny: prawdziwy Extractor uruchomiony z tej samej specyfikacji co kolejka: PASS (także `-Cancel`); `-Parallel 2` FAIL (stały potok);
- zestaw do testów w Revicie uruchomiono na takim eksporcie.

2026-11-16, ten sam komputer: wszystkie testy jednostkowe 924 OK (w tym karta Chmura na atrapach WPF i kolejka z kopiowaniem); sprawdzenie wczytywania XAML 6 PASS; przebieg integracyjny w trybie chmury PASS (fałszywe drzewo pamięci podręcznej w `%TEMP%`, skopiowany model wyeksportowany prawdziwym Extractorem, pliki w pamięci podręcznej bez zmian, został tylko `stage.json`); zestaw do testów w Revicie wypisuje wyłącznie liczby dotyczące chmury.

Skrypty testowe, na których opierają się te wyniki, nie są częścią tego repozytorium.

### W Revicie

Ręczna lista kontrolna wykonana przez autora zmian, wyniki do 18.11.2026, na wersjach z kilku dni: 42 punkty zaliczone, 4 niezaliczone, 6 nierozstrzygniętych.

- **Revit 2022 (Extractor 2025.3), zaliczone:** przycisk w pyRevit, lista modeli i jej filtry, wybór widoków, kolejka i okno statusu, anulowanie, zamknięcie Revita w trakcie eksportu, eksport z udziału sieciowego i polski tekst.
- **Chmura (ACC), Revit 2022, zaliczone:** lista z dzienników, przycisk Zapamiętaj model z chmury, sprzątanie oraz eksport z twardymi dowiązaniami (19 plików, przygotowanie 3 s).
- **Niezaliczone:** eksport w Revicie 2025. W folderze Extractora na komputerze testowym brakowało `RevitExtractor_Client.exe`. Dwa eksporty naraz też się tam nie udały.
- **Nierozstrzygnięte:** kopiowanie modeli z chmury działało, ale bardzo wolno (około 1200 s dla około 4 GB, Revit zamrożony); czy otwarcie w tle pliku z pamięci podręcznej pokazuje jego linki; skrypt z natywnym parserem; jedna końcowa kontrola procesów.

**Niezweryfikowane:** Revit 2026 i nowsze, formaty dzienników Revita po 2022 oraz zmiany wprowadzone po wykonaniu danego punktu listy, w tym (30.11.2026) czekanie na `RevitExtractor_Client.exe` przed następnym eksportem i zgłaszanie modelu, którego nie udało się zamknąć.
