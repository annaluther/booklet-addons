# Kurvenintegrale und Mehrfachintegrale in Bewegung

Begleitmaterial zum Mathe-2-Booklet, Sprint 3. Jede Abbildung lässt sich starten, anhalten und verändern. Die Zahlen werden live aus den Formeln berechnet.

[Kurvenintegral im Vektorfeld](#kurven)[Doppelintegral als Volumen](#volumen)[Maschinenbau: Rohrquerschnitt](#rohr)

## Arbeit entlang eines Weges: Kurvenintegral im Vektorfeld

Ein Bauteil wird von *A*(1|0) nach *B*(0|1) bewegt. In jedem Augenblick zählt nur der Anteil der Kraft F in Bewegungsrichtung ṙ: das Skalarprodukt *F*·*ṙ*. Aufsummiert ergibt das die Arbeit *W* = ∫ *F*·d*s* = ∫ *F*(*r*(*t*))·*ṙ*(*t*) d*t*. Die Spur färbt sich blau, wo das Feld mitschiebt, und rot, wo es bremst.

### Kraftfeld

### Weg von A nach B

**0,00**Parameter t

**0,00**F·ṙ im Moment

**0,00**Arbeit bisher W(t)

### Arbeit am Ziel, alle Wege im Vergleich

## Doppelintegral als Volumen: Säulen, Schnitte und der Satz von Fubini

Aufgabe aus dem Booklet: ∫−11∫03 *x*²*e**y* d*x* d*y*. Das Rechteck wird in *n*×*n* Zellen zerlegt, über jeder Zelle steht eine Säule mit der Höhe des Funktionswerts in der Zellmitte. Die Summe der Säulenvolumen nähert das Integral an. **Schnittweise** zeigt Fubini: Erst wird jeder Streifen mit festem *y* aufsummiert (inneres Integral, Schnittfläche *A*(*y*)), dann die Streifen nacheinander (äußeres Integral).

Zellen pro Richtung: **8**

**0**Säulensumme

**21,15**exakt 9(e − 1/e)

**0**Abweichung

### Schnittfläche A(y) = ∫₀³ x² ey dx = 9 ey

Die Fläche unter A(y) ist wieder das Volumen. Die Reihenfolge der Integration ist egal, weil über ein Rechteck integriert wird.

## Maschinenbau: Warum Wellen und Rahmen aus Rohr sind

Wie stark sich ein Träger oder eine Welle durchbiegt, bestimmt das Flächenträgheitsmoment *Ix* = ∬ *y*² d*A* des Querschnitts (Durchbiegung ∝ 1/(*E*·*I*)). In Polarkoordinaten wird der Kreisring zum Rechteck: *y* = *r* sin φ, d*A* = *r* d*r* dφ. Die Animation füllt die Zellen und summiert ihre Beiträge; dunkle Zellen liegen weit von der Biegeachse und zählen am meisten.

Wandstärke s bei Außendurchmesser 60 mm: **5 mm**

**0**Summe y²·r·dr·dφ in cm⁴

**0**exakt π/4 (R₂⁴ − R₁⁴) in cm⁴

**0**Fläche A in cm² (∝ Masse)

### Gleiche Masse, andere Form

Ix = ∫02π∫R₁R₂ r² sin²φ · r dr dφ = ¼(R₂⁴ − R₁⁴) · ∫02π sin²φ dφ = π/4 (R₂⁴ − R₁⁴)

Beispielwerte: Kran mit m = 200 kg und Schwenkradius r = 3 m; Rohr mit Außendurchmesser 60 mm. Alle übrigen Zahlen sind aus den Aufgaben des Booklets „Mathe 2, Sprint 3“ abgeleitet.