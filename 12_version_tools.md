# 🧰 12. Versi & Tools Pendukung (Version & Tools)

PEP 8 tidak hanya berbicara tentang gaya penulisan, tapi juga mendorong penggunaan alat bantu otomatis agar standar ini bisa diterapkan secara konsisten oleh semua anggota tim.

Bagian ini menjelaskan alat, versi Python, dan praktik manajemen kode yang disarankan agar tim tetap produktif dan terhindar dari perbedaan gaya antar developer.

## 🐍 1. Versi Python
- Gunakan versi Python 3.8 atau lebih baru (disarankan 3.10+).
- Hindari Python 2 karena sudah tidak didukung sejak 2020.
- ✅ Disarankan: Python 3.10 atau 3.11
- 🧩 Kompatibilitas lebih baik, performa lebih tinggi, dan mendukung sintaks baru (seperti pattern matching).

## ⚙️ 2. Virtual Environment
Gunakan virtual environment untuk memisahkan dependensi tiap proyek:

```
python -m venv .venv
source .venv/bin/activate   # Linux / Mac
.venv\Scripts\activate      # Windows
```

Tujuannya agar setiap project memiliki lingkungan terisolasi dan tidak bentrok dengan sistem global Python.


## 📦 3. File Dependensi
Gunakan file requirements.txt untuk menyimpan daftar library:
```
# contoh requirements.txt
black
flake8
isort
requests
rpa-framework
```

Instalasi:
```
pip install -r requirements.txt
```

## 🧹 4. Code Formatter: black
black adalah formatter otomatis untuk Python yang mengikuti standar PEP 8 secara ketat. <br>

Gunakan perintah berikut untuk memformat seluruh proyek:

```
black .
```

Atau hanya satu file:

```
black my_module.py
```

Kelebihan Black:

- Konsisten dan cepat.
- Tidak perlu debat gaya indentasi.
- Otomatis menjaga panjang baris dan struktur kode.


## 🔄 5. Import Sorter: isort
isort mengatur urutan import agar rapi dan sesuai PEP 8.

```
isort .
```

Contoh:
```python
# ❌ Sebelum
import sys
import os
from datetime import datetime

# ✅ Sesudah
import os
import sys
from datetime import datetime
```

isort bisa digabung dengan black agar hasilnya sinkron:
```
isort . && black .
```

## 🔍 6. Linter: flake8
flake8 mendeteksi kesalahan gaya, sintaks, atau potensi bug kecil.

Jalankan:
```
flake8 .
```

Contoh output::
```java
my_module.py:10:5: E303 too many blank lines (3)
my_module.py:22:80: E501 line too long (82 > 79 characters)

```

Gunakan flake8 sebagai quality gate sebelum push ke repository.


## 🧪 7. Integrasi Editor (VS Code)
Di file .vscode/settings.json, tambahkan konfigurasi berikut agar editor otomatis mengikuti PEP 8:
```python
{
  "editor.insertSpaces": true,
  "editor.tabSize": 4,
  "editor.detectIndentation": false,
  "editor.formatOnSave": true,
  "python.formatting.provider": "black",
  "python.linting.flake8Enabled": true,
  "python.sortImports.args": ["--profile", "black"]
}
```
✨ Hasilnya:

- Setiap kali kamu menekan Ctrl + S, kode langsung rapi otomatis.
- Tidak perlu manual menjalankan black atau isort.

## 🔁 8. Pre-commit Hooks (Opsional)
Gunakan pre-commit -> untuk memastikan setiap commit sudah lolos pengecekan format. <br>
Contoh .pre-commit-config.yaml:
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.7.0
    hooks:
      - id: black
  - repo: https://github.com/PyCQA/isort
    rev: 5.12.0
    hooks:
      - id: isort
  - repo: https://github.com/PyCQA/flake8
    rev: 6.1.0
    hooks:
      - id: flake8
```

Instal dan aktifkan:
```
pip install pre-commit
pre-commit install
```

Setelah aktif, setiap kali kamu git commit, semua file otomatis diformat & dicek.

## 🧭 9. Standar Dokumentasi & Versi Kode
Gunakan docstring terstruktur untuk setiap fungsi/kelas dan tuliskan versi di header file:

```python
"""
Module: payment_processor
Author: Tim BenangPutih_RPA
Version: 1.0.3
Description: Mengatur logika pembayaran otomatis dan validasi transaksi.
"""
```
Dengan dokumentasi versi seperti ini, tim mudah melacak perubahan antar versi file tanpa harus buka Git log.

## 💡 Tips Tim BenangPutih_RPA

- Terapkan Black, isort, dan flake8 secara default di semua proyek.
- Simpan semua konfigurasi di folder .vscode agar tim memakai standar yang sama.
- Buat satu file template project standar (benangputih_rpa_template) berisi:
    - Struktur folder
    - .vscode/settings.json
    - requirements.txt
    - Pre-commit config


## 🏁 Kesimpulan
Dengan mengikuti PEP 8 dan menggunakan alat bantu seperti black, isort, dan flake8:

- Kode lebih konsisten dan profesional
- Tim bisa bekerja tanpa konflik gaya
-  Review jadi lebih fokus ke logika bukan formatting