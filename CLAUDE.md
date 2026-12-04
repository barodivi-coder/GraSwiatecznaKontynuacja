# Wiercańska Gra Świąteczna — przewodnik dla AI i dla człowieka

Prosta gra 3D (three.js r128, bez bundlera) o traktorze. Pliki: `index.html`, `game.js` (~13 tys. linii, cały kod gry), `style.css`, `bilety-podglad.jpg` (obrazek finału poziomu 5, nie ruszać).

## ZASADY PRACY (przeczytaj najpierw)
1. **Nigdy nie pisz gry od zera i nie przepisuj całych plików.** Edytuj `game.js` małymi zmianami (str_replace / diff). Jeśli nie masz `game.js` i `index.html`, **poproś o nie** zamiast tworzyć własną wersję.
2. Nowy poziom = **jeden własny blok kodu** w `game.js` + kilka wpisów w istniejących miejscach (lista niżej). Nie zmieniaj logiki innych poziomów.
3. Żadnych nowych bibliotek, plików ani zewnętrznych assetów. Modele rób z prostych brył (`THREE.BoxGeometry`, `CylinderGeometry`) i materiału `toonMat(0xRRGGBB)`.
4. Teksty w grze po polsku, styl dialogów: `'Imię: kwestia'`.
5. Po zmianie zwiększ numer `?v=` przy `game.js` w `index.html` (cache). Przy zmianie CSS także przy `style.css`.
6. Odpowiedź: pokaż tylko zmienione fragmenty + 3–5 zdań podsumowania + co sprawdzić ręcznie.
7. Uwaga na `let`/`const` zadeklarowane niżej w pliku: nie wołaj ich z kodu wykonywanego przy ładowaniu strony (TDZ). Funkcje wołane z `startRun`/pętli gry są bezpieczne.

## Jak dodać NOWY POZIOM N (checklista — wzoruj się na poziomie 7: `startHay7Level`)
1. `LEVELS` — dodaj `{ id: N, name: '…', icon: '🎄' }`.
2. `LEVEL_UNLOCK_DATES` — dodaj `N: [rok, miesiąc, dzień]`. **Bez daty poziom jest ukryty i niedostępny.** Lista poziomów, pasek „Ukończono X / Y” i zapis postępu biorą się z tych dat automatycznie.
3. `LEVEL_HUD` (opcjonalnie) — `N: { label: 'Zebrane …', max: 5, hideLives: true }` (etykieta licznika, X/max, ukrycie ikon żyć). Brak wpisu = domyślny HUD z życiami.
4. Napisz blok `// POZIOM N: …` tuż przed komentarzem `// ---------- Start wybranego poziomu (poziom > 1) ----------`, z funkcjami:
   - `startXxxLevel()` — ustawia świat (kopiuj początek z `startHay7Level`: flagi planszy, `clearItems()`, `clearArenaItems()`, `removeMarten()`, pozycja traktora, `score = 0`), spawnuje obiekty poziomu i pokazuje dialog `showDialogueModal([...], onComplete)`.
   - `resetXxx()` — usuwa z `scene` wszystko, co poziom stworzył (restart poziomu musi być czysty).
   - `updateXxx(dt, t)` — na początku `if (currentRunLevel !== N) return;`.
5. Podłącz w 3 miejscach (każde ma komentarz „NOWY POZIOM”/wzór poziomu 7):
   - `applyLevelStart(id)` — `else if (id === N) { startXxxLevel(); }`
   - `startRun(...)` — obok `resetHay7();` dodaj `resetXxx();`
   - pętla `animate()` — obok `updateHay7(dt, t);` dodaj `updateXxx(dt, t);`
6. Koniec poziomu: `showDayDone(N)` (ekran „Dzisiejsza praca wykonana!”, zapisuje ukończenie). Poziom 5 ma osobny finał z biletami — nie kopiuj go.
7. Test: w poziomie 1 wpisz na klawiaturze `planszaN` (np. `plansza12`) — startuje poziom N z pominięciem daty.

Ukryte, nieskończone poziomy 30 (prasowanie siana) i 31 (zbieranie siana) nie mają daty. Numery 8–29 są wolne dla nowych poziomów.

## Istniejące poziomy
1 sprzątanie łąki (kot = życia, zbieranie przedmiotów) · 2 ujeżdżalnia · 3 łapanie renifera (klatka na przyczepkę, kuna/renifer) · 4 lepienie bałwana (lemiesz, minigra narzędzi) · 5 odśnieżanie łąki + finał z biletami · 6 bramka dla reniferów (zbieranie drewna, budowa bramki) · 7 siano dla reniferów (5 kostek na przyczepkę, rozładunek przy bramce od zewnątrz).

## Mapa świata (współrzędne three.js: x, z; y = góra)
- Łąka reniferów/plansza: x −30…30, z −30 (`PLAY_Z_MIN`)…20 (`PLAY_Z_MAX`). Droga leży dla z > 20. Ogrodzenie na z = 20; brama 1 w x −30…−20 (`GATE1_X_MIN/MAX`, środek `GATE6_CENTER`); po poziomie 6 zabudowana (`gate1Sealed`, `gate6Group`).
- Dom i parking: ok. x −160…−122, z −26…16. Przyczepka startowa: `TRAILER_START` (−133.5, −20.5). Lemiesz `BLADE_START`. Traktor w poziomach > 1 zwykle startuje w ok. (−125, −8).
- Kolizje: `FARM_BLOCKERS`, `bodyPushAt(x, z, yaw, [[0,0,r]])`; wolne miejsce na obiekt: `gate6SpotFree(x, z)`.

## Przydatne gotowe elementy (nie dubluj, używaj)
- Dialog modalny (pauzuje grę, SPACJA/tap): `showDialogueModal(['Imię: tekst', …], onComplete)`.
- Dymek: `showSpeech(tekst, ms)`. Podpowiedź na dole: `setHint(tekst, pokazPrzycisk, gotowe)` / `hideHint()`.
- Przyczepka: `startHitchPhase()` (pokazuje strzałkę/podpowiedź, klawisz P, minigra ze słowem), `trailerPhase` (`'parked'|'awaiting'|'hitched'`), `hitchStage`, `trailerBodyCenter()`, `trailer` (kostki/ładunek dodawaj przez `trailer.add(mesh)`, podłoga skrzyni y≈0.76, z −1.5…−3.9, szer. 1.7). W `doHitchTrailer` poziom 7 przejmuje etap przez `hay7OnHitched()` — nowy poziom z przyczepką zrób analogicznie (dopisz `if (currentRunLevel === N) { … return; }`).
- Lemiesz: `startBladePhase`, `bladePhase`. Strzałka-wskaźnik: `bladeArrow` (pozycja + `visible`).
- Renifery na łące: `gate6SpawnDeer()` (sprzątane przez `resetGateLevel`; `updateGateLevel` działa dla poziomów 6 i 7).
- Koniec dnia: `showDayDone(N)`; zapis ukończenia `markLevelDone(N)`.
- Życia/kot/`gameOver` dotyczą poziomu 1 (kot w `updateItems`). W innych poziomach nie ma kota — nie licz żyć.
- Restart poziomu (menu pauzy / game over) wywołuje `startRun(currentRunLevel)`: wszystko, co poziom stworzył, musi dać się wyczyścić w `resetXxx()`.

## Gotowy prompt na nowy poziom (wklej razem z game.js, index.html, CLAUDE.md)
> Przeczytaj CLAUDE.md i trzymaj się go. Dodaj POZIOM N: <opis>. Data odblokowania: <d.m.rrrr>. Wzoruj się na poziomie 7 (`startHay7Level`). Edytuj tylko potrzebne fragmenty `game.js`, nie przepisuj plików. Pokaż same zmiany i co sprawdzić.
