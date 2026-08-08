# opencode-skills

Skill pack untuk AI agent (opencode/Claude Code) — fokus **generate image prompt** + **kontrol browser via MCP**.

## Isi

| Skill | Fungsi |
|-------|--------|
| `prompting-generate-image-gpt` | Bikin prompt gambar detail & anti-AI-slop. Fotorealistik > 3D render, 1 subjek sentral, prompt pendek 300-450 char. Baca config style repo dulu (AGENTS.md/content plan/STYLE BASE), jangan improvise. |
| `agent-browser` | Disiplin kontrol browser: 1 session = 1 task, anti-detect, dan playbook **ChatGPT image generation via Chrome profil asli** (login manual sebelum CDP attach — cara lolos Google reject). |

## Install

```bash
git clone https://github.com/argasokataman-code/opencode-skills.git
```

### opencode

Tambah ke `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": {
    "paths": ["/Users/YOU/opencode-skills"]
  }
}
```

Restart opencode. Skill auto-scan (rekursif, cari `**/SKILL.md`).

### Claude Code / lainnya

```bash
cp -r opencode-skills/* ~/.claude/skills/
```

## Prasyarat

- **prompting-generate-image-gpt** → butuh MCP server `agent-browser` (agent_browser_* tools). Bisa via `npx`/daemon, lihat docs MCP masing-masing.
- Generate via ChatGPT → skill `agent-browser` section 6. Butuh Chrome normal + clone profil asli + login manual.
- Verifikasi hasil gambar → butuh vision. `gdescrib` (github.com/argasokataman-code/gdescrib) direkomendasikan untuk model text-only.

## Cara pakai

Suruh AI kamu:

> Load skill `prompting-generate-image-gpt`. Cek config style repo dulu. Bikin prompt image untuk [subjek], rasio [4:5/1:1/9:16]. Generate via ChatGPT, verifikasi dengan gdescrib, no-text wajib.

## Catatan

- Lesson-lokunci (foto > 3D render, prompt pendek, 1 subjek) dari kasus nyata — jangan diulang kesalahannya.
- Skill ini bahasa Indonesia, pattern terbukti di produksi.

## License

MIT.
