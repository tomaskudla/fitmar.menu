# FitMar — Prototyp navigace

Klikatelný prototyp redesignu navigace pro **fitmar.cz** s editorem, který umožňuje úpravu textů, barev a obrázků přímo v prohlížeči — bez nutnosti psát kód.

## 📁 Co najdeš v repozitáři

```
fitmar-prototype/
├── index.html      ← Čistý prototyp pro veřejnost (Vercel servíruje toto)
├── editor.html     ← Editor pro úpravu prototypu (yourdomain.vercel.app/editor.html)
└── README.md       ← Tento soubor
```

## 🚀 Workflow

1. **Edituješ** v editoru (`editor.html`) — měníš texty, barvy, obrázky
2. **Stáhneš** výsledek tlačítkem „Stáhnout HTML" v editoru — dostaneš nový `index.html`
3. **Nahraješ** ho na GitHub (přepíšeš starý)
4. **Vercel** automaticky deployne novou verzi do ~30 sekund

---

## 🛠️ První nasazení — krok za krokem

### 1. GitHub: Vytvořit repozitář (2 minuty)

1. Jdi na [github.com/new](https://github.com/new)
2. Repository name: `fitmar-prototype` (nebo cokoliv)
3. Public nebo Private — obojí funguje s Vercelem
4. Klikni **Create repository**
5. Na další obrazovce klikni **uploading an existing file**
6. Přetáhni všechny tři soubory: `index.html`, `editor.html`, `README.md`
7. Commit changes

### 2. Vercel: Připojit a deploynout (3 minuty)

1. Jdi na [vercel.com](https://vercel.com) → **Sign up** (přihlas se přes GitHub účet)
2. Po přihlášení klikni **Add New… → Project**
3. Najdi `fitmar-prototype` v seznamu repozitářů → **Import**
4. Žádné nastavení neměň, klikni **Deploy**
5. Za ~30 sekund máš funkční web na `https://fitmar-prototype.vercel.app` (přesný název ti Vercel dá)

### 3. Hotovo!

- **Veřejný prototyp:** `https://fitmar-prototype.vercel.app/`
- **Editor:** `https://fitmar-prototype.vercel.app/editor.html`

---

## 🎨 Jak používat editor

Otevři **editor.html** (lokálně dvojklikem nebo na adrese `tvuj-web.vercel.app/editor.html`).

### Top toolbar (zleva doprava)

- **Editor / Náhled** — Editor zobrazuje oranžové tečkované rámečky kolem editovatelných polí; Náhled je vypne pro čistý pohled
- **Desktop / Mobil** — přepínání zařízení
- **Reset** (🔄) — vrátí výchozí texty a barvy
- **Barvy** (🎨) — modal pro úpravu všech barev (akcent, pozadí, kategorie)
- **Stáhnout HTML** — exportuje aktuální stav jako čistý `index.html`

### Co lze editovat

**Texty:** Klikni na podtržené pole → piš → Enter (nebo klik mimo).

- Oranžový proužek nahoře
- Telefon a otevírací hodiny
- Všech 7 názvů kategorií
- Mega menu: nadpisy sloupců, jednotlivé odkazy, featured banner (tag, nadpis, podnadpis, CTA)
- Mobil: chips/tabs, hero banner, jména a ceny produktů

**Barvy:** Klikni „Barvy" → otevře se modal. Pro každou barvu máš:
- **Color picker** (klikneš → vybereš barvu)
- **Hex input** (zadáš ručně, např. `#dd6e42`)
- Změna se okamžitě projeví

**Obrázky na featured banner:** Najdi mega menu featured slot vpravo → najetím myší se objeví dvě tlačítka:
- **„Nahrát"** — vybereš obrázek z disku (embedne se do HTML jako base64)
- **„URL"** — vložíš URL obrázku (např. ze Shopify CDN — výhoda: HTML zůstane malé)

⚠️ **Doporučení k obrázkům:** Použij URL pokud možno (pro hosting). Soubory přes „Nahrát" zvětší velikost HTML — pro 1 MB obrázek bude `index.html` ~1.4 MB.

### Co se NEDÁ editovat (pevný layout)

- Logo „FitMar." a vyhledávací pole
- Ikony (srdce, košík, vlajka)
- Struktura mega menu (počet sloupců, mřížka)
- Velikosti písma, typografie

---

## 🔄 Update prototypu po prvním deploy

Když chceš změnit prototyp později:

1. Otevři **editor.html** (lokálně nebo na `tvujweb.vercel.app/editor.html`) — tvé předchozí úpravy se obnoví automaticky (uloženo v prohlížeči)
2. Uprav co potřebuješ
3. Klikni **Stáhnout HTML** → stáhne se `index.html`
4. Jdi do GitHub repa → klikni na soubor `index.html` → ikona tužky (✏️ edit) → smaž obsah → vlož obsah staženého souboru → **Commit changes**
5. Vercel automaticky deployne za ~30 vteřin

**Tip:** Pokud chceš snadnější update, použij GitHub Desktop nebo `git push` lokálně — drag & drop nového souboru do repa.

---

## 🧰 Pro IT kolegu

Tento prototyp je čistý vanilla HTML/CSS/JS bez build kroku. Žádný npm, žádné dependencies kromě dvou CDN (Tabler icons, Google Fonts Manrope).

- Obě HTML soubory jsou self-contained
- `editor.html` ukládá stav do `localStorage` (klíč `fitmar_editor_v6`)
- `index.html` rendruje statický prototyp z inline JSON dat ve `<script>` tagu na konci souboru
- Pokud chceš data extrahovat: konstanty `NAV`, `MEGA`, `MOBILE`, `CROSS`, `CONTACT`, `ANNOUNCE` v `index.html`
- Tabler icons: `<i class="ti ti-flame">` atd. (knihovna [tabler.io/icons](https://tabler.io/icons))
- Brand barva: CSS var `--accent` (default `#dd6e42`, oficiální FitMar oranžová)

### Lokální rozjetí

```bash
# Stačí otevřít soubory v prohlížeči, nebo:
python3 -m http.server 8000
# pak http://localhost:8000
```

### Custom doména na Vercelu

Vercel → Project → Settings → Domains → Add (např. `prototype.fitmar.cz`).
Pak v DNS providera (CZ.NIC, WEDOS atd.) přidej CNAME na `cname.vercel-dns.com`.

---

## 📝 Brand spec

- **Hlavní akcent:** `#dd6e42` (FitMar oranžová, z `theme-color` na fitmar.cz)
- **Akční červená:** `#DC2F2F`
- **Pozadí:** `#FAFAF7`
- **Text:** `#1B1A20`
- **Font:** Manrope (Google Fonts, weights 400–800)

---

## ❓ Časté otázky

**Q: Když přepnu mezi editorem a náhledem, ztratí se moje změny?**  
A: Ne. Změny se ukládají automaticky do prohlížeče. Náhled jen vypne vizuální vodítka.

**Q: Můžu editor používat z více počítačů?**  
A: Změny jsou uloženy lokálně v prohlížeči (localStorage). Pro přenos: stáhni `index.html` → uprav z druhého PC stažením znovu, nebo použij stejný prohlížeč přes login.

**Q: Co když Vercel chce kreditku?**  
A: Free plán je zdarma navždy pro statické weby (limit 100 GB bandwidth/měsíc, dostatečný pro prototyp). Žádná kreditka není potřeba pro Hobby plán.

**Q: Jde nahrát PDF/video?**  
A: Editor podporuje pouze obrázky (jpg, png, webp). Pro PDF/video by IT kolega musel přidat soubor do repa a upravit kód.
