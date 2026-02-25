# Jawaban Week 4 Lab

## Latihan 1

### Eksperimen 1: @Controller vs @RestController
- /test/view → _Ini dari @Controller_
- /test/text → _Ini dari @Controller + @ResponseBody → text langsung_
- Kesimpulan: _@Controller tanpa @ResponseBody → return nama template
  Dengan @ResponseBody → return data langsung_

### Eksperimen 2: Template Tidak Ada
- HTTP Status: _500_
- Error: _Error resolving template [product/halaman-tidak-ada]_

### Eksperimen 3: @RequestParam vs @PathVariable
| URL                            | Hasil di Halaman         |
| ------------------------------ | ------------------------ |
| `/greet`                       | Selamat Pagi, Mahasiswa! |
| `/greet?name=Budi`             | Selamat Pagi, Budi!      |
| `/greet?name=Budi&waktu=Siang` | Selamat Siang, Budi!     |
| `/greet/Ani`                   | Halo, Ani!               |
| `/greet/Ani/detail`            | Halo, Ani!               |
| `/greet/Ani/detail?lang=EN`    | Hello, Ani!              |

### Pertanyaan Refleksi
1. @Controller Digunakan untuk aplikasi berbasis MVC (Model-View-Controller), Mengembalikan nama template (HTML), Biasanya dipakai dengan Thymeleaf. @RestController, Digunakan untuk membuat REST API, Mengembalikan data langsung (JSON/XML), Tidak merender HTML
2. Kenapa Template Reusable Itu Menguntungkan?
Template product/list.html dipakai untuk:
List semua produk
Filter kategori
Search
Keuntungannya:
Mengurangi duplikasi kode
Lebih mudah maintenance
Desain konsisten
Perubahan cukup di satu tempat
Kalau tidak reusable → harus buat 3 file HTML berbeda.
Itu tidak efisien.
3. Kenapa Controller Inject ProductService?
Karena kita mengikuti prinsip:
Separation of Concerns
Controller: 
Mengatur request & response
Service: Mengatur logic bisnis & data
4. | MVC             | REST             |
   | --------------- | ---------------- |
   | Kirim ke View   | Kirim JSON       |
   | Pakai Thymeleaf | Tidak pakai HTML |

5. Jika buka /products/abc (ID bukan angka)
Misalnya endpoint:
@GetMapping("/products/{id}")
public String getProduct(@PathVariable Long id)
Kalau kita akses:
/products/abc
 Yang terjadi:
Akan muncul error 400 Bad Request
Karena:
Spring mencoba mengubah "abc" menjadi Long
Dan itu gagal.
Jadi terjadi:
Failed to convert value of type 'String' to required type 'Long'
6. Keuntungan @RequestMapping("/products") di Level Class
Contoh:
@RequestMapping("/products")
@Controller
public class ProductController {
Lalu method:
@GetMapping
@GetMapping("/{id}")
@GetMapping("/search")
Keuntungannya:
Tidak perlu tulis /products berulang
Kode lebih bersih
Mudah ubah base URL
Kalau suatu saat mau ubah jadi /api/products → cukup ubah 1 tempat.
7. Arti "Model" dalam Lab Ini
Kata "Model" muncul dalam 3 konteks berbeda:
Model di parameter Controller
public String list(Model model)
Ini adalah: Objek untuk mengirim data dari Controller ke View (HTML) Folder model/
Ini adalah:
Tempat menyimpan class representasi data
Biasanya disebut:
Domain Model atau Entity
Class Product
public class Product
Ini adalah:
Representasi struktur data produk
Berisi: id name price dll
Perbedaannya
Model	Arti
Model (parameter)	Penghubung data ke View
Folder model/	Tempat class data
Class Product	Struktur objek data

## Latihan 2

### Eksperimen 1: Fragment Tidak Ada
- Apakah error?              Ya
  Error message:             
  Error resolving fragment: "fragments/layout :: navbar-yang-salah"

### Eksperimen 2: Static Resource
- CSS masih bekerja?         Ya
- Apakah halaman error?      Tidak
- Apakah CSS diterapkan?     Tidak

### Pertanyaan Refleksi
1. Keuntungannya:
Reusable (tidak duplikasi kode)
Navbar dan footer cukup dibuat satu kali.
Mudah maintenance
Jika ingin ubah menu → cukup edit 1 file fragment.
Konsistensi tampilan Semua halaman punya layout yang sama.
Struktur lebih rapi & modular
2. | Folder       | Fungsi                                 |
   | ------------ | -------------------------------------- |
   | `templates/` | File HTML yang diproses oleh Thymeleaf |
   | `static/`    | File statis (CSS, JS, gambar)          |

3. | replace               | insert                  |
   | --------------------- | ----------------------- |
   | Tag asli hilang       | Tag asli tetap ada      |
   | Fragment menggantikan | Fragment masuk ke dalam |

4. Karena:
Mengikuti context path
Lebih fleksibel saat deploy
Bisa otomatis tambahkan parameter
Aman untuk URL rewriting
5. Lebih modular
   Mudah di-test
   Lebih scalable
   Sesuai arsitektur Spring