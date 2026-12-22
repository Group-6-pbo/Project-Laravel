# Catatan Refactor OOP

Pemetaan perubahan ke materi kuliah OOP PHP.

| Pertemuan | Penerapan | Lokasi |
|---|---|---|
| P2 Konvensi | `declare(strict_types=1)` di semua file `app/` dan `tests/` | seluruh project |
| P3 Encapsulation | `Pesanan::pindahTahap()` menjadi satu-satunya jalan mengubah tahap/status; aturan divalidasi di dalam model; enum di-cast di model | `app/Models/Pesanan.php` |
| P4 Constructor, readonly, static | Value object `NomorAntrean` dan `KodeLacak` (`final readonly`, konstruktor private, static factory `untuk()`, `dari()`, `acak()`); constructor promotion di service | `app/ValueObjects/`, `app/Services/` |
| P5 Inheritance | `AturanCetakan` (abstract) diturunkan ke `CetakOutdoor`, `CetakIndoor`, `CetakPrinting`, `JasaDesain`, `CetakUmum`; `parent::catatanMasuk()`; method `final`; hierarki exception `PercetakanException` | `app/Domain/Cetakan/`, `app/Exceptions/` |
| P6 Polymorphism | `alurTahap()` berbeda per jenis; `PesananService` dan `Pesanan` memanggil `aturan()` tanpa `if` per jenis | `app/Domain/Cetakan/` |
| P7 Abstraction | `interface GeneratorNomorAntrean`, `GeneratorKodeLacak`; `PesananService` bergantung pada interface (DIP); binding di `AppServiceProvider` | `app/Contracts/`, `app/Services/`, `app/Providers/` |
| P8 Exception & File I/O | `TransisiTidakValidException`, `JenisCetakanDipakaiException`, `EksporGagalException`; `try/catch/finally`; `JSON_THROW_ON_ERROR`, `flock(LOCK_EX)`; perintah `php artisan pesanan:ekspor` | `app/Exceptions/`, `app/Services/EksporPesananJson.php` |

## Aturan bisnis baru (hasil encapsulation + polymorphism)
- Tahap hanya boleh maju sesuai alur jenis cetakan (mis. Outdoor: Outdoor, Finishing, Siap Diambil).
- Status tidak boleh mundur; status Selesai/Diambil hanya jika tahap Siap Diambil.
- Pesanan berstatus Diambil bersifat final.
- `kode_awal` jenis cetakan wajib alfanumerik.

## Menjalankan test
    php artisan test

## Fitur hapus pesanan (khusus admin)
- `enum Role` (admin/operator) di-cast pada `User`; `User::isAdmin()`.
- `PesananPolicy::delete()` hanya mengizinkan admin; dipasang lewat middleware `can:delete,pesanan` pada route `DELETE /pesanan/{pesanan}`.
- `PesananService::hapus()`; log status ikut terhapus (cascade di database).
- Tombol "Hapus Pesanan" (dengan konfirmasi) hanya tampil untuk admin di halaman detail pesanan.
- Perbaikan terkait: seeder kini benar-benar membuat admin (`role` tidak mass-assignable, diisi dengan `forceFill`), dan `NomorAntreanHarian` memakai urutan tertinggi, bukan `count()`, agar nomor antrean tidak bentrok setelah ada penghapusan.

## API v1 (token Sanctum), lihat `docs/API.md`
| Materi | Penerapan | Lokasi |
|---|---|---|
| P3 Encapsulation | Resource memisahkan data internal dan publik; `Pesanan::tahapTersedia()`, `statusTersedia()`, `scopeFilter()` jadi satu sumber kebenaran untuk web dan API | `app/Http/Resources/`, `app/Models/Pesanan.php` |
| P5 Inheritance | `KredensialSalahException` ikut hierarki `PercetakanException` | `app/Exceptions/` |
| P6 Polymorphism | `PercetakanException::statusHttp()` (abstract) diimplementasikan tiap turunan; satu handler global membalas kode HTTP yang tepat tanpa `if`/`match` | `app/Exceptions/`, `bootstrap/app.php` |
| P7 Abstraction | Controller API tetap tipis dan bergantung pada `PesananService`; policy per role (`PesananPolicy`, `JenisCetakanPolicy`) | `app/Http/Controllers/Api/`, `app/Policies/` |
| P8 Exception | Pelanggaran aturan di API dilempar sebagai exception domain dan dibalas JSON (422/409/401) | `bootstrap/app.php` |

Perubahan perilaku:
- Semua endpoint API sekarang di `/api/v1/...`; hampir semuanya butuh token. Hanya `login` dan `lacak` yang publik (dengan rate limit).
- Pelacakan (web dan API) hanya menerima **kode lacak**. Nomor antrean berurutan sehingga mudah ditebak.
- Login web dan API dibatasi 5 percobaan/menit; pelacakan 30 permintaan/menit.
- Token API kedaluwarsa dalam 1 hari (`SANCTUM_EXPIRATION`, menit).

## Diagram UML
Class Diagram (4 diagram) dan Use Case ada di `docs/UML.md` dan `docs/uml/` (sumber `.puml`, hasil `.png` dan `.svg`).
