# SLIKE SA ZAVRŠENE INSTALACIJE – Veb Aplikacija

Responzivna veb aplikacija namenjena terenskim inženjerima i izvođačima radova za brzo online popunjavanje dokumentacije **„SLIKE SA ZAVRŠENE INSTALACIJE“** (slajdovi 1–21, pozicije fotografija 1–88 i *Zapisnik o demontaži uređaja za napajanje*) i direktan izvoz u **PowerPoint (`.pptx`)** i **A4 Landscape PDF**.

---

## Glavne funkcionalnosti

- **Kompletna struktura prezentacije (21 slajd / 7 sekcija):**
  1. *Naslovna strana* (Site ID, Site Name, datum, inženjer/izvođač, upravljanje aktivnim slajdovima)
  2. *Kabinet* (pozicije 1–9)
  3. *Trase i Labele* (pozicije 10–20, uz odvojene slajdove za Stub i Rooftop)
  4. *RRU Jedinice* (pozicije 21–56, za RRU #1–#12, donju stranu i uzemljenje)
  5. *Antene po sektorima* (pozicije 57–80, Sektori #1–#4)
  6. *Lokacija i Kran* (pozicije 81–88)
  7. *Zapisnik o demontaži uređaja za napajanje* (opšti podaci, ispravljački sistem, akumulatorske baterije i potpisi za Telekom Srbija i Izvođača)
- **Direktan izvoz u PowerPoint (`.pptx`) i PDF:**
  - **PPTX Export:** Klikom na dugme **PPTX** aplikacija direktno u pregledaču generiše i preuzima pravi `.pptx` fajl (`16:9` format) sa svim aktivnim slajdovima, fotografijama (sa očuvanim odnosom stranica) i tabelama zapisnika — spreman za dalje uređivanje u PowerPoint-u ili LibreOffice Impress-u.
  - **PDF Export:** Klikom na dugme **PDF** generiše se čist **A4 Landscape** dokument spreman za čuvanje kao PDF ili štampu.
  - **Standardizovano imenovanje fajlova:** Svi izvezeni fajlovi (`.pptx`, `.pdf` i `.json`) automatski dobijaju naziv u formatu:  
    `[Site ID] - [Site Name] - SLIKE SA ZAVRŠENE INSTALACIJE`
- **Direktno fotografisanje i višestruki unos iz galerije:**
  - Dugme **Kamera / Slikaj** direktno pokreće zadnju kameru na mobilnom telefonu.
  - Dugme **Galerija** podržava selektovanje **više slika odjednom** — prva slika ulazi u izabrano polje, a ostale se automatski raspoređuju u naredna slobodna polja po numeričkom redosledu.
  - Ugrađena rotacija fotografija za `90°`, zamena ili brisanje pojedinačne slike.
- **Automatska kompresija fotografija (`1280px`):**
  - Sve učitane fotografije se automatski optimizuju u pregledaču (`max 1280px`, JPEG kvalitet `0.75`), što štedi memoriju telefona i ubrzava generisanje `.pptx` i `.pdf` fajlova.
- **Offline rad (`IndexedDB`):**
  - Svi unosi i fotografije se automatski čuvaju u lokalnoj bazi pregledača (`IndexedDB`), tako da podaci ostaju sačuvani i nakon osvežavanja stranice ili prekida interneta.
- **Timski rad na terenu (`Backup`, `Učitaj` i `Spoji`):**
  - **Backup:** Preuzima kompletan izveštaj (uključujući sve kompresovane slike i unete podatke) kao jedan `.json` fajl.
  - **Učitaj:** Učitava postojeći `.json` fajl i zamenjuje trenutni prikaz.
  - **Spoji (Merge):** Omogućava da dva člana ekipe slikaju odvojeno na svojim telefonima, a zatim se kolegin `.json` fajl spoji sa vašim — aplikacija čuva sve vaše postojeće slike i dopunjava isključivo vaša prazna polja.
- **Upravljanje slajdovima:**
  - Nepotrebni slajdovi za konkretnu lokaciju (npr. *Sektor #4*, *RRU #7–#12*, *Stub* ili *Rooftop*, *Kran*, *Zapisnik*) mogu se isključiti jednim klikom.

---

## Uputstvo za rad u dvoje (prenos slika sa telefona na telefon)

1. **Kolega na svom telefonu** otvori aplikaciju, unese osnovne podatke i fotografiše svoj deo lokacije (npr. kabinet i trase).
2. Klikne na dugme **Backup** u gornjem meniju i pošalje preuzeti `.json` fajl (putem Viber-a, WhatsApp-a ili mejla).
3. **Vi na svom telefonu ili računaru** otvorite aplikaciju, kliknete na zeleno dugme **Spoji** i izaberete primljeni `.json` fajl.
4. Sve koleginе slike (zajedno sa tekstualnim poljima) automatski se ubacuju u vaša prazna polja, dok vaše već uslikane fotografije ostaju netaknute.
5. Nakon dopune preostalih polja kliknite na **PPTX** za direktno preuzimanje PowerPoint prezentacije ili na **PDF** za čuvanje u PDF formatu.

---

## Tehničke napomene

- Aplikacija je izrađena kao samostalni `index.html` fajl (HTML5, Tailwind CSS, Vanilla JavaScript, PptxGenJS, Lucide Icons, IndexedDB) i ne zahteva instalaciju niti poseban serverski backend.
- Preporučeni pregledači: Google Chrome, Safari (iOS), Microsoft Edge, Firefox.