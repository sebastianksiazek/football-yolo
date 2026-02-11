# Football Vision (YOLO) — Players, Referees & Possession Time

Projekt computer vision oparty o YOLO do analizy meczu piłkarskiego z nagrania (broadcast / wide cam).
Na ten moment skupiam się na:
- rozpoznawaniu zawodników,
- rozpoznawaniu sędziów,
- estymacji czasu posiadania piłki przez drużyny.

---

## Co robi model / pipeline

### 1) Detekcja obiektów (YOLO)
Model wykrywa na każdej klatce m.in.:
- **player** (zawodnik)
- **referee** (sędzia)

Wyjściem są bounding boxy + confidence.

### 2) Śledzenie (tracking)
Detekcje są łączone w tracki (ID obiektu w czasie), żeby:
- stabilizować wyniki,
- liczyć statystyki per zawodnik / per drużyna,

### 3) Przypisanie do drużyn (team assignment)
Zawodnicy są przypisywani do drużyn na podstawie cech wizualnych (np. kolor koszulki / dominujące barwy w ROI),
z uwzględnieniem filtrów stabilizujących (żeby pojedyncza klatka nie zmieniała drużyny).

### 4) Posiadanie piłki (possession)
Czas posiadania jest liczony jako suma czasu, w którym „posiadaczem” jest dana drużyna.
W praktyce posiadanie wyznaczam heurystycznie na podstawie:
- najbliższego zawodnika do piłki (jeśli piłka jest wykrywana),
- lub proxy posiadania (np. najbliższy zawodnik do miejsca zdarzenia / kierunku akcji), jeśli piłka nie jest stabilna,
- oraz warunków przejścia (histereza / minimalny czas przejęcia), aby uniknąć skakania posiadania co klatkę.

---

## Co pokazuję na overlayu (HUD)
- znaczniki/łuki pod obiektami (zawodnicy, sędzia),
- bieżące liczniki posiadania (czas lub %),
- wskaźniki „dominacji terytorialnej” / metryki stref (w planie / częściowo).

---
