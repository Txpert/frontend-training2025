
**Schritt 1: Erstellen Sie einen Header-Component**

Erstellen Sie eine neue Datei, z.B. `components/Header.js`. Dies wird der Ort für Ihren Navigations-Header.



```JavaScript
// components/Header.js
import { useState } from 'react'; // Benötigen wir für den Zustand des Menüs
import Link from 'next/link'; // Für die Navigation
// Importieren Sie hier Ihr Logo oder Titel, falls vorhanden

export default function Header() {
  // Zustand, um zu verfolgen, ob das mobile Menü geöffnet ist oder nicht
  const [isOpen, setIsOpen] = useState(false);

  // Funktion zum Umschalten des Menü-Zustands
  const toggleMenu = () => {
    setIsOpen(!isOpen);
  };

  return (
    <header className="bg-gray-800 text-white p-4">
      <div className="container mx-auto flex justify-between items-center">
        {/* Ihr Logo oder Titel */}
        <Link href="/" className="text-xl font-bold">
          Mein Logo/Titel
        </Link>

        {/* Burger Icon (wird auf mittleren Bildschirmen versteckt) */}
        <button onClick={toggleMenu} className="md:hidden focus:outline-none">
          {/* Ein einfaches Icon, z.B. 3 Linien */}
          <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4 6h16M4 12h16m-7 6h7"></path>
          </svg>
        </button>

        {/* Navigationslinks (werden auf kleinen Bildschirmen versteckt, auf mittleren Bildschirmen sichtbar) */}
        {/* Auf kleinen Bildschirmen (isOpen = true) wird das Menü absolut positioniert */}
        <nav className={`
          md:flex md:items-center md:space-x-6
          ${isOpen ? 'block absolute top-16 left-0 w-full bg-gray-800 p-4' : 'hidden'}
        `}>
          <Link href="/shop" className="block md:inline-block mt-2 md:mt-0 hover:text-gray-300">
            Shop
          </Link>
          <Link href="/kontakt" className="block md:inline-block mt-2 md:mt-0 hover:text-gray-300">
            Kontakt
          </Link>
          <Link href="/musik" className="block md:inline-block mt-2 md:mt-0 hover:text-gray-300">
            Musik
          </Link>
          <Link href="/info" className="block md:inline-block mt-2 md:mt-0 hover:text-gray-300">
            Info
          </Link>
        </nav>
      </div>
    </header>
  );
}
```

**Schritt 2: Erläuterung des Codes**

- `useState(false)`: Wir initialisieren den Zustand `isOpen` auf `false`, was bedeutet, dass das Menü standardmäßig geschlossen ist.
- `toggleMenu`: Diese Funktion ändert den Zustand von `isOpen` bei jedem Klick auf das Burger-Icon.
- `md:hidden`: Diese Tailwind-Klasse versteckt das Burger-Icon auf Bildschirmen der Größe "medium" und größer. Auf kleineren Bildschirmen ist es standardmäßig sichtbar.
- `md:flex md:items-center md:space-x-6`: Diese Klassen sorgen dafür, dass die Navigationslinks auf mittleren Bildschirmen (und größer) nebeneinander als Flexbox angezeigt werden, vertikal zentriert sind (`items-center`) und einen Abstand zwischen den Links haben (`space-x-6`).
- `${isOpen ? '...' : '...'}`: Dies ist bedingtes Styling mit JavaScript-Template-Literalen.
    - `isOpen ? 'block absolute top-16 left-0 w-full bg-gray-800 p-4'`: Wenn `isOpen` `true` ist (Menü geöffnet), werden die Navigationslinks als `block` angezeigt (vertikal untereinander), absolut positioniert, nehmen die volle Breite ein, haben den gleichen Hintergrund wie der Header und erhalten Padding.
    - `: 'hidden'`: Wenn `isOpen` `false` ist (Menü geschlossen), werden die Navigationslinks auf kleinen Bildschirmen versteckt.
- `block md:inline-block mt-2 md:mt-0`: Diese Klassen sorgen dafür, dass jeder Link auf kleinen Bildschirmen einen eigenen Block einnimmt (untereinander) mit einem oberen Rand (`mt-2`), während er auf mittleren Bildschirmen inline angezeigt wird (`md:inline-block`) ohne oberen Rand (`md:mt-0`).

**Schritt 3: Verwenden Sie den Header-Component in Ihrer Anwendung**

Importieren Sie nun den `Header`-Component in Ihre Seiten oder Ihre Layout-Datei (falls Sie eine globale Layout-Struktur haben). Platzieren Sie ihn typischerweise am Anfang Ihres Hauptinhalts.

Zum Beispiel in Ihrer `page.js`:

JavaScript

```JavaScript
// pages/page.js oder app/page.js (je nach Router)
import Header from '@/components/Header'; // Pfad anpassen
import Footer from '@/components/Footer';
import Hero from '@/components/Hero';
// ... andere Imports

export default function Home() {
  // ... Ihr bestehender Code für den useRouter Hook etc.

  return (
    <div>
      <Header /> {/* Fügen Sie den Header hier ein */}
      <Hero />
      <section className=" /* Ihre bestehenden Klassen */ ">
        <div className="
          grid
          grid-cols-1
          md:grid-cols-3 {/* Responsive Grid für die Karten */}
          gap-4
          p-4
          py-12
        ">
          {/* Ihre FeatureCard Komponenten hier */}
          <FeatureCard ... />
          <FeatureCard ... />
          {/* ... */}
        </div>
      </section>
      <Footer />
    </div>
  );
}
```

**Schritt 4: Testen Sie das Menü**

Starten Sie Ihren Next.js-Entwicklungsserver (`npm run dev` oder `yarn dev`).

- **Auf einem großen Bildschirm:** Sie sollten das Logo/den Titel links und die Navigationslinks rechts sehen. Das Burger-Icon sollte nicht sichtbar sein.
- **Auf einem kleinen Bildschirm (Fenster verkleinern oder mobile Geräte-Simulation im Browser):** Sie sollten das Logo/den Titel links und das Burger-Icon rechts sehen. Die Navigationslinks sollten versteckt sein.
- **Klicken Sie auf das Burger-Icon auf einem kleinen Bildschirm:** Die Navigationslinks sollten nun untereinander sichtbar werden. Ein erneuter Klick sollte sie wieder verstecken.

Dies ist eine grundlegende Implementierung. Sie können sie erweitern, indem Sie:

- Das Burger-Icon animieren, wenn das Menü geöffnet/geschlossen wird (z. B. die Linien in ein "X" verwandeln).
- Das Menü schließen, wenn ein Link angeklickt wird.
- Übergänge für das Ein- und Ausblenden des Menüs hinzufügen.
- Achten Sie auf Barrierefreiheit (ARIA-Attribute).

Probieren Sie diese Schritte aus, und passen Sie die Tailwind-Klassen und Farben nach Ihren Wünschen an!