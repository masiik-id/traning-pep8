# PEP 8 — Panjang Baris (Line Length)

## 🧩 Apa Itu Panjang Baris?

Panjang baris adalah jumlah karakter maksimal dalam satu baris kode.
Tujuannya agar kode tetap mudah dibaca, terutama saat ditampilkan di layar kecil atau saat code review di GitHub/GitLab.


## 📏 Aturan Utama
| Jenis Baris          | Batas Maksimal  | Keterangan                              |
| -------------------- | --------------- | --------------------------------------- |
| Kode program         | **79 karakter** | Untuk keterbacaan yang baik             |
| Komentar & docstring | **72 karakter** | Biasanya tampilan terminal lebih sempit |


**Python tidak akan error kalau lebih dari 79 karakter,
tapi ini dianggap melanggar standar gaya penulisan (PEP 8).**

### ✅ Contoh yang Benar
```python
def process_data(user_id: int, data_source: str, output_format: str = "json") -> dict:
    """Proses data dari sumber tertentu dan kembalikan hasil terformat."""
    result = get_data_from_source(user_id, data_source)
    formatted = format_output(result, output_format)
    return formatted
```
- Setiap baris pendek dan mudah dibaca.
- Tidak perlu scroll horizontal di editor.

### ❌ Contoh yang Salah (Baris Terlalu Panjang)
```python
def process_data(user_id: int, data_source: str, output_format: str = "json") -> dict:  # baris ini sangat panjang dan sulit dibaca di layar sempit
    """Fungsi ini akan memproses data dari sumber tertentu dan mengembalikan hasil yang sudah diformat ke dalam format tertentu seperti JSON."""  # docstring juga terlalu panjang
```
- Baris terlalu panjang membuat sulit membaca dan mencari bug.


## ✂️ Jika Baris Terlalu Panjang, Gunakan Line Continuation
Ada beberapa cara yang disarankan oleh PEP 8 untuk memecah baris panjang:
### ✅ 1️⃣ Menggunakan Kurung (Direkomendasikan)
```python
result = process_user_data(
    user_id,
    data_source,
    output_format,
    validate=True,
    compress=False,
)
```
- Python otomatis tahu baris masih berlanjut selama masih di dalam ().

### ⚠️ 2️⃣ Menggunakan Backslash (\) (Tidak Direkomendasikan)
```python
result = process_user_data(user_id, data_source, output_format, \
                           validate=True, compress=False)
```
- Rentan error kalau ada spasi setelah \.
- Gunakan hanya jika tanda kurung tidak memungkinkan.

### ✅ 3️⃣ Untuk String Panjang
Gunakan penggabungan otomatis:
```python
message = (
    "File konfigurasi tidak ditemukan. "
    "Pastikan file berada di folder config "
    "dan coba jalankan ulang program."
)
```
- Python otomatis menggabungkan string literal yang bersebelahan.

## 💡 Tips di Editor
Buat panduan visual di VSCode agar kamu tahu batas 79 karakter:
```python
{
  "editor.rulers": [79],
  "editor.wordWrap": "wordWrapColumn",
  "editor.wordWrapColumn": 79
}
```
- Ini akan menampilkan garis vertikal di kolom ke-79.

### 🧠 Kenapa 79 Karakter?

- Dapat ditampilkan penuh di layar split view (dua jendela berdampingan).
- Mudah dibaca dalam terminal logs atau git diff.
- Banyak proyek besar Python (termasuk CPython) menggunakan batas ini.

### ⚙️ Rangkuman Cepat
| Aturan                | Keterangan                  |
| --------------------- | --------------------------- |
| Maksimum 79 karakter  | Untuk kode                  |
| Maksimum 72 karakter  | Untuk komentar/docstring    |
| Gunakan kurung `()`   | Untuk memecah baris panjang |
| Hindari `\`           | Rentan error                |
| Gunakan VSCode rulers | Bantu jaga batas panjang    |
