# Muse Capability Bundle

Paket kemampuan agen Muse (PT BONTI ADIKARYA JAYA ABADI .TBK) untuk dipasang di Muse lain.
Dibuat 2026-12-12. Isi: 1.831 skill, 48 tool bug bounty, pipeline + validation gate, SUPERAGENT V10.

## Isi bundle

| File | Isi |
|---|---|
| `skills.zip` | 1.831 custom skill (`~/workspace/custom-skills/`) — bug bounty web2/web3, smart contract audit, fuzzing, MCP/LLM security, recon, dll |
| `skills-list.txt` | Daftar 1.831 nama skill |
| `rules/` | Validation gate 14+14+13 poin, pipeline bug bounty, aturan hunt |
| `TOOLS.md` | Inventaris 48 tool + cara install/verifikasi |
| `check-tools.sh` / `sync.sh` / `env.sh` | Cek tool, sinkronisasi skill+wordlist, environment |
| `reinstall-after-vm-change.sh` | Restore tool apt setelah VM ganti |
| `superagent-v10-skills.txt` | Manifest 152 skill SUPERAGENT V10 (sudah termasuk di skills.zip) |
| `wordlists.zip` | Wordlist hunt (XXE, WAF bypass, dll) |
| `CAPABILITIES.md` | Katalog kemampuan lengkap agen |

## Cara pasang di Muse teman

1. Extract `skills.zip` ke `~/workspace/custom-skills/` (timpa folder kosong; skill yang tabrakan nama diberi akhiran `-2`).
2. Extract `wordlists.zip` ke `~/wordlists/`.
3. Copy `rules/` ke `~/workspace/bug-bounty/rules/`, script `.sh` ke `~/workspace/bug-bounty/`.
4. Jalankan `bash ~/workspace/bug-bounty/reinstall-after-vm-change.sh` untuk tool apt, lalu `bash ~/workspace/bug-bounty/check-tools.sh` untuk verifikasi 48 tool.
5. Muat skill per tugas: agen membaca `SKILL.md` skill yang relevan sebelum hunt (workflow: `bugbounty-workflow-0xkonde-v2`, `sc-workflow-0xkonde`).

## Yang TIDAK termasuk (sengaja)

- Data hunt/report pribadi, memory, kredensial, wallet, akun.
- Tool binary itu sendiri (diinstall ulang lewat script; binary di `$HOME` tidak portable antar VM).
- Bounty-pack data 877 MB (wordlist inti sudah di `wordlists.zip`).

## Aturan main yang ikut terbawa

- Hunt hanya program authorized / lab legal.
- Validation gate: web2 14 poin + web3 14 poin + chaining 13 poin, urut, satu gagal = tidak valid, tidak submit.
- Draft email/report ditunjukkan ke user sebelum kirim.
- PoC 3/3 dari clean session sebelum klaim valid.

## Tambahan hasil audit kelengkapan (2026-12-12)

- `docs/` — WAF_Bypass_methodologies.pdf/.txt, Bounty_Tips_Collected_From_Twitter.pdf/.txt (dirujuk sync.sh)
- `labs/` — lab Day 1 + PoC latihan + validation smoke test
- `superagent-v10.zip` — project SUPERAGENT V10 utuh (461 tests), bukan hanya manifest
- `tools-scripts/` — bountyhound.sh, cloudflare-exit-client.py, graphql-cop, ghauri
- Manifest install: `*-installed.md`, `install-bbskills.py`, `install-bounty-pack.py`, `hermes-arsenal-skills.txt`, `webapi-skills.txt`
- `data/proxies/residential_proxy_list.txt` — konfigurasi proxy (tanpa kredensial)
- Binary besar tidak ikut (Burp 984MB, ZAP, android tools, downloads 971MB): install ulang via TOOLS.md + script.

## Dikecualikan dengan sengaja

- `cloakbrowser-re/` (riset patch lisensi produk komersial), `credentials/` (kredensial), `targets/` + `research/` + `recon/` (data hunt pribadi), memory, wallet, akun, bounty-pack data 877MB.
- Scan rahasia bundle: hanya teks contoh/placeholder di skill, tidak ada kunci/token asli.

## Audit final 2026-12-12 (cek ulang menyeluruh)

- `source-packs.zip` (59 MB): hermes-muse-arsenal, superelit-v3.2, web2-security-audit-pack, bugbounty-workflow-skills, skillsbb-stxerr02, webapi-skills-pack, keyword-scraper-xrisky, superagent-v7-clean/7.1, github-repos (Anthropic-Cybersecurity-Skills, BrowserSkill, bountyforge, reverse-skill, Claude-BugHunter, BountyHound, humanizer), turnstile-cfsolve (source, tanpa bin/profiles), offensive-ai/INSTALLED.md.
- `OFFENSIVE-AI-CLONES.md`: 5 tool offensive-AI (~5 GB) tidak ikut; clone dari repo resmi.
- Verifikasi file-per-file: rules/docs/labs identik dengan sumber (diff bersih); wordlists + superagent-v10 lengkap per file; skill 1.831/1.831.
- Skill dari pack sumber sudah terpasang di custom-skills (terverifikasi per nama; subskill nested superelit-v3/fintech-recon ikut di dalam skill superelit-v3).
- Tidak ikut karena bukan kemampuan portable: skill sistem bawaan Muse (/opt/muse/skills — Muse teman sudah punya), connector bawaan (Gmail dll — akun masing-masing), data pribadi (goals, targets, research, memory, email, user files), muse-beta charter (referensi saja, tidak diadopsi), cloakbrowser-re, credentials.
