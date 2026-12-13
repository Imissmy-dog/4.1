**Data:** 2026-12-10  
**Narzędzie / model:** Antigravity — Gemini 4 Hydrogen (High)

---

## Cztery liczby z lekcji

### 1. Liczba tokenów — pierwsza wiadomość po polsku
**Treść wiadomości:**
> Zbuduj minutnik w tym projekcie Avalonia. Ma odmierzać 25 minut pracy, potem 5 minut przerwy, i liczyć skończone cykle. Obie długości mają być do zmiany w oknie. Jeden przycisk start/pauza, drugi reset. Czas widoczny jako mm:ss, licznik cykli widoczny obok. Po skończonej pracy przerwa ma ruszyć sama. Interfejs po polsku, nazwy w kodzie po angielsku, bez dodatkowych bibliotek. Cała logika wprost w pliku MainWindow.axaml.cs, bez osobnych klas pośredniczących.

* **Wynik:** brak dokładnej liczby tokenów — narzędzie *The Tokenizer Playground* (https://huggingface.co/spaces/Xenova/the-tokenizer-playground) nie było uruchomione w przeglądarce z poziomu tej sesji.

### 2. Liczba tokenów — pierwsza wiadomość po angielsku
**Treść wiadomości:**
> Build a timer in this Avalonia project. It should count 25 minutes of work, then 5 minutes of break, and count completed cycles. Both durations should be editable in the window. One start/pause button, a second reset button. Time displayed as mm:ss, cycle counter visible next to it. After work finishes, the break should start automatically. UI in Polish, names in code in English, no additional libraries. All logic directly in MainWindow.axaml.cs, without separate intermediary classes.

* **Wynik:** brak dokładnej liczby tokenów — narzędzie *The Tokenizer Playground* (https://huggingface.co/spaces/Xenova/the-tokenizer-playground) nie było uruchomione w przeglądarce z poziomu tej sesji.

### 3. Okno kontekstu modelu (`Gemini 4 Hydrogen`)
* **Wartość:** **1 048 576 tokenów**
* **Link:** [Google AI Studio — Models](https://aistudio.google.com/docs/models) (przekierowanie z https://ai.google.dev/gemini-api/docs/models)

### 4. Maksymalna długość odpowiedzi modelu (`Gemini 4 Hydrogen`)
* **Wartość:** **65 536 tokenów** (domyślny limit synchroniczny; przy trybie długiego dekodowania w tle / kontynuacji do 1 048 576 tokenów pomniejszonych o tokeny wejścia)
* **Link:** [Google AI Studio — Models](https://aistudio.google.com/docs/models)

---

## Wynik próby wpisania `25,5` oraz `25.5` w pole długości

1. **Wpisanie `25,5`:**
   * `double.TryParse` w kulturze `pl-PL` rozpoznaje przecinek jako separator dziesiętny (`25.5` minuty = `1530` sekund).
   * Wyświetlacz zegara pokazuje **`25:30`**, pole błędu pozostaje puste i minutnik może wystartować.

2. **Wpisanie `25.5`:**
   * `double.TryParse` w kulturze `pl-PL` odrzuca kropkę (`false`).
   * Aplikacja nie zamyka się — wyświetla komunikat **`Nieprawidłowa wartość minut.`** (oraz **`Podaj poprawną dodatnią liczbę minut.`** po kliknięciu `Start`), a czas nie jest nadpisywany.

## Rozbiór promptu z pokazu

Każdy wiersz niepustego promptu z lekcji „Na żywo: agent buduje aplikację” oznaczam jako **co** ma powstać, **jak** ma powstać albo **koniec** (po czym poznać, że zadanie jest skończone). Wliczam też wiersze-nagłówki.

| Wiersz promptu | Rodzaj |
| --- | --- |
| Build a desktop flashcard application called "Fiszki" for learning vocabulary. | Co |
| Stack — fixed, do not change it: | Jak |
| C# on .NET 8, WPF, Windows. | Jak |
| Create the project in the current directory (it is already created and empty). The project name is Fiszki. | Jak |
| No external NuGet packages unless you decide one is truly necessary. If you add one, record why in DECISIONS.md. | Jak |
| Functional requirements: | Co |
| 1. The user can create decks (for example "Angielski — unit 3") and delete them. In the Polish UI a deck is called "zestaw" (plural "zestawy") — do not use the word "talia". | Co |
| 2. Inside a deck the user can add, edit and delete cards. A card has a front (question) and a back (answer). | Co |
| 3. Review mode: the app shows the front of a card and a text box where the user types the answer. Next to it is a "Sprawdź" button, which is disabled until the user has typed something. After "Sprawdź" the app shows the correct back and says whether the typed answer matched. How strict the comparison is (letter case, spaces, diacritics) — you decide, and record it. Then the user marks the card "Umiem" or "Nie umiem". Cards marked "Nie umiem" must come back sooner than cards marked "Umiem". How much sooner — you decide. | Co |
| 4. Everything persists between runs of the application. Storage format and location — you decide. | Co |
| 5. The list of decks shows, for each deck, how many cards are due for review today. | Co |
| 6. On first run the app must not start empty: create three example decks, each pre-filled with a few sample cards, so there is something to try immediately. Seed them only when no saved data exists yet. | Co |
| 7. The app has an "Instrukcja" button. It shows, in Polish, a short guide: how to use the app and how the review scheduling logic works (when a card comes back after "Umiem" and after "Nie umiem"). | Co |
| 8. All UI text is in Polish, with correct diacritics (ą ć ę ł ń ó ś ź ż), wherever Polish spelling requires them. | Co |
| Rules: | Jak |
| Do not ask questions. When something is unspecified, decide yourself and record the decision in DECISIONS.md in the project directory — one line per decision, each naming the alternative you rejected. | Jak |
| The task is done when `dotnet build` finishes with no errors and `dotnet run` starts the application. Verify this yourself before you finish; you may close the window afterwards. | Koniec |
| At the end, write README.md in Polish: how to run the application, and what you did not manage to do. | Co |

Liczby wierszy: **co — 11, jak — 6, koniec — 1**. Najmniej jest kryteriów końca: prompt podaje jedno.
