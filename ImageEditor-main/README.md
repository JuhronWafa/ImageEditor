
# ImageEditor

**Aplikasi Pengeditan Gambar Berbasis Python**

ImageEditor adalah aplikasi pengeditan gambar berbasis desktop yang dikembangkan menggunakan Python. Aplikasi ini menyediakan fitur penghapusan dan penggantian latar belakang, penerapan filter gambar, serta pengelolaan hasil edit dengan dukungan komunikasi client-server.

## Fitur Utama

- **Background Removal** – Menghapus latar belakang gambar secara otomatis.
- **Background Replacement** – Mengganti latar belakang dengan gambar pilihan.
- **Image Filters** – Menambahkan efek Sepia, Blur, Sharpen, dan Grayscale.
- **Undo & Redo** – Membatalkan atau mengembalikan perubahan gambar.
- **Multi-Tab Editing** – Mengedit beberapa gambar dalam tab terpisah.
- **Canvas Orientation** – Mengatur orientasi canvas horizontal dan vertikal.
- **Save Image** – Menyimpan hasil pengeditan.
- **Client-Server Communication** – Mendukung pertukaran gambar melalui WebSocket.

## Teknologi yang Digunakan

- Python
- Tkinter
- Pillow (PIL)
- OpenCV
- NumPy
- rembg
- FastAPI
- WebSocket
- Uvicorn

## Instalasi dan Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/JuhronWafa/ImageEditor.git
```

### 2. Masuk ke Folder Project

```bash
cd ImageEditor
```

### 3. Buat Virtual Environment

```bash
python -m venv venv
```

Aktifkan environment di Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install pillow opencv-python numpy rembg fastapi uvicorn websockets
```

### 5. Jalankan Server

Buka terminal pertama:

```bash
python server.py
```

### 6. Jalankan Client

Buka terminal kedua:

```bash
python client.py
```

## Author

**Juhron Wafa**

GitHub: [@JuhronWafa](https://github.com/JuhronWafa)

---

*Personal Project – Desktop Application & Image Processing.*
