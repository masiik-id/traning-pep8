# 🧱 10. Class & Function Definitions

## 📘 Definisi:
Class adalah struktur atau rancangan (blueprint) dalam pemrograman yang digunakan untuk membuat objek.
Di dalam class terdapat data (atribut) dan fungsi (metode) yang menggambarkan perilaku dari objek tersebut.

🎯 Analogi
Bayangkan kamu ingin membuat banyak mobil.
Sebelum membuatnya, kamu buat dulu rancangan mobil yang berisi:

- warna mobil,
- merk mobil,
- cara mobil berjalan.

Rancangan itulah yang disebut class.
Setiap mobil yang dibuat dari rancangan itu (misalnya Mobil A, Mobil B) disebut objek dari class tersebut.

## 📘 Definisi:

Function adalah blok kode yang digunakan untuk menjalankan satu tugas tertentu.
Fungsi bisa dipanggil kapan saja tanpa perlu menulis ulang kodenya, sehingga membuat program lebih rapi dan efisien.

### 🎯 Analogi:

Bayangkan kamu punya mesin pembuat kopi.
Kapan pun kamu ingin kopi, kamu cukup menekan tombol mesin, tidak perlu membuat dari awal.
Mesin itu bekerja secara otomatis sesuai perintahnya — itulah fungsi.



## 📘 Tujuan

PEP 8 memberikan panduan agar penulisan kelas (class) dan fungsi (def) tetap konsisten, mudah dibaca, serta memudahkan kolaborasi antar anggota tim.
Konsistensi ini juga membantu ketika menggunakan alat bantu seperti pydoc, black, atau flake8.

## ⚖️ Prinsip Dasar

Gunakan 2 baris kosong sebelum definisi kelas atau fungsi di tingkat atas (top-level).

Gunakan 1 baris kosong antar metode dalam kelas.

Selalu gunakan huruf kecil dan garis bawah (snake_case) untuk fungsi dan nama metode.

Gunakan huruf besar di awal (PascalCase) untuk nama kelas.

Gunakan argumen default tanpa spasi di sekitarnya, seperti arg=value, bukan arg = value.

## 1️⃣ Struktur Dasar Fungsi

### ✅ Contoh Benar
```python
def hitung_total(harga_barang: int, pajak: float = 0.1) -> float:
    """Menghitung total harga termasuk pajak."""
    return harga_barang + (harga_barang * pajak)
```
### ❌ Contoh Salah
```python
def hitung_total ( harga_barang , pajak = 0.1 ):
 return harga_barang + ( harga_barang * pajak )
```

Penjelasan:

- Tidak perlu spasi di dalam tanda kurung.
- Gunakan indentasi 4 spasi untuk isi fungsi.
- Gunakan anotasi tipe (type hints) agar fungsi mudah dipahami.

## 2️⃣ Struktur Dasar Kelas
### ✅ Contoh Benar
```python
class Pelanggan:
    """Representasi data pelanggan."""

    def __init__(self, nama: str, email: str):
        self.nama = nama
        self.email = email

    def kirim_email(self) -> None:
        """Mengirim email ke pelanggan."""
        print(f"Mengirim email ke {self.email}")
```

### ❌ Contoh Salah
```python
class pelanggan:
 def __init__(self,nama,email):
  self.nama=nama
  self.email=email
 def kirimEmail(self):
  print("kirim email ke",self.email)
```

Penjelasan:

- Nama kelas seharusnya PascalCase, bukan huruf kecil semua.
- Setiap metode di dalam kelas harus diindentasi dengan 4 spasi.
- Nama metode mengikuti gaya snake_case.
- Gunakan docstring di level kelas dan metode untuk menjelaskan fungsinya.


## 3️⃣ Fungsi Panjang → Bagi Jadi Beberapa Fungsi
Jika fungsi terlalu panjang, pecah jadi beberapa fungsi kecil dengan tanggung jawab spesifik.
### ✅ Contoh Benar
```python
def proses_transaksi(pelanggan, jumlah):
    validasi_pelanggan(pelanggan)
    total = hitung_total(jumlah)
    kirim_email_konfirmasi(pelanggan, total)
```

### ❌ Contoh Salah
```python
def proses_transaksi(pelanggan, jumlah):
    # validasi
    if not pelanggan.is_active:
        raise Exception("Tidak aktif")
    # hitung total
    total = jumlah + (jumlah * 0.1)
    # kirim email
    print(f"Kirim email ke {pelanggan.email}")
```

Kenapa?<br>
Memisahkan logika memperjelas maksud fungsi dan mempermudah testing.

## 4️⃣ Gunakan Argumen Default dengan Bijak
### ✅ Contoh Benar
```python
def buat_laporan(status: str = "draft") -> None:
    """Membuat laporan dengan status default 'draft'."""
    print(f"Laporan dibuat dengan status: {status}")

```
### ❌ Contoh Salah
```python
def buat_laporan(status = "draft"):
    print("Laporan dibuat dengan status:", status)
```

Kenapa?<br>
- Tidak perlu spasi di sekitar tanda =.
- Gunakan anotasi tipe (: str) agar jelas parameter dan return-nya.

## 5️⃣ Gunakan @staticmethod dan @classmethod Bila Perlu
### ✅ Contoh Benar
```python
class Utilitas:
    """Fungsi bantu yang tidak tergantung instance."""

    @staticmethod
    def format_email(email: str) -> str:
        """Format email menjadi huruf kecil."""
        return email.lower()


```
### ❌ Contoh Salah
```python
class Utilitas:
    def format_email(email):
        return email.lower()

```

Kenapa?<br>
Tanpa @staticmethod, Python tetap mengirim argumen self, sehingga bisa menimbulkan error.


## 6️⃣ Baris Kosong Sesuai PEP 8
| Konteks                                   | Jumlah Baris Kosong | Contoh |
| ----------------------------------------- | ------------------- | ------ |
| Antara dua fungsi top-level               | 2 baris             | ✅      |
| Antara dua kelas                          | 2 baris             | ✅      |
| Antar metode dalam kelas                  | 1 baris             | ✅      |
| Di dalam fungsi (untuk memisahkan logika) | Seperlunya          | ✅      |

### Contoh
```python
def fungsi_pertama():
    pass


def fungsi_kedua():
    pass
```

## 7️⃣ Anotasi Tipe (Type Hints)
Gunakan type hints untuk memperjelas tipe data input/output.
### ✅ Contoh Benar
```python
def tambah(a: int, b: int) -> int:
    return a + b
```
### ❌ Contoh Salah
```python
def tambah(a, b):
    return a + b


```
kenapa<br>
Type hints membantu IDE dan tim memahami fungsi tanpa membaca seluruh isi logika.

## 🧭 Kesimpulan

| Aturan                            | Contoh Benar | Catatan                    |
| --------------------------------- | ------------ | -------------------------- |
| 2 baris kosong antar fungsi/kelas | ✅            | Memisahkan logika besar    |
| 1 baris kosong antar metode       | ✅            | Biar rapi dan mudah dibaca |
| Nama fungsi pakai `snake_case`    | ✅            | `def kirim_email()`        |
| Nama kelas pakai `PascalCase`     | ✅            | `class Pelanggan`          |
| Gunakan docstring                 | ✅            | Menjelaskan tujuan fungsi  |
| Hindari fungsi panjang            | ✅            | Pecah jadi fungsi kecil    |
| Gunakan type hints                | ✅            | Mempermudah kolaborasi     |


## ✨ Prinsip Utama
“Fungsi dan kelas adalah blok utama dalam Python.
Menulisnya dengan gaya konsisten bukan hanya membuat kode rapi,
tapi juga membantu tim memahami maksud dan tanggung jawab setiap bagian.”