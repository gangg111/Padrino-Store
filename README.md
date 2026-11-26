<p align="center">
  <img src="app/sce_sys/pic0.png" alt="Padrino Store" width="100%">
</p>

<p align="center">
  <b>Katalog gier, który trafia prosto na Twoje PS5: bez PC, bez kombinowania.</b>
</p>

<p align="center">
  <a href="https://github.com/B4ckd0orl/Padrino-Store/releases/latest"><img src="https://img.shields.io/github/v/release/B4ckd0orl/Padrino-Store?style=for-the-badge&label=release&labelColor=1e1e1e&color=e09f3e" alt="Najnowsze wydanie" width="170"></a>
  <a href="https://github.com/B4ckd0orl/Padrino-Store/releases"><img src="https://img.shields.io/github/downloads/B4ckd0orl/Padrino-Store/total?style=for-the-badge&label=downloads&labelColor=1e1e1e&color=e09f3e" alt="Łączna liczba pobrań" width="185"></a>
  <a href="https://github.com/B4ckd0orl/Padrino-Store/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/B4ckd0orl/Padrino-Store/build.yml?branch=main&style=for-the-badge&label=build&labelColor=1e1e1e&color=e09f3e" alt="Stan kompilacji" width="160"></a>
</p>

<p align="center">
  <a href="https://github.com/B4ckd0orl/Padrino-Store/releases/latest/download/PadrinoStore.exfat"><img src="https://img.shields.io/badge/Pobierz-PadrinoStore.exfat-e09f3e?style=for-the-badge&labelColor=1e1e1e&color=1e1e1e" alt="Pobierz PadrinoStore.exfat" width="400"></a>
  <br>
  <sub>Obraz do instalacji przez ShadowMount+ · Dostępny też <a href="https://github.com/B4ckd0orl/Padrino-Store/releases/latest/download/update-app.zip"><b>update-app.zip</b></a> do instalacji jako folder</sub>
</p>

### Co to jest

Padrino Store to aplikacja homebrew na PS5, która działa jak sklep z grami: przeglądasz katalog ponad 2400 tytułów z okładkami, ocenami i filtrami i pobierasz je prosto na dysk konsoli. Bez pośredniczącego PC, bez dodatkowych kroków.

### Funkcje

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Ponad 2400 gier</b><br>
      Katalog z okładkami, ocenami Metacritic, rozmiarem i filtrami według platformy, stanu i gatunku. Wybór redakcji i cotygodniowe wyróżnienia.
    </td>
    <td width="50%" valign="top">
      <b>Natywne pobieranie</b><br>
      Prosto na dysk wewnętrzny albo USB. Prędkość na żywo, wykresy aktywności, pauza i wznawianie oraz kolejka z priorytetami.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Wiele serwerów z zapasem</b><br>
      Każda gra ma kilka źródeł. Gdy jedno padnie, aplikacja sama próbuje następnego.
    </td>
    <td width="50%" valign="top">
      <b>Ulubione i wyszukiwanie</b><br>
      Trwała lista życzeń, historia wyszukiwań i sprzątanie plików z karty Pliki.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>17 języków</b><br>
      Español, English, Deutsch, Français, Português (Brasil i Portugal), русский, 日本語, 中文 (uproszczony i tradycyjny), العربية, हिन्दी, Bahasa Indonesia, Italiano, فارسی, اردو i Bangla.
    </td>
    <td width="50%" valign="top">
      <b>Aktualizacja w aplikacji</b><br>
      Gdy wyjdzie nowa wersja, aplikacja Cię powiadomi. Stukasz Install, aplikacja sama się zamyka i masz już nową wersję. Działa przy instalacji z obrazu i jako folder.
    </td>
  </tr>
</table>

### Wymagania

- **PS5 z jailbreakiem**, na którym działa
  **[ShadowMount+](https://github.com/drakmor/ShadowMountPlus)** (do instalacji z obrazu `.exfat`),
  albo dostęp przez FTP do `/data/` (do instalacji jako folder).
- **Pendrive sformatowany w exFAT** (tylko dla metody z obrazem).

### Instalacja

Wybierz metodę w zależności od tego, jak chcesz instalować:

<details>
<summary><b>Metoda A: obraz .exfat przez ShadowMount+ (zalecana)</b></summary>

<br>

1. **Pobierz `PadrinoStore.exfat`** z
   [najnowszego wydania](https://github.com/B4ckd0orl/Padrino-Store/releases/latest).
   To jedyny plik, którego potrzebujesz: nie rozpakowuj go i nie zmieniaj mu rozszerzenia.

2. **Skopiuj go na pendrive exFAT**, do folderu o nazwie dokładnie `homebrew`
   w katalogu głównym dysku:

   ```text
   Pendrive
   └── homebrew
       └── PadrinoStore.exfat
   ```

3. **Podłącz pendrive do PS5.** ShadowMount+ sam wykryje plik, zamontuje go
   i zainstaluje; po zakończeniu pokaże powiadomienie.

4. **Otwórz Padrino Store z ekranu głównego.**

> [!TIP]
> Wolisz FTP? Wgraj plik `.exfat` na dysk konsoli, również do folderu
> `homebrew`: `/data/homebrew/PadrinoStore.exfat`.

</details>

<details>
<summary><b>Metoda B: folder przez FTP</b></summary>

<br>

1. **Pobierz `update-app.zip`** z
   [najnowszego wydania](https://github.com/B4ckd0orl/Padrino-Store/releases/latest).

2. **Połącz się przez FTP** z PS5 i przejdź do `/data/homebrew/`.

3. **Rozpakuj tam archiwum zip.** Ma powstać folder `PPSA99059` z plikiem `eboot.bin`:

   ```text
   /data/homebrew/
   └── PPSA99059/
       ├── eboot.bin
       ├── sce_sys/
       ├── data/
       └── ...
   ```

4. **Otwórz Padrino Store z ekranu głównego** (albo ze swojego launchera homebrew).

</details>

### Aktualizacje

Ręcznie instalujesz ją tylko raz. Potem, gdy wyjdzie nowa wersja, aplikacja powiadomi Cię
o tym kilka sekund po starcie:

1. Otworzy się okno z listą zmian. Stuknij **Install**.
2. Aplikacja pobierze paczkę, sprawdzi ją i nadpisze nią starą wersję.
3. Sama się zamknie. Otwórz ją ponownie i masz już nową wersję.

Działa tak samo przy instalacji z obrazu i jako folder. Potrzeba około **600 MB wolnego
miejsca** na dysku, na którym jest zainstalowana.

### Funkcje wewnętrzne

- **Kopia zapasowa**: wyeksportuj listę życzeń, historię wyszukiwań i ulubione do pliku JSON; zaimportujesz je w dowolnej chwili w Ustawienia → Dane.
- **Limit prędkości**: ustaw w Ustawieniach górną granicę pobierania, żeby zostawić pasmo innym urządzeniom.
- **Interfejs konsoli**: przeprojektowane Pobieranie i Ustawienia z kartami, animacjami i panelem aktywności na żywo.

### Rozwiązywanie problemów

<details>
<summary><b>Nie widzę ikony na ekranie głównym</b></summary>

<br>

- Upewnij się, że **ShadowMount+ działa** (przy starcie pokazuje swoje powiadomienie).
- Folder musi nazywać się **`homebrew`**, małymi literami, i leżeć w **katalogu głównym** pendrive'a.
- Sprawdź, czy plik kończy się na **`.exfat`**: jeśli Twój PC ukrywa rozszerzenia, mógł Ci
  zostać `PadrinoStore.exfat.zip`, a taki plik się nie zainstaluje.
- Odczekaj minutę: ShadowMount+ czeka, aż plik skończy się kopiować, zanim go zamontuje.

</details>

<details>
<summary><b>Zainstalowałem jako folder i nie startuje</b></summary>

<br>

- Sprawdź, czy folder nazywa się **`PPSA99059`** (a nie `update-app` ani inaczej).
- Upewnij się, że **`eboot.bin`** leży w katalogu głównym tego folderu, a nie w podkatalogu.
- Sprawdź uprawnienia: FTP musi skopiować pliki z prawem odczytu i zapisu.

</details>

<details>
<summary><b>Padrino Store się otwiera, ale strona się nie ładuje</b></summary>

<br>

- Zwykle to uszkodzona albo niepełna kopia **`PadrinoStore.exfat`**. Usuń plik z folderu
  `homebrew` **oraz** ikonę z ekranu głównego (jak wyżej) i pobierz go ponownie
  z [najnowszego wydania](https://github.com/B4ckd0orl/Padrino-Store/releases/latest).
- Skopiuj go jeszcze raz przez **PS5Upload** (albo metodą, której używasz) i sprawdź, czy rozmiar
  pliku zgadza się z podanym na GitHubie.

</details>

<details>
<summary><b>Po aktualizacji dalej widzę starą wersję</b></summary>

<br>

Nowa wersja jest już zainstalowana, ale konsola wciąż ma w pamięci starą.
**Uruchom konsolę ponownie** i otwórz aplikację jeszcze raz.

</details>

<details>
<summary><b>Aktualizacja mówi, że brakuje miejsca</b></summary>

<br>

Paczka pobiera się obok zainstalowanej aplikacji: zwolnij około 600 MB na tym dysku i spróbuj ponownie.
Gdy to się zdarzy, nic jeszcze nie zostało zmienione.

</details>

<details>
<summary><b>Jak ją odinstalować?</b></summary>

<br>

**Z obrazu**: **najpierw** usuń `PadrinoStore.exfat` z folderu `homebrew`, a potem
usuń ikonę z ekranu głównego. W odwrotnej kolejności ShadowMount+ znów znajdzie plik
i przywróci ikonę.

**Jako folder**: usuń folder `PPSA99059` z `/data/homebrew/`, a potem ikonę.

</details>

### Zbuduj sam

<details>
<summary><b>Struktura repozytorium</b></summary>

<br>

| Folder / plik | Zawartość |
| --- | --- |
| `app/` | Aplikacja: JSX, stan, zasoby, dane katalogu i `app.json` (title id `PPSA99059`) |
| `ps5-react/` | Framework, na którym działa |
| `packaging/make-exfat.sh` | Składa obraz exFAT instalowany przez ShadowMount+ |
| `.github/workflows/build.yml` | Kompilacja w CI |

</details>

<details>
<summary><b>CI</b></summary>

<br>

CI działa na `ubuntu-24.04` z clang 18. **Każdy push do `main`** automatycznie buduje
i publikuje wydanie: tag to `v1.<run_number>` (zawsze rosnący), a wydanie
zawiera `PadrinoStore.exfat`, `update.zip` (obraz) i `update-app.zip` (folder).

Możesz też ręcznie uruchomić kompilację z **Actions → Run workflow**, wybierając
dowolną gałąź (przydatne do szybkich poprawek bez ruszania `main`).

</details>

<details>
<summary><b>Kompilacja lokalna</b></summary>

<br>

Na dowolnym Linuksie z pakietami z workflow (`clang-18`, `llvm-18`, `cmake`,
`ninja-build`, `nodejs`, `npm`, `zlib1g-dev`, `build-essential`, `pkg-config`, `unzip`,
`curl`, `exfatprogs` oraz Pillow z `ps5-react/requirements.txt`):

```sh
cd ps5-react
python3 tools/build_ps5.py --app-dir ../app --llvm /usr/bin
sudo ../packaging/make-exfat.sh dist/PPSA99059 ../PadrinoStore.exfat
```

Obraz to wolumin exFAT z folderem aplikacji w katalogu głównym, klastrami 64 KiB
i etykietą `PADRINO`.

</details>

<p align="center">
  <img src="app/sce_sys/icon0.png" width="72" alt="Padrino Store">
</p>

<p align="center">
  <sub>Padrino Store to niekomercyjny projekt homebrew, niepowiązany z Sony Interactive Entertainment
  i niepopierany przez tę firmę. PlayStation i PS5 są znakami towarowymi Sony Interactive
  Entertainment.</sub>
</p>
