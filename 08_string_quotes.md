# 🧵 8. String Quotes (Tanda Kutip untuk String)

## 📘 Tujuan

Python memperbolehkan kita menulis string dengan tanda kutip tunggal '...' atau ganda "...".
Namun agar konsisten dan mudah dibaca, PEP 8 memberikan panduan cara memilih dan menggunakannya dengan benar.

## ⚖️ Prinsip Dasar

1. Pilih satu gaya (kutip tunggal atau ganda) dan gunakan secara konsisten di seluruh proyek.
→ PEP 8 tidak mewajibkan ' atau ", tapi konsistensi lebih penting.

2. Gunakan kutip yang berlawanan jika ingin menghindari escape character.
Contoh: "It's OK" lebih rapi daripada 'It\'s OK'.

3. Gunakan triple quotes (''' atau """) hanya untuk:
- Docstring (komentar dokumentasi),
- atau string multiline (beberapa baris).

### ✅ Contoh yang Benar
```python
# Menggunakan kutip tunggal konsisten
greeting = 'Halo Dunia'
title = 'Laporan Penjualan'

# Menghindari escape yang tidak perlu
message = "Hari ini cuacanya cerah, it's a good day!"

# Docstring atau string multiline
def welcome_message():
    """
    Mengembalikan pesan sambutan untuk pengguna baru.
    """
    return """Selamat datang di aplikasi Benang Putih.
Silakan login untuk melanjutkan."""
```

### ❌ Contoh yang Salah
```python
# Campur kutip tanpa alasan
greeting = "Halo Dunia'
title = 'Laporan "Penjualan"'

# Escape tidak perlu
message = 'Hari ini cuacanya cerah, it\'s a good day!'

# Menggunakan triple quotes untuk string satu baris
text = """Ini seharusnya tidak pakai triple quotes"""
```

## 💡 Tips Praktis
### 1️⃣ Gunakan Formatter Otomatis

Gunakan black agar kutipan otomatis diseragamkan.
Black default-nya menggunakan kutip ganda (" ") untuk semua string kecuali bila diperlukan sebaliknya.
```
black .
```

### 2️⃣ Gunakan repr() untuk debugging
Jika kamu butuh melihat string lengkap dengan karakter escape-nya:
```python
text = "Halo\nDunia"
print(repr(text))  # output: 'Halo\nDunia'
```

### 3️⃣ Gunakan f-string untuk format string modern
```python
name = "Arief"
print(f"Halo, {name}!")  # Lebih efisien dan mudah dibaca
```

### ✨ Best Practice (Disarankan Tim Python Modern)
| Jenis String                          | Disarankan Menggunakan | Alasan                                                  |
| ------------------------------------- | ---------------------- | ------------------------------------------------------- |
| String biasa                          | `"..."`                | Lebih konsisten dengan formatter modern (Black, Flake8) |
| String berisi kutip ganda di dalamnya | `'...'`                | Menghindari escape berlebihan                           |
| Multiline / docstring                 | `"""..."""`            | Sesuai PEP 257 dan dokumentasi Python                   |
| F-string format                       | `f"..."`               | Lebih bersih dan cepat dibanding `.format()`            |

## 🧭 Kesimpulan
### Konsistensi adalah kunci.
Gunakan satu gaya kutip di seluruh proyek.
PEP 8 tidak memaksa ' atau ", tapi tim kamu harus punya kesepakatan gaya tetap agar kode terlihat rapi dan seragam.

### 🔍 Rangkuman Cepat
| Aturan                             | Contoh Benar      | Contoh Salah                    |
| ---------------------------------- | ----------------- | ------------------------------- |
| Konsisten                          | `"Halo Dunia"`    | `"Halo"` dan `'Dunia'` dicampur |
| Hindari escape berlebihan          | `"It's OK"`       | `'It\'s OK'`                    |
| Triple quote hanya untuk multiline | `"""Docstring"""` | `"""String pendek"""`           |
