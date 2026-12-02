# AsesmenLapangan
Pengajaran Selama Asesmen Lapangan

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pengajaran Selama Asesmen Lapangan</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f3f6fc;
    color: #333;
    line-height: 1.7;
}

/* NAVBAR */
header {
    background: #123c69;
    color: white;
    padding: 18px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

header h2 {
    font-size: 22px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 7px;
    font-weight: bold;
}

nav a:hover {
    color: #ffd166;
}

/* BERANDA */
.hero {
    background:
    linear-gradient(rgba(10,40,75,0.65),
    rgba(10,40,75,0.65)),
    url('gambar 1.webp');

    background-size: cover;
    background-position: center;
    min-height: 450px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
    padding: 40px 20px;
}

.hero h1 {
    font-size: 38px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
    max-width: 750px;
    margin: auto;
}

.hero a {
    display: inline-block;
    margin-top: 25px;
    background: #ffd166;
    color: #123c69;
    padding: 12px 25px;
    text-decoration: none;
    border-radius: 8px;
    font-weight: bold;
}

/* SECTION */
section {
    padding: 55px 8%;
}

.judul {
    text-align: center;
    color: #123c69;
    margin-bottom: 30px;
    font-size: 28px;
}

/* TENTANG */
.tentang {
    background: white;
    text-align: center;
}

.tentang p {
    max-width: 900px;
    margin: auto;
}

/* KARTU */
.kartu-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 22px;
}

.kartu {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    transition: 0.3s;
}

.kartu:hover {
    transform: translateY(-5px);
}

.kartu h3 {
    color: #123c69;
    margin-bottom: 12px;
}

/* TAHAPAN */
.tahapan {
    background: white;
}

.tahapan ul {
    max-width: 850px;
    margin: auto;
    padding-left: 25px;
}

/* DOKUMENTASI */
.galeri {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 22px;
}

.galeri img {
    width: 100%;
    height: 260px;
    object-fit: cover;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    transition: 0.3s;
}

.galeri img:hover {
    transform: scale(1.03);
}

/* KESAN */
.kesan {
    background: #e4edf8;
    text-align: center;
}

.kesan p {
    max-width: 850px;
    margin: auto;
}

/* MEDIA SOSIAL */
.media-sosial {
    background: #f3f6fc;
    text-align: center;
}

.sosial-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.sosial-card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    transition: 0.3s;
}

.sosial-card:hover {
    transform: translateY(-5px);
}

.sosial-card h3 {
    color: #123c69;
    margin-bottom: 10px;
}

.sosial-card a {
    display: inline-block;
    background: #123c69;
    color: white;
    padding: 9px 18px;
    text-decoration: none;
    border-radius: 7px;
    margin-top: 12px;
}

.sosial-card a:hover {
    background: #ffd166;
    color: #123c69;
}

/* FOOTER */
footer {
    background: #123c69;
    color: white;
    text-align: center;
    padding: 30px;
}

footer p {
    margin: 5px;
}

/* TAMPILAN HP */
@media(max-width:600px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav {
        margin-top: 12px;
    }

    nav a {
        display: inline-block;
        font-size: 13px;
    }

    .hero h1 {
        font-size: 27px;
    }
}
</style>
</head>

<body>

<!-- MENU -->
<header>
    <h2>📚 Asesmen Lapangan</h2>

    <nav>
        <a href="#beranda">Beranda</a>
        <a href="#tentang">Tentang</a>
        <a href="#kegiatan">Kegiatan</a>
        <a href="#metode">Metode</a>
        <a href="#dokumentasi">Dokumentasi</a>
        <a href="#kesan">Kesan</a>
        <a href="#media-sosial">Media Sosial</a>
    </nav>
</header>

<!-- BERANDA -->
<div class="hero" id="beranda">
    <div>
        <h1>Pengajaran Selama Asesmen Lapangan</h1>

        <p>
            Mengabadikan pengalaman, kebersamaan,
            dan kegiatan pembelajaran selama
            pelaksanaan asesmen lapangan.
        </p>

        <a href="#tentang">Jelajahi Website</a>
    </div>
</div>

<!-- TENTANG -->
<section class="tentang" id="tentang">
    <h2 class="judul">Tentang Asesmen Lapangan</h2>

    <p>
        Asesmen lapangan merupakan kegiatan pengamatan
        dan penilaian secara langsung terhadap proses
        pendidikan dan pembelajaran di lingkungan sekolah.
        Melalui kegiatan ini, kita dapat memperoleh
        pengalaman, pengetahuan, serta pemahaman mengenai
        pelaksanaan proses pengajaran secara langsung.
        Kegiatan ini juga menjadi kesempatan untuk
        membangun kerja sama, komunikasi, dan kebersamaan
        antara mahasiswa, guru, dan pihak yang terlibat.
    </p>
</section>

<!-- KEGIATAN -->
<section id="kegiatan">
    <h2 class="judul">Kegiatan Pengajaran</h2>

    <div class="kartu-container">

        <div class="kartu">
            <h3>📖 Persiapan Mengajar</h3>
            <p>
                Mempersiapkan materi pembelajaran,
                media pembelajaran, serta perangkat
                yang diperlukan sebelum mengajar.
            </p>
        </div>

        <div class="kartu">
            <h3>👩‍🏫 Penyampaian Materi</h3>
            <p>
                Menyampaikan materi pembelajaran
                kepada siswa dengan bahasa yang
                mudah dipahami.
            </p>
        </div>

        <div class="kartu">
            <h3>✍️ Diskusi dan Tanya Jawab</h3>
            <p>
                Memberikan kesempatan kepada siswa
                untuk bertanya, berdiskusi, dan
                menyampaikan pendapat.
            </p>
        </div>

        <div class="kartu">
            <h3>📝 Evaluasi Pembelajaran</h3>
            <p>
                Memberikan latihan dan pertanyaan
                untuk mengetahui pemahaman siswa
                terhadap materi pembelajaran.
            </p>
        </div>

    </div>
</section>

<!-- TAHAPAN -->
<section class="tahapan">
    <h2 class="judul">Tahapan Pelaksanaan Pengajaran</h2>

    <ul>
        <li>
            <b>Kegiatan Pembukaan:</b>
            Mengucapkan salam, berdoa, memeriksa
            kehadiran, dan menyampaikan tujuan pembelajaran.
        </li>

        <li>
            <b>Kegiatan Inti:</b>
            Menjelaskan materi, memberikan contoh,
            melakukan diskusi, dan membimbing siswa.
        </li>

        <li>
            <b>Kegiatan Penutup:</b>
            Menyimpulkan materi, memberikan evaluasi,
            dan menutup pembelajaran.
        </li>
    </ul>
</section>

<!-- METODE -->
<section id="metode">
    <h2 class="judul">Metode Pembelajaran</h2>

    <div class="kartu-container">

        <div class="kartu">
            <h3>Metode Ceramah</h3>
            <p>
                Guru menjelaskan materi secara langsung
                kepada siswa agar mereka memahami
                konsep pembelajaran.
            </p>
        </div>

        <div class="kartu">
            <h3>Metode Diskusi</h3>
            <p>
                Siswa bekerja sama dan bertukar
                pendapat untuk menyelesaikan
                permasalahan yang diberikan.
            </p>
        </div>

        <div class="kartu">
            <h3>Metode Tanya Jawab</h3>
            <p>
                Guru dan siswa melakukan interaksi
                melalui pertanyaan dan jawaban
                selama pembelajaran.
            </p>
        </div>

    </div>
</section>

<!-- DOKUMENTASI -->
<section id="dokumentasi" style="background:white;">

    <h2 class="judul">
        Dokumentasi Kegiatan Asesmen Lapangan
    </h2>

    <p style="text-align:center; margin-bottom:30px;">
        Berikut adalah dokumentasi kebersamaan
        selama kegiatan asesmen lapangan.
    </p>

    <div class="galeri">

        <img src="gambar 1.webp"
        alt="Foto kebersamaan asesmen lapangan">

        <img src="gambar 2.webp"
        alt="Dokumentasi kegiatan asesmen lapangan">

        <img src="gambar 3.webp"
        alt="Foto bersama peserta asesmen lapangan">

    </div>

    <p style="text-align:center; margin-top:25px;">
        Kebersamaan dan pengalaman menjadi kenangan
        berharga selama pelaksanaan asesmen lapangan.
    </p>

</section>

<!-- KESAN DAN PESAN -->
<section class="kesan" id="kesan">

    <h2 class="judul">Kesan dan Pesan</h2>

    <p>
        Kegiatan asesmen lapangan memberikan pengalaman
        dan pembelajaran yang sangat berharga.
        Melalui kegiatan ini, kita belajar tentang
        pentingnya kerja sama, tanggung jawab,
        kedisiplinan, dan komunikasi dalam dunia pendidikan.
        Semoga pengalaman ini dapat menjadi motivasi
        untuk terus meningkatkan kualitas pendidikan
        dan menjadi tenaga pendidik yang lebih baik.
    </p>

</section>

<!-- MEDIA SOSIAL -->
<section class="media-sosial" id="media-sosial">

    <h2 class="judul">
        Media Sosial Pendidikan Matematika MBD
    </h2>

    <p style="margin-bottom:30px;">
        Ikuti dan kunjungi media sosial kami untuk mendapatkan
        informasi, dokumentasi, serta berbagai kegiatan
        Pendidikan Matematika Maluku Barat Daya.
    </p>

    <div class="sosial-container">

        <div class="sosial-card">
            <h3>🎵 TikTok</h3>
            <p>Video dan dokumentasi kegiatan Pendidikan Matematika.</p>
            <a href="https://www.tiktok.com/@pendidikanmatematikambd?_r=1&_t=ZS-9BsgJD3WOgu"
            target="_blank">Kunjungi TikTok</a>
        </div>

        <div class="sosial-card">
            <h3>▶️ YouTube</h3>
            <p>Video kegiatan dan siaran Pendidikan Matematika.</p>
            <a href="https://www.youtube.com/live/1_j0HDNOPFY?si=ohfwsXtAF4ZXkmKo"
            target="_blank">Kunjungi YouTube</a>
        </div>

        <div class="sosial-card">
            <h3>📘 Facebook</h3>
            <p>Informasi dan dokumentasi kegiatan pendidikan.</p>
            <a href="https://www.facebook.com/profile.php?id=61560958020434"
            target="_blank">Kunjungi Facebook</a>
        </div>

        <div class="sosial-card">
            <h3>📸 Instagram</h3>
            <p>Foto dan informasi kegiatan Pendidikan Matematika.</p>
            <a href="https://www.instagram.com/pendmatekpsdkumbd?cnvx=eTYxY2d2enh3M29s"
            target="_blank">Kunjungi Instagram</a>
        </div>

    </div>
</section>

<!-- FOOTER -->
<footer>
    <h3>Pengajaran Selama Asesmen Lapangan</h3>
    <p>Website Dokumentasi Kegiatan Pendidikan</p>
    <p>Dibuat oleh: Adelia Dalo</p>
    <p>Mata Kuliah: Pemrograman Web</p>
    <p>&copy; 2026 - Semua Hak Dilindungi</p>
</footer>

</body>
</html>
