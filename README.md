# LocalScribe

[Polski](#polski) | [English](#english) | [Pobierz / Download](https://github.com/dziobi74/LocalScribe-wydania/releases/latest)

## Polski

LocalScribe zamienia spotkania w sprawdzoną transkrypcję i gotowe podsumowanie. Działa na komputerze z Windows 11, a nagrania i transkrypcje nie trafiają do zewnętrznej usługi transkrypcji.

### Jaki problem rozwiązuje

Po spotkaniu ktoś musi odtworzyć ustalenia, spisać zadania i rozesłać notatkę. Usługi internetowe to przyspieszają, ale wymagają wysłania nagrania poza firmę, co przy poufnych rozmowach często jest niedopuszczalne. LocalScribe wykonuje transkrypcję na miejscu i zostawia człowiekowi decyzję, co trafi do dokumentu.

### Dla kogo

- Zespoły, które omawiają sprawy klientów, umowy, szkody, finanse lub kwestie kadrowe.
- Kierownicy projektów i osoby prowadzące spotkania, które odpowiadają za notatki i zadania.
- Zespoły polsko-angielskie, także gdy oba języki padają w jednej rozmowie.

### Co daje

| Potrzeba | Jak pomaga LocalScribe |
|---|---|
| Poufność | Transkrypcja powstaje na komputerze użytkownika |
| Mniej ręcznego pisania | Tekst z podziałem na mówców i czasem wypowiedzi |
| Wiarygodna notatka | Edycja z odsłuchem, historia wersji i zatwierdzanie transkrypcji |
| Szybkie podsumowanie | Model Bielik 11B na tym samym komputerze albo Microsoft 365 Copilot |
| Praca z istniejącymi nagraniami | Import plików wideo i audio |
| Łatwe przekazanie dalej | Eksport do DOCX i Markdown |

### Jak to działa

1. Nagraj spotkanie przez OBS Studio albo dodaj gotowy plik.
2. Aplikacja przygotuje transkrypcję i rozdzieli mówców.
3. Nazwij mówców, popraw tekst i zatwierdź transkrypcję.
4. Przygotuj podsumowanie, sprawdź je i zapisz dokument.

Obsługiwane pliki: MP4, MKV, MOV, WEBM, AVI, MP3, M4A, WAV, FLAC, OGG, OPUS, AAC, WMA.

### Kiedy aplikacja korzysta z internetu

- Przy pobieraniu modeli i FFmpeg.
- Przy sprawdzaniu i pobieraniu nowej wersji. Automatyczne sprawdzanie można wyłączyć.
- Gdy użytkownik wybierze Copilota i sam wklei do niego transkrypcję. Treść trafia wtedy do usługi Microsoft. Podsumowanie modelem Bielik tego nie wymaga.

### Wymagania

- Windows 11 x64 i około 220 MB na modele oraz FFmpeg.
- OBS Studio 30.2 lub nowsze, jeśli chcesz nagrywać. Do dodawania plików nie jest potrzebne.
- Do podsumowań na komputerze: dodatkowe 7,9 GB na dysku i zalecane 32 GB pamięci RAM, jeśli nie ma karty graficznej.
- Do podsumowań w Copilocie: dostęp do Microsoft 365 Copilot.

### Technologia

Stos technologiczny, budowę aplikacji i zasady bezpieczeństwa opisuje [docs/architektura.md](docs/architektura.md).

### O czym pamiętać

- Transkrypcja i podsumowanie mogą zawierać błędy. Przed użyciem trzeba je sprawdzić.
- Za poinformowanie uczestników i podstawę prawną nagrania odpowiada osoba nagrywająca.
- Instalator nie jest podpisany certyfikatem, więc Windows może pokazać ostrzeżenie SmartScreen.
- Składniki aplikacji i ich licencje są opisane na ekranie **O aplikacji**.

### Licencja

LocalScribe ma [własną licencję](LICENSE). Każdy może bezpłatnie używać aplikacji, także w firmie, i przekazywać innym niezmieniony instalator. Kod źródłowy jest prywatny. Zmieniać aplikację może osoba z dostępem do kodu, pod warunkiem że zgłosi zmiany do repozytorium autora.

## English

LocalScribe turns meetings into a reviewed transcript and a ready summary. It runs on a Windows 11 PC, and recordings and transcripts are not sent to an external transcription service.

### The problem it solves

After a meeting, someone has to reconstruct the decisions, write down the tasks and send out the notes. Online services speed this up, but they require sending the recording outside the company, which is often unacceptable for confidential conversations. LocalScribe transcribes on the spot and leaves people in control of what goes into the document.

### Who it is for

- Teams that discuss client matters, contracts, claims, finance or HR issues.
- Project managers and meeting hosts who are responsible for notes and tasks.
- Polish and English speaking teams, even when both languages are used in one conversation.

### What it offers

| Need | How LocalScribe helps |
|---|---|
| Confidentiality | Transcription runs on the user's own computer |
| Less manual writing | Text split by speaker, with timestamps |
| Reliable notes | Editing with playback, version history and transcript approval |
| Fast summaries | The Bielik 11B model on the same computer, or Microsoft 365 Copilot |
| Use of existing recordings | Import of video and audio files |
| Easy sharing | Export to DOCX and Markdown |

### How it works

1. Record a meeting with OBS Studio or add an existing file.
2. The app prepares a transcript and separates the speakers.
3. Name the speakers, correct the text and approve the transcript.
4. Prepare a summary, review it and save the document.

Supported files: MP4, MKV, MOV, WEBM, AVI, MP3, M4A, WAV, FLAC, OGG, OPUS, AAC, WMA.

### When the app uses the internet

- To download the models and FFmpeg.
- To check for and download a new version. Automatic checks can be turned off.
- When the user chooses Copilot and pastes the transcript into it. The content then goes to the Microsoft service. Summaries made with Bielik do not need this.

### Requirements

- Windows 11 x64 and about 220 MB for the models and FFmpeg.
- OBS Studio 30.2 or later for recording. It is not needed for adding files.
- For summaries on the computer: another 7.9 GB of disk space, and 32 GB of RAM is recommended without a graphics card.
- For summaries in Copilot: access to Microsoft 365 Copilot.

### Technology

The technology stack, architecture and security rules are described in [docs/architektura.md](docs/architektura.md) (in Polish).

### Keep in mind

- Transcripts and summaries can contain errors. Review them before use.
- The person recording is responsible for informing participants and for the legal basis of the recording.
- The installer is not code-signed, so Windows may show a SmartScreen warning.
- The app interface is in Polish.
- The app's components and their licences are listed on the **O aplikacji** (About) screen.

### Licence

LocalScribe has [its own licence](LICENSE). Anyone may use the app free of charge, also at work, and share the unmodified installer. The source code is private. The app may be modified by people with access to the code, provided that they submit their changes to the author's repository.
