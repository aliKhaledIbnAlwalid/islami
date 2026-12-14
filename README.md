# Islami

An Islamic app built with Flutter: Quran, Hadith, Quran radio and a tasbeeh counter, in Arabic and English, with light and dark themes.

## Features

- **Quran** - browse suras by name and read the full text from local files, no connection needed
- **Hadith** - a collection of hadith with a reading screen for each
- **Quran radio** - stream reciters
- **Tasbeeh** - a counter for dhikr
- **Arabic and English** with RTL support, switchable while the app runs
- **Light and dark themes**, remembered between sessions

## Stack

Flutter · Provider · shared_preferences · flutter_localizations

## Project structure

```
lib/
  home/
    Quran/     sura list, sura details, sura names
    Hadeth/    hadith list and reading screen
    Radio/     streaming radio
    Tasbeh/    dhikr counter
  providers/   theme and app config state
  Setteings/   theme and language bottom sheets
  l10n/        app_ar.arb, app_en.arb
assets/files/  Quran and Hadith text
```

## Run

```bash
flutter pub get
flutter run
```

## License

MIT. See [LICENSE](LICENSE).
