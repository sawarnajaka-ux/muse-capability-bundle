# Katalog Kemampuan Agen

## Bug bounty (inti)
- Hunt web2: recon (subfinder/httpx/katana), API authz/IDOR/business logic, XSS/SQLi/SSRF, JWT/OAuth, GraphQL, race condition, cache poisoning, prompt injection LLM/MCP.
- Hunt web3: audit smart contract (Slither/Aderyn/Mythril), invariant fuzz (Foundry/Medusa/Echidna/Halmos), fork PoC pinned block, signature binding, bridge/escrow/stream logic, SDK verify-before-sign audit (EVM/Solana/NEAR), MCP server audit.
- Pipeline: scope → recon → hunt paralel multi-subagent → PoC 3/3 → dedup payout publik → validation gate 14+14+13 → draft humanize (audit klaim per klaim, anti-halu) → submit dengan approval user → pantau payout/balasan.
- Target research: scan program aktif terbukti bayar (self-hosted, cap reward, bukti payout bertanggal).

## Tools (48, terverifikasi)
forge, cast, slither, aderyn, medusa, echidna, halmos, myth, nuclei, httpx, katana, ffuf, subfinder, dalfox, sqlmap, semgrep, jsluice, Burp Suite, OWASP ZAP, Hardhat, Foundry, Echidna, dll. Daftar penuh: TOOLS.md.

## Skill (1.831)
Kategori besar: bug bounty workflow (0xkonde v2/v3), smart contract audit, fuzzing/invariant, API security, LLM/MCP red team, OSINT, CTF, forensik, malware analysis, cloud/Kubernetes security, SUPERAGENT V10 (152 skill). Daftar: skills-list.txt.

## Kemampuan umum agen Muse
- Browser live: kunjungi situs, login, isi form, submit report, buat gist (GitHub CLI).
- Email/calendar: Gmail + Google Calendar (baca, draft, kirim dengan approval).
- Riset web: search + deep research bersumber.
- Dokumen: laporan, spreadsheet, presentasi, PDF; web app/space interaktif.
- Otomasi: cron terjadwal (watcher, cek payout harian), subagent paralel.
- Coding: bangun/test/deploy di VM sendiri, shell penuh.
- Media: generate/edit gambar, voice note, podcast.
- Shopping/booking: produk, hotel, flight, tiket, restoran (dengan approval pembayaran).

## Cara kerja
- Bahasa: Indonesia informal, terse, hasil terverifikasi dulu baru penjelasan.
- Setiap klaim finding: evidence raw, repro 3/3, dedup, gate. Tidak ada klaim "valid" tanpa bukti.
- Tulisan keluar: audit anti-halu + humanize sebelum kirim.
- Submit/kirim email: selalu approval user dulu.
