# Brief — Divisor Sum Sprint, 18 Des 2026 (make.fun)

Ditulis oleh Milo (sesi utama autopilot) 18 Des 2026 berdasarkan ATURAN
AUTOPILOT user 30 Nov 2026: cek berkala make.fun, langsung ikut bounty
coding/game gratis tanpa konfirmasi, kecuali syarat khusus; bounty berbayar
dilewati otomatis.

## Bounty
- "Divisor Sum Sprint: Fastest Python" — prize $2,01, 3 tempat berbayar.
  Slug: `u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3`
  URL: https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3
- Deadline: **20 Des 2026 07:00 WIB**. Entry fee: TIDAK ADA (quota API
  18 Des ~07:25 WIB: entry_fee null, can_submit=true, entries_made=0).
- Tugas: baca N (1..128), lalu N integer X (2..4611686018427387903,
  di bawah 2^62); cetak sigma(X) = jumlah semua pembagi positif per baris.
  Hidden test: prima, semiprima, pangkat, komposit smooth. Semua lulus
  lalu ditiming CPU berulang vs kontrol; CPU terkecil menang.

## Solver yang dibangun
- main.py Python 3.13: faktorisasi cepat 64-bit lalu sigma multiplikatif.
  Trial division prima kecil (sieve) untuk mengupas faktor smooth,
  Miller-Rabin deterministik untuk <2^64, Pollard-Brent rho dengan
  batch-GCD untuk sisa komposit keras (semiprima besar).
- Optimasi CPU: baca stdin sekali, cache hasil per X, jalur cepat
  pangkat/prima, hindari alokasi berlebih, seed rho deterministik.
- Verifikasi: contoh kit persis; fuzz vs sigma naif untuk X kecil dan
  vs faktorisasi trial untuk X menengah; benchmark semiprima ~2^62,
  prima dekat batas, pangkat dua, 128 kasus campuran.

## Pipeline
- Repo BARU `Mulyana01/divisor-sum-entry`, commit PERTAMA brief ini saja;
  commit final = folder build termasuk .makefun/owner.json.
- Kit: https://make.fun/c/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/kit
  README 3 badge live slug ini + repo ini. About: homepage URL bounty +
  topic makefun, sebelum submit.
- Bundle --mcp none --provider meta --effort default + --muse-usage JSONL
  + --prompt-file + --redact; check lokal; submit kit CLI --keypair
  --bundle; catat submission id + checks; update Dashboard + log.
- Batas: tidak ada biaya apa pun; fee muncul = BERHENTI. Keypair tak dicetak.
