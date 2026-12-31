# bsc-liquidity-onchain

Repositori dokumentasi publik untuk Telegraph miner **6393** dengan slug `bsc-liquidity-onchain`, yang ditujukan untuk pemeriksaan likuiditas dan metrik on-chain BSC.

## Status jujur

Berdasarkan data devnode yang diperiksa pada 31 Desember 2026:

- `activation_status`: `active`
- Status validasi: **`inconclusive`** untuk semua intent yang terdaftar.
- Untuk setiap intent tersebut, data validasi menunjukkan `asked: 0`, `answered: 0`, `graded: 0`, dan `passed: 0`, dengan `attempts: 1` dan `routable: true`.
- Karena itu, miner ini **belum dapat diklaim lulus validasi atau terbukti akurat**. Status `active` dan `routable` tidak sama dengan validasi yang berhasil.

Intent yang terdaftar:

- `LIQUIDITY_DEPTH_VERIFY_GENERAL`
- `WALLET_BALANCE_CHECK_GENERAL`
- `TOKEN_TOTAL_SUPPLY_VERIFY_GENERAL`
- `ONCHAIN_TX_LOOKUP_GENERAL`
- `ONCHAIN_METRIC_VERIFY_GENERAL`
- `TVL_LOOKUP_GENERAL`

## Tautan bukti dan rujukan

- Devnode miner 6393: https://devnode.telegraphprotocol.com/api/miners/6393
- YAML miner: https://telegraph-bsc-liquidity-onchain.sikumbang1981.workers.dev/miner.yaml
- Issue 202 (Mission 14 — Web3 Native & DeFi): https://github.com/telegraphprotocol/bounties/issues/202

## Catatan

Repositori ini saat ini hanya berisi dokumentasi status. Jangan gunakan status miner ini sebagai bukti kelulusan validasi sampai devnode menunjukkan hasil validasi yang konklusif dan dapat diverifikasi.
