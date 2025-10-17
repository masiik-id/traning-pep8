# PEP 8 — Aturan Penamaan (Naming Conventions)

## 🧩 Mengapa Penamaan Itu Penting?

- Penamaan (naming) yang konsisten dan jelas membuat kode:
- Lebih mudah dibaca oleh orang lain,
- Mengurangi kesalahan interpretasi,
- Mencerminkan maksud dari fungsi atau variabel tanpa perlu membaca detail kodenya.

💡 Ingat: “Kode yang bagus adalah kode yang bisa dibaca seperti kalimat.”

## 🎯 Tujuan
- Standar ini memastikan setiap anggota tim:
- Menggunakan penamaan yang konsisten dan bermakna,
- Dapat membaca kode orang lain tanpa perlu menebak maksud variabel,
- Dapat mengembangkan modul baru tanpa membuat nama duplikat atau membingungkan.


## ⚙️ 1. Gaya Penulisan Berdasarkan Jenis Elemen
| Jenis                          | Gaya Penulisan  | Contoh                           | Keterangan                         |
| ------------------------------ | --------------- | -------------------------------- | ---------------------------------- |
| **Variabel / Fungsi / Method** | `snake_case`    | `get_user_data`, `total_harga`   | Huruf kecil + underscore `_`       |
| **Kelas / Exception**          | `PascalCase`    | `UserModel`, `DatabaseError`     | Huruf besar tiap kata              |
| **Konstanta (constant)**       | `UPPER_CASE`    | `MAX_RETRY`, `DEFAULT_PATH`      | Semua huruf besar + underscore `_` |
| **Private (internal)**         | `_snake_case`   | `_cache_data`, `_helper`         | Awali dengan `_`                   |
| **Module / File**              | `snake_case.py` | `data_handler.py`, `main_app.py` | Huruf kecil + underscore           |
| **Package / Folder**           | `snake_case`    | `my_project`, `utils_lib`        | Huruf kecil semua                  |

## 🧠 2. Penamaan Variabel
Nama variabel harus:
- Mewakili makna objek atau nilai yang disimpan.
- Gunakan kata benda (noun) karena variabel biasanya menyimpan data.
- Gunakan Bahasa Inggris, kecuali istilah teknis yang sudah baku di tim.
- Hindari singkatan kecuali sudah umum (misal: id, cfg, db).


### ✅ Benar
```python
user_name = "Arief"
total_harga = 25000
jumlah_barang = 5
invoice_date = "2025-10-13"
```
### ❌ Salah
```python
a = "Arief"              # ❌ tidak jelas maksudnya
data1 = 25000            # ❌ terlalu umum
totalHarga = 25000       # ❌ camelCase, bukan snake_case
harga_total_barang = 25000  # ❌ kata berulang
```
💡 Tips Penamaan Variabel
| Jenis Data            | Awalan Disarankan                       | Contoh                              |
| --------------------- | --------------------------------------- | ----------------------------------- |
| Angka / Nilai numerik | `total_`, `jumlah_`, `max_`, `min_`     | `total_harga`, `max_score`          |
| Objek / Entitas       | nama entitas langsung                   | `user`, `invoice`, `product_data`   |
| Boolean               | `is_`, `has_`, `can_`                   | `is_valid`, `has_error`, `can_edit` |
| Koleksi (list/dict)   | bentuk jamak (plural)                   | `users`, `items`, `records`         |
| Waktu / Tanggal       | `created_at`, `updated_on`, `timestamp` | `created_at = datetime.now()`       |


## 🧠 3. Penamaan Fungsi
### 🎯 Prinsip Dasar

Nama fungsi harus:
- Gunakan kata kerja (verb) di awal karena fungsi melakukan aksi.
- Menggambarkan tujuan dan hasil fungsi dengan jelas.
- Gunakan snake_case, huruf kecil semua.
- Hindari nama terlalu panjang (> 4 kata).



✅ Benar
```pyton
def get_user_by_id(user_id):
    """Mengambil data user berdasarkan ID."""
    pass

def calculate_total(price, tax):
    """Menghitung total harga termasuk pajak."""
    pass
```
❌ Salah
```python
def HitungTotal():   # ❌ PascalCase
    pass

def do_stuff():      # ❌ tidak jelas maksudnya
    pass
```


### 💡 Tips Penamaan Fungsi
| Tujuan Fungsi        | Awalan Disarankan               | Contoh                               |
| -------------------- | ------------------------------- | ------------------------------------ |
| Mengambil data       | `get_`, `fetch_`, `load_`       | `get_user_data`, `fetch_records`     |
| Mengubah / Menyimpan | `set_`, `update_`, `save_`      | `save_to_db`, `update_profile`       |
| Memeriksa kondisi    | `is_`, `has_`, `can_`           | `is_valid_user`, `has_permission`    |
| Melakukan proses     | `run_`, `process_`, `generate_` | `process_invoice`, `generate_report` |


## ⚙️ 4. Penamaan Kelas
🎯 Prinsip Dasar
- Gunakan PascalCase: huruf pertama setiap kata kapital.
- Gunakan kata benda (noun), karena class mewakili entitas / objek nyata.
- Jika class adalah turunan dari base tertentu, pertimbangkan suffix sesuai peran.

### ✅ Benar
```python
class UserAccount:
    pass

class DatabaseConnection:
    pass

class PaymentProcessor:
    pass
```
### ❌ Salah
```python
class user_account:   # ❌ huruf kecil
    pass

class processPayment: # ❌ camelCase dan kata kerja
    pass

```
💡 Gunakan PascalCase untuk nama class, dan akhiri dengan kata yang menjelaskan perannya (Manager, Model, Service, dll).

## ⚙️ 5. Penamaan Konstanta
🎯 Prinsip Dasar

- Gunakan huruf besar semua (UPPER_CASE).
- Gunakan underscore _ untuk memisahkan kata.
- Hanya untuk nilai tetap yang tidak akan berubah selama runtime.


### ✅ Benar
```python
MAX_RETRY = 3
DEFAULT_TIMEOUT = 60
API_BASE_URL = "https://api.example.com"
```
### ❌ Salah
```python
max_retry = 3          # ❌ bukan konstanta
DefaultTimeout = 60    # ❌ PascalCase
```
💡 Konstanta = nilai yang tidak berubah selama program berjalan. Gunakan huruf kapital semua.

## ⚙️ 6. Penamaan Modul & Package
### 🎯 Prinsip Dasar
- Gunakan huruf kecil semua.
- Gunakan _ hanya jika perlu pemisah kata.
- Hindari nama yang sama dengan library bawaan Python (json, sys, dll).


### ✅ Benar
```
rpa_project/
 ├── main.py
 ├── data_handler.py
 ├── utils/
 │   ├── file_tools.py
 │   └── string_helper.py
```

### ❌ Salah
```python
RPAProject/
 ├── DataHandler.py
 ├── Utils/
```

## ⚙️ 7. Private / Internal Naming
Gunakan _ di awal nama untuk menunjukkan bahwa fungsi/variabel bersifat internal,
tidak untuk digunakan di luar modul.
### ✅ Contoh
```python
def _connect_db():
    """Internal function, hanya dipakai di modul ini."""
    pass
```
💡 Gunakan _ hanya untuk hal yang tidak ingin diekspos secara publik.

## ⚙️ 8. Dunder (Double Underscore __)
Gunakan awalan is_, has_, atau can_ agar kode terbaca seperti kalimat logis.

### ✅ Benar
```python
is_active = True
has_permission = False
can_send_email = True

if is_active and has_permission:
    send_email()

```

### ❌ Salah
```python
active = True         # ❌ tidak jelas (adjective)
permission = False    # ❌ seharusnya has_permission
```

## ⚙️ 9. Hindari Nama yang Tumpang Tindih
Jangan gunakan nama variabel yang sama dengan modul atau fungsi bawaan Python.

### ✅ Benar
```python
user_list = [1, 2, 3]
user_id = 5
```
### ❌ Salah
```python
list = [1, 2, 3]     # ❌ menimpa list bawaan
id = 5               # ❌ tumpang tindih dengan built-in id()
```

## 💡 10. Tips & Trik Penamaan
| Tujuan                                       | Contoh                       | Catatan                              |
| -------------------------------------------- | ---------------------------- | ------------------------------------ |
| Singkatan boleh tapi konsisten               | `cfg`, `tmp`, `db`           | Hindari singkatan tidak jelas        |
| Boolean gunakan awalan `is_`, `has_`, `can_` | `is_valid`, `has_data`       | Mudah dibaca seperti kalimat         |
| Hindari nama 1 huruf kecuali loop kecil      | `for i in range(5):`         | Hindari `x, y, z` untuk hal kompleks |
| Hindari duplikasi kata                       | `user_data_data` ❌           | Redundant, bingung dibaca            |
| Nama fungsi sebaiknya kata kerja             | `load_file()`, `save_data()` | Lebih jelas maksudnya                |
| **Variabel data pengguna**        | `user_` diikuti objek           | `user_id`, `user_email`    |
| **Variabel sistem / konfigurasi** | awali dengan `sys_` atau `cfg_` | `sys_path`, `cfg_timeout`  |
| **Variabel sementara**            | gunakan awalan `tmp_`           | `tmp_file`, `tmp_data`     |
| **Loop kecil**                    | gunakan `i`, `j`, `k` (boleh)   | `for i in range(10):`      |
| **Variabel kompleks**             | hindari huruf tunggal           | ❌ `x, y` pada data penting |

## 📋 Contoh Lengkap
```python
"""Contoh penamaan variabel, fungsi, dan kelas sesuai standar Benang Putih RPA."""

# KONSTANTA
MAX_RETRY = 3
DEFAULT_TIMEOUT = 60

# VARIABEL
user_name = "Arief"
total_harga = 25000
is_active = True

# FUNGSI
def calculate_total(price, tax):
    """Hitung total harga setelah pajak."""
    return price + tax


# CLASS
class UserAccount:
    """Representasi data akun pengguna."""

    def __init__(self, user_id, user_name):
        self.user_id = user_id
        self.user_name = user_name
        self.is_active = True

    def deactivate(self):
        """Nonaktifkan akun pengguna."""
        self.is_active = False

```

## 🧩 Kesimpulan

- Gunakan snake_case untuk variabel & fungsi.
- Gunakan PascalCase untuk class & exception.
- Gunakan UPPER_CASE untuk konstanta.
- Hindari nama bentrok dengan bawaan Python.
- Penamaan harus jelas, konsisten, dan deskriptif.
- Gunakan nama yang mendeskripsikan objek / fungsi secara jelas.
- Tentukan pola awalan sesuai konteks (is_, get_, total_, cfg_).
- Gunakan snake_case untuk variabel/fungsi, PascalCase untuk class, dan UPPER_CASE untuk konstanta.
- Konsistensi adalah kunci agar kode tim mudah dipelihara.