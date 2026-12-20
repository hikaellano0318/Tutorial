* Tema : Pemanggilan Foto Pada HTML
* Masalah : Tidak dapat menampilkan foto saat di run atau saat di buka
* Kategori : Basic, Masalah umum
* Tools : [ChatGPT](https://chatgpt.com/)

Masalah kalian adalah dimana saat kalian megirimkan aset atau file barupa foto entah itu berformat **.png** **.jpg** **.jpeg** kepada AI dan setelah di buatkan suatu project foto atau gambar sering tidak munculkan??? itu **bukan salah AI** itu adalah murni **kesalahan kalian sendiri** dimana ada beberapa kesalahan dalam pemahaman dari **Basic Pemrograman** dan mungkin kesalahan dari segi **Pemahaman AI** ini adalah asumsi dan tebakan, **Maybee..** Oke disini aku akan membantunya dengan beberapa cara 

***
**Pahami Basic dari HTML**
Disini saya langsung menyarankan untuk menggunakan **Folder** agar rapi dan terlihat profesional, oke seperti ini kira kira kasarnya : 

![alt text](image.png)

dimana **gambar 1** sebagai folder tempat menyimpan aset untuk foto dengan nama **img** dan di **gambar 2** sebagai file html nya 

Oke masukke file htmlnya dimana untuk pemanggilan gambarnya itu ada code :

`<img src="img/rpla.jpeg" alt="">`

dengan hasil output : 

<img src="img/rpla.jpeg" alt="">

gambaran dalam code 

![alt text](img/image.png)
___
**Penjelasan Tag IMG**

**`<img>`** ini adalah tag dimana yang menghasilkan gambar, dimana jika dalam kodingan anda tidak terdapat ini maka gambar anda tidak akan muncul 

**`src`** adalah singkatan dari source (sumber). Ini adalah atribut wajib yang fungsinya menentukan lokasi atau alamat file gambar yang mau ditampilkan oleh browser. Tanpa src, browser tidak tahu gambar mana yang harus diambil.

**`alt`** adalah singkatan dari alternative text (teks alternatif). Fungsinya ada tiga: 
1. Sebagai teks pengganti yang muncul di layar kalau gambar gagal dimuat (misalnya nama file salah ketik, gambar terhapus, atau koneksi lambat).
*ini salah satunya dan lupakan itu karena jarang digunakan*
___

**Masalah**

Dimana dalam beberapa yang saya ketemui adalah dimana di dalam AI mereka itu membuat apa yang kalian berikan kan atau perintahkan, dimana saya sering menemui dalam AI yaitu sudah dibuatkan foldernya sedangkan kalian hanya membuat folder dan file html nya bukan folder img nya maka itu adalah kesalahannya 

**Prompt** 
ada beberapa prompt untuk menyempurnakannya **sebelumnya kalian harus memahami BASIC nya dulu dan jangan berpikir bahwa ai adalah segalanya**

Untuk prompt yang mudah dipahami AI mungkin seperti ini :
**Buatkan saya project code dimana (terdapat/dengan/berisi) bahasa pemrograman berbasis (html/css/javascript) untuk selanjutnya saya kirim kan asetnya berupa (foto/gambar)**

**Hasil**

setalah mendapatkan kodenya 
<!DOCTYPE html>

<html lang="id">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>X RPL A - Rekayasa Perangkat Lunak</title>

</head>

<body>

    <header>

        <h1>X RPL A</h1>

        <p>Rekayasa Perangkat Lunak</p>

        <img src="assets/logo-rpla.webp"

             alt="Logo X RPL A"

             width="200">

        <nav>

            <a href="#beranda">Beranda</a> |

            <a href="#tentang">Tentang</a> |

            <a href="#kegiatan">Kegiatan</a> |

            <a href="#kontak">Kontak</a>

        </nav>

    </header>

    <hr>

    <main>

        <section id="beranda">

            <h2>Selamat Datang di X RPL A</h2>

            <p>

                Tempat belajar, berkarya, dan berkembang

                bersama di bidang teknologi dan pemrograman.

            </p>

        </section>

        <hr>

        <section id="tentang">

            <h2>Tentang Kami</h2>

            <p>

                X RPL A merupakan kelas Rekayasa Perangkat

                Lunak yang mempelajari dasar-dasar teknologi,

                logika pemrograman, dan pengembangan aplikasi.

            </p>

        </section>

        <hr>

        <section id="kegiatan">

            <h2>Kegiatan Kami</h2>

            <article>

                <h3>1. Belajar Pemrograman</h3>

                <p>

                    Mengenal HTML dan berbagai dasar

                    bahasa pemrograman.

                </p>

            </article>

            <article>

                <h3>2. Mengerjakan Proyek</h3>

                <p>

                    Mengembangkan ide menjadi karya

                    digital sederhana.

                </p>

            </article>

            <article>

                <h3>3. Belajar Bersama</h3>

                <p>

                    Berdiskusi, berbagi pengetahuan,

                    dan saling membantu.

                </p>

            </article>

        </section>

        <hr>

        <section id="kontak">

            <h2>Kontak</h2>

            <p>

                Terhubung dengan kelas X RPL A.

            </p>

            <p>

                Media Sosial: Belum tersedia

            </p>

        </section>

    </main>

    <hr>

    <footer>

        <p>&copy; 2026 X RPL A</p>

        <p>Rekayasa Perangkat Lunak</p>

    </footer>

</body>

</html>

Kurang lebih seperti ini dan saat kalian run tidak muncul gambarkan?? maka itu **kesalahan kalian sendiri bukan AI ya** 

**Cara Perbaikan**

Cari dulu kode **img** dengan tekan **Ctrl + F** dimana nanti ada kolom pencarian kalian tinggal klik dan ketik immg atau masalahnya 
![alt text](img/imgg.png)
dimana didalam kode nya hanya disebutkan `src="aset/logo-rpla.webp"`
ini adalah kesalahan yang meembuat gambar tidak muncul maka hapus dari `"aset/logo-rpla.webp"` dan kalian ganti dengan "`img/file_foto"` dan maka akan muncul 

Sebelum
![alt text](img/imggg.png)

Sesudah 
![alt text](img/immg.png)
___

**MATERI INI HANYA LAH PERANTARA DAN HANYA SEBAGAI MATERI BASIC MAKA DARI ITU KALIAN HARUS BELAJAR DAN BERUSAAHA SENDIRI DAN JANGAN MENGANGGAP AI ADALAH SEGALANYA, AI HANYALAH TOOLS DAN HANYA AKAN BEKERJA DAN HANYA AKAN MEMBERIKAN APA YANG KALIAN MINTA**

# JANGAN SALAHKAN AI TAPI SALAHKAN DIRI SENDIRI
# TERIMAKASIH



