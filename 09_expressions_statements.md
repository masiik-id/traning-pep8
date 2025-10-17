# ⚙️ 9. Expressions & Statements
(Ekspresi dan Pernyataan dalam Kode Python)

## 📘 Tujuan
Bagian ini membahas cara menulis ekspresi dan pernyataan Python secara bersih, konsisten, dan mudah dibaca.
Walaupun hasil eksekusinya sama, gaya penulisan yang rapi akan mempermudah debugging, review, dan kolaborasi tim.

## ⚖️ Prinsip Dasar
1. Tulislah kode yang mudah dibaca, bukan yang paling singkat. <br>
Hindari “one-liner” yang sulit dipahami.
2. Gunakan tanda kurung secukupnya, bukan berlebihan.
3. Hindari ekspresi kompleks dalam satu baris.<br>
Pecah jadi beberapa langkah agar lebih jelas.
4. Gunakan spasi secara konsisten di sekitar operator, sesuai aturan PEP 8.

## 1️⃣ Penggunaan Spasi di Ekspresi
✅ Contoh Benar
```python
total = harga_barang + pajak
diskon = (total * 10) / 100
if total >= 5000:
    kirim_bonus = True
```

❌ Contoh Salah
```python
total=harga_barang+pajak
diskon=( total*10 )/100
if(total>=5000): kirim_bonus=True
```

**Kenapa?<br>**
Spasi membantu otak memproses logika lebih cepat dan menjaga struktur kode tetap bersih.

## 2️⃣ Gunakan Operator Perbandingan dengan Jelas
### ✅ Contoh Benar
```python
if 0 < score < 100:
    print("Nilai valid")
```

### ❌ Contoh Salah
```python
if score > 0 and score < 100:
    print("Nilai valid")
```

**Kenapa?<br>**
Python mendukung chained comparison — lebih ringkas dan mudah dibaca.



## 3️⃣ Penulisan Pernyataan (Statements)
### ✅ Contoh Benar
```python
if user.is_active:
    send_email()
else:
    log_inactive_user()
```

### ❌ Contoh Salah
```python
if user.is_active: send_email()
else: log_inactive_user()
```

**Kenapa?<br>**
Menulis pernyataan di satu baris membuat kode sulit dibaca dan mudah terlewat saat review.



## 📜 4️⃣ Jangan Gunakan Banyak Pernyataan dalam Satu Baris
### ✅ Contoh Benar
```python
do_something()
do_something_else()

```

### ❌ Contoh Salah
```python
do_something(); do_something_else()
```

**Kenapa?<br>**
Tanda titik koma (;) membuat kode tampak seperti C/Java — tidak sesuai gaya Pythonik dan susah dilacak bila terjadi error.

## 5️⃣ Gunakan is dan is not untuk Perbandingan Identitas
### ✅ Contoh Benar
```python
if result is None:
    handle_empty_result()
```

### ❌ Contoh Salah
```python
if result == None:
    handle_empty_result()
```

**Kenapa?<br>**
is membandingkan identitas objek (apakah benar-benar None), bukan nilainya.



## 6️⃣ Gunakan in dan not in untuk Keanggotaan
### ✅ Contoh Benar
```python
if user_role in allowed_roles:
    grant_access()
```

### ❌ Contoh Salah
```python
if user_role == 'admin' or user_role == 'editor' or user_role == 'manager':
    grant_access()
```

**Kenapa?<br>**
Lebih ringkas, ekspresif, dan Pythonik.




## 7️⃣ Gunakan Ternary Expression dengan Bijak
- Ternary Expression = a if kondisi else b
- Gunakan hanya untuk kondisi sederhana.

### ✅ Contoh Benar
```python
status = "Aktif" if user.is_active else "Nonaktif"

```

### ❌ Contoh Salah
```python
status = "Aktif" if user.is_active and user.age > 18 and not user.is_banned else "Nonaktif"
```

**Kenapa?<br>**
Kondisi terlalu kompleks sebaiknya dipisahkan dengan if biasa agar mudah dibaca.


## 💬 8️⃣ Gunakan Garis Baru untuk Ekspresi Panjang

### ✅ Contoh Benar
```python
total_harga = (
    harga_barang
    + pajak
    - diskon
    + ongkir
)

```

### ❌ Contoh Salah
```python
total_harga = harga_barang + pajak - diskon + ongkir
```

**Kenapa?<br>**
Baris panjang sulit dibaca dan rentan melebihi batas 79 karakter (aturan PEP 8 bagian 2).



## 🧰 9️⃣ Gunakan Formatter dan Linter
- Black → otomatis memperbaiki format ekspresi.
- Flake8 → mendeteksi ekspresi yang berlebihan atau tidak sesuai gaya.

### 🧭 Kesimpulan
| Aturan                            | Contoh Benar                 | Catatan                  |
| --------------------------------- | ---------------------------- | ------------------------ |
| Satu pernyataan per baris         | `if ...: do()` ❌             | Gunakan blok multi-baris |
| Spasi di sekitar operator         | `x = a + b` ✅                | Bukan `x=a+b`            |
| Gunakan `is` untuk None           | `if x is None:` ✅            | Jangan `== None`         |
| Gunakan `in` / `not in`           | `if a in b:` ✅               | Lebih Pythonik           |
| Hindari ekspresi terlalu kompleks | Pecah menjadi beberapa baris | Lebih mudah dibaca       |

### ✨ Prinsip Utama
“Kode Python yang baik terlihat seperti bahasa Inggris sederhana, bukan teka-teki.”

Konsistensi dan keterbacaan jauh lebih penting daripada kecepatan menulis.
Tim yang disiplin terhadap gaya ekspresi akan lebih mudah menjaga kualitas dan stabilitas proyek jangka panjang.