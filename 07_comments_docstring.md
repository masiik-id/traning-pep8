# 🗒️ 7. Comments & Docstring (Komentar & Dokumentasi)

## 📘 Tujuan

Komentar dan docstring bukan sekadar pelengkap, tapi alat komunikasi antar manusia dalam kode.
Keduanya membantu tim memahami apa yang dilakukan kode dan mengapa dilakukan seperti itu, tanpa harus menebak-nebak logika program.

## ⚖️ Prinsip Dasar
1. Komentar bukan pengganti kode buruk.<br/>
Kode harus tetap jelas, komentar hanya membantu menjelaskan maksud.

2. Selalu update komentar ketika kode berubah.<br/>
Komentar usang jauh lebih berbahaya daripada tidak ada komentar sama sekali.

3. Gunakan bahasa yang konsisten (biasanya bahasa Inggris di proyek global, tapi boleh bahasa Indonesia untuk proyek internal asal konsisten).

4. Gunakan komentar untuk menjelaskan "mengapa", bukan "bagaimana".


## ✍️ Jenis Komentar
### 1️⃣ Inline Comment (Komentar di baris yang sama)

- Diletakkan di sisi kanan kode, diawali dengan dua spasi sebelum #.
- Gunakan hanya untuk menjelaskan hal singkat yang tidak langsung jelas.
    #### ✅Contoh Benar:

    ```python
    x = x + 1  # increment counter
    ```
    #### ✅Contoh Salah:

    ```python
    x = x + 1#increment counter
    ```

    Tips:
    - Jangan tulis hal yang sudah jelas dari kodenya.
    ```python
    x = x + 1  # tambah 1 ke x  ❌ (tidak perlu)
    ```

### 2️⃣ Block Comment (Komentar di atas blok kode)

- Digunakan untuk menjelaskan logika atau langkah-langkah.
- Setiap baris diawali dengan # dan satu spasi setelahnya.
    #### ✅Contoh Benar:

    ```python
    # Cek apakah user aktif dan punya izin sebelum kirim notifikasi
    if user.is_active and user.has_permission:
        send_email_notification()

    ```
    #### ✅Contoh Salah:

    ```python
    #Cek apakah user aktif dan punya izin sebelum kirim notifikasi
    if user.is_active and user.has_permission:
        send_email_notification()

    ```

### 3️⃣ Docstring (Komentar dokumentasi)
Docstring adalah komentar khusus yang berada di dalam fungsi, kelas, atau modul, menggunakan tanda kutip tiga (""").

Digunakan untuk menjelaskan apa yang dilakukan, parameter apa yang digunakan, dan apa yang dikembalikan.

#### 🧩 Penulisan Docstring
#### 🧠 Fungsi

#### Contoh Benar:
```python
def get_user_age(birth_year: int) -> int:
    """
    Menghitung umur user berdasarkan tahun lahir.

    Args:
        birth_year (int): Tahun lahir pengguna.

    Returns:
        int: Umur pengguna saat ini.
    """
    from datetime import datetime
    return datetime.now().year - birth_year
```

#### Contoh Salah:
```python
def get_user_age(birth_year):
    # Fungsi ini menghitung umur
    return 2025 - birth_year
```


### 🧱 Class

#### Contoh Benar:
```python
class User:
    """
    Representasi data pengguna dalam sistem.

    Attributes:
        name (str): Nama pengguna.
        email (str): Alamat email pengguna.
    """

    def __init__(self, name, email):
        self.name = name
        self.email = email
```
📦 Modul

Tambahkan docstring di bagian paling atas file .py.

Contoh:
```python
"""
modul: user_service.py
Deskripsi: Modul ini menangani proses autentikasi dan manajemen pengguna.
"""
```


## 💡 Tips Profesional

- ✅ Gunakan format standar docstring
Gunakan format yang diakui seperti Google style, NumPy style, atau reStructuredText.
Contoh (Google style) sudah digunakan di atas — paling mudah dibaca.

- ✅ Gunakan docstring hanya untuk hal penting.
Jika fungsinya sudah sangat jelas, docstring bisa di-skip agar tidak berlebihan.
- ✅ Komentar harus menjawab "mengapa", bukan "apa".
```python
# Menggunakan algoritma BFS karena dataset kecil dan butuh hasil cepat
result = bfs_search(tree)
```

### ✅ Gunakan alat bantu seperti:
- pydoc ::  → untuk membuat dokumentasi otomatis.
- Sphinx :: → untuk dokumentasi besar skala proyek.

### 🚫 Kesalahan Umum
### ❌ Komentar menjelaskan hal yang sudah jelas:
```python
x = 10  # Set x menjadi 10
```

### ❌ Komentar tidak di-update:
```python
# Hitung diskon 10%
price = get_discount(price, 0.2)  # Sebenarnya 20%
```


### ❌ Docstring tidak informatif:
```python
def process_data():
    """Proses data."""
    pass
```

### 🧭 Kesimpulan
Komentar dan docstring adalah alat bantu komunikasi antar programmer, bukan sekadar hiasan.
Gunakan mereka untuk:

- Menjelaskan tujuan dan alasan kode dibuat seperti itu.
- Menyederhanakan pemahaman tim terhadap sistem besar.
- Meningkatkan maintainability proyek.

✨ Kode yang baik menjelaskan dirinya sendiri, tapi kode yang luar biasa juga mendokumentasikan alasannya."