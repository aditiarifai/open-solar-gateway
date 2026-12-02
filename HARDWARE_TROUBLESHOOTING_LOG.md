# Hardware Troubleshooting & History Log — Open Solar Gateway (ESP32-C3)

Catatan kronologis seluruh *baseline* yang sudah terbukti *working*, insiden kerusakan, penggantian komponen, dan hasil tes agar tidak ada pengecekan berulang di sesi berikutnya.

---

## 1. Known-Good Baseline (Sudah Terbukti Working — Jangan Diulang)

Seluruh bagian di bawah ini **sudah terbukti 100% *working*** pada pengujian awal di Bekasi (saat pakai ESP32-C3 SuperMini + MAX485 5V + power USB laptop) dan **tidak ada perubahan**:
- **Inverter Growatt SPF 5000 ES (Bekasi):** Setting `Program 28 = 001` (`Addr 1`) dan `Program 05 = USE`.
- **Kabel RJ45 & Port Growatt:** Port kanan `RS485`, polaritas `A` (Pin 2 Oranye solid) & `B` (Pin 1 Putih-Oranye) sudah benar dan *working*.
- **Firmware Modbus RTU (`open-solar-gateway`):** Logika frame `0x04`, CRC16, dan kontrol `DE+RE` sudah terbukti *working*.

---

## 2. Kronologi Insiden & Perubahan Hardware

### [Insiden 1] Kerusakan Jalur VCC pada ESP32-C3 SuperMini & Pergantian Board
- **Penyebab:** Penggunaan adaptor **USB PD** merusak jalur VCC pada **ESP32-C3 SuperMini**; IC RS485 pada modul ikut diganti.
- **Tindakan Penggantian:**
  - Board diganti dari **ESP32-C3 SuperMini** → **CORE-ESP32 (ESP32-C3 DevKit)** ([foto atas](snapshots/core-esp32-c3-top.jpg) | [pinout belakang](snapshots/core-esp32-c3-back-pinout.jpg)), pinout sesuai `HARDWARE_WIRING_DIAGRAM.md` (`6412c62`): `DI = GPIO 5`, `DE+RE = GPIO 3`, `RO = GPIO 6`.
  - IC pada modul RS485 diganti ke **`SP3485`** (3.3V transceiver).
  - Suplai `VCC` modul RS485 diubah ke **3.3V**; seluruh pin sinyal dihubungkan **langsung tanpa *level shifter***.

### [Tes 1 — Akhir Pekan di Bandung]
- Pengujian **CORE-ESP32 (ESP32-C3 DevKit) + modul SP3485 (3.3V)** di Bandung dilaporkan **working dan merespons**.

### [Tes 2 — 02 Des 2026 di Bekasi (Terhubung ke Growatt)]
- **Firmware:** Commit `6412c62` di-compile (`cargo build`) dan di-flash ke `COM12` (ESP32-C3 rev `v0.4`, MAC `70:af:09:87:e5:a0`).
- **Hasil Serial Monitor:**
  - Boot normal, SoftAP `OpenSolarGateway-Setup` (`192.168.71.1`) aktif, RS485 init `DI=GPIO5(TX), DE+RE=GPIO3, RO=GPIO6(RX)`.
  - Modbus polling gagal: `Modbus RS485 Timeout / Error: Modbus response too short / timeout: 0 bytes (expected 109)`.
- **Observasi Fisik:** LED power pada modul RS485 tampak redup (normal karena resistor seri LED modul dirancang untuk 5V, kini disuplai 3.3V).

---

## 3. Analisis Fokus (Hanya Delta yang Berubah: `MAX485 5V` → `SP3485 3.3V` + `CORE-ESP32`)

Karena sisi Growatt, kabel RJ45, A/B, dan firmware sudah *known-good*, investigasi di kantor difokuskan murni pada perbedaan hardware baru:

1. **Drive strength `SP3485` di 3.3V vs. beban bus Growatt (`R7 = 120Ω`):**
   - Modul biru standar memiliki resistor terminasi `R7` (120Ω) + bias `R5/R6` (20kΩ) untuk 5V. Di 3.3V, tegangan diferensial `VOD (A-B)` lebih kecil (~1.5V) dan berisiko drop jika rail 3.3V LDO CORE-ESP32 turun saat Wi-Fi SoftAP aktif.
   - Waspadai kemungkinan IC `SP3485` pasaran berupa `MAX485` (5V) *re-marked*: bisa lolos tes jarak pendek di meja (Bandung), tetapi gagal men-drive bus Growatt jarak lebih panjang.
2. **Ukur rail 3.3V & sinyal di kantor:**
   - Ukur `VCC` di pin 8 SP3485 saat Wi-Fi aktif (pastikan stabil ≥ 3.2V).
   - Cek solderan kaki IC SP3485 & resistor SMD modul (antisipasi longgar saat perjalanan Bandung → Bekasi).
   - Tes *loopback* `GPIO 5 ↔ GPIO 6` pada CORE-ESP32 (harus terbaca `8 bytes`) untuk memastikan GPIO RX/TX board baru 100% sehat.
3. **Opsi Jangka Panjang:**
   - Pertimbangkan modul **Isolated TTL-to-RS485 3.3V/5V Auto-Direction** (`CA-IS3082W` / `XY-K485`) agar tahan *ground loop* dan tidak memerlukan pin `DE+RE`.
