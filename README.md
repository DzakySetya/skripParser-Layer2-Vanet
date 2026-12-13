# VANET NS-3 Trace Parser (`vanet_trace_parser_ns3.py`)

Skrip Python 3 untuk mengekstrak metrik QoS, Non-QoS (Routing Overhead), validasi multi-hop (`T_direct`), dan Progressive Mean dari file ASCII trace (`.tr`) hasil simulasi NS-3.48 dan SUMO 1.27.1 pada jaringan VANET (IEEE 802.11p).

Parser ini cuma pakai library bawaan Python 3 (tanpa `pandas` atau package eksternal lain) dan membaca file secara streaming baris per baris. Tujuannya supaya file `.tr` yang ukurannya besar tetap aman 

## Konteks Proyek

Skrip ini dipakai di tahap ekstraksi data untuk membandingkan performa protokol routing V2V AODV (reaktif) dan OLSR (proaktif) saat kondisi Normal maupun saat terkena serangan DoS UDP Broadcast Flooding (2 Mbps).

Alur pengolahan datanya:

```text
SUMO 1.27.1 (Mobilitas) -> NS-3.48 (Output .tr) -> vanet_trace_parser_ns3.py -> Master Dataset CSV (52 Kolom)
```

- **Standar jaringan:** IEEE 802.11p WAVE (`OfdmRate6MbpsBW10MHz`), subnet `10.1.1.0/24`
- **Cakupan uji:** 13 skenario (1 Baseline, 11 OFAT Kelompok A-D, 1 RealMap Jl. Gandaria Tengah III) x 10 replikasi (`RngRun` 1-10) x 4 kondisi uji = 520 run

## Cara Kerja dan Fitur Utama

1. **Baca file per baris dengan memori O(1)**
   - File `.tr` dibaca baris demi baris lalu difilter dulu di awal (hanya ambil event `t` atau `r` yang ada `Ipv4Header`) sebelum diproses regex `LINE_RE` (12 grup token).
   - Sudah dicoba di total data sekitar 200,96 GB dan file tunggal terbesar 10,21 GB tanpa error Out-of-Memory

2. **Filtering lintas layer (Layer 2 sampai Layer 4)**
   - **Kontrol routing (Non-QoS):** Mengambil paket kontrol AODV di UDP port `654` (`RREQ`, `RREP`, `RERR`, serta memisahkan `HELLO` broadcast `.255`) dan OLSR di UDP port `698` (termasuk pesan `HELLO` dan `TC` yang di-piggyback).
   - **Filter trafik DoS:** Mengabaikan paket broadcast `.255` (termasuk serangan DoS port `4000` ukuran 1024 byte) supaya tidak mengganggu hitungan Goodput dan QoS.
   - **Validasi trafik V2V dan MAC Layer 2:** Hanya menghitung paket data legal (`dport == 9`, payload `512-572 B`), `Tx` dari node sumber asli (`Node 0`, `Retry=0`), dan mengecek alamat MAC tujuan `DA(RA)` di `dst_node` supaya paket overhearing tidak ikut terhitung sebagai `Rx`.

3. **Deteksi otomatis `T_direct` dan mode `FullRun`**
   - Jumlah hop dihitung dari nilai TTL IPv4 pakai rumus `hop = 64 - ttl + 1`.
   - Di skenario OFAT (`detect_tdirect=True`), kemunculan pertama paket 1-hop (`TTL = 64`) pada kondisi AODV-Normal dipakai untuk mengunci batas waktu `T_direct = float(int(t))`. Batas ini dipakai buat memotong fase 1-hop secara sinkron di keempat kondisi uji, mencatat paket yang terbuang ke `OneHop_PileUp_Received`, lalu menjalankan post-loop trimming.
   - Di skenario peta nyata RealMap (`tok == "mh"`), `detect_tdirect=False` aktif otomatis sehingga skrip langsung jalan di mode `FullRun`.

4. **Perhitungan Progressive Mean dan handling `N/A`**
   - Hasil replikasi `Run_Ke` (1-10) diurutkan secara numerik dan dicek pakai `seen_keys` supaya tidak ada kunci duplikat.
   - Kalau pembagi nol (`Rx = 0` atau `Tx = 0`), skrip otomatis menulis `"N/A"`.
   - Sebanyak 17 kolom `ProgMean_*` dihitung memakai penghitung penyebut valid (`valid_k`) supaya baris `"N/A"` tidak menarik turun rata-rata kumulatif.

## Prasyarat

- Python 3.8 atau lebih baru.
- Tidak perlu `pip install` karena semua modul pakai library bawaan (`argparse`, `csv`, `re`, `pathlib`).

## Cara Penggunaan

Jalankan skrip lewat terminal (PowerShell, CMD, atau Bash/WSL2) dengan mengarahkan `-d` ke folder yang berisi file `.tr` dan `-o` ke path file CSV output:

```bash
python vanet_trace_parser_ns3.py -d <folder_trace_tr> -o <output_file.csv>
```

### Argumen CLI

| Argumen | Singkatan | Wajib | Deskripsi |
| :--- | :---: | :---: | :--- |
| `--dir` | `-d` | Ya | Path folder target yang berisi file `.tr` (dipindai secara rekursif) |
| `--output` | `-o` | Ya | Path dan nama file CSV output (UTF-8, 52 kolom) |
