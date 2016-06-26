(WIP)

- Klassen für Lokalisierung ist vor allem im Paket `System-Localization`
- einzelne Strings können theoretisch über `'lorem ipsum' translated` in die jeweilige, gerade aktive Sprache übersetzt werden
- Exporter/Importer für GetText-Dateien (siehe https://de.wikipedia.org/wiki/GNU_gettext) unter `GetText-Editor`
- in Klasse Locale kann theoretisch über `currentPlatform` die derzeitige Sprache abgefragt werden, die gibt aber nur die Standardsprache zurück
- -> ![determineLocale](http://i.imgur.com/2jl5vml.png)
- `LanguageEditor` kann theoretisch genutzt werden, um einzelne Strings zu übersetzen, startet aber noch mit der Fehlermeldung, dass `InternalTranslator` noch nicht initialisiert sei...
- derzeitige Sprache kann über `Locale switchTo: (Locale isoLanguage: 'de')` gesetzt werden
- Ordner für jeweilige Sprachen können theoretisch über `InternalTranslator directoryForLanguage: 'de' country: nil create: true` abgefragt (und bei Bedarf angelegt) werden (gibt man jedoch einen Wert für `country` an oder versucht das Anlegen über `directoryForLocaleID:create:`, so erhält man einen NullPointerException, weil Fehler im Quellcode...)
- -> ![fehrlerhafter Code](http://imgur.com/boejh8k.png)
- -> (ist `isoCountry` nicht `nil`, dann wird `languageDir` nicht initialisiert...)
- Ablage der Sprachdateien eigentlich über `Contents/Resources/prefs/locale/{de,...}`