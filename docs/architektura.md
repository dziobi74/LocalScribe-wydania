# Architektura i stos technologiczny

Dokument opisuje LocalScribe w wersji 0.3.2.

## 1. Założenia

- Aplikacja działa na jednym komputerze z Windows 11 x64. Nie ma serwera, konta użytkownika ani telemetrii.
- Nagrania, transkrypcje i podsumowania są plikami oraz lokalną bazą na tym komputerze.
- Nagrywa OBS Studio, a aplikacja nim steruje. Gotowe pliki można dodać bez OBS.
- Transkrypcja zawsze powstaje lokalnie. Podsumowanie przygotowuje model lokalny albo Microsoft 365 Copilot, zależnie od wyboru użytkownika.
- Nagrywanie i transkrypcja mają pierwszeństwo przed podsumowaniem.

## 2. Stos technologiczny

| Obszar | Technologia | Licencja |
|---|---|---|
| Logika aplikacji | Rust | |
| Okno i instalator | Tauri 2, WebView2, NSIS | MIT lub Apache 2.0 (Tauri) |
| Ekrany | TypeScript, React 19, Vite | Apache 2.0, MIT |
| Baza danych | SQLite 3 | Domena publiczna |
| Nagrywanie | OBS Studio 30.2 lub nowsze, przez obs-websocket | GPL 2, instalowane osobno |
| Odczyt nagrań | FFmpeg 8.0.1 | GPL 3, pobierany osobno |
| Rozpoznawanie mowy i języka | TinyASR, TinyLID | Apache 2.0 |
| Wykrywanie mowy | Silero VAD | MIT |
| Rozróżnianie mówców | pyannote segmentation 3.0, WeSpeaker ResNet34-LM, sherpa-onnx, ONNX Runtime | MIT, CC BY 4.0, Apache 2.0, MIT |
| Podsumowania lokalne | Bielik 11B v3.2 Instruct (Q4_K_M) z modelem pomocniczym DFlash2, llama.cpp | Apache 2.0, MIT. Pobierane po włączeniu funkcji |

Pełna lista składników i teksty licencji są w aplikacji na ekranie **O aplikacji**.

## 3. Budowa

```mermaid
flowchart LR
    subgraph PC[Komputer użytkownika]
        UI[Ekrany<br/>React] <--> APP[Aplikacja<br/>Tauri, Rust]
        APP <-->|127.0.0.1| OBS[OBS Studio]
        PLIK[Gotowy plik] --> APP
        APP --> FF[FFmpeg<br/>dźwięk mono 16 kHz]
        FF --> ASR[Rozpoznawanie mowy,<br/>języka i mówców]
        ASR --> DB[(SQLite i pliki)]
        APP <--> DB
        APP <-->|127.0.0.1| LLM[llama.cpp<br/>Bielik 11B]
        APP --> DOC[DOCX, Markdown]
    end
    APP -.->|modele i nowe wersje| NET[GitHub, Hugging Face]
    DOC -.->|tylko na życzenie użytkownika| COP[Microsoft 365 Copilot]
```

| Warstwa | Odpowiedzialność |
|---|---|
| Ekrany | Lista spotkań, nagrywanie, edytor transkrypcji, podsumowanie, ustawienia |
| Aplikacja | Sterowanie nagrywaniem, kolejka zadań, dostęp do plików, aktualizacje |
| Rdzeń | Przetwarzanie dźwięku, baza, dokumenty, zabezpieczenia. Nie zależy od okna aplikacji |
| Osobne procesy | OBS Studio, FFmpeg i llama.cpp. Awaria modelu językowego nie zamyka aplikacji |

## 4. Przebieg pracy

```mermaid
sequenceDiagram
    actor U as Użytkownik
    participant A as LocalScribe
    participant O as OBS Studio
    participant P as Przetwarzanie
    participant M as Bielik 11B

    alt Nowe nagranie
        U->>A: Rozpocznij nagrywanie
        A->>O: start i zatrzymanie nagrania
        O-->>A: plik MP4
    else Gotowy plik
        U->>A: Dodaj plik
        A->>A: kopia pliku, oryginał bez zmian
    end
    A->>P: dźwięk
    P-->>A: tekst z czasem, językiem i mówcami
    U->>A: nazwiska, poprawki, zatwierdzenie
    alt Podsumowanie lokalne
        A->>M: zatwierdzona transkrypcja
        M-->>A: propozycja podsumowania
    else Copilot
        A-->>U: dokument i prompt do wklejenia
    end
    U->>A: sprawdzenie i zapis
```

- Transkrypcję najpierw zatwierdza człowiek, a dopiero potem powstaje podsumowanie.
- Długa rozmowa jest czytana częściami. Notatki z części zostają w bazie, więc kolejne podsumowanie powstaje szybciej.
- Na procesorze pisanie przyspiesza mały model pomocniczy. Proponuje kolejne słowa, a Bielik sprawdza każde z nich.
- Przerwane przetwarzanie można wznowić od ostatniego ukończonego fragmentu.
- Oryginalny wynik rozpoznawania nie zmienia się. Poprawki tworzą kolejne wersje.

## 5. Dane i połączenia

| Dane | Miejsce |
|---|---|
| Baza, dziennik, modele | `%LOCALAPPDATA%\pl.localscribe` |
| Nagrania i dokumenty | Podfolder `dane` albo folder wybrany w ustawieniach |

| Połączenie | Kiedy | Co jest wysyłane |
|---|---|---|
| GitHub, Hugging Face | Pobieranie modeli, FFmpeg i llama.cpp | Zapytanie o plik |
| GitHub | Sprawdzanie i pobieranie nowej wersji, najwyżej raz dziennie lub na żądanie | Zapytanie o najnowsze wydanie. Automatyczne sprawdzanie można wyłączyć |
| Microsoft 365 Copilot | Gdy użytkownik wybierze Copilota | To, co użytkownik sam przekaże w przeglądarce |

## 6. Bezpieczeństwo

| Obszar | Rozwiązanie |
|---|---|
| Dostęp do nagrań | Uprawnienia folderu tylko dla użytkownika, administratorów i systemu |
| Dysk | Ostrzeżenie, gdy dysk nie jest szyfrowany |
| Hasło OBS | Szyfrowane przez Windows DPAPI |
| Model językowy | Dostępny tylko na tym komputerze, z jednorazowym kluczem. Nie ma dostępu do plików ani narzędzi |
| Pobierane pliki | Stałe adresy i sprawdzanie sumy SHA-256 |
| Dodawane nagrania | Lista dozwolonych formatów, odczyt tylko plików lokalnych |
| Dziennik | Nie zawiera treści rozmów |

Instalator nie jest podpisany certyfikatem. Aktualizacja sprawdza sumę SHA-256 podaną przez GitHub, więc jej bezpieczeństwo zależy od bezpieczeństwa konta, które publikuje wydania.
