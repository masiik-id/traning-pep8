# PEP 8 — Aturan Penulisan import

## 🧩 Apa Itu Import?

Dalam Python, import digunakan untuk memanggil modul atau pustaka eksternal agar bisa digunakan di dalam program.
Contoh sederhana:

```pyton
import os
import sys
```

Namun, urutan dan cara menulis import sangat penting agar kode tetap:
- Rapi,
- Mudah dibaca,
- Tidak membingungkan ketika banyak dependensi digunakan.

## 📏 Aturan Utama PEP 8
PEP 8 menyarankan agar urutan import dibagi menjadi tiga kelompok utama:

1. Import bawaan Python (standard library) </br>→ Contoh: os, sys, datetime

2. Import pihak ketiga (third-party) </br> → Contoh: requests, pandas, flask

3. Import lokal/proyek sendiri (local imports)</br>
→ Contoh: from myapp.utils import helper

💡 Tambahkan satu baris kosong antar kelompok.

### ✅ Contoh yang Benar
```python
# Standard library
import os
import sys
from datetime import datetime

# Third-party
import requests
from flask import Flask

# Local project
from myapp.utils import log_to_file
from myapp.database import connect_db
```

### 🧠 Penjelasan:

- Setiap kelompok dipisahkan oleh satu baris kosong.
- Import disusun dalam urutan standard → third-party → local.
- Menggunakan satu per baris, bukan banyak sekaligus.

### ❌ Contoh yang Salah
```python
import requests, os, sys
from flask import Flask
from myapp.database import connect_db
from myapp.utils import log_to_file
```

### 🚫 Kesalahan:

- Menggabungkan banyak modul dalam satu baris (import requests, os, sys).
- Tidak ada pemisahan kelompok import.
- Urutan tidak jelas antara library bawaan dan pihak ketiga.


## 📚 Aturan Tambahan
### 1️⃣ Gunakan import per baris
```python
# ✅ Benar
import os
import sys

# ❌ Salah
import os, sys
```
### 2️⃣ Gunakan from ... import ... hanya bila perlu
```python
# ✅ Benar (spesifik)
from math import sqrt

# ❌ Hindari ini (membingungkan)
from math import *
```
### 3️⃣ Import lokal ditempatkan di bawah atau di dalam fungsi bila dibutuhkan
Jika suatu library hanya digunakan oleh satu fungsi,
bisa di-import di dalam fungsi untuk mempercepat waktu load:
```python
def read_excel(file_path):
    import pandas as pd  # hanya digunakan di sini
    return pd.read_excel(file_path)

```

## 💡 Tips Praktis
### 🔸 Gunakan isort untuk mengatur urutan import otomatis
Jalankan perintah berikut:
```python
pip install isort
isort .
```
Atau tambahkan ke VSCode agar otomatis saat menyimpan:
```python
{
  "editor.codeActionsOnSave": {
    "source.organizeImports": true
  }
}
```
### 📋 Urutan Lengkap Menurut PEP 8
| Kelompok                | Contoh Modul                      | Pemisahan      | Keterangan           |
| ----------------------- | --------------------------------- | -------------- | -------------------- |
| **1. Standard Library** | `os`, `sys`, `json`, `datetime`   | ✅ baris kosong | Modul bawaan Python  |
| **2. Third-Party**      | `requests`, `numpy`, `flask`      | ✅ baris kosong | Modul dari `pip`     |
| **3. Local Imports**    | `myapp.models`, `config.settings` | -              | Modul buatan sendiri |

## 🧠 Tips Profesional
- Urutkan import secara alfabetis dalam setiap kelompok.
<br>→ Mudah dicari, mudah difilter.
- Gunakan alias dengan jelas untuk import panjang:
```python
import numpy as np
import pandas as pd
```

### Jangan pernah menggabungkan import dan kode dalam baris yang sama:
```python
import os; print(os.getcwd())  # ❌ Sangat tidak disarankan
```

### ⚙️ Contoh Lengkap
```python
"""Contoh struktur import yang ideal."""

# Standard library
import os
import sys
from datetime import datetime

# Third-party
import requests
import pandas as pd

# Local project
from app.utils import logger
from app.config import settings


def main():
    print("Waktu saat ini:", datetime.now())
    logger.info("Program berjalan di", os.getcwd())
```

## 📌 Rangkuman Cepat
| Aturan                                | Penjelasan                   |
| ------------------------------------- | ---------------------------- |
| Import dibagi jadi 3 kelompok         | standard, third-party, local |
| Gunakan 1 baris kosong antar kelompok | agar jelas dan rapi          |
| Satu import per baris                 | jangan digabung              |
| Hindari `from module import *`        | berpotensi konflik           |
| Gunakan alat bantu seperti `isort`    | untuk format otomatis        |
