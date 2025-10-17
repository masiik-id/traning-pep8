# PEP 8 — Baris Kosong (Blank Lines)

## 🧩 Apa Itu Baris Kosong?
Baris kosong (blank line) digunakan untuk memisahkan bagian logika kode agar lebih rapi dan mudah dibaca.
Python tidak membutuhkan baris kosong agar kode berjalan,
tetapi PEP 8 merekomendasikan penggunaannya untuk keterbacaan.

Bayangkan baris kosong seperti paragraf dalam tulisan — membantu pembaca memahami alur.

## 📏 Aturan Utama
| Konteks                                   | Jumlah Baris Kosong | Keterangan                                 |
| ----------------------------------------- | ------------------- | ------------------------------------------ |
| Antara **fungsi atau kelas tingkat atas** | **2 baris kosong**  | Untuk membedakan antar komponen utama      |
| Antara **metode dalam kelas**             | **1 baris kosong**  | Karena masih dalam ruang lingkup yang sama |
| **Di dalam fungsi/metode**                | Secukupnya          | Untuk memisahkan logika berbeda            |
| **Antara import dan kode utama**          | **1 baris kosong**  | Supaya kode lebih jelas terbaca            |

### ✅ Contoh yang Benar
```python
"""Contoh penggunaan baris kosong sesuai PEP 8."""

import os
import sys


def load_config():
    """Membaca file konfigurasi."""
    config_path = "config.yaml"
    if not os.path.exists(config_path):
        raise FileNotFoundError("Config file tidak ditemukan.")

    # Bagian 1: Baca file
    with open(config_path) as f:
        data = f.read()

    # Bagian 2: Proses data
    return data.splitlines()


def main():
    """Fungsi utama."""
    config = load_config()
    print("Konfigurasi berhasil dimuat.")
    print(config)


class Processor:
    """Contoh kelas dengan pemisahan metode yang rapi."""

    def __init__(self, name: str):
        self.name = name

    def process(self, data: list[str]):
        """Proses data."""
        for item in data:
            print(f"Memproses {item}...")

    def summarize(self):
        """Ringkasan hasil."""
        print(f"Pemrosesan selesai oleh {self.name}.")
```

### 🧠 Penjelasan:

- Dua baris kosong antar fungsi (load_config dan main).
- Satu baris kosong antar metode dalam kelas (process dan summarize).
- Baris kosong di dalam fungsi untuk memisahkan logika.

### ❌ Contoh yang Salah
```python
import os
import sys
def load_config():
    """Tidak ada baris kosong setelah import, sulit dibaca."""
    config_path = "config.yaml"
    if not os.path.exists(config_path):
        raise FileNotFoundError("Config file tidak ditemukan.")
    with open(config_path) as f:
        data = f.read()
    return data.splitlines()
def main():
    """Fungsi utama."""
    print("Halo dunia!")
```

#### 🚫 Masalah:
- Tidak ada baris kosong setelah import.
- Tidak ada dua baris kosong antar fungsi.
- Sulit dibaca karena “menempel”.

## 💡 Tips & Trik
### 1️⃣ Gunakan formatter otomatis
        black akan menambahkan baris kosong sesuai aturan PEP 8:
        ```python
        black .
        ```
### 2️⃣ Hindari baris kosong berlebihan
Contoh yang terlalu banyak baris kosong juga salah:
```python
def hello():


    print("Hai!")  # ❌ Tidak perlu lebih dari satu baris kosong
```

### 3️⃣ Gunakan baris kosong untuk memisahkan blok logika

Contoh yang benar:
```python
def register_user(data):
    """Registrasi pengguna baru."""
    # Validasi data
    validate(data)

    # Simpan ke database
    save_to_db(data)

    # Kirim email konfirmasi
    send_email(data)
```

## ⚙️ Rangkuman Cepat
| Situasi                        | Jumlah Baris Kosong | Catatan |
| ------------------------------ | ------------------- | ------- |
| Antarkelas/fungsi tingkat atas | 2                   | ✅       |
| Antarmetode dalam kelas        | 1                   | ✅       |
| Dalam fungsi/metode            | Secukupnya          | ✅       |
| Setelah import                 | 2                   | ✅       |
| Terlalu banyak baris kosong    | ❌                   | Hindari |


## ✨ Tips Editor

Agar mudah menjaga konsistensi, aktifkan auto formatting di VSCode:
```python
{
  "editor.formatOnSave": true,
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter"
  }
}
```

Setiap kali kamu menekan Ctrl + S, VSCode akan otomatis:

- Menambahkan blank line yang tepat.
- Menghapus blank line berlebihan.
- Menjaga jarak antar fungsi & kelas.
