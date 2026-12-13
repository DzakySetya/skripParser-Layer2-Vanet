# VANET NS-3 Trace Parser (`vanet_trace_parser_ns3.py`)

Skrip parser Python 3 berbasis *streaming* $O(1)$ untuk mengekstrak metrik **Quality of Service (QoS)**, **Non-QoS (Routing Overhead)**, validasi **multi-hop (`T_direct`)**, dan **Progressive Mean** dari berkas *ASCII trace* (`.tr`) hasil simulasi **NS-3.48** dan **SUMO 1.27.1** pada jaringan **VANET (IEEE 802.11p)**.

Skrip ini dirancang menggunakan *pure Python 3 standard library* (tanpa dependensi eksternal seperti `pandas`), sehingga sangat ringan, portabel, dan mampu memproses berkas `.tr` berukuran multi-gigabyte (1,46 GB hingga 10,21 GB) dengan konsumsi puncak RAM hanya **~7,74 MB**.

---

## Konteks Proyek

Parser ini merupakan komponen inti pada tahap **Analisis & Ekstraksi Metrik** dalam proyek evaluasi ketahanan protokol routing V2V **AODV** (reaktif) dan **OLSR** (proaktif) pada kondisi **Normal** dan serangan **DoS UDP Broadcast Flooding (2 Mbps)**:

```text
SUMO 1.27.1 (Mobilitas) ──► NS-3.48 (Simulasi .tr) ──► vanet_trace_parser_ns3.py ──► Master Dataset CSV (52 Kolom)
```

- **Standar Jaringan:** IEEE 802.11p WAVE (`OfdmRate6MbpsBW10MHz`), subnet `10.1.1.0/24`
- **Cakupan Uji:** 13 skenario unik (1 Baseline, 11 OFAT Kelompok A–D, 1 RealMap Jl. Gandaria Tengah III) $\times$ 10 replikasi (`RngRun` 1–10) = **520 run**

---

## Fitur Utama

1. **Pemrosesan *Streaming* Memori Konstan $O(1)$**
   - Membaca berkas `.tr` baris demi baris (*line-by-line streaming*) dengan *fast pre-filter* (hanya memproses event `t`/`r` yang memuat `Ipv4Header`) sebelum menjalankan regex `LINE_RE` (12 grup token).
   - Teruji pada korpus data ~200,96 GB dan uji ketahanan berkas tunggal **10,21 GB** tanpa galat *Out-of-Memory* (RAM puncak terukur **7,74 MB**).

2. **Saringan Lintas-Layer (Layer 2 – Layer 4)**
   - **Kontrol Routing (Non-QoS):** Mengekstrak paket kontrol **AODV** (UDP port `654`: `RREQ`, `RREP`, `RERR`, serta memisahkan `HELLO` broadcast `.255`) dan **OLSR** (UDP port `698`: mendukung *piggybacking* pesan `HELLO` dan `TC`).
   - **Filtrasi Banjir DoS:** Membuang trafik *broadcast* `.255` (termasuk serangan DoS port `4000`, 1024 byte) agar tidak mencemari perhitungan *Goodput* dan QoS.
   - **Validasi Trafik V2V Legal & MAC Layer 2:** Hanya menghitung paket data legal (`dport == 9`, *payload* `512–572 B`), `Tx` pada node sumber asli (`Node 0`, `Retry=0`), serta memvalidasi alamat MAC tujuan `DA(RA)` pada `dst_node` untuk mencegah paket *overhearing* ikut terhitung sebagai `Rx`.

3. **Auto-Deteksi Deterministik `T_direct` & Mode `FullRun`**
   - Menghitung jumlah hop berdasarkan nilai TTL IPv4 (`hop = 64 - ttl + 1`).
   - Pada skenario OFAT (`detect_tdirect=True`), kemunculan pertama paket 1-hop (`TTL = 64`) pada **AODV-Normal** mengunci batas waktu `T_direct = float(int(t))` untuk memotong fase 1-hop secara sinkron pada keempat kondisi uji, merekap paket terbuang ke `OneHop_PileUp_Received`, serta menerapkan *post-loop trimming*.
   - Pada skenario peta nyata RealMap (`tok == "mh"`), `detect_tdirect=False` secara otomatis mengaktifkan mode **FullRun**.

4. **Mesin *Progressive Mean* & Penanganan `"N/A"` Aman**
   - Mengurutkan hasil replikasi `Run_Ke` (1–10) secara numerik dan mencegah bentrokan kunci duplikat (`seen_keys`).
   - Menulis `"N/A"` secara otomatis jika pembagi bernilai nol (`Rx = 0` atau `Tx = 0`).
   - Menghitung 17 kolom `ProgMean_*` menggunakan pelacak penyebut valid (`valid_k`) agar baris `"N/A"` tidak menggeser turun rata-rata kumulatif.

---

## Prasyarat

- **Python 3.8+** (hanya menggunakan pustaka standar: `argparse`, `csv`, `re`, `pathlib`)
- Tidak memerlukan instalasi paket pihak ketiga (`pip install` tidak diperlukan).

---

## Cara Penggunaan

Jalankan skrip melalui terminal (PowerShell, Command Prompt, atau Bash/WSL2) dengan menentukan direktori input (`-d`) yang berisi berkas `.tr` dan path berkas CSV keluaran (`-o`):

```bash
python vanet_trace_parser_ns3.py -d <folder_trace_tr> -o <output_file.csv>
```

### Argumen CLI

| Argumen | Singkatan | Wajib | Deskripsi |
| :--- | :---: | :---: | :--- |
| `--dir` | `-d` | Ya | Path direktori target yang berisi berkas `.tr` (dipindai secara rekursif) |
| `--output` | `-o` | Ya | Path dan nama berkas CSV hasil ekstraksi (UTF-8, 52 kolom) |

### Contoh Eksekusi

```powershell
# 1. Ekstraksi Skenario Baseline (10x Run)
python vanet_trace_parser_ns3.py -d "C:\Perkuliahan\PBL\hasil_Simulasi\Pengujian-10x-Baseline" -o "baseline-pengujian10x.csv"

# 2. Ekstraksi Skenario OFAT Kelompok A-D (10x Run)
python vanet_trace_parser_ns3.py -d "C:\Perkuliahan\PBL\hasil_Simulasi\Pengujian-10x-OFAT" -o "new1-master-pengujian10x-OFAT.csv"

# 3. Ekstraksi Skenario RealMap (Mode FullRun)
python vanet_trace_parser_ns3.py -d "C:\Perkuliahan\PBL\hasil_Simulasi\realMap" -o "master-realMap.csv"
```

---

## Struktur Output CSV (52 Kolom)

Berkas CSV yang dihasilkan terdiri dari **52 kolom** yang dikelompokkan sebagai berikut:

| Kelompok Kolom | Jumlah | Contoh Kolom |
| :--- | :---: | :--- |
| **Metadata Skenario** | 10 | `File`, `Protokol`, `Kondisi`, `Kelompok_OFAT`, `Variabel_Uji`, `Nilai_Variabel`, `Jumlah_Node`, `Jarak_m`, `Kecepatan_kmh`, `MaxRange_m` |
| **Validasi Jendela & Multi-Hop** | 7 | `T_direct_s`, `Window_Duration_s`, `Tx_Packets`, `Rx_Packets`, `Lost_Packets`, `OneHop_PileUp_Received`, `Hop_Count_Mean` |
| **Metrik QoS Utama** | 4 | `Throughput_kbps`, `PDR_pct`, `PLR_pct`, `Avg_Delay_ms` |
| **Metrik Non-QoS (Routing Overhead)** | 13 | `Routing_Overhead_Pkts`, `RO_per_s`, `NRL_Ratio`, `RO_Ratio`, `RO_Bytes`, `RO_Bytes_per_s`, `NRL_Bytes_Ratio`, `olsrHelloMsgs`, `olsrTcMsgs`, `aodvRreq`, `aodvRrep`, `aodvRerr`, `aodvHello` |
| **Indeks Replikasi** | 1 | `Run_Ke` (1–10) |
| **Progressive Mean** | 17 | `ProgMean_Throughput_kbps`, `ProgMean_PDR_pct`, `ProgMean_PLR_pct`, `ProgMean_Avg_Delay_ms`, beserta 13 `ProgMean_*` untuk metrik Non-QoS |

---

## Alur Kerja Internal Skrip

Secara garis besar, `vanet_trace_parser_ns3.py` (464 baris) bekerja dalam lima tahap:

1. **Pemindaian & Penjadwalan Ganda (`export_master_csv`):** Memindai `*.tr` via `rglob`, mengekstrak token nama berkas dengan `FILE_RE`, lalu memprioritaskan parsing `AODV-Normal` terlebih dahulu agar nilai `T_direct` dapat disinkronkan ke kondisi lain pada `(skenario, Run_Ke)` yang sama.
2. **Pembacaan *Streaming* & Pre-Filter (`parse_trace`):** Menyaring baris `t`/`r` yang memuat `Ipv4Header` dan mengekstrak header L2/L3/L4 menggunakan `LINE_RE`.
3. **Klasifikasi Paket & Pencatatan `Tx`/`Rx`:** Memisahkan paket kontrol routing, membuang banjir DoS, memvalidasi MAC `DA(RA)`, dan mengunci `T_direct` saat paket 1-hop pertama terdeteksi.
4. **Kalkulasi Metrik & Penanganan `"N/A"`:** Menghitung 4 metrik QoS dan 13 metrik Non-QoS pada jendela waktu sinkron `Window_Duration_s = effective_end - 5.0`.
5. **Akumulasi *Progressive Mean* & Ekspor CSV:** Menghitung rata-rata progresif per kelompok `(Protokol, Kondisi, Skenario)` dan menulis seluruh 52 kolom ke CSV UTF-8.

---

## Penulis

**Dzaky Setya Nugraha**  
*QoS & Performance Analyst* — D4 Teknik Multimedia dan Jaringan (TMJ)  
Politeknik Negeri Jakarta (PNJ)  
GitHub: [@DzakySetya](https://github.com/DzakySetya)
