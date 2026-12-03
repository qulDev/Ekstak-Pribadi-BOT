### Materi Inti: Mau Bikin Apa, Dapet Apa, Pake Tools Apaan

#### 1. Struktur Navigasi

- **Apaan tuh?**
  Peta denah aplikasi lo. User flow itu rute jalan kaki user dari titik A ke titik B biar nggak nyasar pas mau nyelesein sesuatu.
- **Ngapain dibikin?**
  Biar user tau lagi di mana dan abis ini mau ke mana. Konten gampang dicari, nggak banyak klik ga penting, dan lo udah tau urutan info sebelum mulai sok-sokan ngedesain visual. Ini jadi blueprint mutlak buat wireframe ama prototype.
- **Barang jadinya:**
  Sitemap (peta layar), User Flow (alur kerja), plus breakdown menu dan relasi antar-halaman.
- **Tools/alat:**
  - **Figma / FigJam:** Tempat nongkrong buat bikin flow bareng tim.
  - **Miro:** Asik buat coret-coret alur pas lagi brainstorming liar.
  - **Draw.io (diagrams.net):** Pilihan gratisan anti-ribet, diagram rapi langsung export.
  - **Overflow:** Khusus yang pengen nyambungin artboard desain jadi alur presentasi cakep.
- **Contoh riil:**
  Home → Pilih Materi → Simulasi Client–Server → Mini Kuis → Cek Skor → Ngulang / Balik ke Menu.

### Contoh diagram navigasi (belum sama user flow jadi tapi ada interaction flow)

### Navigation design pipeline

```mermaid
flowchart TD
    A[Home] --> B[Explore]
    A --> C[Mini Kuis]
    A --> D[Progress]
    B --> E[How the Web Works]
    B --> F[Client & Server]
    B --> G[DNS Journey]
    E --> H[Interactive Simulation]
    F --> H
    G --> H
    H --> C
    C --> I[Feedback]
    I -->|Try again| C
    I -->|Continue| D
```

### Product design pipeline

```mermaid
flowchart TD
    A[Design Brief] --> B[Navigation]
    B --> C[Layout]
    C --> D[Interface]
    D --> E[Storyboard]
    E --> F[Scripting]
    F --> G[Asset Production]
    G --> H[Prototipe]
    H --> I[Usability Pengujian]
    I --> J{Meets user needs?}
    J -->|Not yet| B
    J -->|Yes| K[Final Product]
```

### Interaction logic

```mermaid
flowchart TD
    A[User clicks Mulai] --> B[Play intro animation]
    B --> C[Show learning menu]
    C --> D[User selects Kuis]
    D --> E[Display question]
    E --> F[Wait for answer]
    F --> G[Show feedback]
    G --> H{Correct?}
    H -->|Yes| I[Continue]
    H -->|No| J[Hint / retry]
    J --> E
```

- **Aturan main:**
  Label tombol kudu jelas, tombol "Back" jangan ngilang-ngilang, dan jangan bikin user mikir keras kayak lagi main tebak-tebakan.

#### . Wireframe

- **Apaan tuh?**
  Sketsa tulang layar. Isinya kotak-kotak abu, garis, teks placeholder doang. Nggak usah mikirin warna mentereng atau font estetik dulu.
- **Ngapain dibikin?**
  Nentuin elemen apa aja yang wajib nongol dan posisinya di mana. Biar tim sepakat dulu soal struktur sebelum visualnya dipoles. Daripada visual udah cakep tapi strukturnya ngaco terus rombak total pas production, boncos waktu namanya.
- **Barang jadinya:**
  Low-fidelity wireframe buat layar utama (menu, materi, kuis, result), plus coretan fungsi tombol.
- **Tools / alat:**
  - **Figma:** Standar industri hari ini, gampang diajak kolaborasi.
  - **Balsamiq:** Buat yang pengen cepet beres pake gaya sketsa tangan.
  - **Whimsical:** Bikin wireframe simpel tanpa pusing tools ribet.
  - **Kertas & Pulpen:** Cara paling ngebut buat eksplorasi ide liar di awal.
- **Contoh riil:**
  Layar materi: video nangkring di atas, ringkasan teks di bawahnya, tombol "Lanjut" mojok di kanan bawah, plus progress bar di pucuk.
- **Aturan main:**
  Wireframe itu buat ngejawab _"Ada apaan aja dan ditaruh mana?"_, bukan _"Keren apa kagak kelihatannya?"_.

#### 3. Desain Layout

- **Apaan tuh?**
  Urusan tata letak: ngatur ukuran, jarak antar-benda, rata kiri-kanan, sampe keselarasan visual di satu layar.
- **Ngapain dibikin?**
  Biar konten enak discan mata, hierarki visualnya dapet, dan nggak bikin juling. Layout juga ngatur gimana tampilan beradaptasi di layar beda ukuran.
- **Barang jadinya:**
  Layout final (hi-fi), spek grid, aturan margin, spacing, plus logic responsive layout (biar bisa di semua device).
- **Tools / alat:**
  - **Figma:** Rajanya Auto Layout, constraints, ama sistem komponen.
  - **Adobe InDesign:** Masternya tata letak dokumen, e-book, atau print.
  - **Adobe Illustrator:** Pas buat urusan komposisi grafis dan vektor bebas.
  - **Webflow:** Buat ngeliat layout web beneran responsif langsung dari browser.
- **Contoh riil:**
  Di desktop layarnya split dua kolom (kiri video, kanan ringkasan materi), tapi pas dibuka di HP otomatis jadi satu kolom ke bawah. Basisnya multi device, tapi konsep ginian juga bisa dipake kalo mau bikin media tradisional macem poster atau buku.
- **Aturan main:**
  Grid, Spacing (Jarak), kontras, nyisain ruang kosong (whitespace). Intinya: _"Gimana susunannya biar mata orang nyaman"_.

#### 4. Desain Interface (UI)

- **Apaan tuh?**
  Semua printilan visual yang dipencet atau diliat user: tombol, menu dropdown, form input, icon, warna, tipografi, sampe status layar pas lagi loading.
- **Ngapain dibikin?**
  Biar user langsung ngeh tombol itu bisa diklik tanpa mikir, ada feedback pas abis mencet sesuatu, konsisten dari halaman depan sampe belakang, dan ramah dibaca (aksesibel).
- **Barang jadinya:**
  Layar UI kinclong (High-Fidelity), Design System / UI Kit, plus variasi status komponen (default, pas di-hover, pas dipencet, pas disabled, pas loading, pas error, sampe sukses).
- **Tools / alat:**
  - **Figma:** Dari bikin icon, varian komponen, sampe handoff ke programmer.
  - **Adobe Illustrator:** Racik icon custom atau grafis vektor rumit.
  - **Adobe Photoshop:** Oprek aset gambar atau foto raster.
  - **Storybook:** Tempat katalogin komponen UI pas udah masuk tahap koding.
- **Contoh riil:**
  Tombol "Periksa Jawaban": pas santai warnanya biru, pas disentuh kursor agak terang, pas diklik ada animasi neken, kalo jawaban bener berubah ijo, kalo ngaco jadi merah ada geterannya dikit.
- **Aturan main:**
  Jaga konsistensi, kontras warna kudu kebaca, affordance (benda yang bisa diklik harus keliatan bisa diklik), dan selalu kasih feedback.

#### 5. Storyboarding

- **Apaan tuh?**
  Komik strip alur sistem. Deretan panel gambar yang nyeritain urutan adegan: apa yang diliat user, aksi apa yang kejadian, dan transisi ke layar berikutnya kayak gimana.
- **Ngapain dibikin?**
  Ngerancang flow cerita atau interaksi dari awal biar nggak halu. Nentuin kebutuhan aset, suara latar, narasi, dan transisi sebelum mulai masuk dapur produksi. Kalo ada alur aneh, ketahuannya di sini, bukan pas udah jadi aplikasi.
- **Barang jadinya:**
  Panel storyboard berurut, lengkap sama coretan visual, trigger aksi, audio/voice-over, dan estimasi durasi.
- **Tools / alat:**
  - **Storyboarder (Wonder Unit):** Enak buat bikin storyboard gerak cepet.
  - **Boords:** Storyboardan tim bareng script dan hitungan detik.
  - **Figma / FigJam:** Praktis buat alur interaksi aplikasi.
  - **Procreate / Photoshop:** Buat yang demen gambar panel manual pake tangan.
  - **PowerPoint:** Cara gerilya paling gampang modal susunan slide.
- **Contoh riil:**
  Panel 1: User mencet "Mulai" → Panel 2: Animasi paket data meluncur ke server → Panel 3: Server ngebales bawa data → Panel 4: Masuk ke halaman soal kuis.
- **Aturan main:**
  Tiap panel wajib nyeritain satu momen krusial. Cantumin aksinya dan transisinya mau gimana, jangan cuma naruh gambar pajangan kosong.

#### 6. Scripting

- **Apaan tuh?**
  Dokumen acuan isi: nyatet teks yang dibaca pengisi suara, teks yang nempel di layar, durasi animasi, sampe aturan main pas tombol dipencet. Ini bukan langsung ngoding di IDE ya; di multimedia, script itu skenario logika dan konten.
- **Ngapain dibikin?**
  Biar pengisi suara, desainer, animator, sampe programmer jalan di rel yang sama. Jadi developer nggak nebak-nebak respon sistem pas user ngelakuin aksi A.
- **Barang jadinya:**
  Naskah voice-over / narasi, panduan aksi per-scene, matriks logika interaksi (event → kondisi → respon), plus timeline durasi.
- **Tools / alat:**
  - **Google Docs / Word:** Tulis naskah keroyokan.
  - **Celtx:** Skenario audio-visual ala standar produksi film/multimedia.
  - **Twine:** Ngerancang alur cerita interaktif yang cabangnya banyak.
  - **Articulate Storyline / Captivate:** Atur logika interaksi kuis (variabel & trigger) buat materi e-learning.
  - **JavaScript / TypeScript:** Pas udah beneran diterjemahin jadi kode di fase development.
- **Contoh riil:**
  ```
  export const metadata = {
    title: 'Cool Static Dashboard',
    description: 'A sleek, modern Next.js static application',
  }

  export default function RootLayout({ children }) {
    return (
      <html lang="en">
        <body style={{ margin: 0, padding: 0, backgroundColor: '#0b0f19', color: '#f3f4f6', fontFamily: 'system-ui, sans-serif' }}>
          {children}
        </body>
      </html>
    )
  }

  ```
- **Aturan main:**
  Detail dan nggak ambigu: siapa yang ngeklik, kapan kejadiannya, syaratnya apa, dan sistem bakal ngebales pake respon apa.

#### 7. Produksi Aset Multimedia

- **Ngapain dibikin?**
  Masak semua bahan visual dan audio: bikin ilustrasi, jepret foto, bikin motion, 3D, rekam suara, motong musik latar, dan sound effect.
- **Barang jadinya:**
  Folder aset yang rapi, formatnya pas, penamaannya jelas, dan siap lempar ke dapur rakit.
- **Tools / alat:**
  - **Photoshop:** Bantai foto dan gambar bitmap.
  - **Illustrator:** Masternya vektor dan ilustrasi flat.
  - **After Effects:** Bikin motion graphic, efek transisi, dan visual dynamic.
  - **Blender:** Modelin objek 3D atau animasi ruang.
  - **Audition / Audacity:** Bersihin audio, potong musik, balancing volume.
  - **Premiere Pro / DaVinci Resolve:** Edit video dan grading warna.
- **Aturan main:**
  Pake aset karena emang ngebantu user paham pesan materi, jangan asal nambahin efek rame-rame norak cuma biar keliatan sibuk.

#### 8. Prototype & Usability Testing (paling akhir)

- **Ngapain dibikin?**
  Ngecek hasil rakitan: aplikasi lo beneran bisa dipake orang atau cuma lo doang yang paham cara pakenya. Diuji sebelum buang duit buat coding final.
- **Barang jadinya:**
  Prototype yang bisa diklik-klik, daftar kebingungan user (pain points), rekaman sesi uji, dan list revisi yang kudu dibenerin duluan.
- **Tools / alat:**
  - **Figma:** Bikin prototype klik-klik interaktif langsung dari canvas.
  - **Maze / Useberry:** Sebar link test buat liat heatmap klik dan rasio keberhasilan user nyelesein misi.
  - **Lookback:** Live interview sambil ngintip layar user pas nyoba aplikasi.
  - **Google Forms:** Angket feedback kilat abis kelar sesi uji coba.
- **Contoh riil:**
  _"Coba buka materi client-server, kelarin kuisnya, terus cari skor lo dapet berapa tanpa nanya siapa-siapa."_
