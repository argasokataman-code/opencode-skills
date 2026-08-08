---
name: agent-browser
description: >
  Agent-Browser discipline. Wajib dipakai SETIAP KALI control browser via MCP
  agent-browser: session management, tab discipline (1 window = 1 session,
  banyak tab dalam 1 session), anti-detect, dan jebakan timeout daemon serial.
  Invoke otomatis saat task melibatkan browsing, screenshot, riset web, preview.
trigger: agent-browser, browser, buka chrome, screenshot, scroll web, cek visual
---

# Agent-Browser Rules

## 1. Session Discipline — WAJIB
**1 session = 1 task = 1 window.** Jangan bikin session baru tiap langkah.

- Buka: `agent_browser_open({ session: "namasession", url, headed, restore })`
- Navigasi: `agent_browser_open({ session: "namasession", url })` — reuse session sama
- Reload: `agent_browser_reload({ session })`
- Tutup: `agent_browser_close({ session })` / `{ all: true }` buat semua
- Larangan: panggil `killall Chrome` di bash (bunuh session user juga). Pake `agent_browser_close` aja.
- Larangan: bikin session `foo`, `bar`, `baz` buat task yang sama. SATU aja.

## 2. Multi-session: PAKAI TAB, BUKAN SESSION BARU
Kalau butuh >1 halaman sekaligus → **1 window, banyak tab** (sesuai preferensi user).

- Buka tab: `agent_browser_tab_new({ session, url, label })`
- Pindah: `agent_browser_tab_switch({ session, tab })`
- List: `agent_browser_tab_list({ session })`
- Tutup: `agent_browser_tab_close({ session, tab })`
- Contoh: tab 1 = preview deck, tab 2 = YouTube search. Semua dalam session yang sama.
- JANGAN bikin session kedua buat halaman kedua — itu bikin window Chrome baru.

## 3. Daemon Serial — Hindari Timeout
Semua session nyatu di **1 MCP daemon** yang proses request **serial** (bukan paralel).

- Kalau session lain lagi sibuk (navigate/screenshot), request kita **ngantri** → bisa `-32001 Request timed out`.
- Jangan jalankan operasi berat session A dan B di waktu yang sama.
- Kalau timeout: retry sekali; kalau makin sering, kurangi jumlah session/tab aktif.
- Reviewer/subagent yang spawn browser sendiri = tambah beban daemon. Batasi kalau gak wajib.

## 4. Anti-Detect Playbook
Tujuan: behave like human, bukan hide like robot. CDP detectable secara teknis; Google bans behaviour, bukan protocol.

**Must-have (90% efek, 4 baris):**
| Teknik | Kode | Efek |
|--------|------|------|
| `headed: true` | open + headed | gede — Chrome beneran muncul |
| `restore: true` session | open + session + restore | gede — cookie persist, gak login ulang |
| split langkah | satu gerakan per execute | AI mikir antar step = delay natural |
| `delayMs` typing | `delayMs: 80 + Math.random()*70` | typing gak presisi robot |

**Skip (YAGNI):**
- Stealth CDP wrapper / undetectable-chrome libs
- Proxy rotation / fake fingerprint
- Init script patch navigator/webdriver
- headless mode (jangan!)

**Pola minimal:**
```js
// 1. buka + login manual sekali
execute({ code: `await tools["agent-browser"].agent_browser_open({ url, session: "mysession", headed: true, restore: true, extraArgs: ["--disable-blink-features=AutomationControlled"] })` })
// 2. lanjut cukup restore
execute({ code: `await tools["agent-browser"].agent_browser_open({ session: "mysession", restore: true })` })
// 3. tiap action di execute terpisah
execute({ code: `await tools["agent-browser"].agent_browser_type({ selector, text, delayMs: 80 + Math.floor(Math.random() * 70) })` })
```

## 5. Tool Path
Tool agent-browser WAJIB dipanggil via `execute`, bukan langsung:

```js
execute({ code: 'return await tools["agent-browser"].agent_browser_open({ url: "..." })' })
```

Pola salah (gak bakal jalan):
```js
tools["agent-browser"].agent_browser_open({...})
```

## 6. ChatGPT Image Generation via Chrome Profil Asli (TERBUKTI)

**Konteks:** Chrome normal tolak CDP di profil asli (`DevTools remote debugging requires a non-default data directory`) dan tolak `--load-extension` (`--load-extension is not allowed in Google Chrome`). Tapi bisa di-control via **port CDP + copy profil asli**, dan login Google **lolos** selama belum ada attach.

**Setup (sekali):**
```bash
# 1. cari profil asli user (BUKAN Default — bisa Default/Profile 1/Profile 2)
#    cek di: ~/Library/Application Support/Google/Chrome/Local State → profile.info_cache
# 2. clone profil (harus saat Chrome mati)
cp -R "$HOME/Library/Application Support/Google/Chrome/Profile 1" /tmp/ab-chrome-main
# 3. launch Chrome normal + port CDP + anti-detect (user-data-dir NON-default = wajib)
nohup "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --remote-debugging-port=9222 --user-data-dir=/tmp/ab-chrome-main \
  --disable-blink-features=AutomationControlled --no-first-run --no-default-browser-check &
# 4. buka tab target via Apple Events (bukan CDP, biar attach belum aktif)
open -a "Google Chrome" "https://chatgpt.com/"
```

**Login — URUTAN PENTING:**
1. Login Google manual di jendela **SEBELUM attach** (port terbuka tanpa client = aman). CDP attach aktif saat login = Google reject (`accounts.google.com/v3/signin/rejected`).
2. Setelah login, baru `agent_browser_connect({ session, target: "9222", restore: true })`. Session login persist walaupun CDP attach setelahnya.

### ⚠️ JANGAN login Google via `agent_browser_open` (REJECT PASTI)
Session yang dibuka lewat `agent_browser_open` di-launch daemon dengan **flag automation**:
`--disable-background-networking --metrics-recording-only --password-store=basic --use-mock-keychain --disable-sync`.
Google flag itu → reject login: `This browser or app may not be secure` / `Couldn't sign you in` — walau pakai real Chrome + clone profil asli. Launch hash `14439555629820547000` = browser daemon dengan flag automation.

**Tes cepat flag:** `ps -p <pid> -o command=` → kalau ada `--use-mock-keychain` / `--password-store=basic` → login Google di window itu PASTI reject. Launch BERSIH cuma berisi: `--remote-debugging-port=9222 --user-data-dir=/tmp/clone --disable-blink-features=AutomationControlled --no-first-run --no-default-browser-check`.

### Akun Google terpisah per service (GSC, GA, dll) — TERBUKTI
- Property GSC/GSC service **dipegang akun terpisah**, BUKAN akun profil utama. Contoh nyata: property `example-domain.com` = `owner-account@example.com`, bukan akun pemilik profil.
- **JANGAN login akun utama profil ke service pihak ketiga** — ganggu session akun lain + bikin bingung ("Signed out", cookie ke-replace).
- GSC error `Oops, you don't have access to this property` = **akun salah**, bukan property salah. Login dgn akun pemilik property, bukan coba-coba akun lain.
- Flow login: clone profil → launch bersih → `open -a "Google Chrome" <url>` → **user login manual** (email pemilik property) → baru agent attach. Login manual user = password milik user, agent gak bisa.

### GOTCHA: `agent_browser_connect` ke port manual (9222) gagal attach
Terbukti (Aug 2026): `agent_browser_connect({ session, target: "9222" })` → `relaunchedBrowser: true`, `get_cdp_url` pindah ke port daemon sendiri (`ws://127.0.0.1:49457/...`) — **bukan** 9222. Session attach nyangkut di browser daemon, tab kosong (`about:blank`). `target: "http://127.0.0.1:9222"` juga sama.
**Workaround baca data tanpa attach:**
```bash
curl -s http://127.0.0.1:9222/json | python3 -c "import json,sys; [print(t['id'][:8], t['url'][:110]) for t in json.load(sys.stdin) if t['type']=='page']"
```
Window manual 9222 = dikontrol user. Agent baca via curl CDP, user yang klik/navigasi, agent kasih instruksi. Interaksi penuh agent → butuh attach sukses (retry / sesuaikan versi daemon).

**Kenapa login Google lancar (anti-reject factors — jangan diubah):**
Google menilai **behavior saat login**, bukan riwayat mesin. Yang bikin reject sebelumnya = attach CDP aktif di momen login. Faktor yang bikin setup ini lolos:
| Faktor | Efek |
|--------|------|
| Browser **normal** versi terbaru, bukan Chrome for Testing | CfT kena `This browser or app may not be secure` |
| **Profil asli user di-clone** (History/Bookmarks/cookies hash identik, riwayat lengkap) | profil kosong = anomali = sus |
| Launch **tanpa `--enable-automation`** | `navigator.webdriver` tetap `false` |
| **Tanpa client CDP terhubung** saat login (port 9222 buka, belum ada websocket client) | halaman gak lihat tanda debugging aktif |
| `--disable-blink-features=AutomationControlled` | lapisan anti-detect tambahan |

Catatan batasan: login yang lancar = login **manual oleh user** (ketik password). Agent TIDAK bisa login otomatis ke akun Google (password milik user). CDP hanya kontrol sesudahnya.

**Profil asli vs Default — PENTING:**
User sering punya >1 profil. Yang dipakai user BUKAN selalu `Default` (contoh nyata: `Profile 1` = profil utama 1GB, `Default` cuma 98M kosong). Cek dulu di `~/Library/Application Support/Google/Chrome/Local State` → `profile.info_cache` → lihat `name` + ukuran folder. Clone profil yang benar, kalau salah user komplain "itu bukan chrome aku" (tampilan beda = profil beda).

**Clone saat Chrome mati — cek dulu:** `pgrep -fl "Google Chrome"`. Kalau session daemon (`agent_browser`) masih jalan pakai profil itu → `agent_browser_close({ session })` dulu, tunggu 2 detik, baru `cp -R`. Clone profil yang lagi dipakai = cookie corrupt / setengah.

**Generate + download (agent):**
```js
// compose textbox (snapshot dulu cari ref "Chat with ChatGPT"/"Message ChatGPT")
await tools["agent-browser"].agent_browser_type({ session, selector: "<ref>", text: "Create an image: ... 4:5 ... No text, no words, no letters.", delayMs: 18 })
await tools["agent-browser"].agent_browser_press({ session, key: "Enter" })
// tunggu selesai: "Stop answering" button hilang (wait_for_function param = `expression`, BUKAN fn)
await tools["agent-browser"].agent_browser_wait_for_function({ session, expression: "document.body.innerText.includes('Stop answering') === false", timeout: 20000 })
```

**Download gambar — GOTCHA:**
- URL `chatgpt.com/backend-api/estuary/content?...` **expired signature** (~menit) — jangan curl, nanti `403 Invalid signature or expired URL`. Bahkan `fetch` di page + cache baru jalan, itu pun hanya sampai signature mati.
- `agent_browser_download({ selector })` gagal kalau elemen tertutup overlay (`Element is covered by ...`).
- **Cara paling mudah (terbukti):** klik tengah gambar → masuk fullscreen/lightbox → klik tombol **Save** (`button "Save"`) → Chrome auto-download PNG ke Downloads dgn **nama random tanpa ekstensi** (`064466a6-...`). Cek `find ~/Downloads -newermt "-3 minutes"`, `file` untuk verifikasi PNG, rename.
- `Page.captureScreenshot` dari `img[alt*=Generated]` → jalan, tapi ke-cover overlay (pakai `agent_browser_download` ke-cover → screenshot juga).
- Navigasi ke `data:` URL via eval diblokir Chrome.
- Generator beri nama judul ("Iridescent Neon Prism Orbit") — dimensi hasil = **1122×1402 = 4:5 pas IG** (state prompt "vertical portrait 4:5").
- Protokol akun free: **maks 2-3 gambar/sesi**, jeda 45-90s, stop di challenge/limit, jangan pindah IP/akun.
- Verifikasi visual: `gdescrib <file>` (no vision di model utama) — cek no-text, gaya sesuai brief.

**Cleanup:** semua Chrome mati → `pkill -f "Google Chrome.app/Contents/MacOS/Google Chrome"`; pastikan tak ada sisa `Chrome for Testing` (crashpad handler orphan di `.agent-browser/browsers/`) — `pgrep -fl "chrome for testing"` → kill.
