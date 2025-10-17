# PEP 8 — Aturan Penggunaan Spasi (Whitespace)

## 🧩 Apa Itu Whitespace?
Whitespace adalah spasi, tab, atau baris kosong di dalam kode Python.
Meski terlihat sepele, penggunaan whitespace yang salah bisa membuat kode:

- Sulit dibaca,
- Tidak konsisten,
- Menyebabkan error yang susah dideteksi.

Tujuan dari aturan whitespace adalah **meningkatkan keterbacaan (readability)** dan menjaga agar semua kode terlihat seragam di tim.

## ⚙️ 1. Spasi di Sekitar Operator
#### ✅ Benar
```python
a = 5
b = 10
total = a + b
```
#### ❌ Salah
```python
a=5
b =10
total =a+b
```

#### 💡 Penjelasan:

- Tambahkan satu spasi di sebelah kiri dan kanan operator (=, +, -, *, dll).
- Tapi hindari spasi berlebihan.

### 🚫 Jangan Tambahkan Spasi Berlebihan
```python
# ❌ Salah
a             = 5
total        = a + b
```
✅ Gunakan satu spasi saja untuk alignment, bukan banyak.

## ⚙️ 2. Spasi Setelah Koma, Titik Koma, dan Titik Dua
### ✅ Benar
```python
def greet(name, age):
    print(name, age)
```
### ❌ Salah
```python
def greet(name ,age):
    print(name ,age)
```
### 💡 Tambahkan spasi setelah koma, bukan sebelum.

## ⚙️ 3. Spasi di Dalam Kurung
### ✅ Benar
```python
my_list = [1, 2, 3]
my_dict = {"name": "Arief", "age": 25}
```
### ❌ Salah
```python
my_list = [ 1, 2, 3 ]
my_dict = { "name" : "Arief", "age" : 25 }
```
### 💡 Tidak ada spasi di dalam tanda kurung, kurawal, atau kotak.

## ⚙️ 4. Spasi Sebelum Tanda Kurung Fungsi
### ✅ Benar
```python
print("Halo dunia")
```

### ❌ Salah
```python
print ("Halo dunia")
```
### 💡 Tidak ada spasi sebelum tanda ( ketika memanggil fungsi.

## ⚙️ 5. Spasi di Sekitar Tanda Kurung Index
### ✅ Benar
```python
item = data[0]
```

### ❌ Salah
```python
item = data [0]
```

## ⚙️ 6. Spasi di Dalam Slice (Potongan List)
### ✅ Benar
```python
numbers = [1, 2, 3, 4, 5]
print(numbers[1:4])
```

### ❌ Salah
```python
print(numbers[1 : 4])
```
### 💡 Tidak ada spasi di sekitar tanda titik dua (:) pada slice.

## ⚙️ 7. Spasi di Sekitar Operator =, Tapi Bukan di Default Argumen

### ✅ Benar
```python
def greet(name="Arief", age=25):
    pass

x = 10
y = 20
```

### ❌ Salah
```python
def greet(name = "Arief", age = 25):  # ❌ jangan
    pass
```
### 💡 Gunakan spasi di operator penugasan biasa (=), tetapi tidak di penugasan dalam parameter fungsi.

## ⚙️ 8. Spasi di Deklarasi Keyword return, yield, lambda
### ✅ Benar
```python
return x + y
square = lambda x: x * x
```

### ❌ Salah
```python
return(x + y)
square = lambda x : x * x
```
### 💡 Gunakan spasi di operator penugasan biasa (=), tetapi tidak di penugasan dalam parameter fungsi.


## 🧠 9. Penjajaran Vertikal (Alignment)
Jika perlu menjajarkan parameter panjang, gunakan indentasi,
bukan spasi manual.
### ✅ Benar

```python
result = some_function(
    first_arg, second_arg,
    third_arg, fourth_arg
)
```

### ❌ Salah
```python
result = some_function(first_arg, second_arg,
                       third_arg, fourth_arg)
```
### 💡 Tips Profesional
| Situasi                             | Aturan        |
| ----------------------------------- | ------------- |
| Setelah koma                        | ✅ 1 spasi     |
| Sebelum koma                        | ❌ Tidak boleh |
| Di dalam kurung `[ ]`, `( )`, `{ }` | ❌ Tidak boleh |
| Sebelum `(` fungsi                  | ❌ Tidak boleh |
| Di sekitar operator                 | ✅ 1 spasi     |
| Di default argumen fungsi           | ❌ Tidak boleh |

## ⚙️ 10. Gunakan Alat Pemeriksa Otomatis
Agar whitespace kamu selalu sesuai PEP 8:
```python
pip install black flake8
black .
flake8 .
```

Atau di VSCode:

```python
{
  "editor.formatOnSave": true,
  "python.formatting.provider": "black"
}
````

## 📋 Contoh Lengkap
```python
"""Contoh penggunaan spasi sesuai PEP 8."""


def hitung_total(harga, pajak):
    total = harga + pajak
    return total


data = [1, 2, 3, 4]
for i in range(len(data)):
    print(data[i])

```

### 🧩 Kesimpulan

- Gunakan spasi secukupnya — tidak lebih, tidak kurang.
- Tujuan utama: membuat kode mudah dibaca oleh manusia.
- Gunakan formatter otomatis seperti Black agar konsisten.