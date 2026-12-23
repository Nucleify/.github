<p align="right"><a href="README.md">English</a> | <strong>Polski</strong></p>

<div align="center">
  <img src="https://nucleify.io/logo-transparent.webp" width="96" alt="Nucleify" />
  <h1>Nucleify</h1>
  <p><strong>Zachowaj produkt. Zmigruj framework.</strong></p>
  <p>Deterministyczny, formalnie weryfikowany kompilator, który przenosi istniejące aplikacje między Vue, Nuxt, React, Next.js, Svelte, Solid i Astro - 1:1, bez ręcznego przepisywania.</p>

  <p>
    <a href="https://nucleify.io/pl/strona-glowna">Strona główna</a> •
    <a href="https://docs.nucleify.io/pl/docs/getting-started/introduction">Dokumentacja</a> •
    <a href="https://cli.nucleify.io">CLI</a> •
    <a href="https://play.nucleify.io">Playground</a> •
    <a href="https://cli.nucleify.io/support">Macierz wsparcia</a> •
    <a href="https://nucleify.io/pl/wycena">Wycena</a>
  </p>
</div>

---

<div align="center">
  <a href="https://nucleify.io/nucleify_explainer_pl.mp4">
    <img src="img/explainer_pl.webp" width="720" alt="Obejrzyj film o Nucleify (01:00)" />
  </a>
  <p><a href="https://nucleify.io/nucleify_explainer_pl.mp4"><strong>▶ Obejrzyj z dźwiękiem (01:00)</strong></a></p>
</div>

---

## Jak to działa

Każdy dialekt źródłowy jest parsowany do jednej, wersjonowanej **Core IR** (obecnie `0.1.0`), a z niej emitowany jest idiomatyczny kod frameworka docelowego. Nie ma osobnych translatorów dla każdej pary ani warstwy runtime:

```txt
Twoja aplikacja (Vue / Nuxt / React / Next / Svelte / Solid / Astro)
      │  parse
      ▼
   Core IR 0.1.0  ──  formalnie wyspecyfikowana w Coq
      │  emit
      ▼
idiomatyczny kod docelowy - bez runtime Nucleify, bez vendor lock-in
```

- **Deterministycznie** - te same dane wejściowe zawsze dają ten sam wynik. Diffy są powtarzalne i łatwe do review, w przeciwieństwie do przepisywania przez AI.
- **1:1** - przed konwersją nie trzeba przepisywać kodu do `*.nuc.tsx`, robić refaktoryzacji do `shared_modules` ani wdrażać tokenów Nucleify.
- **Cała aplikacja, nie tylko komponenty** - szablony, stan, routing i struktura projektu.
- **Zero runtime** - wynik niczego nie importuje z Nucleify i nie łączy się z serwerami Nucleify.

---

## Wspierane frameworki i wersje

| Framework | Wersje | Zakres | Uwagi |
|---|---|---|---|
| **Vue** | 3 | `^3.3.0` | SFC, `<script setup>`, Composition API, dyrektywy |
| **Nuxt** | 3 | `^3.8.0` | auto-importy, routing plikowy, middleware |
| **React** | 18, 19 | `^18.0.0`, `^19.0.0` | hooki, JSX |
| **Next.js** | 14, 15 | `^14.0.0`, `^15.0.0` | App Router |
| **Svelte** | 4, 5 | `^4.0.0`, `^5.0.0` | dialekt Svelte 4 (`on:click`, `export let`) oraz runy Svelte 5 |
| **Solid** | 1 | `^1.8.0` | sygnały, `<Show>` / `<For>` / `<Switch>` |
| **Astro** | 4, 5 | `^4.0.0`, `^5.0.0` | wyspy (`client:load` / `visible` / `idle`) |

### Macierz migracji

Wiersze to źródło, kolumny to cel. **GA** oznacza wersję ogólnodostępną, zweryfikowaną w runtime. **Częściowo** oznacza konwersję z udokumentowanymi lukami.

| Z \ Na | Vue / Nuxt | React / Next | Svelte | Solid | Astro |
|---|:-:|:-:|:-:|:-:|:-:|
| **Vue / Nuxt** | - | GA | GA | GA | Częściowo |
| **React / Next** | GA | React 18 ↔ 19, Next 14 ↔ 15: GA | GA | GA | Częściowo |
| **Svelte** | GA | GA | 4 ↔ 5: GA | GA | Częściowo |
| **Solid** | GA | GA | GA | - | Częściowo |
| **Astro** | GA | GA | GA | GA | 4 ↔ 5: Częściowo |

Vue i Nuxt mają wspólny dialekt, tak samo React i Next.js, więc macierz traktuje każdą z tych par jak jedną rodzinę. Podbicia wersji głównych wewnątrz rodziny (React 18 → 19, Next 14 → 15, Svelte 4 → 5) są kompilowane tak samo jak każda inna para.

**Pokrycie funkcji według źródła:** Vue / Nuxt 65, React / Next 59, Svelte 54, Solid 51, Astro 50 funkcji. Pochodzą one z katalogu 111 funkcji: dyrektywy, formularze, stan, kompozycja, host, style i inne. W każdej wspieranej parze każda pokryta funkcja ma najwyższy poziom dowodu, `FORMAL+PARSE`. Dowolną parę, aż do pojedynczych funkcji, sprawdzisz w [macierzy wsparcia](https://cli.nucleify.io/support).

**Znane luki (wszystkie cele):**

- `<KeepAlive>` i `<Teleport>` / portale są rozwijane, a ich dzieci emitowane bezpośrednio.
- Scoped styles trafiają do osobnego pliku CSS/SCSS obok komponentu, a nie do natywnych atrybutów scoped frameworka.

**Astro jako cel działa częściowo:** konwersja produktu osadza komponenty jako wyspy bez zdarzeń DOM. Przenośny emit `.astro` zachowuje zdarzenia i stan, żeby aplikację dało się później zmigrować ponownie.

---

## Weryfikacja formalna w Coq

Rdzeń kompilatora ma równoległą formalizację w **Coq (Gallina)**. Są w niej zamodelowane Core IR, semantyka denotacyjna i emit dla każdej rodziny dialektów. Emit napisany w TypeScript jest porównywany z referencją w Gallinie przez fixtury zgodności.

**Co jest udowodnione.** Dla funkcji `F` i dialektu docelowego `T`:

```coq
(* SemPreserve: emisja drzewa Core nie zmienia jego znaczenia *)
forall n env, denote_T (emit_T n) env = denote_node n env

(* + parse: na fragmencie funkcji sparsowanie wyemitowanego kodu zwraca to samo drzewo *)
forall n, Frag_F n -> parse_T (emit_T n) = Some n
```

**Poziomy dowodu** widoczne w macierzy wsparcia:

| Poziom | Znaczenie |
|---|---|
| `FORMAL+PARSE` | SemPreserve oraz `parse ∘ emit = id` na indukcyjnie zdefiniowanym fragmencie, potwierdzone testami property-based i fixturami składni produkcyjnej |
| `FORMAL` | SemPreserve w Gallinie oraz fixtury zgodności |
| `UNIT` | wyłącznie testy adapterów i testy jednostkowe |
| `ALGEBRA` | tabele macierzy są zgodne z wygenerowanymi snapshotami - bez twierdzeń semantycznych |

**Jak pilnujemy uczciwości:**

- Około 200 plików źródłowych w Gallinie, podzielonych na kernel niezależny od frameworków, wspólne traity, emit per rodzina (Vue, Svelte, Solid, Astro, JSX) i silnik orkiestracji.
- Negatywny zestaw „counter” (około 5 tys. linii) dowodzi, co **musi się nie udać**, np. niepoprawny parse albo nieobsługiwany kształt drzewa.
- CI przebudowuje dowody i blokuje zmiany, jeśli katalog formalny rozjedzie się z publiczną macierzą wsparcia.
- Bramka audytowa degraduje funkcję z `FORMAL+PARSE` do `FORMAL`, gdy tylko zabraknie wymaganego lematu, fragmentu albo fixtury.

**Czego wprost nie twierdzimy:** poprawności Twojej logiki biznesowej, runtime'ów frameworków (schedulery, VDOM, hydracja), zachowania przeglądarki, bezpieczeństwa XSS surowego HTML (`v-html`, `dangerouslySetInnerHTML`, `{@html}`, `set:html`), identyczności białych znaków, treści własnych akcji i dyrektyw, semantyki bibliotek store (Pinia, Zustand, Redux) ani pełnego routingu plikowego i RSC.

---

## Ekosystem

| | |
|---|---|
| [**Nucleify CLI**](https://cli.nucleify.io) | `nuc emit` - interaktywny shell: wybierasz źródło, cel, ścieżkę lub URL repozytorium i katalog wyjściowy. Licencja per zespół. |
| [**Playground**](https://play.nucleify.io) | Napisz przenośny komponent w przeglądarce i zobacz obok siebie jego wersje w Vue, React, Svelte, Solid i Astro. |
| [**Dokumentacja**](https://docs.nucleify.io/pl/docs/getting-started/introduction) | Kompilator, CLI, FAQ migracji, monorepo (PL / EN). |
| [**Nucleify**](https://github.com/Nucleify/Nucleify) | Publiczne monorepo: web + admin w Nuxt, dokumentacja w Astro, `shared_modules`, Supabase. |
| [**nucleify-ui**](https://github.com/Nucleify/nucleify-ui) | Web Components w Lit 3 z tree-shakingiem i typowanymi tokenami designu. |

```bash
npm install -g @nucleify/cli
nuc emit                     # interaktywnie: źródło → cel → ścieżka → wynik
```

---

## Współpraca

| | |
|---|---|
| **Zespoły produktowe** | Pilotaż „pod klucz”: my konwertujemy, Ty akceptujesz odbiór. Orientacyjne widełki (USD netto): **S** $5–8k · **M** $8–14k · **L** $14–20k · **XL** $20k+ - [cennik](https://nucleify.io/pl/cennik) |
| **Agencje** | Licencja na samodzielne migracje albo partnerstwo: Ty prowadzisz klienta, my robimy migrację techniczną - [dla agencji](https://nucleify.io/pl/agencje) |
| **Odbiór** | Aplikacja buduje się w docelowym frameworku, uzgodnione widoki działają, a Twoje testy są uruchamiane i raportowane |
| **Bezpieczeństwo** | Najpierw NDA, dostęp read-only ograniczony w czasie, bez sekretów, infrastruktura w UE, kopie usuwane w ciągu 30 dni, on-premise na życzenie - [bezpieczeństwo](https://nucleify.io/pl/bezpieczenstwo) |

Zacznij od [wyceny w 4 pytaniach](https://nucleify.io/pl/wycena). Nie potrzebujemy kodu i odpowiadamy w 1 dzień roboczy.

<div align="center">
  <br />
  <sub>Nucleify · ul. Gospodarcza 24/25, 20-213 Lublin · KRS 0001147827 · <a href="mailto:business@nucleify.io">business@nucleify.io</a></sub>
</div>
