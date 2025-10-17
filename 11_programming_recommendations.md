# 11. Rekomendasi Pemrograman (Programming Recommendations)

Bagian ini mencakup cara menulis kode Python yang bersih, efisien, dan mudah dirawat — bukan hanya soal gaya, tapi juga good practices dalam logika dan struktur program.

## 🎯 Prinsip Dasar

“Code is read much more often than it is written.”
— Artinya: tulislah kode untuk manusia, bukan hanya untuk mesin.

Gunakan pendekatan explicit, clear, dan predictable.
Jangan terlalu cerdas — jadilah jelas dan konsisten.

## ✅ Panduan Utama
### 1. Gunakan is / is not untuk membandingkan dengan None
    ```python
    # ✅ Benar
    if value is None:
        handle_missing()

    # ❌ Salah
    if value == None:
        handle_missing()
    ```

**is** membandingkan identitas objek, bukan nilai, sehingga lebih akurat untuk None.

### 2. Hindari penggunaan == True atau == False
    ```python
    # ✅ Benar
    if is_ready:
        start_process()

    # ❌ Salah
    if is_ready == True:
        start_process()
    ```

Cukup gunakan variabel boolean langsung, karena sudah bernilai True/False.

### 3. Gunakan operator logika eksplisit
```python
# ✅ Benar
if a is not None and a > 10:
    print("Valid")

# ❌ Salah
if a and a > 10:
    print("Valid")
```
Ini membuat kode lebih aman dari error ketika a bernilai None.

### 4. Gunakan startswith() dan endswith() daripada slicing
```python
✅ Benar
if filename.endswith(".txt"):
    print("Text file detected")

❌ Salah
if filename[-4:] == ".txt":
    print("Text file detected")
```
Lebih mudah dibaca dan bebas dari potensi index error.

### 5. Hindari “bare except” tanpa jenis exception
```python
✅ Benar
try:
    process_file()
except FileNotFoundError:
    print("File tidak ditemukan.")

❌ Salah
try:
    process_file()
except:
    print("Terjadi kesalahan.")
```

Menangkap semua exception tanpa spesifik bisa menyembunyikan bug penting.


### 6. Gunakan with untuk operasi file dan resource
```python
✅ Benar
with open("data.txt") as file:
    data = file.read()

❌ Salah
file = open("data.txt")
data = file.read()
file.close()
```
with memastikan file ditutup otomatis walaupun ada error.


### 7. Gunakan list comprehension bila sesuai
```python
✅ Benar
squares = [x**2 for x in range(10)]

# ❌ Salah
squares = []
for x in range(10):
    squares.append(x**2)
```

Lebih ringkas dan pythonic, tapi hindari jika terlalu kompleks.

### 8. Gunakan fungsi enumerate() daripada range(len())
```python
✅ Benar
for i, value in enumerate(items):
    print(i, value)

❌ Salah
for i in range(len(items)):
    print(i, items[i])
```

Lebih jelas, dan menghindari potensi error indexing.


### 9. Hindari import berlebihan dalam satu file
Jika sebuah modul terlalu panjang karena banyak dependensi, pisahkan menjadi beberapa modul yang lebih kecil.

### 10. Gunakan f-string untuk formatting
```python
✅ Benar
print(f"Halo {name}, umurmu {age}")

❌ Salah
print("Halo {}, umurmu {}".format(name, age))
```
f-string lebih cepat, mudah dibaca, dan mendukung ekspresi langsung.

## 💡 Tips & Trik

- Gunakan fungsi kecil dengan satu tanggung jawab (single responsibility).
- Hindari nested if terlalu dalam — gunakan return lebih awal (early exit).
- Lebih baik jelas dan lambat daripada cerdas tapi sulit dibaca.
- Komentar boleh sedikit, asal kode sudah menjelaskan dirinya sendiri.

### 🧠 Contoh Mini: Kombinasi Prinsip Baik
```python
def process_user_data(user):
    """Validasi dan proses data user."""
    if user is None:
        return "User tidak ditemukan."

    if not user.is_active:
        return "User tidak aktif."

    with open(f"{user.username}.txt", "w") as f:
        f.write(f"Nama: {user.name}\nStatus: Aktif")

    return "Data user berhasil diproses."
```

### ✅ Kode di atas:

- Menggunakan is None dengan benar.
- Menggunakan with untuk file.
- Menggunakan f-string.
- Memiliki struktur logis dan mudah dipahami.