================================================================================
SLIKE SA ZAVRSENE INSTALACIJE - ONLINE POPUNJAVANJE, PPTX I PDF EXPORT
================================================================================

OPIS APLIKACIJE:
Ova web aplikacija sluzi za brzo popunjavanje dokumentacije "SLIKE SA ZAVRSENE
INSTALACIJE" (slajdovi 1-21, pozicije fotografija 1-88 i Zapisnik o demontazi
uredjaja za napajanje) direktno na terenu putem mobilnog telefona, tableta ili
racunara, kao i za izvoz gotovog dokumenta u PowerPoint (.pptx) i A4 Landscape
PDF format.

--------------------------------------------------------------------------------
GLAVNE FUNKCIONALNOSTI:
--------------------------------------------------------------------------------
1. STRUKTURA OD 7 SEKCIJA (21 SLAJD):
   - Naslovna strana (Site ID, Site Name, datum, inzenjer/izvodjac)
   - Kabinet (pozicije 1-9)
   - Trase i Labele (pozicije 10-20; odvojeni slajdovi za Stub i Rooftop)
   - RRU Jedinice (pozicije 21-56; RRU #1-#12, donja strana i uzemljenje)
   - Antene po sektorima (pozicije 57-80; Sektori #1-#4)
   - Lokacija i Kran (pozicije 81-88)
   - Zapisnik o demontazi uredjaja za napajanje (opsti podaci, ispravljacki
     sistem, akumulatorske baterije i potpisi TS / Izvodjac)

2. DIREKTAN EXPORT U POWERPOINT (.PPTX) I PDF:
   - Dugme "PPTX" direktno u pregledacu generise i preuzima pravi PowerPoint
     fajl (16:9 format) sa svim aktivnim slajdovima, slikama i tabelama.
   - Dugme "PDF" otvara dijalog za stampu gde birate opciju "Save as PDF"
     (Sacuvaj kao PDF) u polozenoj (Landscape) orijentaciji.
   - Svi izvezeni fajlovi (.pptx, .pdf i .json) automatski dobijaju naziv:
     [Site ID] - [Site Name] - SLIKE SA ZAVRSENE INSTALACIJE

3. KAMERA I VISESTRUKI IZBOR IZ GALERIJE:
   - Dugme "Kamera / Slikaj" direktno otvara zadnju kameru na telefonu.
   - Dugme "Galerija" omogucava izbor vise slika odjednom: prva slika ulazi u
     izabrano polje, a svaka sledeca se automatski rasporedjuje u naredna
     slobodna polja po redosledu.
   - Svaka slika se moze rotirati za 90 stepeni, zameniti ili obrisati.

4. AUTOMATSKA KOMPRESIJA I OFFLINE CUVANJE:
   - Sve slike se automatski smanjuju na max 1280px (JPEG 0.75) radi brzog rada.
   - Svi podaci i slike se automatski cuvaju lokalno u memoriji pregledaca
     (IndexedDB), tako da ostaju sacuvani cak i bez internet konekcije.

5. TIMSKI RAD (BACKUP, UCITAJ I SPOJI):
   - Backup: Preuzima ceo izvestaj sa svim slikama i podacima u jedan .json fajl.
   - Ucitaj: Ucitava postojeci .json fajl i menja trenutni prikaz.
   - Spoji (Merge): Omogucava da kolega slika na svom telefonu i posalje vam
     svoj .json backup fajl. Klikom na "Spoji" aplikacija zadrzava sve vase
     postojece slike, a dopunjava samo vasa prazna polja.

6. UPRAVLJANJE SLAJDOVIMA:
   - Nepotrebne slajdove (npr. Sektor #4, RRU #7-#12, Stub/Rooftop, Kran)
     mozete iskljuciti da se ne bi prikazivali u konacnom PPTX/PDF dokumentu.

--------------------------------------------------------------------------------
KRATKO UPUTSTVO ZA SPAJANJE SLIKA SA DVA TELEFONA:
--------------------------------------------------------------------------------
Korak 1: Kolega na svom telefonu uslika svoj deo posla i klikne "Backup".
Korak 2: Kolega vam posalje preuzeti .json fajl (Viber, WhatsApp, email).
Korak 3: Vi na svom uredjaju otvorite aplikaciju, kliknete zeleno dugme
         "Spoji" u gornjem meniju i izaberete primljeni .json fajl.
Korak 4: Sve slike i podaci iz koleginog fajla se automatski ubacuju u vasa
         prazna polja. Na kraju kliknite "PPTX" ili "PDF".
================================================================================