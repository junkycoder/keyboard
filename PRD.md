# Product Requirement Document (PRD)

## Název projektu: Hybrid Custom Keyboard Engine
**Verze:** 1.0  
**Status:** Koncept / Návrh architektury  
**Autor:** [Vaše Jméno/Firma]  

---

## 1. Cíl projektu (Vision & Goals)
Cílem projektu je vytvořit platformu pro iOS, která uživatelům umožní používat plně přizpůsobitelnou softwarovou klávesnici. 

Hlavním byznysovým a vývojářským cílem je **maximalizovat rychlost vývoje a změn**. Toho bude dosaženo hybridní architekturou: administrace, konfigurace a pokročilá správa obsahu budou vyvíjeny ve webových technologiích (HTML/JS/CSS přes Capacitor.js), zatímco samotné tělo klávesnice bude vysoce optimalizovaný, datově řízený nativní iOS komponent (Swift).

### Hlavní přínosy:
*   **Flexibilita:** Změna rozvržení nebo obsahu klávesnice nevyžaduje rekompilaci nativního kódu.
*   **Uživatelská hodnota:** Rychlý přístup k vlastním textům, makrům, vyhledávání a multimédiím (náhledy fotek/souborů) přímo z klávesnice.
*   **Bezpečnost a stabilita:** Striktní dodržení paměťových limitů iOS, aby klávesnice nepadala.

---

## 2. Architektura systému (High-Level Architecture)

Systém se skládá ze dvou oddělených procesů, které komunikují přes sdílené úložiště:

1.  **Container App (Hlavní aplikace):** Běží na Capacitor.js. Slouží jako konfigurátor, správce obsahu, editor maker a správce importovaných souborů/fotek.
2.  **Keyboard Extension (Klávesnice):** Nativní iOS proces (Swift). Načítá konfiguraci a data ze sdíleného úložiště a vykresluje UI.
3.  **App Group Storage:** Sdílený prostor (`UserDefaults` + sdílený adresář na disku) přístupný pro oba procesy.

---

## 3. Funkční požadavky (Functional Requirements)

### 3.1 Hlavní aplikace (Capacitor.js Container App)
*   **REQ-1.1: Průvodce aktivací:** Krok za krokem návod pro uživatele, jak klávesnici povolit v nastavení iOS a jak zapnout „Plný přístup" (Full Access).
*   **REQ-1.2: Správce rozvržení (Layout Editor):** Webové rozhraní pro definici tlačítek, textových maker a kategorií (tabů).
*   **REQ-1.3: Import médií a souborů:** Možnost nahrát do aplikace fotky nebo dokumenty, které chce mít uživatel dostupné v klávesnici.
*   **REQ-1.4: Synchronizace dat:** Ukládání konfigurace do App Group (`group.com.fakana.mykeyboard`) tak, aby je klávesnice okamžitě viděla.

### 3.2 Rozšíření klávesnice (iOS Native Keyboard Extension)
*   **REQ-2.1: Dynamické vykreslení:** Klávesnice se po otevření sestaví dynamicky podle JSON konfigurace uložené v App Group.
*   **REQ-2.2: Systémová tlačítka:** Klávesnice musí obsahovat funkční tlačítko se symbolem zeměkoule pro přepínání mezi klávesnicemi (vyžadováno Applem).
*   **REQ-2.3: Textový vstup:** Kliknutí na textové/makro tlačítko vloží text do cílové aplikace pomocí `textDocumentProxy`.
*   **REQ-2.4: Vlastní vyhledávací řádek (Input View):** Integrovaný `UISearchBar` přímo v horní liště klávesnice pro filtrování maker/souborů. Během psaní do vyhledávače se focus přepne interně do klávesnice.
*   **REQ-2.5: Náhledy médií (Media Previews):** Zobrazení mřížky s lehkými miniaturami (thumbnails) importovaných fotek a souborů.
*   **REQ-2.6: Kopírování do Schránky (Clipboard Copy):** Po kliknutí na náhled souboru/fotky se data zkopírují do `UIPasteboard.general` a uživateli se zobrazí vizuální výzva k vložení (Paste).

---

## 4. Nefunkční požadavky (Non-Functional Requirements)

*   **NREQ-3.1: Paměťový limit (RAM):** Nativní klávesnice nesmí v žádném okamžiku překročit **30 MB RAM** (ideální cíl je pod 20 MB), aby nedocházelo k jejímu ukončování systémem iOS.
*   **NREQ-3.2: Výkon miniatury:** Obrázky v klávesnici musí být předgenerované z hlavní aplikace v nízkém rozlišení (max 150x150 px), aby se šetřila RAM a CPU.
*   **NREQ-3.3: Kompatibilita:** Podpora iOS 15.0 a novější.
*   **NREQ-3.4: Offline funkčnost:** Klávesnice musí fungovat plně offline na základě lokálně nacachovaných dat z hlavní aplikace.

---

## 5. Uživatelské scénáře (User Stories)

1.  **Správa obsahu:** Jako uživatel si v hlavní aplikaci vytvořím makro `[Předmět: Faktura]` a uložím ho. Otevřu iMessage, přepnu na svou klávesnici, vidím nové tlačítko, kliknu na něj a text se vloží.
2.  **Práce se souborem:** Jako uživatel si v aplikaci uložím PDF s ceníkem. V e-mailovém klientovi na iPhonu otevřu klávesnici, vyhledám „ceník", kliknu na náhled. Klávesnice oznámí „Zkopírováno". Podržím prst v těle e-mailu a dám „Vložit". PDF se přiloží jako příloha.

---

## 6. Omezení a rizika (Constraints & Risks)

| Riziko | Dopad | Mitigace |
| :--- | :--- | :--- |
| **Překročení RAM (Crash)** | Kritický | Klávesnice nepoužívá těžké `WKWebView`. UI je vykresleno nativně (`UIStackView`/`UICollectionView`), data se předávají jako lehký JSON. |
| **Odmítnutí v App Store** | Vysoký | Musí být striktně implementováno tlačítko pro přepnutí klávesnice a jasně vysvětlena nutnost „Plného přístupu" (Full Access) uživateli. |
| **Nemožnost přímého vložení obrázku** | Střední | Uživatelské rozhraní klávesnice musí obsahovat jasný onboarding/tooltips vysvětlující princip „Klikni pro zkopírování -> Podrž pro vložení". |

---

## 7. Plán fází vývoje (Phased Roadmap)

### Fáze 1: MVP (Minimum Viable Product)
*   Zprovoznění Capacitor projektu a iOS Targetu pro klávesnici.
*   Nastavení App Groups a úspěšné předání statického pole textů z webu do Swiftu.
*   Základní nativní UI (řada tlačítek) v klávesnici, které vkládá text.

### Fáze 2: Vyhledávání a Správa
*   Implementace dynamického Layout Editoru ve webové aplikaci.
*   Přidání `UISearchBar` do nativní klávesnice a filtrace textů na straně Swiftu.

### Fáze 3: Média a Soubory
*   Implementace importu souborů/fotek v Capacitoru (generování thumbů).
*   Zobrazení mřížky s náhledy v klávesnici a integrace s `UIPasteboard`.
