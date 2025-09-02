
Wir bauen ein **simples Blog-CMS**, bei dem du Beiträge erstellen (vereinfacht: als Daten speichern) und anzeigen kannst. Fokus liegt auf der Nutzung von TypeScript in verschiedenen Teilen der Anwendung.

**Projektaufbau:**

1. **Projekt aufsetzen:** Next.js mit TypeScript und Tailwind CSS.
2. **Datenmodell definieren:** Wie sieht ein Blogbeitrag aus? Wir definieren die Struktur mit TypeScript.
3. **Beispieldaten erstellen:** Ein paar Blogbeiträge als JavaScript/TypeScript-Objekte.
4. **Datenabruf (Liste):** Alle Beiträge auf der Startseite anzeigen (Server Components Data Fetching).
5. **Komponente für Beitragsvorschau:** Eine Komponente, die einen einzelnen Beitrag in der Liste darstellt (Props-Typisierung).
6. **Dynamische Seite für Einzelansicht:** Eine Seite für jeden Beitrag (Dynamische Routen, Data Fetching).
7. **Komponente für Beitragsdetails:** Eine Komponente, die den vollständigen Beitrag anzeigt (Props-Typisierung).
8. **(Optional) API-Route:** Eine einfache API-Route, die Beiträge zurückgibt (API Route Typisierung).
9. **(Optional) Einfaches State Management:** Ein Beispiel für lokalen State mit TypeScript (z. B. für Filter oder Suche).
10. **Styling:** Grundlegendes Styling mit Tailwind CSS.

Legen wir los!

---

**Schritt 1: Projekt aufsetzen**

Wir verwenden `create-next-app`, um ein neues Next.js-Projekt mit TypeScript und Tailwind CSS zu erstellen.

Öffne dein Terminal und führe den folgenden Befehl aus:

Bash

```
npx create-next-app@latest mein-nextjs-blog --typescript --tailwind --eslint --app # Wähle 'Yes' für alle Fragen (App Router, ESLint, Tailwind, src directory)
```

- `mein-nextjs-blog`: Der Name deines Projekts. Du kannst ihn anpassen.
- `--typescript`: Sagt Next.js, dass wir TypeScript verwenden möchten.
- `--tailwind`: Richtet Tailwind CSS automatisch ein.
- `--eslint`: Richtet ESLint für Code-Qualität ein (gute Praxis mit TS).
- `--app`: Verwendet den neueren App Router, der besser mit modernen React Features und Server Components harmoniert.

Navigiere in das Projektverzeichnis:

Bash

```
cd mein-nextjs-blog
```

Jetzt hast du ein funktionierendes Next.js-Projekt mit TypeScript und Tailwind. Die Hauptdateien für deine Anwendung liegen im `src/app` Ordner.

**Schritt 2: Datenmodell definieren**

Wie sehen unsere Blogbeiträge aus? Wir erstellen ein TypeScript `interface`, um die Struktur zu beschreiben. Interfaces sind ideal, um die Form von Objekten festzulegen.

Erstelle einen Ordner `src/types` und darin eine Datei `src/types/post.ts`.

TypeScript

```TypeScript
// src/types/post.ts

/**
 * TypeScript: Definieren eines Interfaces für die Struktur eines Blogbeitrags.
 * Interfaces sind ein Vertrag, der festlegt, welche Eigenschaften ein Objekt haben muss
 * und welchen Typ diese Eigenschaften haben. Dies hilft uns, Fehler zu erkennen,
 * wenn wir versuchen, auf Eigenschaften zuzugreifen, die nicht existieren, oder
 * den falschen Datentyp zu verwenden.
 */
export interface Post {
  id: string; // Eine eindeutige ID für den Beitrag
  slug: string; // Ein lesbarer Identifier für die URL (z.B. "mein-erster-beitrag")
  title: string; // Der Titel des Beitrags
  content: string; // Der HTML-Inhalt des Beitrags (vereinfacht als String)
  author: string; // Der Name des Autors
  date: string; // Das Veröffentlichungsdatum (wir nutzen String für Einfachheit, Date könnte auch verwendet werden)
  excerpt?: string; // Eine kurze Zusammenfassung (das '?' macht diese Eigenschaft optional)
  category?: string; // Optional: Eine Kategorie für den Beitrag
}
```

**Schritt 3: Beispieldaten erstellen**

Statt einer Datenbank nutzen wir für den Anfang einfache JavaScript-Objekte, die wir exportieren. Diese Objekte müssen unserem gerade definierten `Post`-Interface entsprechen.

Erstelle einen Ordner `src/data` und darin eine Datei `src/data/posts.ts`.

TypeScript

```TypeScript
// src/data/posts.ts

import { Post } from '@/types/post'; // TypeScript: Importieren unseres Post-Interfaces

/**
 * TypeScript: Wir definieren ein Array von Objekten.
 * Durch die Angabe `: Post[]` sagen wir TypeScript, dass dieses Array
 * NUR Objekte vom Typ 'Post' enthalten darf.
 * Wenn wir hier ein Objekt erstellen würden, das nicht dem Post-Interface entspricht
 * (z.B. eine Eigenschaft vergessen oder einen falschen Typ verwenden),
 * würde TypeScript uns sofort einen Fehler anzeigen.
 */
export const samplePosts: Post[] = [
  {
    id: '1',
    slug: 'erster-beitrag',
    title: 'Mein erster Next.js Blogbeitrag mit TypeScript',
    content: '<p>Hallo Welt! Dies ist mein erster Blogbeitrag in meinem neuen CMS.</p>',
    author: 'Dein Name',
    date: '2023-10-27',
    excerpt: 'Ein kurzer Überblick über meinen ersten Beitrag.',
    category: 'Webentwicklung',
  },
  {
    id: '2',
    slug: 'typescript-vorteile',
    title: 'Vorteile von TypeScript in Next.js',
    content: '<p>TypeScript bringt viele Vorteile, besonders in größeren Projekten...</p>',
    author: 'Dein Name',
    date: '2023-11-01',
    excerpt: 'Warum TypeScript eine gute Wahl für Next.js ist.',
    category: 'Programmierung',
  },
  {
    id: '3',
    slug: 'styling-mit-tailwind',
    title: 'Schnelles Styling mit Tailwind CSS',
    content: '<p>Tailwind ermöglicht schnelles und konsistentes Styling direkt im Markup...</p>',
    author: 'Dein Name',
    date: '2023-11-05',
    excerpt: 'Einführung in die Nutzung von Tailwind.',
    category: 'Webdesign',
  },
];

/**
 * TypeScript: Eine einfache Funktion, um alle Posts zurückzugeben.
 * Wir typisieren den Rückgabewert als `Promise<Post[]>`, da Datenabruf oft asynchron ist,
 * auch wenn wir hier nur ein lokales Array zurückgeben.
 */
export const getPosts = async (): Promise<Post[]> => {
  // In einem echten Projekt würdest du hier eine Datenbank oder ein API aufrufen.
  // Die 'await' Simulation macht es realistischer für zukünftige Erweiterungen.
  await new Promise((resolve) => setTimeout(resolve, 100)); // Kleine Verzögerung simulieren
  return samplePosts;
};

/**
 * TypeScript: Eine Funktion, um einen einzelnen Post anhand seines Slugs zu finden.
 * Der Parameter 'slug' ist vom Typ string.
 * Der Rückgabewert ist vom Typ `Post | undefined`.
 * `undefined` wird zurückgegeben, falls kein Post mit dem gegebenen Slug gefunden wird.
 * TypeScript hilft uns später, diesen Fall korrekt zu behandeln.
 */
export const getPostBySlug = async (slug: string): Promise<Post | undefined> => {
  await new Promise((resolve) => setTimeout(resolve, 100)); // Kleine Verzögerung simulieren
  return samplePosts.find(post => post.slug === slug);
};

/**
 * TypeScript: Eine Funktion, um alle Slugs zurückzugeben. Nützlich für die
 * statische Generierung von Seiten (`generateStaticParams` im App Router).
 * Rückgabetyp: Ein Array von Objekten, von denen jedes eine 'slug'-Eigenschaft vom Typ string hat.
 */
export const getPostSlugs = async (): Promise<{ slug: string }[]> => {
    await new Promise((resolve) => setTimeout(resolve, 100)); // Kleine Verzögerung simulieren
    return samplePosts.map(post => ({ slug: post.slug }));
};
```

**Schritt 4: Datenabruf und Anzeige der Post-Liste auf der Startseite**

Im App Router können wir Daten direkt in Server Components abrufen.

Bearbeite die Datei `src/app/page.tsx`.

TypeScript

```TypeScript
// src/app/page.tsx

import Link from 'next/link'; // Für Links zu den einzelnen Posts
import { getPosts } from '@/data/posts'; // TypeScript: Importieren unserer getPosts-Funktion
import { Post } from '@/types/post'; // TypeScript: Importieren des Post-Interfaces
import PostCard from '@/components/PostCard'; // TypeScript: Importieren der PostCard Komponente (erstellen wir gleich)

/**
 * TypeScript: Eine Server Component. Im App Router sind Komponenten standardmäßig Server Components.
 * Server Components können asynchron sein (`async` Keyword) und Daten direkt abrufen.
 * Der Rückgabetyp ist ein Promise, das JSX-Elemente rendert.
 */
export default async function Home() {
  // TypeScript: Ruft die getPosts-Funktion auf, die ein Promise<Post[]> zurückgibt.
  // TypeScript weiß, dass 'posts' nach dem await ein Array von Post-Objekten ist.
  const posts: Post[] = await getPosts(); // Explizite Typisierung ist optional, aber klar

  return (
    <main className="container mx-auto px-4 py-8">
      <h1 className="text-4xl font-bold mb-8 text-center">Aktuelle Blogbeiträge</h1>

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {/* TypeScript: Die map-Funktion iteriert über das 'posts' Array,
            das TypeScript als 'Post[]' kennt.
            TypeScript weiß daher, dass jedes 'post'-Element im Loop vom Typ 'Post' ist.
            Dadurch bekommen wir Autovervollständigung und Typ-Sicherheit beim Zugriff
            auf post.title, post.slug, etc. */}
        {posts.map((post: Post) => ( // Explizite Typisierung im map-Callback ist optional, aber hilft der Klarheit
          // TypeScript: Die PostCard Komponente erwartet Props vom Typ Post.
          // TypeScript prüft hier, ob das 'post'-Objekt alle notwendigen
          // Eigenschaften des Post-Interfaces hat, bevor es an PostCard übergeben wird.
          <PostCard key={post.id} post={post} />
        ))}
      </div>
    </main>
  );
}
```

**Schritt 5: Komponente für Beitragsvorschau (PostCard)**

Wir erstellen eine wiederverwendbare Komponente für die Anzeige eines einzelnen Beitrags in der Liste. Hier typisieren wir die Props.

Erstelle einen Ordner `src/components` und darin die Datei `src/components/PostCard.tsx`.

TypeScript

```TypeScript
// src/components/PostCard.tsx

import Link from 'next/link';
import { Post } from '@/types/post'; // TypeScript: Importieren des Post-Interfaces

/**
 * TypeScript: Definieren eines Interfaces für die Props unserer PostCard Komponente.
 * Diese Komponente benötigt ein einzelnes 'post'-Objekt, das dem 'Post'-Interface entspricht.
 */
interface PostCardProps {
  post: Post; // TypeScript: Die Prop 'post' MUSS vom Typ 'Post' sein.
}

/**
 * TypeScript: Definieren der PostCard Komponente als React Funktionale Komponente.
 * Durch `: React.FC<PostCardProps>` sagen wir React und TypeScript, dass diese
 * Komponente die Props empfängt, die im PostCardProps-Interface definiert sind.
 * Alternativ und oft empfohlen im modernen React/TS:
 * `const PostCard = ({ post }: PostCardProps) => { ... }`
 */
const PostCard: React.FC<PostCardProps> = ({ post }) => {
  return (
    <div className="border p-6 rounded-lg shadow-lg bg-white">
      {/* TypeScript: Da die 'post'-Prop vom Typ 'Post' ist,
          weiß TypeScript, dass post.title und post.slug existieren und strings sind.
          Das ermöglicht Autovervollständigung und verhindert Tippfehler. */}
      <h2 className="text-2xl font-semibold mb-2">
        {/* Link zur Detailseite des Beitrags. Wir nutzen den Slug. */}
        <Link href={`/posts/${post.slug}`} className="hover:underline text-blue-600">
          {post.title}
        </Link>
      </h2>
      <p className="text-gray-600 text-sm mb-4">
        Von {post.author} am {post.date}
        {/* TypeScript: Die 'category'-Eigenschaft ist optional (siehe Post-Interface).
            Wir prüfen, ob sie existiert, bevor wir sie anzeigen. TypeScript hilft uns hier,
            indem es uns sagt, dass post.category vom Typ 'string | undefined' ist. */}
        {post.category && ` in ${post.category}`}
      </p>
      {/* TypeScript: Die 'excerpt'-Eigenschaft ist optional.
          Wir prüfen, ob sie existiert. */}
      {post.excerpt && <p className="text-gray-700">{post.excerpt}</p>}
      <Link href={`/posts/${post.slug}`} className="mt-4 inline-block text-blue-500 hover:text-blue-700">
        Weiterlesen &rarr;
      </Link>
    </div>
  );
};

export default PostCard;
```

**Schritt 6: Dynamische Seite für Einzelansicht**

Wir erstellen eine dynamische Route, um für jeden Beitrag eine eigene Seite zu haben, z. B. `/posts/erster-beitrag`.

Erstelle einen Ordner `src/app/posts/[slug]` und darin die Datei `src/app/posts/[slug]/page.tsx`.

Im App Router können wir `generateStaticParams` verwenden, um Next.js mitzuteilen, welche Pfade (Slugs) statisch generiert werden sollen. Dann holen wir die Daten für den spezifischen Slug in der `page.tsx` selbst (wenn sie als Server Component gerendert wird).

TypeScript

```TypeScript
// src/app/posts/[slug]/page.tsx

import { getPostBySlug, getPostSlugs } from '@/data/posts'; // TypeScript: Import der Datenfunktionen
import { Post } from '@/types/post'; // TypeScript: Import des Post-Interfaces
import PostDetail from '@/components/PostDetail'; // TypeScript: Import der Detail Komponente (erstellen wir gleich)
import { notFound } from 'next/navigation'; // Hilfsfunktion für 404 Seiten

/**
 * TypeScript: Definieren des Typs für die Parameter, die diese dynamische Seite erhält.
 * Im App Router kommen dynamische Segmente (hier '[slug]') als Eigenschaften im `params`-Objekt an.
 * Der Typ des `slug` ist ein string.
 */
interface PostPageProps {
  params: {
    slug: string; // TypeScript: Das dynamische Segment '[slug]' ist vom Typ string
  };
}

/**
 * TypeScript: generateStaticParams Funktion.
 * Wird zur Build-Zeit ausgeführt, um eine Liste aller möglichen `params`-Objekte zu generieren.
 * Next.js erstellt dann für jedes dieser Objekte eine statische Seite.
 * Wir typisieren den Rückgabewert als Array von Objekten, die die Struktur der params haben.
 */
export async function generateStaticParams() {
  // TypeScript: getPostSlugs gibt uns { slug: string }[] zurück. generateStaticParams erwartet genau dieses Format.
  const slugs = await getPostSlugs();
  return slugs;
}


/**
 * TypeScript: Die Page Component für die Einzelansicht eines Posts.
 * Sie ist eine Server Component und kann daher Daten direkt abrufen.
 * Die Props sind vom Typ 'PostPageProps', den wir oben definiert haben.
 * TypeScript stellt sicher, dass wir auf params.slug zugreifen können.
 */
export default async function PostPage({ params }: PostPageProps) {
  const { slug } = params; // TypeScript: TypeScript weiß, dass 'slug' ein string ist.

  // TypeScript: Ruft die getPostBySlug Funktion auf.
  // TypeScript weiß, dass 'post' vom Typ 'Post | undefined' sein wird.
  const post: Post | undefined = await getPostBySlug(slug); // Explizite Typisierung ist optional, aber klar

  // TypeScript: Prüfen, ob der Post gefunden wurde.
  // Falls nicht, rufen wir die next/navigation notFound Funktion auf, die eine 404 Seite rendert.
  if (!post) {
    notFound(); // Next.js eigene 404 Seite
  }

  // TypeScript: Wenn der Post gefunden wurde, übergeben wir das getypte 'post' Objekt an die PostDetail Komponente.
  // TypeScript prüft, ob das 'post' Objekt dem von PostDetail erwarteten Typ (Post) entspricht.
  return (
    <main className="container mx-auto px-4 py-8">
        {/* Wir übergeben das gefundene und getypte Post-Objekt an die Detail-Komponente */}
        <PostDetail post={post} />
    </main>
  );
}

// (Optional) Metadaten für die Seite typisieren - gut für SEO
import type { Metadata } from 'next'

// TypeScript: Definieren des Typs für die generateMetadata Funktion Props
interface GenerateMetadataProps {
    params: {
        slug: string
    }
    // searchParams: { [key: string]: string | string[] | undefined } // Falls Suchparameter relevant wären
}

/**
 * TypeScript: generateMetadata Funktion zum Generieren von Metadaten basierend auf dem Inhalt.
 * Wird auf dem Server zur Build- oder Request-Zeit ausgeführt.
 * Wir typisieren die Props und den Rückgabetyp.
 */
export async function generateMetadata(
    { params }: GenerateMetadataProps,
    // parent: ResolvingMetadata // Falls wir Metadaten vom Layout übernehmen wollten
  ): Promise<Metadata> {
    // read route params
    const slug = params.slug

    // fetch data
    // TypeScript: Wir wissen, dass post vom Typ 'Post | undefined' ist
    const post = await getPostBySlug(slug)

    // Falls Post nicht gefunden, Standard-Metadaten zurückgeben
    if (!post) {
        return {
            title: 'Post nicht gefunden',
        }
    }

    // generate metadata based on post data
    // TypeScript: Wir wissen, dass post existiert und vom Typ 'Post' ist
    return {
        title: post.title,
        description: post.excerpt || `Details zu "${post.title}"`, // Fallback, falls excerpt fehlt
        // Weitere Metadaten wie Keywords, Open Graph etc. hier hinzufügen
    }
}
```

**Schritt 7: Komponente für Beitragsdetails**

Eine einfache Komponente zur Anzeige des vollständigen Beitragsinhalts. Wieder typisieren wir die Props.

Erstelle die Datei `src/components/PostDetail.tsx`.

TypeScript

```TypeScript
// src/components/PostDetail.tsx

import React from 'react'; // Wichtig, wenn JSX verwendet wird
import { Post } from '@/types/post'; // TypeScript: Import des Post-Interfaces

/**
 * TypeScript: Definieren eines Interfaces für die Props unserer PostDetail Komponente.
 * Diese Komponente benötigt ein einzelnes 'post'-Objekt vom Typ 'Post'.
 */
interface PostDetailProps {
  post: Post; // TypeScript: Die Prop 'post' MUSS vom Typ 'Post' sein.
}

/**
 * TypeScript: Definieren der PostDetail Komponente als React Funktionale Komponente.
 * Wir empfangen die Props vom Typ 'PostDetailProps'.
 */
const PostDetail: React.FC<PostDetailProps> = ({ post }) => {
  return (
    <article className="prose lg:prose-xl mx-auto bg-white p-8 rounded-lg shadow-lg">
      {/* TypeScript: Wir greifen auf Eigenschaften des getypten 'post'-Objekts zu.
          TypeScript stellt sicher, dass diese Eigenschaften existieren und den richtigen Typ haben. */}
      <h1 className="text-4xl font-bold mb-4">{post.title}</h1>
      <p className="text-gray-600 text-sm mb-6">
        Von {post.author} am {post.date}
        {/* TypeScript: Wieder die optionale Kategorie prüfen */}
        {post.category && ` in ${post.category}`}
      </p>
      {/* TypeScript: post.content ist vom Typ string. Wir nutzen dangerouslySetInnerHTML,
          da unser content einfacher HTML-String ist. Vorsicht bei echtem User-Input! */}
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
};

export default PostDetail;
```

