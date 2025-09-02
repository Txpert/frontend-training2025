

**Die Lösung:**

Sie können die Anzahl der Spalten für verschiedene Bildschirmgrößen definieren. Standardmäßig (für kleine Bildschirme) setzen Sie 1 Spalte und definieren dann bei einem bestimmten Breakpoint (z. B. `md` für mittlere Bildschirme) 3 Spalten.

Ändern Sie die Klasse auf dem umschließenden `div` wie folgt:

HTML

``` HTML
<div className="
  grid
  grid-cols-1       {/* Standardmäßig 1 Spalte auf kleinen Bildschirmen */}
  md:grid-cols-3    {/* Ab mittleren Bildschirmen (md) 3 Spalten */}
  gap-4
  p-4
  py-12
">
  {/* Ihre FeatureCard Komponenten hier */}
  <FeatureCard ... />
  <FeatureCard ... />
  {/* ... */}
</div>
```

**Erklärung:**

- `grid-cols-1`: Diese Klasse wird standardmäßig angewendet, d.h. auf den kleinsten Bildschirmen und auf allen, für die keine spezifischere Anweisung existiert. Die Karten stehen untereinander.
- `md:grid-cols-3`: Dies ist ein responsiver Präfix. Es bedeutet "ab der Bildschirmgröße 'medium' und größer, setze die Spalten auf 3".

Sie können auch andere Breakpoints wie `sm:` (small), `lg:` (large), `xl:` (extra large) verwenden, je nachdem, bei welcher Bildschirmgröße der Umbruch von einer auf drei Spalten stattfinden soll. `md` ist oft ein guter Ausgangspunkt.

Ersetzen Sie einfach die bestehende `grid-cols-3`-Klasse in Ihrem `div` durch `grid-cols-1 md:grid-cols-3`.