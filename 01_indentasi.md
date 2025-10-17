# 01_indentasi.md — Indentasi (Indentation)

## Apa itu Indentasi?
Indentasi adalah **penggunaan spasi di awal baris kode** untuk menunjukkan blok logika dalam Python.
Python **mengandalkan indentasi** (bukan tanda kurung {} seperti bahasa lain) untuk menentukan scope dari fungsi, kondisi, dan perulangan.

Kalau indentasi salah, kode Python **tidak akan bisa dijalankan.**

## Prinsip Dasar
- Gunakan **4 spasi** per level indentasi.
- ❌ Jangan menggunakan **tab**.
- ✅ Jangan mencampur tab dan spasi, — ini penyebab umum error IndentationError..
- Atur editor agar otomatis memasukkan spasi saat menekan Tab.

### Contoh Benar
```python
def greet(name: str) -> None:
    """Menampilkan salam."""
    if name:
        print(f"Halo, {name}!")
    else:
        print("Halo, pengguna anonim!")
```

### Contoh yang Salah (Campur Tab dan Spasi)
```python
def greet_user(name: str):
	print(f"Halo, {name}!")  # ← Menggunakan tab
    print("Selamat datang!")  # ← Menggunakan spasi

Notes ::
Biasanya jika error seperti ini 
IndentationError: unindent does not match any outer indentation level
```

## Tips Praktis
- Di VSCode, tambahkan ke `.vscode/settings.json`:
```json
{
  "editor.insertSpaces": true,
  "editor.tabSize": 4,
  "editor.detectIndentation": false,
  "editor.formatOnSave": true
}
```
## Gunakan Formatter Otomatis
- Gunakan `black` untuk memperbaiki indentasi otomatis:
```bash
black .
```
Black akan otomatis mengganti semua tab menjadi 4 spasi dan menjaga format PEP 8.

## Kenapa Harus 4 Spasi?
- Mudah dibaca di semua editor.
- Konsisten dengan mayoritas proyek open-source Python (termasuk Django, Flask, dan Pandas).
- Terbukti paling nyaman untuk mata saat membaca blok kode yang dalam.

## ⚙️ Rangkuman Cepat

| Aturan                         | Keterangan                      | Contoh |
|--------------------------------|----------------------------------|:------:|
| Gunakan 4 spasi                | Bukan tab                        | ✅     |
| Hindari campuran tab + spasi   | Akan error                       | ❌     |
| Editor diset otomatis          | Diatur di `.vscode/settings.json` | ✅     |
| Gunakan `black` untuk format otomatis | Aman & cepat                | ✅     |
