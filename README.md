# Pertemuan 9 – REST API & Antarmuka Web IoT

## Deskripsi
Proyek ini merupakan implementasi sistem Internet of Things (IoT) menggunakan Node-RED, REST API, MQTT HiveMQ, dan Dashboard Web untuk monitoring suhu dan kelembapan serta kontrol perangkat.

## Teknologi yang Digunakan
- Node-RED
- MQTT HiveMQ
- REST API
- HTML, CSS, dan JavaScript
- Google Chrome

## Fitur
1. Monitoring suhu.
2. Monitoring kelembapan.
3. Menampilkan riwayat data sensor.
4. Kontrol perangkat melalui tombol Hidupkan dan Matikan.
5. Komunikasi data menggunakan MQTT.

## Endpoint API
| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/api/suhu` | Mengambil data suhu dan kelembapan |
| GET | `/api/history` | Mengambil riwayat sensor |
| POST | `/api/kontrol` | Mengirim perintah perangkat |

## Hasil Pengujian
- Suhu: 28.5 °C
- Kelembapan: 65%
- Riwayat sensor berhasil ditampilkan.
- Perintah kontrol berhasil dikirim melalui API dan MQTT.

## File Proyek
- `flows.json`: Konfigurasi flow Node-RED.
- `dashboard.html`: Antarmuka monitoring IoT.
- `screenshots/`: Dokumentasi hasil pengujian.

## Kesimpulan
Sistem monitoring IoT berhasil dibuat menggunakan Node-RED, REST API, dan MQTT HiveMQ. Dashboard dapat menampilkan data sensor serta mengirim perintah kontrol perangkat.
