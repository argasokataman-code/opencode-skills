---
name: prompting-generate-image-gpt
description: >
  Prompt engineering + generate image via ChatGPT (agent-browser). Bikin prompt
  yang detail, spesifik, sesuai brand/niche tiap repo. Baca dulu konfigurasi
  style dari repo lokal (AGENTS.md, content plan, brand guide, STYLE BASE) —
  JANGAN improvise kalau sudah ada. Saat generate via browser → enforce
  agent-browser SKILL section 6. Invoke otomatis saat task: bikin prompt image,
  generate prompt, image prompt, prompt ChatGPT/DALL-E/Midjourney/SDXL,
  generate gambar via ChatGPT, image untuk IG/website/social.
trigger: prompt, image prompt, generate prompt, bikin prompt, prompt ai, dall-e, midjourney, sdxl, generate image gpt, gambar chatgpt, gambar ig, image ig
---

# Prompting Skill (General — adaptif per repo)

## Prinsip
Generator AI **pinter baca prompt detail**. Kualitas output = kualitas prompt. Prompt 1 baris abstrak = hasil jelek. Prompt terstruktur (subjek, komposisi, lighting, material, palet, mood) = hasil premium.

## Pelajaran Kunci (dari kasus nyata — JANGAN diulang)
1. **Gaya FOTO > 3D render grafis.** Prompt "photorealistic, shot on DSLR, 50mm lens, cinematic photograph" = hasil nyata, gak AI-slop. "Clean 3D render" berlebihan (banyak elemen + cyberpunk/detail overload) = hasil klise/slop. DEFAULT SELALU fotorealistik.
2. **Prompt SINGKAT & fokus > prompt panjang overload.** Prompt 400-900 char berisi daftar teknis (rim light, fill, bokeh, particles, gradient border...) bikin model menumpuk semua elemen → penuh, generic, slop. Sebaliknya, prompt pendek (~300-450 char, subjek + mood + 2-3 detil) = hasil bersih.
3. **1 subjek sentral > ramai.** Banyak ikon/objek = hasil menumpuk. Satu subjek fokus tengah, negative space, moody = premium.
4. **EVIDENCE > CONFIG REPO.** Config repo (STYLE BASE, AGENTS.md) bisa KUNO/salah — predate hasil aktual. Contoh nyata: alisana STYLE BASE "clean 3D render style" menghasilkan slop, padahal prompt gaya FOTO yg dipakai di P2/P3 terbukti bagus. Rule: kalau config repo set gaya 3D render/abstract/ramai → OVERRIDE ke fotorealistik, KECUALI hasil generate aktual repo membuktikan gaya itu bagus. Kalau ragu, generate 1 test dulu, jangan langsung percaya config.
5. **Anti-slop red flag config:** kata "3D render", "cyberpunk", "futuristic", "glowing particles", "bokeh", "icon set" di STYLE BASE/prompt = tanda config kuno → ganti ke foto.
6. Review hasil dengan vision tool, bandingkan ke gaya rujukan repo kalau ada.

## Fase 1 — Cari Konfigurasi Repo (WAJIB, sebelum nulis prompt)
Tiap repo bisa punya style/niche sendiri. Cari & baca:
1. `AGENTS.md` di folder kerja (bisa berisi section style/brand)
2. File content plan: pola `*content*.md`, `*plan*.md`, `*copy*.md`, dll
3. Brand guide: cari kata kunci `STYLE BASE`, `style base`, `brand`, `tone`, `palette`, `color scheme`
4. File konfigurasi eksplisit: `PROMPTS.md` / `.prompts.json`

Yang diambil dari repo:
- **Niche/positioning** (bidang bisnis, audiens target)
- **Style base** (palet, tema, aesthetic)
- **Aspek rasio** (mis. 4:5, 1:1, 9:16, sesuai platform)
- **Larangan** (mis. "no text", "no local references", "no watermark")
- **Subject per konten** (kalau ada plan per post/section — WAJIB ikut, jangan ganti)

**Kalau TIDAK ADA konfigurasi di repo:**
- Pakai template umum di bawah (Fase 3).
- Atau tanya user: niche apa, style apa, rasio apa? Jangan nebak.

## Fase 2 — Cek Ada Plan Per-Konten?
Kalau repo punya plan per konten (mis. section `### Image prompt` per item) → **WAJIB** pakai prompt yang sudah ada verbatim + append style base repo. JANGAN menulis ulang dari nol. Improvise saat plan ada = kesalahan fatal (kasus nyata: plan minta subjek spesifik, hasil diganti subjek lain).

## Fase 3 — Template Prompt Detail (wajib isi SEMUA)
Gunakan template ini saat bikin/update prompt:

```
[Komposisi/view]: angle + posisi subjek + negative space
[Subjek + scene]: objek utama + elemen pendukung, jumlah, posisi (kiri/tengah/kanan)
[Gaya]: FOTO realistis ("photorealistic, shot on DSLR, 50mm lens, cinematic") — OVERRIDE config repo yg set "3D render"/abstract/ramai kecuali terbukti bagus
[Material]: per objek — glass, metal, matte, glossy, frosted
[Lighting]: arah lampu, efek glow, refleksi, depth of field
[Palet]: warna spesifik + gradient (ikuti style base repo)
[Mood]: 2-3 kata (premium, focused, cinematic)
[Rasio]: sesuai platform target (4:5, 1:1, 9:16, 16:9 — ikut config repo)
[Larangan]: "no text, no letters, no words" (kecuali teks memang lewat overlay/Canva)
```

Aturan template: **maksimal 3 elemen subjek**, jangan daftar teknis berlebihan (pilih 2-3 detil lighting/mood terpenting). Panjang target 300-450 char.

## Fase 4 — Review Hasil (WAJIB)
Setelah generate:
1. Bandingkan visual hasil dengan prompt/plan (pakai vision tool yang tersedia).
2. Subject beda dari plan? → **REGEN**, jangan pakai.
3. Ada teks AI rusak? → regen (AI render teks jelek).
4. Baru lanjut ke penggunaan (upload, deploy, dsb).

## Standar
- Evidence hasil generate aktual > plan repo > template umum > nebak.
- Config repo (STYLE BASE / AGENTS.md) = saran, bukan hukum. Kalau bertentangan dgn lesson kunci (foto>3D, short, 1 subjek) → ikut lesson, tanya user kalau perlu.
- Kalau ragu konfigurasi → tanya user, jangan asumsi.
- Jangan tambah gaya/model aneh di luar kebutuhan.

## Generate via ChatGPT — ENFORCE agent-browser
Kalau task = generate gambar via ChatGPT/browser, WAJIB ikuti:
1. Load skill `agent-browser` (baca `~/.config/opencode/skills/agent-browser/SKILL.md` **section 6**) — setup Chrome normal profil asli, login manual sebelum attach CDP, download via lightbox Save.
2. Ikuti protokol akun free di `AGENTS.md` repo content: maks 2-3 gambar/sesi, jeda 45-90s, stop di challenge/rate-limit, 1 tab aja.
3. Kirim prompt ke ChatGPT pakai `### Image prompt` dari plan repo (verbatim + `[style base]`).

## Strategi Prompt PANJANG (WAJIB untuk model flash/sub-agent)
DeepSeek flash / sub-agent model **gak bisa ngetik prompt panjang** lewat `agent_browser_type` — truncate, delay overload, hasil rusak. JANGAN typing panjang. Pakai salah satu:
- **Metode eval set value (terbukti):** set textarea value + dispatch input event, sekali jalan:
  ```js
  // cari textarea compose, set prompt utuh
  const r = await tools["agent-browser"].agent_browser_eval({ session, script: `
    (() => {
      const ta = document.querySelector('#prompt-textarea, textarea[placeholder*="Chat"], div[contenteditable="true"]');
      const setter = Object.getOwnPropertyDescriptor(window.HTMLTextAreaElement.prototype, "value").set;
      setter.call(ta, ${JSON.stringify(promptJson)});
      ta.dispatchEvent(new Event("input", { bubbles: true }));
      return ta.value.length;
    })()
  ` })
  ```
- **Pecah prompt:** kalau eval gak bisa (gak ada JS context), kirim prompt terpotong (isi prompt dari plan repo, bukan prompt kreatif panjang di luar plan).
- Setelah value masuk → `agent_browser_press({ key: "Enter" })`.
- Jangan double submit / jangan paste berulang.

Aturan: prompt sumber = PLAN REPO verbatim. Agent TIDAK menulis ulang prompt kreatif saat generate — cukup tempel verbatim + style base.
