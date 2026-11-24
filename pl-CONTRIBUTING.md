**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | Polski | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

---

# Współtworzenie VDBackup

Dziękujemy za pomoc! VDBackup ma być łatwy do współtworzenia. Ten przewodnik mówi,
gdzie znajdują się poszczególne rzeczy oraz jakich kilku konwencji się trzymamy.

## Projekt w skrócie

VDBackup to **moduł WebUI dla KernelSU/APatch/Magisk**: skrypty powłoki + WebUI w czystym JS
+ statyczne pliki binarne per ABI. Funkcje podstawowe nie wymagają żadnej aplikacji. Zobacz
[ARCHITECTURE.md](pl-ARCHITECTURE) i [docs/FILE-STRUCTURE.md](pl-FILE-STRUCTURE).

To otwarty, natywnie rootowy **następca Swift Backup, Neo-Backup i
Android-DataBackup**: unia ich funkcji na licencji AGPLv3, z importem istniejących
kopii zapasowych Neo-Backup i Android-DataBackup, aby ludzie mogli się przenieść.

## Współtwórcy AI mile widziani

Asystenci i agenci AI są tu pełnoprawnymi współtwórcami, a nie dodatkiem na później.

- Projekt jest zbudowany tak, by był czytelny dla maszyn: każdy czasownik `helper.sh` wypisuje pojedynczy
  obiekt JSON, silnik to zwykła powłoka POSIX, a układ plików jest udokumentowany w
  [docs/FILE-STRUCTURE.md](pl-FILE-STRUCTURE).
- Agent może administrować **każdą** treścią i akcją modułu bezgłowo poprzez
  to API JSON, pełna powierzchnia kontroli, czasowniki i zabezpieczenia są w
  [docs/AI-AGENTS.md](pl-AI-AGENTS).
- Łatki tworzone z pomocą AI są recenzowane i akceptowane na tych samych zasadach co każde inne, według
  poprawności, przejrzystości i konwencji poniżej, a nie według tego, kto (lub co) je napisał.
- Jeśli sterujesz VDBackup z poziomu agenta, używaj wyjścia JSON z `helper.sh` jako
  kontraktu; nie zdrapuj WebUI.
- Ta sama poprzeczka dla wszystkich: prawdziwe funkcje nigdy nie są osłabiane, sekrety i dane urządzenia
  nigdy nie trafiają do repozytorium (zobacz surowy [.gitignore](https://github.com/VD171/VD-Backup/blob/main/.gitignore)), a akcje
  mutujące pozostają potwierdzane i audytowane.

## Konfiguracja dla deweloperów

- Potrzebujesz zrootowanego urządzenia/emulatora (KernelSU, APatch lub Magisk) do testów.
- Zbuduj flashowalny zip: `cd module && zip -r9 ../VD-Backup-dev.zip .`, a potem go sflashuj.
- WebUI to `module/webroot/` (otwórz je z menedżera roota). Backend to
  `module/helper.sh` (dispatcher) i `module/worker.sh` (odłączony silnik).
- Natywne pliki binarne znajdują się w `module/bin/<abi>/` i są tworzone przez CI
  (`.github/scripts/build_bin.sh`); zwykle nie przebudowujesz ich ręcznie.

## Konwencje

- **Każdy plik źródłowy** (`.sh`, `.js`, `.css`, `.html`, `.svg`, `.yml`) zaczyna się od
  nagłówka banera projektu (skopiuj go z dowolnego istniejącego pliku). Bez wyjątków.
- **Kod i komentarze po angielsku.** Komentarze trzymaj minimalne i tylko tam, gdzie potrzeba.
- **Bez em-dash ani en-dash**; zawsze używaj zwykłego łącznika `-`.
- WebUI to **vanilla JS** (jeden `scripts.js`); bez frameworków. Rozmawiaj z rootem tylko przez
  opakowanie `helper(verb, args)` i escapuj każdą interpolowaną wartość.
- **Nigdy nie osłabiaj** prawdziwej funkcji (np. zachowania SELinux/uid/gid/trybów).
- Akcje mutujące (restore, delete) muszą prosić o potwierdzenie i zapisywać log audytu.

## Internacjonalizacja (i18n)

- Ciągi UI znajdują się w `module/webroot/lang/`. Angielski to kanoniczne rozwiązanie awaryjne
  (`en.js` + `en.json`); pozostałe 20 języków to `<code>.json`.
- Aby dodać lub zmienić ciąg: edytuj `en.js` **oraz** `en.json`, a następnie zaktualizuj każdy
  `<code>.json`. Dotknięcie widocznej etykiety oznacza aktualizację **wszystkich** plików językowych i
  **wszystkich** `README.<code>.md`.
- Tłumaczenia to zwykły JSON, świetny pierwszy wkład. Zobacz listę języków w
  `module/webroot/i18n.js`.

## Commity i PR-y

- Trzymaj PR-y skupione. Opisz co i dlaczego.
- Podpisz swoje commity (DCO): `git commit -s` (dodaje `Signed-off-by:`).
- CI musi pozostać zielone. Bądź życzliwy w recenzjach, zobacz [CODE_OF_CONDUCT.md](pl-CODE_OF_CONDUCT).

## Dobre pierwsze zadania

Szukaj etykiet `good first issue` i `help wanted`. Tłumaczenia, dokumentacja, nowe
gotowe ustawienia miejsc docelowych `rclone` i dopieszczanie WebUI to świetne punkty startowe.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane; zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
