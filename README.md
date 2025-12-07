<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Kode IP Rating?", "id": "Standar Ketahanan, Terhadap Debu Air." },
  { "en": "Apa Arti Kode IP20?", "id": "Tidak Tahan Air, Hanya Sentuhan." },
  { "en": "Apa Arti Kode IP44?", "id": "Tahan Debu Kasar, Dan Cipratan." },
  { "en": "Apa Arti Kode IP54?", "id": "Tahan Debu Halus, Dan Cipratan." },
  { "en": "Apa Arti Kode IP65?", "id": "Anti Debu Total, Tahan Semprotan." },
  { "en": "Apa Arti Kode IP67?", "id": "Tahan Rendaman Air, Kedalaman Semeter." },
  { "en": "Apa Arti Kode IP68?", "id": "Tahan Rendaman Air, Terus Menerus." },
  { "en": "Apa Itu Heat Shrink Tube?", "id": "Selongsong Bakar, Pelindung Sambungan Kabel." },
  { "en": "Apa Fungsi Flux Saat Menyolder?", "id": "Membersihkan Oksidasi, Agar Timah Nempel." },
  { "en": "Apa Tanda Solderan Dingin?", "id": "Permukaan Kusam, Dan Mudah Retak." },
  { "en": "Apa Suhu Ideal Solder Timbal?", "id": "Sekitar 300, Hingga 350 Derajat." },
  { "en": "Apa Bahaya Menghirup Asap Solder?", "id": "Gangguan Pernapasan, Akibat Uap Flux." },
  { "en": "Apa Cara Membersihkan Mata Solder?", "id": "Gunakan Spons Basah, Saat Panas." },
  { "en": "Apa Itu Multimeter Mode Buzzer?", "id": "Mode Kontinuitas, Berbunyi Jika Sambung." },
  { "en": "Apa Itu Multimeter Mode hFE?", "id": "Mengukur Penguatan Arus, Transistor Bipolar." },
  { "en": "Apa Itu Multimeter Mode NCV?", "id": "Deteksi Tegangan, Tanpa Sentuh Kabel." },
  { "en": "Apa Itu Kabel Jumper Male-Female?", "id": "Kabel Tusuk, Ke Lubang Header." },
  { "en": "Apa Itu Kabel Jumper Male-Male?", "id": "Kabel Tusuk, Ke Tusuk Breadboard." },
  { "en": "Apa Itu Kabel Jumper Female-Female?", "id": "Kabel Lubang, Ke Lubang Header." },
  { "en": "Apa Itu Breadboard Power Supply?", "id": "Modul Daya, Khusus Papan Roti." },
  { "en": "Apa Itu Terminal Screw Block?", "id": "Konektor Kabel, Dengan Pengunci Baut." },
  { "en": "Apa Itu Tang Crimping RJ45?", "id": "Tang Khusus, Pasang Kepala LAN." },
  { "en": "Apa Itu Tang Crimping Skun?", "id": "Tang Khusus, Pasang Sepatu Kabel." },
  { "en": "Apa Itu Obeng Test Pen DC?", "id": "Tespen Khusus, Aki Mobil Motor." },
  { "en": "Apa Itu Isolasi Kertas?", "id": "Selotip Pelindung, Sementara Saat Cat." },
  { "en": "Apa Itu Isolasi Kain?", "id": "Selotip Tahan Panas, Kabel Otomotif." },
  { "en": "Apa Itu Kabel Ties Nylon?", "id": "Pengikat Kabel, Bahan Plastik Kuat." },
  { "en": "Apa Itu Kabel Ties Stainless?", "id": "Pengikat Kabel, Bahan Logam Tahan." },
  { "en": "Apa Itu Klem Kabel Paku?", "id": "Pengikat Kabel, Ke Dinding Tembok." },
  { "en": "Apa Itu Dakting Kabel Lantai?", "id": "Pelindung Kabel, Bentuk Setengah Lingkaran." },
  { "en": "Apa Itu Stop Kontak Timer?", "id": "Sakelar Otomatis, Berdasarkan Waktu Setelan." },
  { "en": "Apa Itu Stop Kontak Remote?", "id": "Sakelar Nirkabel, Dengan Remote Control." },
  { "en": "Apa Itu Stop Kontak Wattmeter?", "id": "Mengukur Konsumsi Daya, Alat Listrik." },
  { "en": "Apa Itu Lampu Sensor Gerak?", "id": "Lampu Nyala, Jika Ada Orang." },
  { "en": "Apa Itu Lampu Sensor Cahaya?", "id": "Lampu Nyala, Saat Malam Hari." },
  { "en": "Apa Itu Lampu Emergency Otomatis?", "id": "Lampu Nyala, Saat Listrik Padam." },
  { "en": "Apa Itu Fitting E27?", "id": "Dudukan Lampu, Ulir Standar Rumah." },
  { "en": "Apa Itu Fitting E12?", "id": "Dudukan Lampu, Ulir Kecil Hias." },
  { "en": "Apa Itu Fitting E40?", "id": "Dudukan Lampu, Ulir Besar Jalan." },
  { "en": "Apa Itu Starter Lampu Neon?", "id": "Tabung Kecil, Pemicu Lampu TL." },
  { "en": "Apa Itu Trafo Ballast?", "id": "Pemberat Induktif, Pada Lampu Neon." },
  { "en": "Apa Itu Driver Lampu LED?", "id": "Kotak Power Supply, Arus Konstan." },
  { "en": "Apa Itu LED Strip 12V?", "id": "Lampu Pita, Butuh Adaptor 12V." },
  { "en": "Apa Itu LED Strip 220V?", "id": "Lampu Pita, Langsung Colok PLN." },
  { "en": "Apa Itu Dimmer Lampu?", "id": "Alat Pengatur, Kecerahan Cahaya Lampu." },
  { "en": "Apa Itu Sakelar Dimmer Kipas?", "id": "Alat Pengatur, Kecepatan Putar Kipas." },
  { "en": "Apa Itu Sakelar Tarik Plafon?", "id": "Sakelar Tali, Untuk Kipas Langit." },
  { "en": "Apa Itu Sakelar Bel?", "id": "Tombol Tekan, Kembali Saat Lepas." },
  { "en": "Apa Itu Sakelar Hotel?", "id": "Sakelar Tukar, Dua Arah Kontrol." },
  { "en": "Apa Itu Sakelar Gantung?", "id": "Sakelar Kecil, Pada Kabel Lampu." },
  { "en": "Apa Itu Steker Arde Bengkok?", "id": "Colokan L, Hemat Ruang Sempit." },
  { "en": "Apa Itu Steker T Multi?", "id": "Cabang Tiga, Dengan Sakelar Lampu." },
  { "en": "Apa Itu Steker Adapter Travel?", "id": "Konverter Colokan, Untuk Luar Negeri." },
  { "en": "Apa Itu Kabel Ekstensi?", "id": "Kabel Perpanjangan, Dengan Stop Kontak." },
  { "en": "Apa Itu Kabel Reel?", "id": "Kabel Gulung, Dengan Terminal Colokan." },
  { "en": "Apa Bahaya Kabel Gulung?", "id": "Panas Berlebih, Jika Beban Besar." },
  { "en": "Apa Itu MCB C6?", "id": "Pembatas Arus, Enam Ampere Rumah." },
  { "en": "Apa Itu MCB C10?", "id": "Pembatas Arus, Sepuluh Ampere Rumah." },
  { "en": "Apa Itu MCB C16?", "id": "Pembatas Arus, Enam Belas Ampere." },
  { "en": "Apa Itu MCB C20?", "id": "Pembatas Arus, Dua Puluh Ampere." },
  { "en": "Apa Itu MCB C32?", "id": "Pembatas Arus, Tiga Puluh Dua." },
  { "en": "Apa Itu Box Sekering Jadul?", "id": "Kotak Pengaman, Rumah Model Lama." },
  { "en": "Apa Itu Kawat Tembaga Email?", "id": "Kawat Lilitan, Berlapis Isolator Vernis." },
  { "en": "Apa Itu Kawat Nikelin?", "id": "Kawat Pemanas, Elemen Setrika Solder." },
  { "en": "Apa Itu Kawat Timah?", "id": "Logam Lunak, Untuk Menyolder Komponen." },
  { "en": "Apa Itu Pasta Pendingin?", "id": "Thermal Paste, Penghantar Panas Prosesor." },
  { "en": "Apa Itu Kipas Brushless?", "id": "Kipas DC, Tanpa Sikat Arang." },
  { "en": "Apa Itu Kipas Ball Bearing?", "id": "Kipas Dengan, Bantalan Bola Awet." },
  { "en": "Apa Itu Kipas Sleeve Bearing?", "id": "Kipas Dengan, Bantalan Boshing Biasa." },
  { "en": "Apa Itu Grill Kipas Besi?", "id": "Jaring Pelindung, Baling-Baling Logam." },
  { "en": "Apa Itu Filter Debu Kipas?", "id": "Busa Penyaring, Udara Masuk Panel." },
  { "en": "Apa Itu Baterai Kancing LR44?", "id": "Baterai Kecil, Untuk Kalkulator Jam." },
  { "en": "Apa Itu Baterai Kancing CR2032?", "id": "Baterai Pipih, Untuk CMOS Motherboard." },
  { "en": "Apa Itu Tempat Baterai?", "id": "Kotak Wadah, Baterai Dengan Kabel." },
  { "en": "Apa Itu Klip Baterai 9V?", "id": "Konektor Kancing, Baterai Kotak." },
  { "en": "Apa Itu Modul Charger TP4056?", "id": "Modul Pengisi, Baterai Lithium 18650." },
  { "en": "Apa Itu Modul Step Up MT3608?", "id": "Penaik Tegangan, DC Ke DC." },
  { "en": "Apa Itu Modul Step Down LM2596?", "id": "Penurun Tegangan, DC Ke DC." },
  { "en": "Apa Itu Arduino Uno?", "id": "Papan Mikrokontroler, Untuk Belajar Robotika." },
  { "en": "Apa Itu Sensor Ultrasonik HC-SR04?", "id": "Sensor Jarak, Menggunakan Gelombang Suara." },
  { "en": "Apa Itu Sensor Suhu DHT11?", "id": "Sensor Suhu, Dan Kelembapan Digital." },
  { "en": "Apa Itu Sensor Cahaya LDR?", "id": "Resistor Berubah, Sesuai Terang Cahaya." },
  { "en": "Apa Itu Sensor Gerak PIR?", "id": "Sensor Deteksi, Panas Tubuh Manusia." },
  { "en": "Apa Itu Relay 1 Channel?", "id": "Modul Sakelar, Kendali Satu Alat." },
  { "en": "Apa Itu Layar LCD 16x2?", "id": "Tampilan Tulisan, Dua Baris Karakter." },
  { "en": "Apa Itu Kabel USB Printer?", "id": "Kabel Data, Tipe A Ke B." },
  { "en": "Apa Itu Kabel USB Micro?", "id": "Kabel Data, HP Android Lama." },
  { "en": "Apa Itu Kabel USB Type-C?", "id": "Kabel Data, HP Android Baru." },
  { "en": "Apa Itu Adaptor 12V 1A?", "id": "Catu Daya, Router Wi-Fi Umum." },
  { "en": "Apa Itu Adaptor 12V 5A?", "id": "Catu Daya, LED Strip Panjang." },
  { "en": "Apa Itu Adaptor 5V 2A?", "id": "Catu Daya, Charger HP Standar." },
  { "en": "Apa Itu Adaptor Universal?", "id": "Catu Daya, Voltase Bisa Diubah." },
  { "en": "Apa Itu Jack DC Jantan?", "id": "Colokan Power, Ujung Kabel Adaptor." },
  { "en": "Apa Itu Jack DC Betina?", "id": "Lubang Power, Pada Body Alat." },
  { "en": "Apa Itu Sakelar On-Off-On?", "id": "Sakelar Tuas, Tiga Posisi Tengah Mati." },
  { "en": "Apa Itu Sakelar Momentary?", "id": "Sakelar Tekan, Balik Sendiri." },
  { "en": "Apa Itu Buzzer Aktif?", "id": "Penghasil Suara, Langsung Bunyi Beep." },
  { "en": "Apa Itu Buzzer Pasif?", "id": "Penghasil Suara, Perlu Sinyal Nada." },
  { "en": "Apa Itu Speaker 8 Ohm?", "id": "Pengeras Suara, Impedansi Standar." },
  { "en": "Apa Fungsi Tombol Hold Multimeter?", "id": "Menahan Angka Pada Layar Agar Terbaca." },
  { "en": "Apa Fungsi Tombol Backlight Multimeter?", "id": "Menyalakan Lampu Layar Saat Gelap." },
  { "en": "Apa Fungsi Skala Buzzer Multimeter?", "id": "Mengecek Sambungan Kabel Yang Putus." },
  { "en": "Apa Fungsi Skala hFE Multimeter?", "id": "Mengukur Nilai Penguatan Transistor Bipolar." },
  { "en": "Apa Fungsi Terminal COM Multimeter?", "id": "Lubang Colokan Kabel Probe Hitam." },
  { "en": "Apa Fungsi Terminal V-Ohm-mA?", "id": "Lubang Colokan Kabel Probe Merah." },
  { "en": "Apa Fungsi Terminal 10A Multimeter?", "id": "Lubang Khusus Ukur Arus Besar." },
  { "en": "Apa Bahaya Salah Colok Terminal 10A?", "id": "Alat Bisa Konslet Jika Ukur Tegangan." },
  { "en": "Apa Itu Kabel Probe Runcing?", "id": "Probe Untuk Komponen Kecil Padat." },
  { "en": "Apa Itu Kabel Probe Jepit?", "id": "Probe Model Kait Untuk IC." },
  { "en": "Apa Fungsi Tang Crimping Ferrule?", "id": "Menjepit Selongsong Kabel Serabut." },
  { "en": "Apa Fungsi Tang Kombinasi?", "id": "Menjepit, Memutar, Dan Memotong Kabel." },
  { "en": "Apa Fungsi Tang Potong Diagonal?", "id": "Memotong Kawat Dekat Permukaan PCB." },
  { "en": "Apa Fungsi Tang Buaya?", "id": "Klem Sementara Untuk Pengujian Arus." },
  { "en": "Apa Fungsi Obeng Magnetik?", "id": "Menahan Baut Agar Tidak Jatuh." },
  { "en": "Apa Fungsi Obeng Test Pen?", "id": "Mendeteksi Kabel Fasa Yang Bertegangan." },
  { "en": "Apa Fungsi Palu Plastik?", "id": "Memukul Benda Tanpa Merusak Permukaan." },
  { "en": "Apa Fungsi Kikir Jarum?", "id": "Menghaluskan Lubang Atau Sisi PCB." },
  { "en": "Apa Fungsi Pisau Cutter?", "id": "Mengupas Kulit Kabel Ukuran Besar." },
  { "en": "Apa Fungsi Gunting Seng?", "id": "Memotong Plat Logam Box Panel." },
  { "en": "Apa Itu Box Panel Outdoor?", "id": "Kotak Listrik Tahan Hujan Panas." },
  { "en": "Apa Itu Box Panel Indoor?", "id": "Kotak Listrik Untuk Dalam Ruangan." },
  { "en": "Apa Itu Kabel Ties Mounting?", "id": "Pengikat Kabel Dengan Lubang Baut." },
  { "en": "Apa Itu Kabel Ties Marker?", "id": "Pengikat Kabel Dengan Label Tulis." },
  { "en": "Apa Itu Spiral Wrapping Band?", "id": "Pelindung Kabel Fleksibel Model Spiral." },
  { "en": "Apa Itu Kabel Gland PG7?", "id": "Pengunci Kabel Kecil Masuk Box." },
  { "en": "Apa Itu Kabel Gland PG13.5?", "id": "Pengunci Kabel Sedang Masuk Box." },
  { "en": "Apa Itu Stop Kontak 3 Lubang?", "id": "Terminal Listrik Tiga Colokan Berderet." },
  { "en": "Apa Itu Stop Kontak 4 Lubang?", "id": "Terminal Listrik Empat Colokan Berderet." },
  { "en": "Apa Itu Stop Kontak 5 Lubang?", "id": "Terminal Listrik Lima Colokan Berderet." },
  { "en": "Apa Itu Steker Sakelar?", "id": "Colokan Listrik Dilengkapi Tombol On-Off." },
  { "en": "Apa Itu Steker T Multi?", "id": "Colokan Cabang Tiga Dengan Lampu." },
  { "en": "Apa Itu Fitting Kombinasi?", "id": "Dudukan Lampu Ditambah Lubang Stop Kontak." },
  { "en": "Apa Itu Fitting Gantung Outdoor?", "id": "Dudukan Lampu Gantung Tahan Air." },
  { "en": "Apa Itu Lampu Indikator Panel?", "id": "Pilot Lamp Penanda Fasa Listrik." },
  { "en": "Apa Warna Pilot Lamp R?", "id": "Merah, Untuk Fasa R." },
  { "en": "Apa Warna Pilot Lamp S?", "id": "Kuning, Untuk Fasa S." },
  { "en": "Apa Warna Pilot Lamp T?", "id": "Hijau, Untuk Fasa T." },
  { "en": "Apa Itu Voltmeter Digital Panel?", "id": "Alat Ukur Tegangan Terpasang Di Box." },
  { "en": "Apa Itu Amperemeter Digital Panel?", "id": "Alat Ukur Arus Terpasang Di Box." },
  { "en": "Apa Itu Selector Switch Volt?", "id": "Sakelar Pemilih Fasa Tegangan Ukur." },
  { "en": "Apa Itu Selector Switch Ampere?", "id": "Sakelar Pemilih Fasa Arus Ukur." },
  { "en": "Apa Itu Push Button Jamur?", "id": "Tombol Emergency Stop Kepala Besar." },
  { "en": "Apa Itu Push Button Illuminated?", "id": "Tombol Tekan Yang Bisa Menyala." },
  { "en": "Apa Itu Buzzer Panel?", "id": "Alarm Suara Penanda Gangguan." },
  { "en": "Apa Itu Terminal Block Keramik?", "id": "Konektor Kabel Tahan Panas Tinggi." },
  { "en": "Apa Itu Terminal Block Plastik?", "id": "Konektor Kabel Standar Suhu Normal." },
  { "en": "Apa Itu Rel MCB Aluminium?", "id": "Dudukan Ringan Untuk Memasang MCB." },
  { "en": "Apa Itu Rel MCB Besi?", "id": "Dudukan Kuat Untuk Memasang MCB." },
  { "en": "Apa Itu Baterai Alkaline?", "id": "Baterai Primer Tahan Lama." },
  { "en": "Apa Itu Baterai Carbon Zinc?", "id": "Baterai Primer Standar Murah." },
  { "en": "Apa Itu Baterai NiMH Low Discharge?", "id": "Baterai Isi Ulang Tahan Simpan." },
  { "en": "Apa Itu Holder Baterai 18650?", "id": "Tempat Pasang Baterai Lithium Silinder." },
  { "en": "Apa Itu Holder Baterai Kancing?", "id": "Tempat Pasang Baterai Pipih CR2032." },
  { "en": "Apa Itu Kabel Jumper Aki?", "id": "Kabel Besar Untuk Menghidupkan Mobil." },
  { "en": "Apa Itu Kabel RCA Audio?", "id": "Kabel Sinyal Suara Merah Putih." },
  { "en": "Apa Itu Kabel RCA Video?", "id": "Kabel Sinyal Gambar Warna Kuning." },
  { "en": "Apa Itu Kabel HDMI Gold?", "id": "Kabel Video Digital Konektor Emas." },
  { "en": "Apa Itu Kabel VGA Monitor?", "id": "Kabel Video Analog Konektor Biru." },
  { "en": "Apa Itu Kabel Power Angka 8?", "id": "Kabel Listrik Radio Dua Lubang." },
  { "en": "Apa Itu Kabel Power CPU?", "id": "Kabel Listrik Komputer Tiga Lubang." },
  { "en": "Apa Itu Kabel Power Adaptor Laptop?", "id": "Kabel Listrik Tiga Lubang Miki Mos." },
  { "en": "Apa Itu Adaptor 12V Jaring?", "id": "Power Supply Switching Casing Logam." },
  { "en": "Apa Itu Adaptor 12V Plastik?", "id": "Power Supply Casing Plastik Tertutup." },
  { "en": "Apa Itu Jack DC Male Baut?", "id": "Colokan Power Tanpa Solder." },
  { "en": "Apa Itu Jack DC Female Baut?", "id": "Lubang Power Tanpa Solder." },
  { "en": "Apa Itu Switch On Off Kotak?", "id": "Sakelar Rocker Bentuk Persegi." },
  { "en": "Apa Itu Switch On Off Bulat?", "id": "Sakelar Rocker Bentuk Lingkaran." },
  { "en": "Apa Itu Switch Toggle 3 Kaki?", "id": "Sakelar Tuas Satu Induk Dua Anak." },
  { "en": "Apa Itu Switch Toggle 6 Kaki?", "id": "Sakelar Tuas Dua Induk Empat Anak." },
  { "en": "Apa Itu Micro Switch Tuas?", "id": "Sakelar Kecil Dengan Lengan Logam." },
  { "en": "Apa Itu Micro Switch Roda?", "id": "Sakelar Kecil Dengan Lengan Roda." },
  { "en": "Apa Itu Solder 40 Watt?", "id": "Pemanas Timah Daya Rendah." },
  { "en": "Apa Itu Solder 60 Watt?", "id": "Pemanas Timah Daya Sedang." },
  { "en": "Apa Itu Solder Adjustable?", "id": "Solder Dengan Pengatur Suhu." },
  { "en": "Apa Itu Timah Solder 0.8mm?", "id": "Kawat Timah Ukuran Standar Elektronik." },
  { "en": "Apa Itu Timah Solder 0.3mm?", "id": "Kawat Timah Halus Untuk SMD." },
  { "en": "Apa Itu Pasta Solder (Flux)?", "id": "Krim Pembersih Oksidasi Logam." },
  { "en": "Apa Itu Solder Wick?", "id": "Pita Tembaga Penyerap Timah Cair." },
  { "en": "Apa Itu Lampu Meja Service?", "id": "Lampu Belajar Dengan Kaca Pembesar." },
  { "en": "Apa Itu Penjepit PCB?", "id": "Alat Pemegang Papan Saat Menyolder." },
  { "en": "Apa Itu Kaca Pembesar Kepala?", "id": "Lensa Pembesar Model Topi." },
  { "en": "Apa Itu Gelang Antistatis?", "id": "Gelang Grounding Pelindung Komponen." },
  { "en": "Apa Itu Karpet Antistatis?", "id": "Alas Meja Kerja Elektronik." },
  { "en": "Apa Itu Box Plastik X1?", "id": "Kotak Wadah Rangkaian Kecil." },
  { "en": "Apa Itu Box Plastik X6?", "id": "Kotak Wadah Rangkaian Besar." },
  { "en": "Apa Itu Baut Spacer PCB?", "id": "Penyangga Kuningan Antara Box PCB." },
  { "en": "Apa Itu Mur M3?", "id": "Pengunci Baut Ukuran 3mm." },
  { "en": "Apa Itu Ring Plat M3?", "id": "Cincin Penguat Baut 3mm." },
  { "en": "Apa Itu Kipas DC 12V 4cm?", "id": "Kipas Pendingin Ukuran Kecil." },
  { "en": "Apa Itu Kipas DC 12V 8cm?", "id": "Kipas Pendingin Ukuran Sedang." },
  { "en": "Apa Itu Kipas DC 12V 12cm?", "id": "Kipas Pendingin Ukuran Besar." },
  { "en": "Apa Itu Grill Kipas 12cm?", "id": "Jaring Besi Pelindung Kipas Besar." },
  { "en": "Apa Itu Thermal Glue?", "id": "Lem Perekat Sekaligus Penghantar Panas." },
  { "en": "Apa Itu Isolasi Kapton?", "id": "Selotip Kuning Tahan Panas Tinggi." },
  { "en": "Apa Itu Double Tape Busa?", "id": "Perekat Dua Sisi Tebal Empuk." },
  { "en": "Apa Itu Lem Tembak?", "id": "Lem Lilin Pemanas Elektrik." },
  { "en": "Apa Itu Kabel Telepon?", "id": "Kabel Isi Dua Atau Empat Kawat." },
  { "en": "Apa Itu Roset Telepon?", "id": "Kotak Terminal Kabel Telepon." },
  { "en": "Apa Fungsi Resistor Variabel?", "id": "Mengatur Arus, Atau Tegangan Rangkaian." },
  { "en": "Apa Fungsi Kapasitor Kopling?", "id": "Meneruskan Sinyal AC, Menahan DC." },
  { "en": "Apa Fungsi Kapasitor Dekopling?", "id": "Membuang Noise Power, Ke Ground." },
  { "en": "Apa Fungsi Induktor Choke?", "id": "Menahan Arus AC, Frekuensi Tinggi." },
  { "en": "Apa Fungsi Trafo Step-Up?", "id": "Menaikkan Tegangan, Listrik Bolak-Balik." },
  { "en": "Apa Fungsi Trafo Step-Down?", "id": "Menurunkan Tegangan, Listrik Bolak-Balik." },
  { "en": "Apa Fungsi Dioda Zener?", "id": "Menstabilkan Tegangan, Pada Nilai Tertentu." },
  { "en": "Apa Fungsi Dioda Varactor?", "id": "Kapasitor Variabel, Kendali Tegangan." },
  { "en": "Apa Fungsi Dioda Schottky?", "id": "Penyearah Cepat, Dengan Drop Rendah." },
  { "en": "Apa Fungsi Transistor Sakelar?", "id": "Memutus Dan Menyambung, Arus Listrik." },
  { "en": "Apa Fungsi Transistor Penguat?", "id": "Memperbesar Amplitudo, Sinyal Input." },
  { "en": "Apa Fungsi IC Regulator?", "id": "Menjaga Tegangan Output, Tetap Stabil." },
  { "en": "Apa Fungsi IC Timer?", "id": "Menghasilkan Pulsa, Waktu Presisi." },
  { "en": "Apa Fungsi IC Op-Amp?", "id": "Penguat Operasional, Sinyal Analog." },
  { "en": "Apa Fungsi Gerbang Logika?", "id": "Melakukan Operasi, Matematika Biner." },
  { "en": "Apa Fungsi Flip-Flop?", "id": "Menyimpan Data Digital, Satu Bit." },
  { "en": "Apa Fungsi Counter Digital?", "id": "Menghitung Jumlah, Pulsa Masukan." },
  { "en": "Apa Fungsi Decoder?", "id": "Menerjemahkan Kode Biner, Ke Desimal." },
  { "en": "Apa Fungsi Encoder?", "id": "Mengubah Input, Menjadi Kode Biner." },
  { "en": "Apa Fungsi Multiplexer?", "id": "Memilih Satu Data, Dari Banyak Input." },
  { "en": "Apa Fungsi Demultiplexer?", "id": "Membagi Satu Data, Ke Banyak Output." },
  { "en": "Apa Fungsi Shift Register?", "id": "Menggeser Posisi Bit, Data Digital." },
  { "en": "Apa Fungsi ADC?", "id": "Mengubah Sinyal Analog, Ke Digital." },
  { "en": "Apa Fungsi DAC?", "id": "Mengubah Data Digital, Ke Analog." },
  { "en": "Apa Fungsi Mikrokontroler?", "id": "Otak Pengendali, Sistem Elektronik." },
  { "en": "Apa Fungsi Memori RAM?", "id": "Menyimpan Data Sementara, Saat Hidup." },
  { "en": "Apa Fungsi Memori ROM?", "id": "Menyimpan Data Tetap, Permanen." },
  { "en": "Apa Fungsi EEPROM?", "id": "Memori Yang Bisa, Dihapus Listrik." },
  { "en": "Apa Fungsi Flash Memory?", "id": "Penyimpan Data, Non-Volatile Cepat." },
  { "en": "Apa Fungsi Port I/O?", "id": "Jalur Masuk Keluar, Data Digital." },
  { "en": "Apa Fungsi Osilator?", "id": "Pembangkit Gelombang, Listrik Periodik." },
  { "en": "Apa Fungsi Kristal?", "id": "Penentu Frekuensi, Yang Sangat Stabil." },
  { "en": "Apa Fungsi Resonator?", "id": "Pembangkit Frekuensi, Biaya Murah." },
  { "en": "Apa Fungsi Relay?", "id": "Sakelar Mekanik, Kendali Elektromagnetik." },
  { "en": "Apa Fungsi Solenoida?", "id": "Penggerak Mekanik, Gerakan Linear." },
  { "en": "Apa Fungsi Motor Stepper?", "id": "Penggerak Sudut, Presisi Per Langkah." },
  { "en": "Apa Fungsi Motor Servo?", "id": "Penggerak Posisi, Sudut Terkendali." },
  { "en": "Apa Fungsi Motor DC?", "id": "Penggerak Putaran, Kecepatan Tinggi." },
  { "en": "Apa Fungsi Motor Brushless?", "id": "Motor Efisiensi Tinggi, Tanpa Sikat." },
  { "en": "Apa Fungsi Driver Motor?", "id": "Penguat Arus, Untuk Menggerakkan Motor." },
  { "en": "Apa Fungsi H-Bridge?", "id": "Mengatur Arah, Putaran Motor DC." },
  { "en": "Apa Fungsi PWM?", "id": "Mengatur Kecepatan, Dengan Lebar Pulsa." },
  { "en": "Apa Fungsi Encoder Motor?", "id": "Sensor Umpan Balik, Posisi Putaran." },
  { "en": "Apa Fungsi Tachometer?", "id": "Alat Ukur, Kecepatan Putaran Mesin." },
  { "en": "Apa Fungsi Sensor Suhu?", "id": "Mendeteksi Perubahan, Panas Lingkungan." },
  { "en": "Apa Fungsi Sensor Cahaya?", "id": "Mendeteksi Intensitas, Sinar Cahaya." },
  { "en": "Apa Fungsi Sensor Jarak?", "id": "Mengukur Jarak, Terhadap Objek." },
  { "en": "Apa Fungsi Sensor Gas?", "id": "Mendeteksi Kebocoran, Gas Berbahaya." },
  { "en": "Apa Fungsi Sensor Kelembapan?", "id": "Mengukur Kadar Air, Di Udara." },
  { "en": "Apa Fungsi Sensor Tekanan?", "id": "Mengukur Tekanan, Gas Atau Cairan." },
  { "en": "Apa Fungsi Sensor Getaran?", "id": "Mendeteksi Guncangan, Atau Vibrasi." },
  { "en": "Apa Fungsi Sensor Magnet?", "id": "Mendeteksi Adanya, Medan Magnet." },
  { "en": "Apa Fungsi Mikrofon?", "id": "Mengubah Gelombang Suara, Jadi Listrik." },
  { "en": "Apa Fungsi Speaker?", "id": "Mengubah Sinyal Listrik, Jadi Suara." },
  { "en": "Apa Fungsi Buzzer?", "id": "Menghasilkan Bunyi, Nada Beep." },
  { "en": "Apa Fungsi Antena?", "id": "Memancar Dan Menerima, Gelombang Radio." },
  { "en": "Apa Fungsi Baterai?", "id": "Menyimpan Energi Listrik, Secara Kimia." },
  { "en": "Apa Fungsi Aki?", "id": "Sumber Listrik DC, Kendaraan Bermotor." },
  { "en": "Apa Fungsi Panel Surya?", "id": "Mengubah Sinar Matahari, Jadi Listrik." },
  { "en": "Apa Fungsi Power Supply?", "id": "Menyediakan Daya, Untuk Perangkat." },
  { "en": "Apa Fungsi Adaptor?", "id": "Mengubah Tegangan AC, Menjadi DC." },
  { "en": "Apa Fungsi Inverter?", "id": "Mengubah Arus DC, Menjadi AC." },
  { "en": "Apa Fungsi Konverter DC?", "id": "Mengubah Level, Tegangan DC." },
  { "en": "Apa Fungsi Charger?", "id": "Mengisi Ulang, Daya Baterai." },
  { "en": "Apa Fungsi UPS?", "id": "Cadangan Listrik, Saat Padam." },
  { "en": "Apa Fungsi Stabilizer?", "id": "Menjaga Tegangan Jala-Jala, Tetap Stabil." },
  { "en": "Apa Fungsi Fuse?", "id": "Memutus Arus, Saat Terjadi Korsleting." },
  { "en": "Apa Fungsi MCB?", "id": "Pemutus Sirkuit, Saat Beban Lebih." },
  { "en": "Apa Fungsi ELCB?", "id": "Melindungi Dari, Kebocoran Arus Listrik." },
  { "en": "Apa Fungsi Grounding?", "id": "Membuang Arus Liar, Ke Dalam Tanah." },
  { "en": "Apa Fungsi Kabel Listrik?", "id": "Media Penghantar, Arus Listrik." },
  { "en": "Apa Fungsi Isolasi Kabel?", "id": "Melindungi Penghantar, Dari Sentuhan." },
  { "en": "Apa Fungsi Pipa Conduit?", "id": "Pelindung Fisik Kabel, Instalasi." },
  { "en": "Apa Fungsi Terminal Kabel?", "id": "Menyambung Kabel, Dengan Rapi." },
  { "en": "Apa Fungsi Sakelar?", "id": "Alat Pemutus, Dan Penyambung Arus." },
  { "en": "Apa Fungsi Stop Kontak?", "id": "Titik Pengambilan, Sumber Listrik." },
  { "en": "Apa Fungsi Steker?", "id": "Menghubungkan Alat, Ke Stop Kontak." },
  { "en": "Apa Fungsi Fitting Lampu?", "id": "Tempat Memasang, Bola Lampu." },
  { "en": "Apa Fungsi Lampu?", "id": "Sumber Cahaya, Penerangan Ruangan." },
  { "en": "Apa Fungsi Ballast?", "id": "Membatasi Arus, Pada Lampu Gas." },
  { "en": "Apa Fungsi Starter Lampu?", "id": "Memicu Nyala Awal, Lampu TL." },
  { "en": "Apa Fungsi Multimeter?", "id": "Alat Ukur, Besaran Listrik Dasar." },
  { "en": "Apa Fungsi Oskiloskop?", "id": "Melihat Bentuk, Gelombang Sinyal." },
  { "en": "Apa Fungsi Solder?", "id": "Alat Pemanas, Untuk Menyambung Logam." },
  { "en": "Apa Fungsi Timah Solder?", "id": "Logam Pengisi, Sambungan Komponen." },
  { "en": "Apa Fungsi Flux Solder?", "id": "Membersihkan Oksidasi, Logam Sambungan." },
  { "en": "Apa Fungsi Penyedot Timah?", "id": "Mengangkat Sisa Timah, Saat Perbaikan." },
  { "en": "Apa Fungsi Tang Potong?", "id": "Memotong Kawat, Atau Kaki Komponen." },
  { "en": "Apa Fungsi Tang Kupas?", "id": "Mengupas Kulit Kabel, Dengan Cepat." },
  { "en": "Apa Fungsi Obeng?", "id": "Membuka Dan Mengencangkan, Baut Sekrup." },
  { "en": "Apa Fungsi Tespen?", "id": "Mendeteksi Kabel, Yang Bertegangan." },
  { "en": "Apa Fungsi Bor PCB?", "id": "Membuat Lubang, Kaki Komponen PCB." },
  { "en": "Apa Fungsi Pelarut PCB?", "id": "Melarutkan Tembaga, Yang Tidak Perlu." },
  { "en": "Apa Fungsi Spidol Permanen?", "id": "Menggambar Jalur, Papan PCB Manual." },
  { "en": "Apa Fungsi Kertas Transfer?", "id": "Memindahkan Desain, Ke Papan PCB." },
  { "en": "Apa Fungsi Setrika Listrik?", "id": "Memanaskan Toner, Agar Menempel PCB." },
  { "en": "Apa Fungsi Kikir?", "id": "Menghaluskan Pinggiran, Papan PCB." },
  { "en": "Apa Fungsi Gergaji Besi?", "id": "Memotong Papan PCB, Sesuai Ukuran." },
  { "en": "Apa Fungsi Pinset?", "id": "Memegang Komponen Kecil, Saat Kerja." },
  { "en": "Apa Fungsi Kaca Pembesar?", "id": "Memeriksa Jalur, Dan Solderan Kecil." },
  { "en": "Apa Itu Hubungan Bintang?", "id": "Ujung Kumparan Disatukan, Di Titik Netral." },
  { "en": "Apa Itu Hubungan Segitiga?", "id": "Ujung Kumparan Disambung, Berurutan Membentuk Loop." },
  { "en": "Apa Fungsi Star-Delta Starter?", "id": "Mengurangi Arus Start, Motor Listrik Besar." },
  { "en": "Apa Itu Direct On Line?", "id": "Metode Start Motor, Langsung Ke Sumber." },
  { "en": "Apa Itu Soft Starter?", "id": "Alat Start Motor, Menaikkan Tegangan Perlahan." },
  { "en": "Apa Itu Variable Frequency Drive?", "id": "Pengatur Kecepatan Motor, Dengan Mengubah Frekuensi." },
  { "en": "Apa Fungsi Kontaktor Magnet?", "id": "Sakelar Daya Besar, Kendali Elektromagnetik." },
  { "en": "Apa Fungsi Thermal Overload Relay?", "id": "Melindungi Motor, Dari Panas Beban Lebih." },
  { "en": "Apa Fungsi Tombol Emergency Stop?", "id": "Mematikan Sistem Seketika, Saat Darurat." },
  { "en": "Apa Fungsi Lampu Indikator Panel?", "id": "Menandakan Status Operasi, Atau Gangguan." },
  { "en": "Apa Itu Busbar Tembaga?", "id": "Batang Penghantar Arus, Dalam Panel Listrik." },
  { "en": "Apa Itu Kabel NYAF?", "id": "Kabel Serabut Fleksibel, Untuk Panel Kontrol." },
  { "en": "Apa Itu Kabel NYY?", "id": "Kabel Tanah Isolasi Ganda, Warna Hitam." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Instalasi Putih, Isolasi PVC Ganda." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tunggal Engkel, Isolasi PVC Satu Lapis." },
  { "en": "Apa Fungsi Sepatu Kabel?", "id": "Menghubungkan Ujung Kabel, Ke Terminal Baut." },
  { "en": "Apa Fungsi Ferrule Kabel?", "id": "Melindungi Ujung Serabut, Agar Tidak Pecah." },
  { "en": "Apa Fungsi Spiral Kabel?", "id": "Merapikan Dan Melindungi, Bundel Kabel." },
  { "en": "Apa Fungsi Dakting Kabel?", "id": "Saluran Kabel Rapi, Dalam Panel Listrik." },
  { "en": "Apa Fungsi Rel DIN?", "id": "Dudukan Pemasangan MCB, Dan Komponen Panel." },
  { "en": "Apa Itu Isolator Tumpu?", "id": "Penyangga Kabel Tegangan Menengah, Di Tiang." },
  { "en": "Apa Itu Isolator Tarik?", "id": "Penahan Tarikan Kabel, Di Ujung Jaringan." },
  { "en": "Apa Itu Isolator Gantung?", "id": "Rangkaian Isolator Piringan, Tegangan Tinggi." },
  { "en": "Apa Fungsi Arrester Petir?", "id": "Membuang Tegangan Surja, Ke Tanah." },
  { "en": "Apa Fungsi Fuse Cut Out?", "id": "Sekering Pemutus Jaringan, Tegangan Menengah." },
  { "en": "Apa Itu Trafo Distribusi?", "id": "Penurun Tegangan Menengah, Ke Rendah." },
  { "en": "Apa Itu Gardu Tiang?", "id": "Trafo Distribusi, Yang Dipasang Di Tiang." },
  { "en": "Apa Itu Gardu Beton?", "id": "Trafo Distribusi, Dalam Bangunan Permanen." },
  { "en": "Apa Itu Low Voltage Panel?", "id": "Panel Pembagi Utama, Tegangan Rendah." },
  { "en": "Apa Itu Kapasitor Bank?", "id": "Panel Perbaikan Faktor Daya, Industri." },
  { "en": "Apa Fungsi Power Factor Controller?", "id": "Mengatur Kerja Kapasitor, Secara Otomatis." },
  { "en": "Apa Itu Megger Test?", "id": "Pengujian Tahanan Isolasi, Kabel Atau Motor." },
  { "en": "Apa Itu Earth Tester?", "id": "Alat Ukur Tahanan, Pembumian Tanah." },
  { "en": "Apa Itu Phase Sequence Meter?", "id": "Alat Cek Urutan Fasa, R S T." },
  { "en": "Apa Itu Clamp Meter?", "id": "Tang Ampere Ukur Arus, Tanpa Putus Kabel." },
  { "en": "Apa Itu Multimeter True RMS?", "id": "Alat Ukur Akurat, Untuk Gelombang Cacat." },
  { "en": "Apa Itu Lux Meter?", "id": "Alat Ukur Intensitas, Cahaya Ruangan." },
  { "en": "Apa Itu Sound Level Meter?", "id": "Alat Ukur Tingkat, Kebisingan Suara." },
  { "en": "Apa Itu Tachometer?", "id": "Alat Ukur Kecepatan, Putaran Motor." },
  { "en": "Apa Itu Infrared Thermometer?", "id": "Alat Ukur Suhu, Tanpa Sentuhan." },
  { "en": "Apa Itu Thermal Camera?", "id": "Kamera Deteksi Panas, Pada Sambungan." },
  { "en": "Apa Itu Power Analyzer?", "id": "Alat Analisis Kualitas, Daya Listrik." },
  { "en": "Apa Itu Oscilloscope?", "id": "Alat Visualisasi Bentuk, Gelombang Sinyal." },
  { "en": "Apa Itu Function Generator?", "id": "Pembangkit Sinyal Uji, Sinus Kotak." },
  { "en": "Apa Itu LCR Meter?", "id": "Alat Ukur Induktansi, Kapasitansi, Resistansi." },
  { "en": "Apa Itu ESR Meter?", "id": "Pengukur Hambatan Seri, Kapasitor Elco." },
  { "en": "Apa Itu IC Tester?", "id": "Alat Penguji Kondisi, Chip Logika." },
  { "en": "Apa Itu Battery Tester?", "id": "Alat Ukur Kapasitas, Dan Kesehatan Baterai." },
  { "en": "Apa Itu Cable Tester?", "id": "Alat Cek Sambungan, Kabel LAN." },
  { "en": "Apa Itu Fiber Optic Tester?", "id": "Alat Cek Kabel, Serat Optik." },
  { "en": "Apa Itu OTDR Fiber?", "id": "Alat Deteksi Lokasi, Putus Kabel Optik." },
  { "en": "Apa Itu Splicing Machine?", "id": "Mesin Penyambung Kabel, Serat Optik." },
  { "en": "Apa Itu Visual Fault Locator?", "id": "Senter Laser Merah, Cek Fiber Putus." },
  { "en": "Apa Itu Optical Power Meter?", "id": "Pengukur Kekuatan Sinyal, Cahaya Optik." },
  { "en": "Apa Fungsi Tang Crimping?", "id": "Menjepit Konektor Pada, Ujung Kabel." },
  { "en": "Apa Fungsi Tang Potong?", "id": "Memotong Kawat Atau, Kaki Komponen." },
  { "en": "Apa Fungsi Tang Kupas?", "id": "Mengupas Isolasi Kabel, Dengan Cepat." },
  { "en": "Apa Fungsi Tang Lancip?", "id": "Menjepit Benda Kecil, Di Ruang Sempit." },
  { "en": "Apa Fungsi Obeng Tespen?", "id": "Mendeteksi Adanya Tegangan, Fasa Listrik." },
  { "en": "Apa Fungsi Solder Listrik?", "id": "Memanaskan Timah, Untuk Menyambung Komponen." },
  { "en": "Apa Fungsi Penyedot Timah?", "id": "Membersihkan Sisa Timah, Saat Perbaikan." },
  { "en": "Apa Fungsi Flux Solder?", "id": "Memudahkan Timah Menempel, Dan Mengkilap." },
  { "en": "Apa Fungsi Pinset?", "id": "Memegang Komponen Kecil, Saat Menyolder." },
  { "en": "Apa Fungsi Kaca Pembesar?", "id": "Melihat Jalur PCB, Yang Sangat Kecil." },
  { "en": "Apa Fungsi Bor PCB?", "id": "Membuat Lubang Kaki, Komponen Di Papan." },
  { "en": "Apa Fungsi Gergaji Besi?", "id": "Memotong Papan PCB, Atau Box Panel." },
  { "en": "Apa Fungsi Kikir?", "id": "Menghaluskan Sisi Kasar, Bekas Potongan." },
  { "en": "Apa Fungsi Lem Tembak?", "id": "Merekatkan Kabel Atau, Komponen Ke Box." },
  { "en": "Apa Fungsi Isolasi Bakar?", "id": "Melindungi Sambungan Kabel, Dengan Rapi." },
  { "en": "Apa Fungsi Kabel Ties?", "id": "Mengikat Kumpulan Kabel, Agar Rapi." },
  { "en": "Apa Fungsi Klem Kabel?", "id": "Memaku Kabel Instalasi, Ke Dinding." },
  { "en": "Apa Fungsi Pipa Conduit?", "id": "Melindungi Kabel Instalasi, Dari Benturan." },
  { "en": "Apa Fungsi T-Dus?", "id": "Kotak Percabangan Kabel, Instalasi Listrik." },
  { "en": "Apa Fungsi Lasdop?", "id": "Menutup Sambungan Kabel, Jenis Puntir." },
  { "en": "Apa Fungsi MCB?", "id": "Memutus Arus Saat, Beban Lebih." },
  { "en": "Apa Fungsi ELCB?", "id": "Memutus Arus Saat, Ada Kebocoran." },
  { "en": "Apa Fungsi Grounding?", "id": "Mengalirkan Arus Bocor, Ke Dalam Tanah." },
  { "en": "Apa Fungsi Stop Kontak?", "id": "Terminal Penyedia Listrik, Untuk Peralatan." },
  { "en": "Apa Fungsi Steker?", "id": "Menghubungkan Alat Listrik, Ke Stop Kontak." },
  { "en": "Apa Fungsi Sakelar?", "id": "Memutus Dan Menyambung, Aliran Listrik." },
  { "en": "Apa Fungsi Fitting Lampu?", "id": "Dudukan Untuk Memasang, Bola Lampu." },
  { "en": "Apa Fungsi Ballast Lampu?", "id": "Membatasi Arus Listrik, Pada Lampu Gas." },
  { "en": "Apa Fungsi Starter Lampu?", "id": "Memicu Nyala Awal, Lampu Tabung." },
  { "en": "Apa Fungsi Trafo Step-Down?", "id": "Menurunkan Tegangan PLN, Ke Level Rendah." },
  { "en": "Apa Fungsi Dioda Bridge?", "id": "Menyearahkan Arus AC, Menjadi DC." },
  { "en": "Apa Fungsi Kapasitor Elco?", "id": "Meratakan Tegangan DC, Hasil Penyearahan." },
  { "en": "Apa Fungsi IC Regulator?", "id": "Menstabilkan Tegangan Output, Power Supply." },
  { "en": "Apa Fungsi Heatsink?", "id": "Membuang Panas Dari, Komponen Daya." },
  { "en": "Apa Fungsi Kipas Pendingin?", "id": "Mengalirkan Udara, Mendinginkan Sistem." },
  { "en": "Apa Fungsi Sekering?", "id": "Pengaman Lebur Saat, Arus Pendek." },
  { "en": "Apa Fungsi Relay?", "id": "Sakelar Elektrik Untuk, Mengendalikan Beban." },
  { "en": "Apa Fungsi Timer Delay?", "id": "Menunda Waktu Hidup, Atau Mati Alat." },
  { "en": "Apa Fungsi Sensor Cahaya?", "id": "Otomatisasi Lampu, Berdasarkan Terang Gelap." },
  { "en": "Apa Fungsi Sensor Gerak?", "id": "Mendeteksi Kehadiran Orang, Untuk Keamanan." },
  { "en": "Apa Fungsi Termostat?", "id": "Mengatur Suhu Ruangan, Atau Mesin." },
  { "en": "Apa Fungsi Limit Switch?", "id": "Membatasi Gerakan Mekanik, Mesin Otomatis." },
  { "en": "Apa Fungsi Motor Listrik?", "id": "Mengubah Energi Listrik, Menjadi Gerak." },
  { "en": "Apa Fungsi Solenoida?", "id": "Menghasilkan Gerakan Linear, Tarik Dorong." },
  { "en": "Apa Itu Ferit Bead Chip?", "id": "Induktor SMD Penghilang Noise." },
  { "en": "Apa Itu Dioda Zener 3.3V?", "id": "Penstabil Tegangan Tiga Koma Tiga." },
  { "en": "Apa Itu Dioda Zener 6.2V?", "id": "Penstabil Tegangan Enam Koma Dua." },
  { "en": "Apa Itu Dioda Zener 9.1V?", "id": "Penstabil Tegangan Sembilan Koma Satu." },
  { "en": "Apa Itu Dioda Zener 15V?", "id": "Penstabil Tegangan Lima Belas Volt." },
  { "en": "Apa Itu Dioda Zener 24V?", "id": "Penstabil Tegangan Dua Puluh Empat." },
  { "en": "Apa Itu Transistor TIP41?", "id": "Transistor NPN Daya Menengah." },
  { "en": "Apa Itu Transistor TIP42?", "id": "Transistor PNP Daya Menengah." },
  { "en": "Apa Itu Transistor TIP3055?", "id": "Transistor NPN Daya Besar." },
  { "en": "Apa Itu Transistor TIP2955?", "id": "Transistor PNP Daya Besar." },
  { "en": "Apa Itu IC LM7805?", "id": "Regulator Tegangan Positif Lima Volt." },
  { "en": "Apa Itu IC LM7809?", "id": "Regulator Tegangan Positif Sembilan Volt." },
  { "en": "Apa Itu IC LM7812?", "id": "Regulator Tegangan Positif Dua Belas." },
  { "en": "Apa Itu IC LM7905?", "id": "Regulator Tegangan Negatif Lima Volt." },
  { "en": "Apa Itu IC LM7912?", "id": "Regulator Tegangan Negatif Dua Belas." },
  { "en": "Apa Itu IC Op-Amp LM741?", "id": "Penguat Operasional Tunggal Jadul." },
  { "en": "Apa Itu IC Audio LM386?", "id": "Penguat Suara Daya Rendah." },
  { "en": "Apa Itu IC Counter CD4017?", "id": "Penghitung Desimal Sepuluh Output." },
  { "en": "Apa Itu IC Shift Register 74HC595?", "id": "Penggeser Data Serial Ke Paralel." },
  { "en": "Apa Itu IC Optocoupler PC817?", "id": "Isolator Optik Empat Kaki." },
  { "en": "Apa Fungsi Kabel USB Extension?", "id": "Memperpanjang Jangkauan Kabel USB." },
  { "en": "Apa Fungsi Kabel Audio Splitter?", "id": "Membagi Satu Audio Ke Dua." },
  { "en": "Apa Fungsi Konverter HDMI Ke VGA?", "id": "Mengubah Sinyal Digital Ke Analog." },
  { "en": "Apa Fungsi Konverter USB Ke Serial?", "id": "Komunikasi Data Komputer Ke Mikrokontroler." },
  { "en": "Apa Fungsi Kabel OTG (On The Go)?", "id": "Menghubungkan Flashdisk, Ke Ponsel Android." },
  { "en": "Apa Itu Soket RCA 2 Pin?", "id": "Terminal Audio Stereo Merah Putih." },
  { "en": "Apa Itu Soket RCA 3 Pin?", "id": "Terminal Audio Video Merah Putih Kuning." },
  { "en": "Apa Itu Soket Audio 3.5mm Stereo?", "id": "Lubang Headset Tiga Kontak." },
  { "en": "Apa Itu Soket Audio 6.5mm Mono?", "id": "Lubang Mikrofon Besar Dua Kontak." },
  { "en": "Apa Itu Soket DC PCB?", "id": "Dudukan Jack Adaptor Di PCB." },
  { "en": "Apa Itu Terminal Blok 2 Pin?", "id": "Konektor Kabel Baut Dua Jalur." },
  { "en": "Apa Itu Terminal Blok 3 Pin?", "id": "Konektor Kabel Baut Tiga Jalur." },
  { "en": "Apa Itu Pin Header Male?", "id": "Deretan Kaki Jarum Jantan." },
  { "en": "Apa Itu Pin Header Female?", "id": "Deretan Lubang Soket Betina." },
  { "en": "Apa Itu Soket IC 28 Pin?", "id": "Dudukan IC Lebar Dua Puluh Delapan." },
  { "en": "Apa Itu Soket IC 40 Pin?", "id": "Dudukan IC Panjang Empat Puluh." },
  { "en": "Apa Itu Breadboard 400 Lubang?", "id": "Papan Proyek Ukuran Setengah." },
  { "en": "Apa Itu Breadboard 830 Lubang?", "id": "Papan Proyek Ukuran Penuh." },
  { "en": "Apa Itu Kabel Dupont Male-Male?", "id": "Kabel Jumper Tusuk Ke Tusuk." },
  { "en": "Apa Itu Kabel Dupont Male-Female?", "id": "Kabel Jumper Tusuk Ke Lubang." },
  { "en": "Apa Itu Box Hitam X2?", "id": "Kotak Plastik Elektronik Ukuran Sedang." },
  { "en": "Apa Itu Box Hitam X3?", "id": "Kotak Plastik Elektronik Ukuran Kecil." },
  { "en": "Apa Itu Box Adaptor Plastik?", "id": "Casing Trafo Adaptor Standar." },
  { "en": "Apa Itu Kaki Karet Box?", "id": "Alas Kotak Agar Tidak Licin." },
  { "en": "Apa Itu Knob Potensiometer?", "id": "Tutup Putaran Resistor Variabel." },
  { "en": "Apa Itu Mur Potensiometer?", "id": "Pengunci Resistor Variabel Ke Box." },
  { "en": "Apa Itu Ring Baut M3?", "id": "Cincin Baut Diameter 3mm." },
  { "en": "Apa Itu Ring Baut M4?", "id": "Cincin Baut Diameter 4mm." },
  { "en": "Apa Itu Baut PCB 5mm?", "id": "Sekrup Pendek Pengikat Papan." },
  { "en": "Apa Itu Baut PCB 10mm?", "id": "Sekrup Sedang Pengikat Papan." },
  { "en": "Apa Fungsi Tang Potong Plato?", "id": "Memotong Kaki Komponen Sangat Rapi." },
  { "en": "Apa Fungsi Pinset Vetus Lurus?", "id": "Menjepit Komponen SMD Dengan Presisi." },
  { "en": "Apa Fungsi Pinset Vetus Bengkok?", "id": "Menjepit Komponen Di Sudut Sulit." },
  { "en": "Apa Fungsi Obeng Set Presisi?", "id": "Membuka Baut HP Atau Laptop." },
  { "en": "Apa Fungsi Pembuka Casing HP?", "id": "Mencungkil Casing Plastik Tanpa Lecet." },
  { "en": "Apa Fungsi Sikat PCB Antistatis?", "id": "Membersihkan Debu Papan Rangkaian." },
  { "en": "Apa Fungsi Botol Flux Jarum?", "id": "Meneteskan Cairan Solder Presisi." },
  { "en": "Apa Fungsi Dispenser Timah?", "id": "Wadah Gulungan Timah Agar Rapi." },
  { "en": "Apa Fungsi Kaca Pembesar Meja?", "id": "Alat Bantu Lihat Servis Elektronik." },
  { "en": "Apa Fungsi Multimeter Pocket?", "id": "Alat Ukur Kecil Mudah Dibawa." },
  { "en": "Apa Fungsi Baterai Checker?", "id": "Mengukur Sisa Daya Baterai." },
  { "en": "Apa Fungsi USB Tester?", "id": "Mengukur Arus Tegangan Charger HP." },
  { "en": "Apa Fungsi Kabel Tester LAN?", "id": "Mengecek Urutan Kabel Jaringan." },
  { "en": "Apa Fungsi Tang Crimping RJ11?", "id": "Memasang Kepala Kabel Telepon." },
  { "en": "Apa Fungsi Konektor RJ11?", "id": "Kepala Konektor Kabel Telepon Rumah." },
  { "en": "Apa Fungsi Kabel Telepon 4 Kawat?", "id": "Kabel Saluran Telepon Dan Data." },
  { "en": "Apa Fungsi Roset Telepon?", "id": "Kotak Sambungan Kabel Telepon Dinding." },
  { "en": "Apa Fungsi Splitter ADSL?", "id": "Memisahkan Suara Telepon, Dan Internet." },
  { "en": "Apa Fungsi Filter ADSL?", "id": "Menghilangkan Noise Internet, Pada Telepon." },
  { "en": "Apa Fungsi Modem ADSL?", "id": "Menghubungkan Internet Lewat Kabel Telepon." },
  { "en": "Apa Itu Resistor 0.22 Ohm?", "id": "Hambatan Nol Koma Dua Dua." },
  { "en": "Apa Itu Resistor 0.47 Ohm?", "id": "Hambatan Nol Koma Empat Tujuh." },
  { "en": "Apa Itu Resistor Kapur 5W?", "id": "Resistor Semen Daya Lima Watt." },
  { "en": "Apa Itu Resistor Kapur 20W?", "id": "Resistor Semen Daya Dua Puluh." },
  { "en": "Apa Itu Kapasitor 10000uF?", "id": "Kapasitor Sepuluh Ribu Mikro Farad." },
  { "en": "Apa Itu Kapasitor 4700uF 50V?", "id": "Kapasitor Besar Tegangan Lima Puluh." },
  { "en": "Apa Itu Variable Capacitor (Varco)?", "id": "Kapasitor Putar Untuk Radio Tuner." },
  { "en": "Apa Itu Trimmer Capacitor?", "id": "Kapasitor Variabel Setelan Obeng Kecil." },
  { "en": "Apa Itu Dioda Bridge 35A?", "id": "Penyearah Jembatan Tiga Puluh Lima." },
  { "en": "Apa Itu Dioda Bridge 50A?", "id": "Penyearah Jembatan Lima Puluh Ampere." },
  { "en": "Apa Itu Transistor 2N3055?", "id": "Transistor Power NPN Logam Jengkol." },
  { "en": "Apa Itu Transistor MJ2955?", "id": "Transistor Power PNP Logam Jengkol." },
  { "en": "Apa Itu IC Audio TDA2030?", "id": "Penguat Suara Daya Menengah Mono." },
  { "en": "Apa Itu IC Audio TDA7294?", "id": "Penguat Suara Daya Besar DMOS." },
  { "en": "Apa Itu Soket IC 8 Pin?", "id": "Dudukan IC Kaki Delapan Standar." },
  { "en": "Apa Itu Soket IC 14 Pin?", "id": "Dudukan IC Kaki Empat Belas." },
  { "en": "Apa Itu Kabel Shielded Stereo?", "id": "Kabel Audio Isi Tiga Serabut." },
  { "en": "Apa Itu Kabel Shielded Mono?", "id": "Kabel Audio Isi Dua Serabut." },
  { "en": "Apa Itu Jack Akai Mono?", "id": "Konektor Audio Besar Satu Garis." },
  { "en": "Apa Itu Jack Akai Stereo?", "id": "Konektor Audio Besar Dua Garis." },
  { "en": "Apa Itu Jack Canon Male?", "id": "Konektor XLR Jantan Tiga Pin." },
  { "en": "Apa Itu Jack Canon Female?", "id": "Konektor XLR Betina Tiga Lubang." },
  { "en": "Apa Itu Soket Speakon?", "id": "Konektor Speaker Profesional Sistem Putar." },
  { "en": "Apa Itu Kabel Listrik 2x0.75?", "id": "Kabel Serabut Isi Dua Kecil." },
  { "en": "Apa Itu Kabel Listrik 2x1.5?", "id": "Kabel Serabut Isi Dua Sedang." },
  { "en": "Apa Itu Kabel Listrik 2x2.5?", "id": "Kabel Serabut Isi Dua Besar." },
  { "en": "Apa Fungsi Tang Kombinasi?", "id": "Menjepit, Memutar, Dan Memotong Kawat." },
  { "en": "Apa Fungsi Tang Lancip Bengkok?", "id": "Menjepit Komponen Di Sudut Sulit." },
  { "en": "Apa Fungsi Obeng Ketok?", "id": "Membuka Baut Keras Dengan Pukulan." },
  { "en": "Apa Fungsi Kunci Inggris?", "id": "Membuka Baut Ukuran Bisa Diubah." },
  { "en": "Apa Fungsi Kunci L?", "id": "Membuka Baut Kepala Segi Enam." },
  { "en": "Apa Itu Mata Bor Besi?", "id": "Ujung Bor Tajam Untuk Logam." },
  { "en": "Apa Itu Mata Bor Beton?", "id": "Ujung Bor Tumpul Untuk Tembok." },
  { "en": "Apa Itu Fisher S6?", "id": "Paku Plastik Tembok Ukuran Enam." },
  { "en": "Apa Itu Fisher S8?", "id": "Paku Plastik Tembok Ukuran Delapan." },
  { "en": "Apa Itu Sekrup Gypsum?", "id": "Baut Hitam Runcing Sangat Tajam." },
  { "en": "Apa Itu Kabel Ties 15cm?", "id": "Pengikat Kabel Ukuran Tanggung." },
  { "en": "Apa Itu Kabel Ties 30cm?", "id": "Pengikat Kabel Ukuran Panjang Besar." },
  { "en": "Apa Itu Isolasi Kertas?", "id": "Selotip Masking Tape Warna Krem." },
  { "en": "Apa Itu Isolasi Kain?", "id": "Isolasi Tahan Panas Gulungan Trafo." },
  { "en": "Apa Fungsi Contact Cleaner?", "id": "Membersihkan Karat Pada Sakelar Potensio." },
  { "en": "Apa Fungsi Cairan WD-40?", "id": "Pelumas Anti Karat Serbaguna." },
  { "en": "Apa Itu Lem Silicon?", "id": "Perekat Karet Tahan Air Fleksibel." },
  { "en": "Apa Itu Lem Epoxy?", "id": "Lem Besi Dua Komponen Campur." },
  { "en": "Apa Itu Lem Korea?", "id": "Lem Cair Bening Cepat Kering." },
  { "en": "Apa Itu Box Panel 20x30?", "id": "Kotak Listrik Besi Ukuran Kecil." },
  { "en": "Apa Itu Box Panel 40x60?", "id": "Kotak Listrik Besi Ukuran Besar." },
  { "en": "Apa Fungsi Kunci Panel?", "id": "Membuka Pintu Box Panel Listrik." },
  { "en": "Apa Fungsi Engsel Las?", "id": "Poros Pintu Box Panel Besi." },
  { "en": "Apa Fungsi Karet Gasket?", "id": "Pelindung Pintu Panel Dari Air." },
  { "en": "Apa Itu MCB 2 Ampere?", "id": "Pengaman Daya 450 Volt Ampere." },
  { "en": "Apa Itu MCB 4 Ampere?", "id": "Pengaman Daya 900 Volt Ampere." },
  { "en": "Apa Itu MCB 6 Ampere?", "id": "Pengaman Daya 1300 Volt Ampere." },
  { "en": "Apa Itu MCB 10 Ampere?", "id": "Pengaman Daya 2200 Volt Ampere." },
  { "en": "Apa Itu MCB 16 Ampere?", "id": "Pengaman Daya 3500 Volt Ampere." },
  { "en": "Apa Itu MCB 20 Ampere?", "id": "Pengaman Daya 4400 Volt Ampere." },
  { "en": "Apa Itu MCB 25 Ampere?", "id": "Pengaman Daya 5500 Volt Ampere." },
  { "en": "Apa Itu MCB 32 Ampere?", "id": "Pengaman Daya 7000 Volt Ampere." },
  { "en": "Apa Itu MCB 40 Ampere?", "id": "Pengaman Daya 8800 Volt Ampere." },
  { "en": "Apa Itu MCB 50 Ampere?", "id": "Pengaman Daya 11000 Volt Ampere." },
  { "en": "Apa Itu MCB 63 Ampere?", "id": "Pengaman Daya 13900 Volt Ampere." },
  { "en": "Apa Itu Pilot Lamp Digital?", "id": "Lampu Indikator Dengan Layar Voltase." },
  { "en": "Apa Itu Trafo Arus (CT)?", "id": "Sensor Penurun Arus Untuk Metering." },
  { "en": "Apa Itu Terminal Nol?", "id": "Busbar Kuningan Untuk Kabel Netral." },
  { "en": "Apa Itu Terminal Ground?", "id": "Busbar Kuningan Untuk Kabel Arde." },
  { "en": "Apa Itu Skun Garpu (Y)?", "id": "Sepatu Kabel Bentuk Huruf U." },
  { "en": "Apa Itu Skun Ring (O)?", "id": "Sepatu Kabel Bentuk Cincin Bulat." },
  { "en": "Apa Itu Skun Jarum (I)?", "id": "Sepatu Kabel Bentuk Batang Lurus." },
  { "en": "Apa Fungsi Tang Hidrolik?", "id": "Menjepit Skun Kabel Ukuran Besar." },
  { "en": "Apa Fungsi Heat Gun?", "id": "Pemanas Udara Untuk Isolasi Bakar." },
  { "en": "Apa Itu Modul Relay 1CH?", "id": "Papan Relay Satu Saluran Arduino." },
  { "en": "Apa Itu Modul Relay 2CH?", "id": "Papan Relay Dua Saluran Arduino." },
  { "en": "Apa Itu Modul Relay 4CH?", "id": "Papan Relay Empat Saluran Arduino." },
  { "en": "Apa Itu Modul Relay 8CH?", "id": "Papan Relay Delapan Saluran Arduino." },
  { "en": "Apa Itu Modul RTC DS3231?", "id": "Modul Jam Digital Presisi Tinggi." },
  { "en": "Apa Itu Modul LCD I2C?", "id": "Layar Karakter Hemat Kabel Data." },
  { "en": "Apa Itu Modul Bluetooth HC-05?", "id": "Komunikasi Nirkabel Serial Master Slave." },
  { "en": "Apa Itu Modul WiFi ESP8266?", "id": "Mikrokontroler Dengan Fitur Internet." },
  { "en": "Apa Itu Modul WiFi ESP32?", "id": "Mikrokontroler Dual Core Bluetooth WiFi." },
  { "en": "Apa Itu Power Modul Breadboard?", "id": "Adaptor Daya Tancap Papan Proyek." },
  { "en": "Apa Itu Kabel Jumper 10cm?", "id": "Kabel Penghubung Pendek Papan Roti." },
  { "en": "Apa Itu Kabel Jumper 20cm?", "id": "Kabel Penghubung Sedang Papan Roti." },
  { "en": "Apa Itu Kabel Jumper 30cm?", "id": "Kabel Penghubung Panjang Papan Roti." },
  { "en": "Apa Itu Resistor 0 Ohm?", "id": "Jumper Kawat Bentuk Komponen Resistor." },
  { "en": "Apa Itu Resistor Network?", "id": "Barisan Resistor Dalam Satu Paket." },
  { "en": "Apa Itu Dip Switch 4?", "id": "Sakelar Geser Empat Jalur PCB." },
  { "en": "Apa Itu Dip Switch 8?", "id": "Sakelar Geser Delapan Jalur PCB." },
  { "en": "Apa Itu Fuse 10A 250V?", "id": "Sekering Kaca Tegangan Tinggi Standar." },
  { "en": "Apa Itu Fuse Holder PCB?", "id": "Dudukan Sekering Tancap Papan Rangkaian." },
  { "en": "Apa Itu Relay 12V 30A?", "id": "Relay Daya Besar Kaki Lima." },
  { "en": "Apa Itu Resistor 1 Ohm?", "id": "Hambatan Satu Ohm." },
  { "en": "Apa Itu Resistor 2.2 Ohm?", "id": "Hambatan Dua Koma Dua Ohm." },
  { "en": "Apa Itu Resistor 4.7 Ohm?", "id": "Hambatan Empat Koma Tujuh Ohm." },
  { "en": "Apa Itu Resistor 8.2 Ohm?", "id": "Hambatan Delapan Koma Dua Ohm." },
  { "en": "Apa Itu Resistor 100 Ohm 5 Watt?", "id": "Resistor Kapur Seratus Ohm." },
  { "en": "Apa Itu Kapasitor 1000uF 16V?", "id": "Elco Seribu Mikro Enam Belas." },
  { "en": "Apa Itu Kapasitor 1000uF 25V?", "id": "Elco Seribu Mikro Dua Puluh Lima." },
  { "en": "Apa Itu Kapasitor 1000uF 35V?", "id": "Elco Seribu Mikro Tiga Puluh Lima." },
  { "en": "Apa Itu Kapasitor 1000uF 50V?", "id": "Elco Seribu Mikro Lima Puluh." },
  { "en": "Apa Itu Kapasitor 4.7uF 50V?", "id": "Elco Kecil Empat Koma Tujuh." },
  { "en": "Apa Itu Trafo 350mA?", "id": "Trafo Kecil Tiga Ratus Lima Puluh." },
  { "en": "Apa Itu Trafo 500mA?", "id": "Trafo Kecil Setengah Ampere." },
  { "en": "Apa Itu Trafo 1A CT?", "id": "Trafo Satu Ampere Center Tap." },
  { "en": "Apa Itu Trafo 2A CT?", "id": "Trafo Dua Ampere Center Tap." },
  { "en": "Apa Itu Trafo 3A CT?", "id": "Trafo Tiga Ampere Center Tap." },
  { "en": "Apa Itu Trafo 5A Murni?", "id": "Trafo Lima Ampere Kawat Besar." },
  { "en": "Apa Itu Trafo 5A Kecil?", "id": "Trafo Lima Ampere Kawat Kecil." },
  { "en": "Apa Itu Trafo 10A Murni?", "id": "Trafo Sepuluh Ampere Besar." },
  { "en": "Apa Itu Soket RCA 4 Pin?", "id": "Terminal Audio Video Stereo." },
  { "en": "Apa Itu Soket RCA 6 Pin?", "id": "Terminal Audio Video Surround." },
  { "en": "Apa Itu Kabel Head?", "id": "Kabel Audio Tape Mobil Shielded." },
  { "en": "Apa Itu Kabel Audio Transparan?", "id": "Kabel Speaker Serabut Warna Bening." },
  { "en": "Apa Itu Kabel Merah Hitam?", "id": "Kabel Power DC Serabut Kembar." },
  { "en": "Apa Itu Switch On-Off Kecil?", "id": "Sakelar Geser Hitam Mini." },
  { "en": "Apa Itu Switch On-Off Besar?", "id": "Sakelar Rocker Lampu Merah." },
  { "en": "Apa Itu Switch Push Lock?", "id": "Tombol Tekan Pengunci Saluran." },
  { "en": "Apa Itu Switch Push On?", "id": "Tombol Tekan Bel Rumah." },
  { "en": "Apa Itu Lampu Cabe?", "id": "Lampu Pijar Kecil Drat E12." },
  { "en": "Apa Itu Lampu Kulkas?", "id": "Lampu Pijar Kecil Drat E14." },
  { "en": "Apa Itu Lampu Oven?", "id": "Lampu Pijar Tahan Panas Tinggi." },
  { "en": "Apa Itu Lampu Disco?", "id": "Lampu Warna Warni Berputar." },
  { "en": "Apa Itu Lampu UV?", "id": "Lampu Ultraviolet Deteksi Uang." },
  { "en": "Apa Itu Lampu Infrared?", "id": "Lampu Pemanas Terapi Kesehatan." },
  { "en": "Apa Itu Baterai 1.2V?", "id": "Tegangan Baterai Isi Ulang NiMH." },
  { "en": "Apa Itu Baterai 1.5V?", "id": "Tegangan Baterai Biasa Sekali Pakai." },
  { "en": "Apa Itu Baterai 3V?", "id": "Tegangan Baterai Kancing Lithium." },
  { "en": "Apa Itu Baterai 3.7V?", "id": "Tegangan Baterai Lithium Ion." },
  { "en": "Apa Itu Baterai 6V?", "id": "Baterai Kotak Besar Lampu Darurat." },
  { "en": "Apa Itu Baterai 12V?", "id": "Baterai Remote Mobil Kecil." },
  { "en": "Apa Itu Aki 6 Volt?", "id": "Aki Mainan Mobil-Mobilan Anak." },
  { "en": "Apa Itu Aki 12 Volt?", "id": "Aki Motor Dan Mobil Standar." },
  { "en": "Apa Itu Aki 24 Volt?", "id": "Dua Aki 12 Volt Seri." },
  { "en": "Apa Itu Terminal Aki?", "id": "Kepala Timbal Kutub Aki." },
  { "en": "Apa Itu Air Aki Merah?", "id": "Air Zuur Untuk Isi Awal." },
  { "en": "Apa Itu Air Aki Biru?", "id": "Air Murni Untuk Menambah Cairan." },
  { "en": "Apa Itu Hydrometer Aki?", "id": "Alat Ukur Berat Jenis Air Aki." },
  { "en": "Apa Itu Multimeter Avometer?", "id": "Ampere Volt Ohm Meter." },
  { "en": "Apa Itu Kabel Probe Jarum?", "id": "Ujung Kabel Multimeter Runcing." },
  { "en": "Apa Itu Kabel Probe Buaya?", "id": "Ujung Kabel Multimeter Penjepit." },
  { "en": "Apa Itu Solder 30 Watt?", "id": "Pemanas Timah Daya Kecil." },
  { "en": "Apa Itu Solder 40 Watt?", "id": "Pemanas Timah Daya Standar." },
  { "en": "Apa Itu Solder 60 Watt?", "id": "Pemanas Timah Daya Menengah." },
  { "en": "Apa Itu Solder 100 Watt?", "id": "Pemanas Timah Daya Besar." },
  { "en": "Apa Itu Mata Solder Tumpul?", "id": "Ujung Solder Panas Merata." },
  { "en": "Apa Itu Mata Solder Lancip?", "id": "Ujung Solder Komponen Kecil." },
  { "en": "Apa Itu Mata Solder Bengkok?", "id": "Ujung Solder Sudut Sempit." },
  { "en": "Apa Itu Timah 60/40?", "id": "Campuran Timah Dan Timbal Standar." },
  { "en": "Apa Itu Timah 63/37?", "id": "Campuran Timah Eutectic Terbaik." },
  { "en": "Apa Itu Timah Lead Free?", "id": "Timah Tanpa Timbal Ramah Lingkungan." },
  { "en": "Apa Itu Pasta Solder?", "id": "Flux Padat Dalam Wadah." },
  { "en": "Apa Itu Arpus (Gondorukem)?", "id": "Getah Pinus Untuk Flux Alami." },
  { "en": "Apa Itu Tang Potong Plato?", "id": "Tang Potong Biru Sangat Tajam." },
  { "en": "Apa Itu Pinset Vetus?", "id": "Pinset Stainless Steel Anti Magnetik." },
  { "en": "Apa Itu Obeng Set HP?", "id": "Kumpulan Obeng Kecil Presisi." },
  { "en": "Apa Itu Obeng Bintang?", "id": "Obeng Kepala Segi Enam." },
  { "en": "Apa Itu Obeng Y?", "id": "Obeng Kepala Cabang Tiga." },
  { "en": "Apa Itu Pembuka LCD?", "id": "Kop Karet Penarik Layar." },
  { "en": "Apa Itu Spatula Besi?", "id": "Alat Cungkil Casing Elektronik." },
  { "en": "Apa Itu Lem LCD?", "id": "Perekat Layar HP Warna Hitam." },
  { "en": "Apa Itu Isolasi Kapton?", "id": "Selotip Tahan Panas Warna Kuning." },
  { "en": "Apa Itu Isolasi Aluminium?", "id": "Selotip Logam Penahan Panas." },
  { "en": "Apa Itu Box X1?", "id": "Kotak Plastik Hitam Kecil." },
  { "en": "Apa Itu Box X2?", "id": "Kotak Plastik Hitam Sedang." },
  { "en": "Apa Itu Box X3?", "id": "Kotak Plastik Hitam Tanggung." },
  { "en": "Apa Itu Box X4?", "id": "Kotak Plastik Hitam Besar." },
  { "en": "Apa Itu Box Adaptor?", "id": "Kotak Plastik Khusus Trafo." },
  { "en": "Apa Itu Box Bell?", "id": "Kotak Plastik Putih Sakelar." },
  { "en": "Apa Itu Box Panel Besi?", "id": "Kotak Panel Listrik Dinding." },
  { "en": "Apa Itu Kunci Panel?", "id": "Kunci Pintu Box Listrik." },
  { "en": "Apa Itu Engsel Panel?", "id": "Engsel Pintu Box Listrik." },
  { "en": "Apa Itu Plat Mounting?", "id": "Papan Dasar Dalam Box Panel." },
  { "en": "Apa Itu Dakting Kabel?", "id": "Saluran Kabel Berlubang Abu-Abu." },
  { "en": "Apa Itu Kabel Ties 10cm?", "id": "Pengikat Kabel Pendek Putih." },
  { "en": "Apa Itu Kabel Ties 15cm?", "id": "Pengikat Kabel Sedang Putih." },
  { "en": "Apa Itu Kabel Ties 20cm?", "id": "Pengikat Kabel Panjang Putih." },
  { "en": "Apa Itu Kabel Ties Hitam?", "id": "Pengikat Kabel Tahan Cuaca." },
  { "en": "Apa Itu Spiral Kabel?", "id": "Pelindung Kabel Lilitan Plastik." },
  { "en": "Apa Itu Selongsong Kabel?", "id": "Pelindung Sambungan Kabel Bakar." },
  { "en": "Apa Itu Skun Y?", "id": "Sepatu Kabel Garpu." },
  { "en": "Apa Itu Skun O?", "id": "Sepatu Kabel Cincin." },
  { "en": "Apa Itu Skun Pin?", "id": "Sepatu Kabel Jarum." },
  { "en": "Apa Itu Ferrules?", "id": "Sepatu Kabel Ujung Serabut." },
  { "en": "Apa Itu Terminal Blok 12P?", "id": "Terminal Sambung Dua Belas Lubang." },
  { "en": "Apa Itu Terminal Keramik?", "id": "Terminal Sambung Tahan Panas." },
  { "en": "Apa Itu Stop Kontak 1 Lubang?", "id": "Terminal Listrik Satu Colokan." },
  { "en": "Apa Itu Stop Kontak 2 Lubang?", "id": "Terminal Listrik Dua Colokan." },
  { "en": "Apa Itu Stop Kontak 3 Lubang?", "id": "Terminal Listrik Tiga Colokan." },
  { "en": "Apa Itu Stop Kontak 4 Lubang?", "id": "Terminal Listrik Empat Colokan." },
  { "en": "Apa Itu Stop Kontak 5 Lubang?", "id": "Terminal Listrik Lima Colokan." },
  { "en": "Apa Itu Stop Kontak 6 Lubang?", "id": "Terminal Listrik Enam Colokan." },
  { "en": "Apa Itu Steker Arde L?", "id": "Colokan Listrik Bengkok." },
  { "en": "Apa Itu Steker Arde Lurus?", "id": "Colokan Listrik Standar." },
  { "en": "Apa Itu Steker Switch?", "id": "Colokan Listrik Dengan Sakelar." },
  { "en": "Apa Itu Steker Lampu?", "id": "Colokan Listrik Dengan Indikator." },
  { "en": "Apa Warna Kabel Grounding Standar?", "id": "Kuning Dengan Garis Hijau." },
  { "en": "Apa Warna Kabel Netral Standar?", "id": "Warna Biru." },
  { "en": "Apa Warna Kabel Fasa Standar?", "id": "Hitam, Cokelat, Atau Abu-Abu." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tunggal Isolasi Lapis Satu." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Putih Isolasi Lapis Dua." },
  { "en": "Apa Itu Kabel NYY?", "id": "Kabel Hitam Tanam Dalam Tanah." },
  { "en": "Apa Bahaya Sambungan Kabel Longgar?", "id": "Menimbulkan Panas Dan Percikan Api." },
  { "en": "Apa Fungsi T-Dus?", "id": "Kotak Percabangan Instalasi Kabel." },
  { "en": "Apa Fungsi Lasdop?", "id": "Penutup Sambungan Kabel Puntir." },
  { "en": "Apa Fungsi Isolasi Listrik?", "id": "Membungkus Bagian Kabel Terbuka." },
  { "en": "Apa Itu Tespen?", "id": "Alat Deteksi Tegangan Fasa." },
  { "en": "Apa Itu Multimeter?", "id": "Alat Ukur Listrik Serbaguna." },
  { "en": "Apa Fungsi Tang Kombinasi?", "id": "Menjepit Dan Memotong Kawat." },
  { "en": "Apa Fungsi Tang Kupas?", "id": "Mengupas Kulit Isolasi Kabel." },
  { "en": "Apa Fungsi Tang Potong?", "id": "Memotong Kaki Komponen Elektronika." },
  { "en": "Apa Fungsi Solder?", "id": "Melelehkan Timah Untuk Menyambung." },
  { "en": "Apa Fungsi Penyedot Timah?", "id": "Mengangkat Sisa Timah Cair." },
  { "en": "Apa Fungsi Flux Solder?", "id": "Membersihkan Oksidasi Saat Menyolder." },
  { "en": "Apa Fungsi Dudukan Solder?", "id": "Tempat Meletakkan Solder Panas." },
  { "en": "Apa Itu Timah Solder?", "id": "Logam Lunak Pengisi Sambungan." },
  { "en": "Apa Itu PCB?", "id": "Papan Tempat Merakit Komponen." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Rangkaian Tanpa Solder." },
  { "en": "Apa Fungsi Kabel Jumper?", "id": "Menghubungkan Titik Pada Breadboard." },
  { "en": "Apa Itu Resistor Tetap?", "id": "Resistor Dengan Nilai Tidak Berubah." },
  { "en": "Apa Itu Potensiometer?", "id": "Resistor Putar Nilai Variabel." },
  { "en": "Apa Itu Trimpot?", "id": "Resistor Variabel Setelan Obeng." },
  { "en": "Apa Itu LDR?", "id": "Resistor Peka Terhadap Cahaya." },
  { "en": "Apa Itu NTC?", "id": "Resistor Peka Terhadap Suhu." },
  { "en": "Apa Fungsi Elco?", "id": "Menyimpan Muatan Listrik Sementara." },
  { "en": "Apa Tanda Kaki Negatif Elco?", "id": "Garis Putih Pada Body Samping." },
  { "en": "Apa Itu Kapasitor Keramik?", "id": "Kapasitor Non-Polar Pipih Kecil." },
  { "en": "Apa Itu Dioda Penyearah?", "id": "Komponen Pengubah AC Jadi DC." },
  { "en": "Apa Tanda Katoda Dioda?", "id": "Gelang Putih Pada Body Hitam." },
  { "en": "Apa Itu LED?", "id": "Dioda Pemancar Cahaya." },
  { "en": "Apa Kaki Panjang LED?", "id": "Anoda Atau Kutub Positif." },
  { "en": "Apa Kaki Pendek LED?", "id": "Katoda Atau Kutub Negatif." },
  { "en": "Apa Itu Transistor NPN?", "id": "Transistor Aktif Dengan Arus Positif." },
  { "en": "Apa Itu Transistor PNP?", "id": "Transistor Aktif Dengan Arus Negatif." },
  { "en": "Apa Fungsi Heatsink?", "id": "Pendingin Komponen Aluminium Sirip." },
  { "en": "Apa Fungsi Thermal Paste?", "id": "Penghantar Panas Ke Heatsink." },
  { "en": "Apa Itu IC Regulator?", "id": "Chip Penstabil Tegangan DC." },
  { "en": "Apa Itu IC Timer 555?", "id": "Chip Pewaktu Serbaguna." },
  { "en": "Apa Itu Relay?", "id": "Sakelar Kendali Elektromagnetik." },
  { "en": "Apa Bunyi Klik Relay?", "id": "Suara Kontak Logam Berpindah." },
  { "en": "Apa Itu Trafo Step Down?", "id": "Penurun Tegangan Listrik AC." },
  { "en": "Apa Itu Trafo Step Up?", "id": "Penaik Tegangan Listrik AC." },
  { "en": "Apa Itu Trafo CT?", "id": "Trafo Dengan Titik Tengah." },
  { "en": "Apa Itu Lilitan Primer?", "id": "Gulungan Input Tegangan Trafo." },
  { "en": "Apa Itu Lilitan Sekunder?", "id": "Gulungan Output Tegangan Trafo." },
  { "en": "Apa Itu Sekering?", "id": "Pengaman Lebur Arus Lebih." },
  { "en": "Apa Itu MCB?", "id": "Pemutus Sirkuit Beban Lebih." },
  { "en": "Apa Itu ELCB?", "id": "Pengaman Anti Kontak Body." },
  { "en": "Apa Itu Stop Kontak?", "id": "Terminal Sumber Listrik Dinding." },
  { "en": "Apa Itu Steker?", "id": "Colokan Penghubung Ke Listrik." },
  { "en": "Apa Itu Sakelar Tunggal?", "id": "Pemutus Satu Lampu Sederhana." },
  { "en": "Apa Itu Sakelar Ganda?", "id": "Pemutus Dua Lampu Terpisah." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Dudukan Pemasangan Bola Lampu." },
  { "en": "Apa Itu Lampu Pijar?", "id": "Lampu Bohlam Kawat Filamen." },
  { "en": "Apa Itu Lampu TL?", "id": "Lampu Tabung Gas Neon." },
  { "en": "Apa Itu Lampu LED Bulb?", "id": "Lampu Hemat Energi Modern." },
  { "en": "Apa Itu Ballast?", "id": "Komponen Pembatas Arus Lampu." },
  { "en": "Apa Itu Starter Lampu?", "id": "Pemicu Nyala Awal Neon." },
  { "en": "Apa Itu Baterai AA?", "id": "Baterai Ukuran Jam Dinding." },
  { "en": "Apa Itu Baterai AAA?", "id": "Baterai Ukuran Remote Kecil." },
  { "en": "Apa Itu Baterai 9V?", "id": "Baterai Kotak Untuk Multimeter." },
  { "en": "Apa Itu Baterai 18650?", "id": "Baterai Lithium Isi Ulang." },
  { "en": "Apa Itu Aki Basah?", "id": "Aki Isi Cairan Zuur." },
  { "en": "Apa Itu Aki Kering?", "id": "Aki Gel Bebas Perawatan." },
  { "en": "Apa Itu Charger?", "id": "Alat Pengisi Daya Baterai." },
  { "en": "Apa Itu Adaptor?", "id": "Pengubah AC Menjadi DC." },
  { "en": "Apa Itu Inverter?", "id": "Pengubah DC Menjadi AC." },
  { "en": "Apa Itu Stabilizer?", "id": "Penstabil Tegangan Jala-Jala." },
  { "en": "Apa Itu UPS?", "id": "Cadangan Listrik Komputer." },
  { "en": "Apa Itu Genset?", "id": "Mesin Pembangkit Listrik BBM." },
  { "en": "Apa Itu Panel Surya?", "id": "Pembangkit Listrik Cahaya Matahari." },
  { "en": "Apa Itu Dinamo DC?", "id": "Motor Listrik Arus Searah." },
  { "en": "Apa Itu Kipas DC?", "id": "Pendingin Peralatan Elektronik." },
  { "en": "Apa Itu Speaker?", "id": "Pengubah Listrik Jadi Suara." },
  { "en": "Apa Itu Mikrofon?", "id": "Pengubah Suara Jadi Listrik." },
  { "en": "Apa Itu Antena?", "id": "Penangkap Gelombang Radio." },
  { "en": "Apa Itu Arus AC?", "id": "Arus Listrik Bolak-Balik." },
  { "en": "Apa Itu Arus DC?", "id": "Arus Listrik Satu Arah." },
  { "en": "Apa Itu Frekuensi 50Hz?", "id": "Gelombang Listrik 50 Kali Detik." },
  { "en": "Apa Itu Tegangan 220V?", "id": "Standar Tegangan Listrik Rumah." },
  { "en": "Apa Itu Short Circuit?", "id": "Hubungan Pendek Arus Listrik." },
  { "en": "Apa Itu Open Circuit?", "id": "Rangkaian Terputus Tidak Mengalir." },
  { "en": "Apa Itu Rangkaian Seri?", "id": "Komponen Disusun Berurutan." },
  { "en": "Apa Itu Rangkaian Paralel?", "id": "Komponen Disusun Berjajar." },
  { "en": "Apa Sifat Rangkaian Seri?", "id": "Arus Sama, Tegangan Terbagi." },
  { "en": "Apa Sifat Rangkaian Paralel?", "id": "Tegangan Sama, Arus Terbagi." },
  { "en": "Apa Itu Hukum Ohm?", "id": "V Sama Dengan I Kali R." },
  { "en": "Apa Itu Daya Listrik?", "id": "Energi Per Satuan Waktu." },
  { "en": "Apa Rumus Daya DC?", "id": "P Sama Dengan V Kali I." },
  { "en": "Apa Itu Kwh Meter?", "id": "Alat Hitung Tagihan Listrik." },
  { "en": "Apa Itu Listrik Token?", "id": "Sistem Pembayaran Listrik Prabayar." },
  { "en": "Apa Fungsi Tang Lancip?", "id": "Menjepit Benda Kecil Di Ruang Sempit." },
  { "en": "Apa Fungsi Tang Kombinasi?", "id": "Memotong, Menjepit, Dan Memutar Kawat." },
  { "en": "Apa Fungsi Tang Potong?", "id": "Memotong Kaki Komponen Dan Kabel." },
  { "en": "Apa Fungsi Tang Kupas?", "id": "Mengupas Kulit Kabel Tanpa Merusak Inti." },
  { "en": "Apa Fungsi Tang Crimping?", "id": "Menjepit Konektor Pada Ujung Kabel." },
  { "en": "Apa Fungsi Obeng Plus?", "id": "Membuka Baut Kepala Kembang." },
  { "en": "Apa Fungsi Obeng Minus?", "id": "Membuka Baut Kepala Pipih." },
  { "en": "Apa Fungsi Obeng Tespen?", "id": "Mendeteksi Adanya Tegangan Listrik Fasa." },
  { "en": "Apa Fungsi Solder Listrik?", "id": "Melelehkan Timah Untuk Menyambung Komponen." },
  { "en": "Apa Fungsi Penyedot Timah?", "id": "Membersihkan Sisa Timah Saat Perbaikan." },
  { "en": "Apa Fungsi Multimeter Analog?", "id": "Mengukur Besaran Listrik Dengan Jarum." },
  { "en": "Apa Fungsi Multimeter Digital?", "id": "Mengukur Besaran Listrik Dengan Angka." },
  { "en": "Apa Fungsi Pinset Lurus?", "id": "Memegang Komponen Kecil Saat Menyolder." },
  { "en": "Apa Fungsi Gelang Antistatis?", "id": "Mencegah Kerusakan Komponen Akibat Listrik Statis." },
  { "en": "Apa Fungsi Kaca Pembesar?", "id": "Melihat Jalur PCB Yang Kecil." },
  { "en": "Apa Fungsi Bor PCB?", "id": "Membuat Lubang Kaki Komponen Di Papan." },
  { "en": "Apa Fungsi Cutter Kabel?", "id": "Mengupas Kulit Kabel Ukuran Besar." },
  { "en": "Apa Fungsi Gergaji Besi?", "id": "Memotong Papan PCB Atau Box Panel." },
  { "en": "Apa Fungsi Kikir Logam?", "id": "Menghaluskan Sisi Potongan Yang Tajam." },
  { "en": "Apa Fungsi Lem Tembak?", "id": "Merekatkan Komponen Atau Kabel Ke Box." },
  { "en": "Apa Itu Kabel Jumper?", "id": "Kabel Penghubung Sementara Pada Rangkaian." },
  { "en": "Apa Itu Kabel Coaxial?", "id": "Kabel Antena TV Dengan Pelindung Ground." },
  { "en": "Apa Itu Kabel UTP?", "id": "Kabel Jaringan Komputer Berpilin." },
  { "en": "Apa Itu Kabel Serabut?", "id": "Kabel Listrik Yang Lentur Dan Fleksibel." },
  { "en": "Apa Itu Kabel Tunggal?", "id": "Kabel Listrik Kaku Inti Satu." },
  { "en": "Apa Itu Kabel Audio?", "id": "Kabel Penyalur Sinyal Suara." },
  { "en": "Apa Itu Kabel Listrik NYA?", "id": "Kabel Tunggal Isolasi Lapis Satu." },
  { "en": "Apa Itu Kabel Listrik NYM?", "id": "Kabel Putih Isi Beberapa Inti." },
  { "en": "Apa Itu Kabel Listrik NYY?", "id": "Kabel Hitam Kuat Tanam Tanah." },
  { "en": "Apa Fungsi Isolasi Bakar?", "id": "Pelindung Sambungan Kabel Yang Rapi." },
  { "en": "Apa Fungsi Kabel Ties?", "id": "Mengikat Kabel Agar Tidak Berantakan." },
  { "en": "Apa Fungsi Klem Kabel?", "id": "Memaku Kabel Ke Dinding Tembok." },
  { "en": "Apa Fungsi Pipa Conduit?", "id": "Saluran Pelindung Kabel Instalasi." },
  { "en": "Apa Fungsi T-Dus?", "id": "Kotak Percabangan Kabel Instalasi." },
  { "en": "Apa Fungsi Stop Kontak?", "id": "Terminal Sumber Listrik Dinding." },
  { "en": "Apa Fungsi Steker Listrik?", "id": "Colokan Penghubung Alat Ke Listrik." },
  { "en": "Apa Fungsi Sakelar Tunggal?", "id": "Memutus Satu Jalur Lampu." },
  { "en": "Apa Fungsi Sakelar Ganda?", "id": "Memutus Dua Jalur Lampu Terpisah." },
  { "en": "Apa Fungsi Fitting Lampu?", "id": "Dudukan Untuk Memasang Bohlam." },
  { "en": "Apa Fungsi MCB Rumah?", "id": "Pembatas Daya Dan Pengaman Korsleting." },
  { "en": "Apa Fungsi ELCB Rumah?", "id": "Pengaman Anti Kontak Body Manusia." },
  { "en": "Apa Fungsi Kwh Meter?", "id": "Mencatat Jumlah Pemakaian Energi Listrik." },
  { "en": "Apa Fungsi Grounding Rod?", "id": "Membuang Arus Bocor Ke Tanah." },
  { "en": "Apa Fungsi Box Sekering?", "id": "Tempat Pengaman Instalasi Listrik Lama." },
  { "en": "Apa Fungsi Lampu Pijar?", "id": "Sumber Cahaya Dari Kawat Panas." },
  { "en": "Apa Fungsi Lampu LED?", "id": "Sumber Cahaya Hemat Energi." },
  { "en": "Apa Fungsi Lampu TL?", "id": "Sumber Cahaya Tabung Gas." },
  { "en": "Apa Fungsi Ballast TL?", "id": "Penstabil Arus Pada Lampu Neon." },
  { "en": "Apa Fungsi Starter TL?", "id": "Pemicu Nyala Awal Lampu Neon." },
  { "en": "Apa Fungsi Resistor Karbon?", "id": "Menghambat Arus Listrik Rangkaian." },
  { "en": "Apa Fungsi Resistor Kapur?", "id": "Menghambat Arus Daya Besar." },
  { "en": "Apa Fungsi Potensiometer?", "id": "Mengatur Nilai Hambatan Putar." },
  { "en": "Apa Fungsi Trimpot?", "id": "Mengatur Hambatan Dengan Obeng." },
  { "en": "Apa Fungsi LDR?", "id": "Sensor Cahaya Otomatis." },
  { "en": "Apa Fungsi Thermistor?", "id": "Sensor Suhu Elektronik." },
  { "en": "Apa Fungsi Kapasitor Elco?", "id": "Menyimpan Muatan Listrik Sementara." },
  { "en": "Apa Fungsi Kapasitor Keramik?", "id": "Menyaring Frekuensi Tinggi." },
  { "en": "Apa Fungsi Induktor?", "id": "Menyimpan Energi Medan Magnet." },
  { "en": "Apa Fungsi Trafo Step Down?", "id": "Menurunkan Tegangan Listrik AC." },
  { "en": "Apa Fungsi Dioda Penyearah?", "id": "Mengubah Arus AC Jadi DC." },
  { "en": "Apa Fungsi Dioda Zener?", "id": "Menstabilkan Tegangan Output." },
  { "en": "Apa Fungsi LED Indikator?", "id": "Menandakan Status Alat Menyala." },
  { "en": "Apa Fungsi Transistor NPN?", "id": "Penguat Arus Atau Sakelar." },
  { "en": "Apa Fungsi Transistor PNP?", "id": "Penguat Arus Kutub Positif." },
  { "en": "Apa Fungsi IC Regulator?", "id": "Menjaga Tegangan Tetap Stabil." },
  { "en": "Apa Fungsi IC Timer?", "id": "Menghasilkan Denyut Waktu." },
  { "en": "Apa Fungsi Relay 12V?", "id": "Sakelar Magnetik Tegangan Rendah." },
  { "en": "Apa Fungsi Heatsink Aluminium?", "id": "Mendinginkan Komponen Yang Panas." },
  { "en": "Apa Fungsi Kipas DC?", "id": "Membuang Udara Panas Dari Box." },
  { "en": "Apa Fungsi Baterai 9V?", "id": "Sumber Daya Multimeter Digital." },
  { "en": "Apa Fungsi Baterai AA?", "id": "Sumber Daya Jam Dinding." },
  { "en": "Apa Fungsi Baterai AAA?", "id": "Sumber Daya Remote TV." },
  { "en": "Apa Fungsi Aki 12V?", "id": "Sumber Listrik Motor Dan Mobil." },
  { "en": "Apa Fungsi Charger HP?", "id": "Mengisi Baterai Ponsel." },
  { "en": "Apa Fungsi Power Bank?", "id": "Baterai Cadangan Portabel." },
  { "en": "Apa Fungsi Inverter?", "id": "Mengubah DC Menjadi AC." },
  { "en": "Apa Fungsi Stabilizer?", "id": "Menjaga Tegangan Listrik Stabil." },
  { "en": "Apa Fungsi UPS?", "id": "Cadangan Listrik Komputer." },
  { "en": "Apa Fungsi Speaker?", "id": "Mengubah Sinyal Listrik Jadi Suara." },
  { "en": "Apa Fungsi Mikrofon?", "id": "Mengubah Suara Jadi Sinyal Listrik." },
  { "en": "Apa Tanda Kabel Putus?", "id": "Alat Listrik Tidak Berfungsi." },
  { "en": "Apa Tanda Sekering Putus?", "id": "Kawat Dalam Kaca Terputus." },
  { "en": "Apa Tanda Elco Rusak?", "id": "Bagian Atas Menggelembung." },
  { "en": "Apa Tanda Resistor Terbakar?", "id": "Berwarna Hitam Dan Bau Gosong." },
  { "en": "Apa Tanda Trafo Rusak?", "id": "Panas Berlebih Dan Bau Angit." },
  { "en": "Apa Tanda Lampu Redup?", "id": "Tegangan Listrik Turun." },
  { "en": "Apa Penyebab MCB Trip?", "id": "Beban Listrik Terlalu Besar." },
  { "en": "Apa Penyebab Korsleting?", "id": "Kabel Fasa Dan Netral Bersentuhan." },
  { "en": "Apa Cara Cek Kabel Putus?", "id": "Gunakan Multimeter Mode Buzzer." },
  { "en": "Apa Cara Cek Tegangan Baterai?", "id": "Gunakan Multimeter Mode DCV." },
  { "en": "Apa Cara Cek Tegangan PLN?", "id": "Gunakan Multimeter Mode ACV." },
  { "en": "Apa Cara Menyambung Kabel?", "id": "Kupas, Plintir, Dan Isolasi." },
  { "en": "Apa Cara Memasang Stop Kontak?", "id": "Sambung Fasa, Netral, Dan Ground." },
  { "en": "Apa Cara Mengganti Lampu?", "id": "Matikan Sakelar, Putar Bohlam." },
  { "en": "Apa Cara Merawat Solder?", "id": "Bersihkan Ujung Setelah Dipakai." },
  { "en": "Apa Cara Menghemat Listrik?", "id": "Matikan Alat Jika Tidak Dipakai." },
  { "en": "Apa Cara Mencegah Korsleting?", "id": "Gunakan Kabel Standar SNI." },
  { "en": "Apa Cara Aman Kerja Listrik?", "id": "Gunakan Alas Kaki Karet." },
  { "en": "Apa Cara Membaca Gelang Resistor?", "id": "Lihat Tabel Kode Warna." },
  { "en": "Apa Kelebihan Resistor Metal Film?", "id": "Nilai Lebih Presisi, Dan Toleransi Kecil." },
  { "en": "Apa Kekurangan Resistor Karbon?", "id": "Nilai Kurang Presisi, Dan Berisik." },
  { "en": "Apa Fungsi Celah Udara Trafo?", "id": "Mencegah Inti Besi, Cepat Jenuh." },
  { "en": "Apa Tanda Dioda Rusak Short?", "id": "Jarum Bergerak Penuh, Dua Arah." },
  { "en": "Apa Tanda Dioda Rusak Putus?", "id": "Jarum Tidak Bergerak, Dua Arah." },
  { "en": "Apa Cara Cek Elco Rusak?", "id": "Gunakan ESR Meter, Atau Multimeter." },
  { "en": "Apa Tanda Elco Kering?", "id": "Nilai Kapasitas Turun, ESR Naik." },
  { "en": "Apa Tanda Transistor Short?", "id": "Semua Kaki Terhubung, Hambatan Nol." },
  { "en": "Apa Fungsi Pasta Solder?", "id": "Memudahkan Timah Menempel, Pada Logam." },
  { "en": "Apa Fungsi Spons Basah Solder?", "id": "Membersihkan Ujung Solder, Dari Kerak." },
  { "en": "Apa Itu Timah Solder 63/37?", "id": "Timah Kualitas Terbaik, Cepat Beku." },
  { "en": "Apa Itu Titik Leleh Timah?", "id": "Suhu Saat Timah, Menjadi Cair." },
  { "en": "Apa Bahaya Solder Terlalu Panas?", "id": "Jalur PCB Mengelupas, Komponen Rusak." },
  { "en": "Apa Itu Cold Solder Joint?", "id": "Sambungan Timah Retak, Tidak Matang." },
  { "en": "Apa Itu Multimeter Kalibrasi?", "id": "Mengatur Posisi Nol, Jarum Penunjuk." },
  { "en": "Apa Fungsi Skala ACV?", "id": "Mengukur Tegangan Listrik, Bolak-Balik." },
  { "en": "Apa Fungsi Skala DCV?", "id": "Mengukur Tegangan Listrik, Searah." },
  { "en": "Apa Fungsi Skala DCmA?", "id": "Mengukur Arus Listrik, Searah Kecil." },
  { "en": "Apa Fungsi Skala Ohm?", "id": "Mengukur Nilai Hambatan, Resistor." },
  { "en": "Apa Itu Paralaks Pada Meter?", "id": "Kesalahan Baca Jarum, Dari Samping." },
  { "en": "Apa Itu Cermin Pada Multimeter?", "id": "Membantu Membaca Jarum, Tegak Lurus." },
  { "en": "Apa Itu Kabel Coaxial RG58?", "id": "Kabel Radio Komunikasi, Impedansi 50 Ohm." },
  { "en": "Apa Itu Kabel Coaxial RG6?", "id": "Kabel Antena TV, Impedansi 75 Ohm." },
  { "en": "Apa Itu Kabel Serabut 2x0.75?", "id": "Kabel Listrik Kecil, Isi Dua." },
  { "en": "Apa Itu Kabel Telepon 2 Kawat?", "id": "Kabel Saluran Telepon, Rumah Standar." },
  { "en": "Apa Itu Kabel Speaker 16AWG?", "id": "Kabel Audio Ukuran, Sedang Standar." },
  { "en": "Apa Itu Sakelar Tarik?", "id": "Sakelar Lampu Gantung, Dengan Tali." },
  { "en": "Apa Itu Sakelar Dimmer?", "id": "Pengatur Terang Redup, Lampu Pijar." },
  { "en": "Apa Itu Fitting E27 Keramik?", "id": "Dudukan Lampu Tahan, Panas Tinggi." },
  { "en": "Apa Itu Fitting Colok Switch?", "id": "Fitting Lampu Langsung, Ada Sakelarnya." },
  { "en": "Apa Itu Steker Kaki 3?", "id": "Colokan Listrik Dengan, Pin Ground." },
  { "en": "Apa Itu Stop Kontak 3 Phase?", "id": "Terminal Listrik Industri, Empat Lubang." },
  { "en": "Apa Itu MCB 10kA?", "id": "MCB Tahan Arus, Hubung Singkat Besar." },
  { "en": "Apa Itu MCB 4.5kA?", "id": "MCB Standar Rumah, Kapasitas Sedang." },
  { "en": "Apa Itu Tespen Digital?", "id": "Tespen Dengan Layar, Angka Voltase." },
  { "en": "Apa Itu Tang Press Hidrolik?", "id": "Alat Jepit Skun, Kabel Besar." },
  { "en": "Apa Itu Obeng Ketok?", "id": "Obeng Pukul Untuk, Baut Macet." },
  { "en": "Apa Itu Kunci Pas Ring?", "id": "Kunci Buka Baut, Kepala Segienam." },
  { "en": "Apa Itu Kunci L?", "id": "Kunci Buka Baut, Kepala Hexagon Dalam." },
  { "en": "Apa Itu Bor Tangan Manual?", "id": "Alat Lubang PCB, Putar Tangan." },
  { "en": "Apa Itu Baterai Kancing AG13?", "id": "Baterai Kecil Untuk, Jam Tangan." },
  { "en": "Apa Itu Baterai Kotak 9V?", "id": "Baterai Untuk Multimeter, Dan Mainan." },
  { "en": "Apa Itu Aki Maintenance Free?", "id": "Aki Kering Tanpa, Perawatan Air." },
  { "en": "Apa Itu Aki Deep Cycle?", "id": "Aki Tahan Kosong, Untuk Solar Panel." },
  { "en": "Apa Itu Inverter Pure Sine Wave?", "id": "Inverter Gelombang Sinus, Murni Halus." },
  { "en": "Apa Itu Inverter Modified Sine Wave?", "id": "Inverter Gelombang Kotak, Kasar Murah." },
  { "en": "Apa Itu Lampu Halogen?", "id": "Lampu Pijar Terang, Dan Panas." },
  { "en": "Apa Itu Lampu Sorot LED?", "id": "Lampu Tembak Hemat, Energi Terang." },
  { "en": "Apa Itu Lampu Jalan PJU?", "id": "Penerangan Jalan Umum, Tahan Hujan." },
  { "en": "Apa Itu Sensor Photocell?", "id": "Sakelar Otomatis Lampu, Siang Malam." },
  { "en": "Apa Itu Sensor Gerak PIR?", "id": "Deteksi Gerakan Manusia, Infra Merah." },
  { "en": "Apa Itu Timer Theben?", "id": "Sakelar Waktu Mekanik, Model Putar." },
  { "en": "Apa Itu Kontaktor 3 Kutub?", "id": "Sakelar Magnetik Utama, Tiga Fasa." },
  { "en": "Apa Itu Thermal Overload?", "id": "Pengaman Motor Listrik, Beban Lebih." },
  { "en": "Apa Itu Push Button Start?", "id": "Tombol Hijau Untuk, Menyalakan Mesin." },
  { "en": "Apa Itu Push Button Stop?", "id": "Tombol Merah Untuk, Mematikan Mesin." },
  { "en": "Apa Itu Box Panel 20x30?", "id": "Kotak Listrik Besi, Ukuran Kecil." },
  { "en": "Apa Itu Rel Omega?", "id": "Dudukan Pemasangan MCB, Dalam Panel." },
  { "en": "Apa Itu Kabel Duct Berlubang?", "id": "Jalur Kabel Rapi, Dalam Panel." },
  { "en": "Apa Itu Spiral Wrapping?", "id": "Pelindung Kabel Fleksibel, Model Lilit." },
  { "en": "Apa Itu Skun Kabel Ring?", "id": "Sepatu Kabel Bulat, Baut O." },
  { "en": "Apa Itu Skun Kabel Garpu?", "id": "Sepatu Kabel Cabang, Baut U." },
  { "en": "Apa Itu Ferrules Kabel?", "id": "Sepatu Kabel Ujung, Kawat Serabut." },
  { "en": "Apa Itu Isolator Busbar?", "id": "Penyangga Batang Tembaga, Dalam Panel." },
  { "en": "Apa Itu Lampu Pilot Hijau?", "id": "Indikator Mesin Atau, Listrik Hidup." },
  { "en": "Apa Itu Lampu Pilot Merah?", "id": "Indikator Mesin Mati, Atau Bahaya." },
  { "en": "Apa Itu Emergency Stop?", "id": "Tombol Darurat Besar, Warna Merah." },
  { "en": "Apa Itu Kunci Panel?", "id": "Alat Buka Pintu, Box Listrik." },
  { "en": "Apa Itu Kipas Panel?", "id": "Pendingin Udara Dalam, Box Listrik." },
  { "en": "Apa Itu Filter Kipas?", "id": "Penyaring Debu Pada, Lubang Angin." },
  { "en": "Apa Itu Thermostat Panel?", "id": "Pengatur Suhu Kipas, Otomatis." },
  { "en": "Apa Itu Heater Panel?", "id": "Pemanas Anti Embun, Dalam Panel." },
  { "en": "Apa Itu Trafo Arus (CT)?", "id": "Sensor Arus Untuk, Ampere Meter." },
  { "en": "Apa Itu Ampere Meter Panel?", "id": "Alat Ukur Arus, Di Pintu Panel." },
  { "en": "Apa Itu Volt Meter Panel?", "id": "Alat Ukur Tegangan, Di Pintu Panel." },
  { "en": "Apa Itu Selector Switch Volt?", "id": "Sakelar Pemilih Fasa, Tegangan Ukur." },
  { "en": "Apa Itu Selector Switch Ampere?", "id": "Sakelar Pemilih Fasa, Arus Ukur." },
  { "en": "Apa Itu Terminal Blok 4 Pole?", "id": "Terminal Sambung Kabel, Empat Jalur." },
  { "en": "Apa Itu Kabel NYAF 0.75?", "id": "Kabel Serabut Kecil, Kontrol Panel." },
  { "en": "Apa Itu Kabel NYAF 1.5?", "id": "Kabel Serabut Sedang, Kontrol Panel." },
  { "en": "Apa Itu Kabel NYAF 2.5?", "id": "Kabel Serabut Besar, Power Panel." },
  { "en": "Apa Itu Marking Tube?", "id": "Selongsong Nomor Penanda, Ujung Kabel." },
  { "en": "Apa Itu Kabel Ties 10cm?", "id": "Pengikat Kabel Ukuran, Paling Pendek." },
  { "en": "Apa Itu Kabel Ties 20cm?", "id": "Pengikat Kabel Ukuran, Sedang." },
  { "en": "Apa Itu Kabel Ties 30cm?", "id": "Pengikat Kabel Ukuran, Panjang." },
  { "en": "Apa Itu Dudukan Kabel Ties?", "id": "Tempelan Plastik Untuk, Ikat Kabel." },
  { "en": "Apa Itu Gland Kabel PG9?", "id": "Pengunci Kabel Kecil, Masuk Box." },
  { "en": "Apa Itu Gland Kabel PG16?", "id": "Pengunci Kabel Sedang, Masuk Box." },
  { "en": "Apa Itu Karet Grommet?", "id": "Pelindung Kabel Pada, Lubang Plat." },
  { "en": "Apa Itu Baut M4?", "id": "Sekrup Ukuran Diameter, Empat Mili." },
  { "en": "Apa Itu Mur M4?", "id": "Pengunci Baut Ukuran, Empat Mili." },
  { "en": "Apa Itu Ring Plat?", "id": "Cincin Penguat Baut, Dan Mur." },
  { "en": "Apa Itu Ring Per?", "id": "Cincin Pengunci Anti, Getar Baut." },
  { "en": "Apa Itu Din Rail 1 Fungsi?", "id": "Rel Dudukan Komponen, Satu Fungsi." },
  { "en": "Apa Itu End Stopper?", "id": "Pengunci Komponen Agar, Tidak Geser." },
  { "en": "Apa Itu Busbar Sisir 1 Fasa?", "id": "Plat Penghubung MCB, Satu Jalur." },
  { "en": "Apa Itu Busbar Sisir 3 Fasa?", "id": "Plat Penghubung MCB, Tiga Jalur." },
  { "en": "Apa Itu Isolator Tumpu?", "id": "Penyangga Busbar Kotak, Di Panel." },
  { "en": "Apa Itu Isolator Tangga?", "id": "Penyangga Busbar Bertingkat, Di Panel." },
  { "en": "Apa Itu Kabel Skun Pin?", "id": "Sepatu Kabel Bentuk, Jarum Lurus." },
  { "en": "Apa Fungsi Multimeter Mode Kontinuitas?", "id": "Mengecek Sambungan Kabel, Yang Putus." },
  { "en": "Apa Bunyi Buzzer Multimeter?", "id": "Tanda Hubungan Pendek, Atau Sambung." },
  { "en": "Apa Itu Kabel Probe Merah?", "id": "Kabel Ukur, Kutub Positif Multimeter." },
  { "en": "Apa Itu Kabel Probe Hitam?", "id": "Kabel Ukur, Kutub Negatif Multimeter." },
  { "en": "Apa Bahaya Salah Batas Ukur?", "id": "Sekering Multimeter Putus, Atau Terbakar." },
  { "en": "Apa Itu Breadboard 400 Lubang?", "id": "Papan Percobaan, Ukuran Setengah Standar." },
  { "en": "Apa Itu Breadboard 830 Lubang?", "id": "Papan Percobaan, Ukuran Penuh Standar." },
  { "en": "Apa Fungsi Jalur Tengah Breadboard?", "id": "Menempatkan Komponen, Dan IC DIP." },
  { "en": "Apa Fungsi Jalur Samping Breadboard?", "id": "Mendistribusikan Tegangan, Power Supply." },
  { "en": "Apa Itu Kabel Jumper Male-Male?", "id": "Kabel Tusuk Ke Tusuk, Breadboard." },
  { "en": "Apa Itu Kabel Jumper Male-Female?", "id": "Kabel Tusuk Ke Lubang, Header." },
  { "en": "Apa Itu Kabel Jumper Female-Female?", "id": "Kabel Lubang Ke Lubang, Header." },
  { "en": "Apa Itu Header Pin Male?", "id": "Deretan Kaki Jarum, Papan PCB." },
  { "en": "Apa Itu Header Pin Female?", "id": "Deretan Lubang Soket, Papan PCB." },
  { "en": "Apa Itu Modul Step Up?", "id": "Penaik Tegangan DC, Ke DC." },
  { "en": "Apa Itu Modul Step Down?", "id": "Penurun Tegangan DC, Ke DC." },
  { "en": "Apa Itu Modul Relay 1 Channel?", "id": "Papan Relay, Satu Saluran Kendali." },
  { "en": "Apa Itu Modul Charger Baterai?", "id": "Papan Pengisi, Baterai Lithium Otomatis." },
  { "en": "Apa Itu Sensor Suhu LM35?", "id": "Sensor Analog, Suhu Presisi Tinggi." },
  { "en": "Apa Itu Sensor Jarak Ultrasonik?", "id": "Pengukur Jarak, Menggunakan Pantulan Suara." },
  { "en": "Apa Itu Sensor Gerak PIR?", "id": "Pendeteksi Gerakan, Panas Tubuh Manusia." },
  { "en": "Apa Itu Sensor Cahaya LDR?", "id": "Resistor Peka, Terhadap Sinar Cahaya." },
  { "en": "Apa Itu Motor Servo Kecil?", "id": "Motor Penggerak Sudut, Lengan Robot." },
  { "en": "Apa Itu Motor DC Gearbox?", "id": "Motor DC, Dengan Penurun Putaran." },
  { "en": "Apa Itu Lampu LED 5mm?", "id": "Lampu Indikator, Kaki Dua Kawat." },
  { "en": "Apa Itu Resistor 220 Ohm?", "id": "Penahan Arus, Untuk Lampu LED." },
  { "en": "Apa Itu Potensiometer 10K?", "id": "Resistor Putar, Sepuluh Ribu Ohm." },
  { "en": "Apa Itu Push Button 4 Kaki?", "id": "Tombol Tekan, Papan Breadboard Kecil." },
  { "en": "Apa Itu Buzzer 5 Volt?", "id": "Penghasil Suara, Tegangan Lima Volt." },
  { "en": "Apa Itu Baterai Kotak 9V?", "id": "Sumber Daya, Untuk Proyek Arduino." },
  { "en": "Apa Itu Kancing Baterai 9V?", "id": "Konektor Kabel, Ke Baterai Kotak." },
  { "en": "Apa Itu Kotak Baterai AA?", "id": "Wadah Baterai, Dengan Kabel Merah Hitam." },
  { "en": "Apa Itu Adaptor 12 Volt 1 Ampere?", "id": "Catu Daya, Umum Perangkat Elektronik." },
  { "en": "Apa Itu Adaptor 12 Volt 5 Ampere?", "id": "Catu Daya, Untuk LED Strip." },
  { "en": "Apa Itu Jack DC Male Baut?", "id": "Colokan Power, Tanpa Perlu Solder." },
  { "en": "Apa Itu Jack DC Female Baut?", "id": "Lubang Power, Tanpa Perlu Solder." },
  { "en": "Apa Itu Obeng Set Presisi?", "id": "Kumpulan Obeng Kecil, Servis HP." },
  { "en": "Apa Itu Pinset Bengkok?", "id": "Alat Capit, Komponen Sudut Sulit." },
  { "en": "Apa Itu Tang Potong Plato?", "id": "Tang Potong Biru, Sangat Tajam." },
  { "en": "Apa Itu Solder 40 Watt?", "id": "Pemanas Timah, Daya Standar Elektronik." },
  { "en": "Apa Itu Dudukan Solder?", "id": "Tempat Meletakkan, Solder Yang Panas." },
  { "en": "Apa Itu Spons Solder?", "id": "Pembersih Ujung Solder, Saat Basah." },
  { "en": "Apa Itu Penyedot Timah?", "id": "Alat Hisap, Sisa Timah Cair." },
  { "en": "Apa Itu Timah Solder Gulung?", "id": "Kawat Timah, Untuk Merakit Komponen." },
  { "en": "Apa Itu Pasta Solder Flux?", "id": "Krim Pelapis, Agar Timah Menempel." },
  { "en": "Apa Itu Multimeter Digital Murah?", "id": "Alat Ukur, Pemula Hobi Elektronik." },
  { "en": "Apa Itu Kabel Serabut Merah Hitam?", "id": "Kabel Power DC, Dua Jalur." },
  { "en": "Apa Itu Kabel Pelangi?", "id": "Kabel Pita, Banyak Warna Jalur." },
  { "en": "Apa Itu Selongsong Bakar?", "id": "Isolasi Kabel, Mengkerut Saat Dipanaskan." },
  { "en": "Apa Itu Korek Api Gas?", "id": "Alat Pemanas, Selongsong Bakar Manual." },
  { "en": "Apa Itu Isolasi Listrik Hitam?", "id": "Selotip PVC, Pembungkus Kabel Sambungan." },
  { "en": "Apa Itu Box Plastik Hitam?", "id": "Wadah Rangkaian, Agar Terlihat Rapi." },
  { "en": "Apa Itu Baut M3?", "id": "Sekrup Kecil, Pengikat Papan PCB." },
  { "en": "Apa Itu Mur M3?", "id": "Pengunci Baut, Ukuran Tiga Mili." },
  { "en": "Apa Itu Spacer Kuningan?", "id": "Tiang Penyangga, Papan PCB Rangkaian." },
  { "en": "Apa Itu Sakelar On Off Kecil?", "id": "Pemutus Arus, Geser Ukuran Mini." },
  { "en": "Apa Itu Sakelar Rocker Bulat?", "id": "Pemutus Arus, Tekan Bentuk Lingkaran." },
  { "en": "Apa Itu Kipas DC 12V?", "id": "Pendingin Alat, Tegangan Dua Belas." },
  { "en": "Apa Itu Grill Kipas Besi?", "id": "Jaring Pelindung, Baling-Baling Kipas." },
  { "en": "Apa Itu Heatsink Aluminium?", "id": "Plat Pendingin, Transistor Atau IC." },
  { "en": "Apa Itu Thermal Paste Putih?", "id": "Salep Pendingin, Antara Komponen Heatsink." },
  { "en": "Apa Itu Mika Isolator?", "id": "Penyekat Listrik, Transistor Dan Heatsink." },
  { "en": "Apa Itu Ring Isolator?", "id": "Cincin Plastik, Pada Baut Transistor." },
  { "en": "Apa Itu Dioda 1N4007?", "id": "Penyearah Arus, Satu Ampere Standar." },
  { "en": "Apa Itu Dioda 1N5408?", "id": "Penyearah Arus, Tiga Ampere Besar." },
  { "en": "Apa Itu Elco 1000uF 25V?", "id": "Kapasitor Filter, Power Supply Kecil." },
  { "en": "Apa Itu Elco 4700uF 50V?", "id": "Kapasitor Filter, Power Supply Besar." },
  { "en": "Apa Itu Trafo 1 Ampere?", "id": "Transformator Daya, Ukuran Kecil." },
  { "en": "Apa Itu Trafo 5 Ampere?", "id": "Transformator Daya, Ukuran Sedang." },
  { "en": "Apa Itu Kabel AC Angka 8?", "id": "Kabel Listrik, Radio Dua Lubang." },
  { "en": "Apa Itu Kabel AC Komputer?", "id": "Kabel Listrik, Tiga Lubang Besar." },
  { "en": "Apa Itu Sekering Tabung Kaca?", "id": "Pengaman Arus, Alat Elektronik Dalam." },
  { "en": "Apa Itu Rumah Sekering Kabel?", "id": "Dudukan Sekering, Gantung Di Kabel." },
  { "en": "Apa Itu Terminal Jepit Speaker?", "id": "Konektor Kabel, Audio Merah Hitam." },
  { "en": "Apa Itu Terminal Baut PCB?", "id": "Konektor Kabel, Masuk Ke Papan." },
  { "en": "Apa Itu Lampu LED Strip?", "id": "Lampu Pita, Hiasan Tegangan 12V." },
  { "en": "Apa Itu Dimmer DC?", "id": "Pengatur Kecepatan, Motor Atau LED." },
  { "en": "Apa Itu Voltmeter Digital Mini?", "id": "Layar Penunjuk, Tegangan DC Kecil." },
  { "en": "Apa Itu Amperemeter Digital Mini?", "id": "Layar Penunjuk, Arus DC Kecil." },
  { "en": "Apa Itu Step Up MT3608?", "id": "Modul Penaik Tegangan, 2A Adjustable." },
  { "en": "Apa Itu Step Down LM2596?", "id": "Modul Penurun Tegangan, 3A Adjustable." },
  { "en": "Apa Itu BMS 1S?", "id": "Pengaman Baterai, Satu Sel Lithium." },
  { "en": "Apa Itu BMS 3S?", "id": "Pengaman Baterai, Tiga Sel Seri." },
  { "en": "Apa Itu Baterai 18650 Bekas?", "id": "Baterai Laptop, Yang Bisa Dipakai." },
  { "en": "Apa Itu Power Bank Case?", "id": "Casing Kosong, Isi Baterai Sendiri." },
  { "en": "Apa Itu Senter LED Cree?", "id": "Senter Tangan, Cahaya Sangat Terang." },
  { "en": "Apa Itu Lem Tembak Kecil?", "id": "Alat Perekat, Batang Lem Lilin." },
  { "en": "Apa Itu Lem Tembak Besar?", "id": "Alat Perekat, Daya Panas Tinggi." },
  { "en": "Apa Itu Isi Lem Tembak?", "id": "Batang Lilin, Perekat Warna Bening." },
  { "en": "Apa Itu Kabel Ties 10cm?", "id": "Pengikat Kabel, Ukuran Paling Kecil." },
  { "en": "Apa Itu Kabel Ties 30cm?", "id": "Pengikat Kabel, Ukuran Paling Besar." },
  { "en": "Apa Itu Gunting Seng?", "id": "Alat Potong, Plat Box Besi." },
  { "en": "Apa Itu Kikir Bulat?", "id": "Alat Haluskan, Lubang Bor Besi." },
  { "en": "Apa Itu Spidol Permanen?", "id": "Penanda Jalur, PCB Manual Tangan." },
  { "en": "Apa Itu Pelarut Ferri Chloride?", "id": "Bubuk Kimia, Pengikis Tembaga PCB." },
  { "en": "Apa Itu Wadah Plastik Pelarut?", "id": "Tempat Merendam, PCB Dan Kimia." },
  { "en": "Apa Itu Bor Mini PCB?", "id": "Bor Dinamo Kecil, Lubang Komponen." },
  { "en": "Apa Itu Mata Bor 0.8mm?", "id": "Ukuran Lubang, Kaki Komponen Biasa." },
  { "en": "Apa Itu Mata Bor 1mm?", "id": "Ukuran Lubang, Kaki Komponen Besar." },
  { "en": "Apa Itu Resistor SMD 100?", "id": "Hambatan Sepuluh Ohm." },
  { "en": "Apa Itu Resistor SMD 101?", "id": "Hambatan Seratus Ohm." },
  { "en": "Apa Itu Resistor SMD 102?", "id": "Hambatan Seribu Ohm, Atau 1K." },
  { "en": "Apa Itu Resistor SMD 103?", "id": "Hambatan Sepuluh Ribu Ohm." },
  { "en": "Apa Itu Resistor SMD 104?", "id": "Hambatan Seratus Ribu Ohm." },
  { "en": "Apa Itu Resistor SMD 220?", "id": "Hambatan Dua Puluh Dua Ohm." },
  { "en": "Apa Itu Resistor SMD 221?", "id": "Hambatan Dua Ratus Dua Puluh." },
  { "en": "Apa Itu Resistor SMD 222?", "id": "Hambatan Dua Ribu Dua Ratus." },
  { "en": "Apa Itu Resistor SMD 470?", "id": "Hambatan Empat Puluh Tujuh Ohm." },
  { "en": "Apa Itu Resistor SMD 471?", "id": "Hambatan Empat Ratus Tujuh Puluh." },
  { "en": "Apa Itu Resistor SMD 472?", "id": "Hambatan Empat Ribu Tujuh Ratus." },
  { "en": "Apa Itu Resistor SMD 473?", "id": "Hambatan Empat Puluh Tujuh Ribu." },
  { "en": "Apa Itu Resistor SMD 000?", "id": "Jumper Kawat, Hambatan Nol Ohm." },
  { "en": "Apa Itu Kapasitor SMD Cokelat?", "id": "Kapasitor Keramik, Multilayer Tanpa Nilai." },
  { "en": "Apa Itu Kapasitor SMD Kuning?", "id": "Kapasitor Tantalum, Dengan Garis Positif." },
  { "en": "Apa Itu Dioda SMD M7?", "id": "Dioda Penyearah, 1N4007 Versi SMD." },
  { "en": "Apa Itu Dioda SMD SS14?", "id": "Dioda Schottky, Satu Ampere SMD." },
  { "en": "Apa Itu Transistor SMD S8050?", "id": "Transistor NPN, Kemasan SOT-23." },
  { "en": "Apa Itu Transistor SMD S8550?", "id": "Transistor PNP, Kemasan SOT-23." },
  { "en": "Apa Itu IC Regulator 78M05?", "id": "Penstabil 5 Volt, Versi SMD." },
  { "en": "Apa Fungsi Solder Uap?", "id": "Melepas Dan Memasang, Komponen SMD." },
  { "en": "Apa Fungsi Pinset Bengkok?", "id": "Memegang Komponen Kecil, Saat Solder." },
  { "en": "Apa Fungsi Kaca Pembesar Lampu?", "id": "Melihat Jalur PCB, Lebih Jelas." },
  { "en": "Apa Fungsi Cairan Flux?", "id": "Memudahkan Timah Cair, Menempel Rata." },
  { "en": "Apa Fungsi Pita Tembaga?", "id": "Menyedot Sisa Timah, Dari PCB." },
  { "en": "Apa Itu Pipa Listrik 20mm?", "id": "Pipa Pelindung Kabel, Standar Rumah." },
  { "en": "Apa Itu Klem Pipa Omega?", "id": "Pengikat Pipa, Bentuk Huruf Omega." },
  { "en": "Apa Itu Elbow Pipa Listrik?", "id": "Sambungan Pipa, Bentuk Siku L." },
  { "en": "Apa Itu Sock Pipa Listrik?", "id": "Sambungan Lurus, Antara Dua Pipa." },
  { "en": "Apa Itu T-Dos Cabang Tiga?", "id": "Kotak Sambungan, Tiga Arah Pipa." },
  { "en": "Apa Itu Cross-Dos Cabang Empat?", "id": "Kotak Sambungan, Empat Arah Pipa." },
  { "en": "Apa Itu Flexible Pipe?", "id": "Pipa Lentur, Untuk Belokan Kabel." },
  { "en": "Apa Itu Inbow Dus Kotak?", "id": "Mangkok Sakelar, Tanam Tembok Persegi." },
  { "en": "Apa Itu Inbow Dus Bulat?", "id": "Mangkok Sakelar, Tanam Tembok Lingkaran." },
  { "en": "Apa Fungsi Per Pipa?", "id": "Alat Bantu, Membengkokkan Pipa Listrik." },
  { "en": "Apa Itu Kabel NYM 2x1.5?", "id": "Kabel Putih, Isi Dua Kawat." },
  { "en": "Apa Itu Kabel NYM 3x2.5?", "id": "Kabel Putih, Isi Tiga Kawat." },
  { "en": "Apa Itu Kabel NYY 4x10?", "id": "Kabel Tanah, Isi Empat Besar." },
  { "en": "Apa Itu Kabel Twist 2x10?", "id": "Kabel Pilin, Tiang Ke Rumah." },
  { "en": "Apa Itu Kabel Telepon Roset?", "id": "Kabel Tipis, Krem Isi Empat." },
  { "en": "Apa Itu Kabel Data Cat5e?", "id": "Kabel LAN, Kecepatan Seratus Mbps." },
  { "en": "Apa Itu Kabel Data Cat6?", "id": "Kabel LAN, Kecepatan Satu Gigabit." },
  { "en": "Apa Itu Konektor RJ45?", "id": "Kepala Kabel LAN, 8 Pin." },
  { "en": "Apa Itu Konektor RJ11?", "id": "Kepala Kabel Telepon, 4 Pin." },
  { "en": "Apa Fungsi Barrel Konektor?", "id": "Penyambung Dua, Kabel LAN Lurus." },
  { "en": "Apa Itu Tang Crimping RJ45?", "id": "Alat Jepit, Kepala Kabel LAN." },
  { "en": "Apa Itu LAN Tester?", "id": "Alat Cek, Urutan Kabel LAN." },
  { "en": "Apa Itu Baterai 18650 Flat Top?", "id": "Baterai Lithium, Ujung Kutub Rata." },
  { "en": "Apa Itu Baterai 18650 Button Top?", "id": "Baterai Lithium, Ujung Kutub Nonjol." },
  { "en": "Apa Itu Baterai Laptop Bekas?", "id": "Sumber Baterai 18650, Murah Meriah." },
  { "en": "Apa Itu BMS 1S 3A?", "id": "Pengaman Baterai, Satu Sel Kecil." },
  { "en": "Apa Itu BMS 3S 20A?", "id": "Pengaman Baterai, Tiga Sel Bor." },
  { "en": "Apa Itu Nickel Strip?", "id": "Plat Tipis, Penyambung Baterai Las." },
  { "en": "Apa Itu Spot Welder?", "id": "Alat Las Titik, Baterai Pack." },
  { "en": "Apa Itu Holder Baterai 4 Slot?", "id": "Tempat Baterai, Isi Empat Seri." },
  { "en": "Apa Itu Isolator Kertas Barley?", "id": "Pelindung Kutub Positif, Baterai Pack." },
  { "en": "Apa Itu Lampu LED 5mm Bening?", "id": "Lampu Indikator, Cahaya Putih Fokus." },
  { "en": "Apa Itu Lampu LED 5mm Diffused?", "id": "Lampu Indikator, Cahaya Warna Menyebar." },
  { "en": "Apa Itu Lampu LED RGB Fast?", "id": "Lampu Warna Warni, Kedip Cepat." },
  { "en": "Apa Itu Lampu LED RGB Slow?", "id": "Lampu Warna Warni, Berubah Lambat." },
  { "en": "Apa Itu Modul Running LED?", "id": "Rangkaian Lampu, Berjalan IC 4017." },
  { "en": "Apa Itu Modul Flip-Flop?", "id": "Rangkaian Lampu, Kedip Bergantian." },
  { "en": "Apa Itu Resistor Variabel Trimpot?", "id": "Pengatur Hambatan, Obeng Di PCB." },
  { "en": "Apa Itu Terminal Block PCB?", "id": "Konektor Kabel, Baut Kaki Dua." },
  { "en": "Apa Itu Pin Header Male?", "id": "Jarum Emas, Penghubung Modul Arduino." },
  { "en": "Apa Itu Pin Header Female?", "id": "Lubang Hitam, Penghubung Modul Arduino." },
  { "en": "Apa Fungsi Breadboard Mini?", "id": "Papan Percobaan Kecil, Warna Warni." },
  { "en": "Apa Itu Kabel Jumper Pelangi?", "id": "Kabel Pita, Bisa Disobek Satuan." },
  { "en": "Apa Itu USB To TTL?", "id": "Alat Program, Arduino Pro Mini." },
  { "en": "Apa Itu Kabel USB Printer?", "id": "Kabel Data, Arduino Uno R3." },
  { "en": "Apa Itu Kabel Micro USB?", "id": "Kabel Data, NodeMCU ESP8266." },
  { "en": "Apa Itu Obeng Set 31 in 1?", "id": "Satu Gagang, Banyak Mata Obeng." },
  { "en": "Apa Itu Obeng Y 0.6?", "id": "Obeng Khusus, Buka iPhone 7." },
  { "en": "Apa Itu Obeng Bintang 0.8?", "id": "Obeng Khusus, Baut Bawah iPhone." },
  { "en": "Apa Itu Spudger Logam?", "id": "Alat Cungkil, Casing HP Kuat." },
  { "en": "Apa Itu Spudger Plastik?", "id": "Alat Cungkil, Casing HP Aman." },
  { "en": "Apa Itu Lem LCD T7000?", "id": "Perekat Layar HP, Warna Hitam." },
  { "en": "Apa Itu Lem LCD B7000?", "id": "Perekat Layar HP, Warna Bening." },
  { "en": "Apa Itu Karet Gelang?", "id": "Penahan Layar HP, Saat Dilem." },
  { "en": "Apa Itu Multimeter Auto Range?", "id": "Alat Ukur, Otomatis Memilih Skala." },
  { "en": "Apa Itu Multimeter Manual Range?", "id": "Alat Ukur, Putar Skala Sendiri." },
  { "en": "Apa Itu Kabel Probe Jarum?", "id": "Kabel Tester, Ujung Sangat Runcing." },
  { "en": "Apa Itu Tespen DC 12V?", "id": "Alat Cek, Kelistrikan Motor Mobil." },
  { "en": "Apa Itu Tang Kupas Kabel?", "id": "Alat Kupas, Isolasi Kabel Otomatis." },
  { "en": "Apa Itu Tang Potong Kabel?", "id": "Alat Potong, Kabel Tembaga Tebal." },
  { "en": "Apa Itu Gunting Seng?", "id": "Alat Potong, Plat Box Panel." },
  { "en": "Apa Itu Kikir Bulat?", "id": "Alat Haluskan, Lubang Bor Panel." },
  { "en": "Apa Itu Mata Bor Pagoda?", "id": "Bor Bertingkat, Untuk Lubang Besar." },
  { "en": "Apa Itu Mata Bor Besi 3mm?", "id": "Bor Lubang Baut, Ukuran Kecil." },
  { "en": "Apa Itu Mata Bor Beton 6mm?", "id": "Bor Lubang Fisher, Ukuran Standar." },
  { "en": "Apa Itu Fisher S6?", "id": "Pasak Plastik, Sekrup 6mm." },
  { "en": "Apa Itu Sekrup Kayu Hitam?", "id": "Baut Gypsum, Tajam Dan Kuat." },
  { "en": "Apa Itu Sekrup Roofing?", "id": "Baut Atap, Dengan Karet Penahan." },
  { "en": "Apa Itu Isolasi Nachi?", "id": "Selotip Listrik, Merk Standar Bagus." },
  { "en": "Apa Itu Isolasi Unibell?", "id": "Selotip Listrik, Merk Harga Murah." },
  { "en": "Apa Itu Kabel Ties 10cm?", "id": "Pengikat Kabel, Paling Pendek." },
  { "en": "Apa Itu Kabel Ties 15cm?", "id": "Pengikat Kabel, Ukuran Sedang." },
  { "en": "Apa Itu Kabel Ties 30cm?", "id": "Pengikat Kabel, Ukuran Panjang." },
  { "en": "Apa Itu Kabel Ties Hitam?", "id": "Pengikat Kabel, Tahan Panas Matahari." },
  { "en": "Apa Tanda Resistor Putus?", "id": "Nilai Hambatan, Menjadi Tak Terhingga." },
  { "en": "Apa Tanda Resistor Terbakar?", "id": "Body Gosong, Dan Bau Hangus." },
  { "en": "Apa Tanda Resistor Melar?", "id": "Nilai Hambatan, Naik Jauh Dari Standar." },
  { "en": "Apa Tanda Kapasitor Short?", "id": "Hambatan Nol Ohm, Pada Multimeter." },
  { "en": "Apa Tanda Kapasitor Bocor?", "id": "Ada Hambatan Kecil, Saat Diukur." },
  { "en": "Apa Tanda Elco Kembung?", "id": "Bagian Atas Cembung, Atau Pecah." },
  { "en": "Apa Tanda Elco Kering?", "id": "Kapasitas Hilang, Meski Fisik Bagus." },
  { "en": "Apa Tanda Dioda Short?", "id": "Mengalirkan Arus, Dua Arah Bolak-Balik." },
  { "en": "Apa Tanda Dioda Putus?", "id": "Tidak Mengalirkan Arus, Sama Sekali." },
  { "en": "Apa Tanda Transistor Jebol?", "id": "Kaki Basis Kolektor Emitor, Terhubung Singkat." },
  { "en": "Apa Tanda Sekering Putus?", "id": "Kawat Filamen Di Dalam, Terlihat Putus." },
  { "en": "Apa Tanda Trafo Terbakar?", "id": "Lilitan Gosong, Dan Bau Menyengat." },
  { "en": "Apa Tanda Kabel Putus Dalam?", "id": "Tidak Ada Kontinuitas, Saat Diukur." },
  { "en": "Apa Tanda Sakelar Rusak?", "id": "Tidak Menyambung, Meski Sudah Ditekan." },
  { "en": "Apa Tanda Relay Rusak?", "id": "Kontak Tidak Pindah, Meski Ada Klik." },
  { "en": "Apa Tanda Baterai Lemah?", "id": "Tegangan Turun, Di Bawah Nilai Nominal." },
  { "en": "Apa Tanda Aki Soak?", "id": "Tidak Bisa Menyimpan Setrum, Saat Dicas." },
  { "en": "Apa Tanda Lampu LED Mati?", "id": "Ada Titik Hitam, Pada Chip LED." },
  { "en": "Apa Tanda Potensiometer Rusak?", "id": "Suara Kresek-Kresek, Saat Putaran Diubah." },
  { "en": "Apa Tanda Solder Rusak?", "id": "Elemen Pemanas Putus, Tidak Panas." },
  { "en": "Apa Fungsi Obeng Magnet?", "id": "Menahan Baut, Agar Tidak Jatuh." },
  { "en": "Apa Fungsi Obeng Ketok?", "id": "Membuka Baut Keras, Dengan Pukulan." },
  { "en": "Apa Fungsi Obeng Trimpot?", "id": "Memutar Resistor Variabel, Ukuran Kecil." },
  { "en": "Apa Fungsi Tang Kombinasi?", "id": "Menjepit Benda, Dan Memotong Kawat." },
  { "en": "Apa Fungsi Tang Potong?", "id": "Memotong Kaki Komponen, Di PCB." },
  { "en": "Apa Fungsi Tang Lancip?", "id": "Menjepit Benda, Di Ruang Sempit." },
  { "en": "Apa Fungsi Tang Crimping?", "id": "Menjepit Konektor Skun, Pada Kabel." },
  { "en": "Apa Fungsi Tang Buaya?", "id": "Menjepit Kabel, Untuk Sambungan Sementara." },
  { "en": "Apa Fungsi Pinset Lurus?", "id": "Memegang Komponen Kecil, Saat Solder." },
  { "en": "Apa Fungsi Pinset Bengkok?", "id": "Mengambil Komponen, Di Celah Sempit." },
  { "en": "Apa Fungsi Kikir Jarum?", "id": "Menghaluskan Lubang, Atau Sisi PCB." },
  { "en": "Apa Fungsi Cutter Besar?", "id": "Memotong Kabel, Atau Mengupas Kulit." },
  { "en": "Apa Fungsi Gergaji Besi?", "id": "Memotong PCB, Atau Box Aluminium." },
  { "en": "Apa Fungsi Palu Plastik?", "id": "Memukul Benda, Tanpa Merusak Permukaan." },
  { "en": "Apa Fungsi Bor Tangan?", "id": "Membuat Lubang PCB, Secara Manual." },
  { "en": "Apa Fungsi Bor Listrik?", "id": "Membuat Lubang Box, Dengan Cepat." },
  { "en": "Apa Fungsi Glue Gun?", "id": "Merekatkan Kabel, Dengan Lem Panas." },
  { "en": "Apa Fungsi Heat Gun?", "id": "Memanaskan Selongsong Bakar, Kabel." },
  { "en": "Apa Fungsi Multimeter?", "id": "Mengukur Tegangan, Arus, Dan Hambatan." },
  { "en": "Apa Itu Stop Kontak?", "id": "Terminal Sumber Listrik, Di Dinding." },
  { "en": "Apa Itu Steker Listrik?", "id": "Colokan Untuk, Masuk Stop Kontak." },
  { "en": "Apa Itu Sakelar Tunggal?", "id": "Pemutus Satu Jalur, Lampu Sederhana." },
  { "en": "Apa Itu Sakelar Seri?", "id": "Pemutus Dua Jalur, Lampu Terpisah." },
  { "en": "Apa Itu T-Dus?", "id": "Kotak Percabangan, Kabel Instalasi Listrik." },
  { "en": "Apa Itu Inbow Dus?", "id": "Mangkok Sakelar, Tanam Dalam Tembok." },
  { "en": "Apa Itu Outbow Dus?", "id": "Mangkok Sakelar, Tempel Luar Tembok." },
  { "en": "Apa Itu Lasdop Kabel?", "id": "Penutup Sambungan, Kabel Model Putar." },
  { "en": "Apa Itu Klem Kabel?", "id": "Paku Pengikat Kabel, Ke Dinding." },
  { "en": "Apa Itu Pipa Conduit?", "id": "Pipa Pelindung Kabel, Instalasi Listrik." },
  { "en": "Apa Itu Elbow Pipa?", "id": "Sambungan Pipa, Bentuk Siku L." },
  { "en": "Apa Itu Sock Pipa?", "id": "Sambungan Lurus, Antara Dua Pipa." },
  { "en": "Apa Itu MCB Box?", "id": "Rumah Pelindung, Breaker Listrik Rumah." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tunggal, Isolasi Satu Lapis." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Putih, Isolasi Dua Lapis." },
  { "en": "Apa Itu Kabel NYY?", "id": "Kabel Hitam, Kuat Tanam Tanah." },
  { "en": "Apa Warna Kabel Fasa?", "id": "Hitam, Cokelat, Atau Abu-Abu." },
  { "en": "Apa Warna Kabel Netral?", "id": "Biru, Sesuai Standar PUIL." },
  { "en": "Apa Warna Kabel Ground?", "id": "Kuning, Dengan Garis Hijau." },
  { "en": "Apa Itu Fitting Lampu?", "id": "Dudukan Untuk, Memasang Bola Lampu." },
  { "en": "Apa Itu Arus Bocor?", "id": "Aliran Listrik, Melalui Isolator Rusak." },
  { "en": "Apa Itu Hubung Singkat?", "id": "Pertemuan Langsung, Fasa Dan Netral." },
  { "en": "Apa Itu Overload?", "id": "Beban Melebihi, Kapasitas Sumber Daya." },
  { "en": "Apa Itu Tegangan Jatuh?", "id": "Berkurangnya Voltase, Di Ujung Kabel." },
  { "en": "Apa Itu Tegangan Sentuh?", "id": "Voltase Pada Body, Saat Bocor." },
  { "en": "Apa Bahaya Kabel Terkelupas?", "id": "Risiko Kesetrum, Dan Kebakaran." },
  { "en": "Apa Fungsi ELCB?", "id": "Memutus Arus, Saat Ada Kebocoran." },
  { "en": "Apa Fungsi Grounding?", "id": "Membuang Arus Bocor, Ke Tanah." },
  { "en": "Apa Itu Sarung Tangan Karet?", "id": "Pelindung Tangan, Dari Sengatan Listrik." },
  { "en": "Apa Itu Sepatu Safety?", "id": "Pelindung Kaki, Isolator Dari Tanah." },
  { "en": "Apa Itu Helm Safety?", "id": "Pelindung Kepala, Dari Benturan Benda." },
  { "en": "Apa Itu Kacamata Safety?", "id": "Pelindung Mata, Dari Percikan Api." },
  { "en": "Apa Itu Masker Debu?", "id": "Pelindung Pernapasan, Saat Mengebor Tembok." },
  { "en": "Apa Itu Tangga Lipat?", "id": "Alat Bantu, Kerja Di Ketinggian." },
  { "en": "Apa Itu Tespen?", "id": "Alat Deteksi, Kabel Bertegangan Fasa." },
  { "en": "Apa Itu LOTO (Lock Out Tag Out)?", "id": "Prosedur Mengunci Sumber, Energi Berbahaya." },
  { "en": "Apa Itu Resistor Karbon?", "id": "Hambatan Bahan, Campuran Serbuk Karbon." },
  { "en": "Apa Itu Resistor Metal Film?", "id": "Hambatan Bahan, Lapisan Logam Presisi." },
  { "en": "Apa Itu Resistor Kapur?", "id": "Hambatan Kawat, Dalam Kotak Semen." },
  { "en": "Apa Itu Kapasitor Mylar?", "id": "Kapasitor Hijau, Bahan Polyester Film." },
  { "en": "Apa Itu Kapasitor Keramik?", "id": "Kapasitor Cokelat, Nilai Sangat Kecil." },
  { "en": "Apa Itu Kapasitor MKM?", "id": "Kapasitor Kotak, Warna Kuning Merah." },
  { "en": "Apa Itu Dioda Bridge?", "id": "Empat Dioda, Dalam Satu Kemasan." },
  { "en": "Apa Itu Dioda Zener?", "id": "Penstabil Tegangan, Saat Bias Mundur." },
  { "en": "Apa Itu Transistor Power?", "id": "Penguat Arus, Untuk Daya Besar." },
  { "en": "Apa Itu IC Regulator 7805?", "id": "Penstabil Tegangan, Positif 5 Volt." },
  { "en": "Apa Itu IC Regulator 7812?", "id": "Penstabil Tegangan, Positif 12 Volt." },
  { "en": "Apa Itu IC Timer 555?", "id": "Chip Pembangkit, Pulsa Waktu." },
  { "en": "Apa Itu Relay 12V?", "id": "Sakelar Magnetik, Tegangan Koil 12V." },
  { "en": "Apa Itu Switch Toggle?", "id": "Sakelar Tuas, Batang Logam." },
  { "en": "Apa Itu Switch Rocker?", "id": "Sakelar Tekan, Jungkat Jungkit." },
  { "en": "Apa Itu Push Button?", "id": "Sakelar Tekan, Balik Saat Lepas." },
  { "en": "Apa Itu Potensiometer Mono?", "id": "Resistor Putar, Satu Saluran." },
  { "en": "Apa Itu Potensiometer Stereo?", "id": "Resistor Putar, Dua Saluran." },
  { "en": "Apa Itu Trimpot?", "id": "Resistor Variabel, Setelan Obeng Kecil." },
  { "en": "Apa Itu Mikrofon Condenser?", "id": "Mic Peka, Perlu Tegangan Bias." },
  { "en": "Apa Itu Jack Audio 3.5mm?", "id": "Colokan Headset, Standar HP Laptop." },
  { "en": "Apa Itu Kabel RCA?", "id": "Kabel Audio Video, Merah Putih Kuning." },
  { "en": "Apa Itu Sakelar Push On?", "id": "Tombol Tekan, Nyambung Saat Ditekan." },
  { "en": "Apa Itu Sakelar Push Off?", "id": "Tombol Tekan, Putus Saat Ditekan." },
  { "en": "Apa Itu Sakelar Toggle 3 Kaki?", "id": "Sakelar Tuas, Satu Induk Dua Anak." },
  { "en": "Apa Itu Sakelar Toggle 6 Kaki?", "id": "Sakelar Tuas, Dua Induk Empat Anak." },
  { "en": "Apa Itu Sakelar Geser SPDT?", "id": "Sakelar Geser, Tiga Kaki Satu Jalur." },
  { "en": "Apa Itu Sakelar Geser DPDT?", "id": "Sakelar Geser, Enam Kaki Dua Jalur." },
  { "en": "Apa Itu Microswitch Tuas?", "id": "Sakelar Kecil, Dengan Lengan Logam." },
  { "en": "Apa Itu Microswitch Roda?", "id": "Sakelar Kecil, Dengan Lengan Roda." },
  { "en": "Apa Itu Reed Switch?", "id": "Sakelar Kaca, Aktif Oleh Magnet." },
  { "en": "Apa Itu Dip Switch 4 Pin?", "id": "Empat Sakelar Geser, Dalam Satu Kotak." },
  { "en": "Apa Itu Tombol Tactile?", "id": "Tombol Tekan Kecil, Pada PCB." },
  { "en": "Apa Itu Sakelar Rotary?", "id": "Sakelar Putar, Memilih Banyak Jalur." },
  { "en": "Apa Itu Relay 5 Volt?", "id": "Relay Dengan, Tegangan Koil 5V." },
  { "en": "Apa Itu Relay 12 Volt?", "id": "Relay Dengan, Tegangan Koil 12V." },
  { "en": "Apa Itu Relay 24 Volt?", "id": "Relay Dengan, Tegangan Koil 24V." },
  { "en": "Apa Fungsi Kaki COM Relay?", "id": "Terminal Pusat, Kontak Sakelar." },
  { "en": "Apa Fungsi Kaki NO Relay?", "id": "Terminal Terbuka, Saat Relay Mati." },
  { "en": "Apa Fungsi Kaki NC Relay?", "id": "Terminal Tertutup, Saat Relay Mati." },
  { "en": "Apa Itu Solid State Relay?", "id": "Relay Tanpa Kontak, Gerak Mekanik." },
  { "en": "Apa Itu Konektor JST?", "id": "Soket Putih, Kabel Baterai Kecil." },
  { "en": "Apa Itu Konektor Molex?", "id": "Soket Putih Besar, Kabel Komputer." },
  { "en": "Apa Itu Konektor XT60?", "id": "Soket Kuning, Arus Besar Baterai." },
  { "en": "Apa Itu Konektor T-Plug?", "id": "Soket Merah, Arus Besar Baterai." },
  { "en": "Apa Itu Konektor USB Male?", "id": "Colokan USB, Yang Masuk Port." },
  { "en": "Apa Itu Konektor USB Female?", "id": "Lubang Port USB, Penerima Colokan." },
  { "en": "Apa Itu Konektor Audio 3.5mm?", "id": "Colokan Headset, Ukuran Standar." },
  { "en": "Apa Itu Konektor Audio 6.5mm?", "id": "Colokan Mic, Ukuran Besar." },
  { "en": "Apa Itu Konektor RCA Male?", "id": "Colokan Kabel, Audio Video Biasa." },
  { "en": "Apa Itu Konektor BNC Male?", "id": "Colokan Kabel, Kamera CCTV Putar." },
  { "en": "Apa Itu Konektor F Drat?", "id": "Colokan Kabel, Antena TV Parabola." },
  { "en": "Apa Itu Terminal Jepit Speaker?", "id": "Konektor Merah Hitam, Sistem Jepit." },
  { "en": "Apa Itu Terminal Baut PCB?", "id": "Konektor Kabel, Masuk Papan Rangkaian." },
  { "en": "Apa Itu Header Pin Male?", "id": "Deretan Jarum, Kaki PCB." },
  { "en": "Apa Itu Header Pin Female?", "id": "Deretan Lubang, Kaki PCB." },
  { "en": "Apa Itu Kabel Jumper Pelangi?", "id": "Kabel Pita, Warna-Warni Bisa Disobek." },
  { "en": "Apa Itu Kabel AWG 24?", "id": "Kabel Serabut Kecil, Arus Rendah." },
  { "en": "Apa Itu Kabel AWG 18?", "id": "Kabel Serabut Sedang, Arus Menengah." },
  { "en": "Apa Itu Kabel Listrik Transparan?", "id": "Kabel Audio, Isolasi Bening." },
  { "en": "Apa Itu Kabel Listrik Merah Hitam?", "id": "Kabel Power DC, Dua Warna." },
  { "en": "Apa Itu Kabel Coaxial RG6?", "id": "Kabel Antena TV, Kawat Tembaga." },
  { "en": "Apa Itu Kabel LAN Cat5e?", "id": "Kabel Jaringan Internet, Standar." },
  { "en": "Apa Itu Kabel Telepon 4 Core?", "id": "Kabel Telepon, Isi Empat Kawat." },
  { "en": "Apa Itu Tang Crimping Skun?", "id": "Alat Jepit, Sepatu Kabel." },
  { "en": "Apa Itu Tang Potong Mini?", "id": "Pemotong Kaki Komponen, Di PCB." },
  { "en": "Apa Itu Tang Kupas Kabel?", "id": "Pengupas Isolasi, Tanpa Potong Inti." },
  { "en": "Apa Itu Solder Tembak?", "id": "Solder Model Pistol, Cepat Panas." },
  { "en": "Apa Itu Solder Station?", "id": "Solder Dengan, Pengatur Suhu Digital." },
  { "en": "Apa Itu Flux Pasta?", "id": "Krim Pelapis, Agar Timah Nempel." },
  { "en": "Apa Itu Timah Gulung?", "id": "Kawat Solder, Batangan Panjang." },
  { "en": "Apa Itu Penyedot Timah?", "id": "Alat Hisap, Timah Cair." },
  { "en": "Apa Itu Multimeter Digital?", "id": "Alat Ukur, Layar Angka LCD." },
  { "en": "Apa Itu Multimeter Analog?", "id": "Alat Ukur, Jarum Penunjuk." },
  { "en": "Apa Fungsi Mode Buzzer?", "id": "Cek Kabel Putus, Dengan Suara." },
  { "en": "Apa Fungsi Mode Diode?", "id": "Cek Kondisi, Kaki Dioda." },
  { "en": "Apa Fungsi Mode hFE?", "id": "Cek Penguatan, Transistor Bipolar." },
  { "en": "Apa Itu Probe Merah?", "id": "Kabel Ukur, Kutub Positif." },
  { "en": "Apa Itu Probe Hitam?", "id": "Kabel Ukur, Kutub Negatif." },
  { "en": "Apa Itu Resistor 1K?", "id": "Hambatan Seribu Ohm." },
  { "en": "Apa Itu Resistor 10K?", "id": "Hambatan Sepuluh Ribu Ohm." },
  { "en": "Apa Itu Resistor 100K?", "id": "Hambatan Seratus Ribu Ohm." },
  { "en": "Apa Itu Resistor 1M?", "id": "Hambatan Satu Juta Ohm." },
  { "en": "Apa Itu Potensiometer 50K?", "id": "Resistor Putar, Lima Puluh Ribu." },
  { "en": "Apa Itu Trimpot 103?", "id": "Resistor Variabel, 10 Ribu Ohm." },
  { "en": "Apa Itu Kapasitor 104?", "id": "Kapasitor Keramik, 100 Nano Farad." },
  { "en": "Apa Itu Kapasitor 103?", "id": "Kapasitor Keramik, 10 Nano Farad." },
  { "en": "Apa Itu Elco 100uF?", "id": "Kapasitor Elektrolit, Seratus Mikro." },
  { "en": "Apa Itu Elco 1000uF?", "id": "Kapasitor Elektrolit, Seribu Mikro." },
  { "en": "Apa Itu Dioda IN4007?", "id": "Penyearah 1 Ampere, Tegangan Tinggi." },
  { "en": "Apa Itu Dioda IN4148?", "id": "Dioda Sinyal Kecil, Kaca." },
  { "en": "Apa Itu Dioda Zener 5V?", "id": "Penstabil Tegangan, Lima Volt." },
  { "en": "Apa Itu LED 5mm Merah?", "id": "Lampu Indikator, Warna Merah." },
  { "en": "Apa Itu LED 5mm Hijau?", "id": "Lampu Indikator, Warna Hijau." },
  { "en": "Apa Itu Transistor BC547?", "id": "Transistor NPN, Umum Daya Kecil." },
  { "en": "Apa Itu Transistor BC557?", "id": "Transistor PNP, Umum Daya Kecil." },
  { "en": "Apa Itu IC 555?", "id": "Chip Timer, Kaki Delapan." },
  { "en": "Apa Itu IC 7805?", "id": "Regulator Tegangan, Output 5 Volt." },
  { "en": "Apa Itu IC 7812?", "id": "Regulator Tegangan, Output 12 Volt." },
  { "en": "Apa Itu Baterai 9V?", "id": "Baterai Kotak, Untuk Multimeter." },
  { "en": "Apa Itu Baterai AA?", "id": "Baterai Jam Dinding, Standar." },
  { "en": "Apa Itu Baterai AAA?", "id": "Baterai Remote, Ukuran Kecil." },
  { "en": "Apa Itu Baterai 18650?", "id": "Baterai Lithium, Isi Ulang." },
  { "en": "Apa Itu Holder Baterai?", "id": "Kotak Wadah, Tempat Baterai." },
  { "en": "Apa Itu Kancing Baterai 9V?", "id": "Kabel Konektor, Baterai Kotak." },
  { "en": "Apa Itu Breadboard?", "id": "Papan Rangkaian, Tanpa Solder." },
  { "en": "Apa Itu PCB Polos?", "id": "Papan Tembaga, Belum Dilarutkan." },
  { "en": "Apa Itu PCB Lubang?", "id": "Papan Siap Pakai, Banyak Lubang." },
  { "en": "Apa Itu Ferri Chloride?", "id": "Bubuk Pelarut, Tembaga PCB." },
  { "en": "Apa Itu Spidol Permanen?", "id": "Alat Gambar Jalur, Di PCB." },
  { "en": "Apa Itu Bor PCB?", "id": "Alat Lubang, Kaki Komponen." },
  { "en": "Apa Itu Adaptor 12V?", "id": "Sumber Daya, Dua Belas Volt." },
  { "en": "Apa Itu Adaptor 5V?", "id": "Sumber Daya, Lima Volt." },
  { "en": "Apa Itu Jack DC Male?", "id": "Colokan Adaptor, Jantan." },
  { "en": "Apa Itu Jack DC Female?", "id": "Lubang Colokan, Adaptor Betina." },
  { "en": "Apa Itu Kipas DC?", "id": "Pendingin Alat, Arus Searah." },
  { "en": "Apa Itu Grill Kipas?", "id": "Jaring Besi, Pelindung Baling-Baling." },
  { "en": "Apa Itu Heatsink?", "id": "Aluminium Pendingin, Komponen Panas." },
  { "en": "Apa Itu Thermal Paste?", "id": "Krim Penghantar Panas, Putih." },
  { "en": "Apa Itu Resistor 330K?", "id": "Hambatan Tiga Ratus, Tiga Puluh Ribu." },
  { "en": "Apa Itu Resistor 560K?", "id": "Hambatan Lima Ratus, Enam Puluh Ribu." },
  { "en": "Apa Itu Resistor 820K?", "id": "Hambatan Delapan Ratus, Dua Puluh Ribu." },
  { "en": "Apa Itu Resistor 1.2M?", "id": "Hambatan Satu Koma, Dua Juta Ohm." },
  { "en": "Apa Itu Resistor 2.2M?", "id": "Hambatan Dua Koma, Dua Juta Ohm." },
  { "en": "Apa Itu Resistor 4.7M?", "id": "Hambatan Empat Koma, Tujuh Juta Ohm." },
  { "en": "Apa Itu Resistor 10M?", "id": "Hambatan Sepuluh Juta Ohm." },
  { "en": "Apa Kode Kapasitor 1000pF?", "id": "Kode Angka 102." },
  { "en": "Apa Kode Kapasitor 0.1uF?", "id": "Kode Angka 104." },
  { "en": "Apa Kode Kapasitor 0.01uF?", "id": "Kode Angka 103." },
  { "en": "Apa Tegangan Kerja LED Putih?", "id": "Sekitar 3 Volt, Sampai 3.4 Volt." },
  { "en": "Apa Tegangan Kerja LED Merah?", "id": "Sekitar 1.8 Volt, Sampai 2 Volt." },
  { "en": "Apa Tegangan Kerja LED Biru?", "id": "Sekitar 3 Volt, Sampai 3.2 Volt." },
  { "en": "Apa Tegangan Kerja LED Hijau?", "id": "Sekitar 2 Volt, Sampai 3 Volt." },
  { "en": "Apa Tegangan Kerja LED Kuning?", "id": "Sekitar 2 Volt, Sampai 2.2 Volt." },
  { "en": "Apa Fungsi Dioda Pada Relay?", "id": "Pengaman Arus Balik, Flyback Diode." },
  { "en": "Apa Arah Arus Transistor NPN?", "id": "Mengalir Dari Kolektor, Ke Emitor." },
  { "en": "Apa Arah Arus Transistor PNP?", "id": "Mengalir Dari Emitor, Ke Kolektor." },
  { "en": "Apa Itu Lilitan Primer Trafo?", "id": "Lilitan Input, Dari Sumber Tegangan." },
  { "en": "Apa Itu Lilitan Sekunder Trafo?", "id": "Lilitan Output, Menuju Ke Beban." },
  { "en": "Apa Itu Trafo Step Up?", "id": "Lilitan Sekunder Lebih Banyak, Dari Primer." },
  { "en": "Apa Itu Trafo Step Down?", "id": "Lilitan Primer Lebih Banyak, Dari Sekunder." },
  { "en": "Apa Itu Sekering 250mA?", "id": "Pengaman Arus, Seperempat Ampere." },
  { "en": "Apa Itu Sekering 500mA?", "id": "Pengaman Arus, Setengah Ampere." },
  { "en": "Apa Itu Sekering 2A?", "id": "Pengaman Arus, Dua Ampere." },
  { "en": "Apa Itu Sekering 3A?", "id": "Pengaman Arus, Tiga Ampere." },
  { "en": "Apa Itu Sekering 5A?", "id": "Pengaman Arus, Lima Ampere." },
  { "en": "Apa Itu Sekering 10A?", "id": "Pengaman Arus, Sepuluh Ampere." },
  { "en": "Apa Itu Slow Blow Fuse?", "id": "Sekering Putus Lambat, Tahan Lonjakan." },
  { "en": "Apa Itu Fast Blow Fuse?", "id": "Sekering Putus Cepat, Sangat Sensitif." },
  { "en": "Apa Itu Logika High?", "id": "Tegangan Mendekati VCC, Atau 5V." },
  { "en": "Apa Itu Logika Low?", "id": "Tegangan Mendekati Ground, Atau 0V." },
  { "en": "Apa Itu Floating State?", "id": "Kondisi Mengambang, Tidak Jelas." },
  { "en": "Apa Fungsi Resistor Pull Up?", "id": "Menarik Sinyal Ke VCC, Saat Terbuka." },
  { "en": "Apa Fungsi Resistor Pull Down?", "id": "Menarik Sinyal Ke Ground, Saat Terbuka." },
  { "en": "Apa Itu Koneksi Breadboard?", "id": "Vertikal Terhubung, Horizontal Power." },
  { "en": "Apa Itu Pelarut PCB?", "id": "Cairan Ferri Chloride, Atau HCL." },
  { "en": "Apa Ukuran Mata Bor PCB?", "id": "Umumnya 0.8mm, Hingga 1mm." },
  { "en": "Apa Daya Solder Standar?", "id": "40 Watt Cukup, Untuk Elektronik Dasar." },
  { "en": "Apa Itu Soldering Station?", "id": "Solder Dengan Suhu, Bisa Diatur." },
  { "en": "Apa Cara Pakai Penyedot Timah?", "id": "Tekan Plunger, Lalu Tekan Tombol." },
  { "en": "Apa Cara Pakai Solder Wick?", "id": "Tempel Dan Panaskan, Dengan Solder." },
  { "en": "Apa Fungsi Buzzer Multimeter?", "id": "Berbunyi Jika Hambatan, Sangat Rendah." },
  { "en": "Apa Cara Ukur Arus?", "id": "Alat Ukur Seri, Dengan Beban." },
  { "en": "Apa Cara Ukur Tegangan?", "id": "Alat Ukur Paralel, Dengan Beban." },
  { "en": "Apa Cara Ukur Hambatan?", "id": "Alat Ukur Paralel, Tanpa Tegangan." },
  { "en": "Apa Batas Tegangan Aman?", "id": "Di Bawah 50 Volt, AC Aman Sentuh." },
  { "en": "Apa Itu Frekuensi 60Hz?", "id": "Enam Puluh Siklus, Per Detik." },
  { "en": "Apa Itu Frekuensi 50Hz?", "id": "Lima Puluh Siklus, Per Detik." },
  { "en": "Apa Periode Gelombang 50Hz?", "id": "20 Milidetik." },
  { "en": "Apa Periode Gelombang 60Hz?", "id": "16.67 Milidetik." },
  { "en": "Apa Tegangan Max Dioda 1N4007?", "id": "Seribu Volt." },
  { "en": "Apa Tegangan Max Dioda 1N4002?", "id": "Seratus Volt." },
  { "en": "Apa Drop Tegangan Schottky?", "id": "0.2 Hingga 0.4 Volt." },
  { "en": "Apa Drop Tegangan Silikon?", "id": "0.6 Hingga 0.7 Volt." },
  { "en": "Apa Drop Tegangan Germanium?", "id": "0.2 Hingga 0.3 Volt." },
  { "en": "Apa Karakteristik LDR?", "id": "Hambatan Turun, Saat Terkena Cahaya." },
  { "en": "Apa Karakteristik NTC?", "id": "Hambatan Turun, Saat Suhu Panas." },
  { "en": "Apa Karakteristik PTC?", "id": "Hambatan Naik, Saat Suhu Panas." },
  { "en": "Apa Kaki Tengah Potensiometer?", "id": "Kaki Wiper, Atau Pengatur Output." },
  { "en": "Apa Rumus Kapasitor Seri?", "id": "1/Ct = 1/C1 + 1/C2." },
  { "en": "Apa Rumus Kapasitor Paralel?", "id": "Ct = C1 + C2." },
  { "en": "Apa Rumus Resistor Seri?", "id": "Rt = R1 + R2." },
  { "en": "Apa Rumus Resistor Paralel?", "id": "1/Rt = 1/R1 + 1/R2." },
  { "en": "Apa Bunyi Rumus Daya?", "id": "Daya Sama Dengan, Tegangan Kali Arus." },
  { "en": "Apa Bunyi Hukum Ohm?", "id": "Tegangan Sama Dengan, Arus Kali Hambatan." },
  { "en": "Apa Hukum Arus Kirchhoff?", "id": "Arus Masuk Sama Dengan, Arus Keluar." },
  { "en": "Apa Hukum Tegangan Kirchhoff?", "id": "Jumlah Tegangan Loop, Adalah Nol." },
  { "en": "Apa Sifat Baterai Seri?", "id": "Tegangan Bertambah, Kapasitas Tetap." },
  { "en": "Apa Sifat Baterai Paralel?", "id": "Kapasitas Bertambah, Tegangan Tetap." },
  { "en": "Apa Tegangan Baterai 18650?", "id": "Nominal 3.7 Volt." },
  { "en": "Apa Tegangan Baterai AA?", "id": "Nominal 1.5 Volt." },
  { "en": "Apa Itu Kancing Baterai 9V?", "id": "Konektor Jepit, Positif Dan Negatif." },
  { "en": "Apa Kontrol Kecepatan Motor DC?", "id": "Menggunakan PWM, Pulse Width Modulation." },
  { "en": "Apa Kontrol Arah Motor DC?", "id": "Membalik Polaritas, Tegangan Masukan." },
  { "en": "Apa Itu Kontak NC Relay?", "id": "Terhubung Saat, Relay Mati." },
  { "en": "Apa Itu Kontak NO Relay?", "id": "Terhubung Saat, Relay Hidup." },
  { "en": "Apa Itu Tegangan Koil Relay?", "id": "Tegangan Pemicu, Elektromagnet." },
  { "en": "Apa Itu Speaker 4 Ohm?", "id": "Beban Berat, Untuk Amplifier." },
  { "en": "Apa Itu Speaker 8 Ohm?", "id": "Beban Ringan, Standar Rumahan." },
  { "en": "Apa Itu Mikrofon Dinamik?", "id": "Tidak Perlu Baterai, Tahan Banting." },
  { "en": "Apa Itu Mikrofon Condenser?", "id": "Perlu Baterai, Lebih Sensitif." },
  { "en": "Apa Itu Jack Audio Mono?", "id": "Satu Cincin Hitam, Dua Kontak." },
  { "en": "Apa Itu Jack Audio Stereo?", "id": "Dua Cincin Hitam, Tiga Kontak." },
  { "en": "Apa Kabel RCA Kuning?", "id": "Kabel Sinyal Video, Komposit." },
  { "en": "Apa Kabel RCA Putih?", "id": "Kabel Audio Kiri, Mono." },
  { "en": "Apa Kabel RCA Merah?", "id": "Kabel Audio Kanan." },
  { "en": "Apa Fungsi Kabel HDMI?", "id": "Audio Video Digital, Resolusi Tinggi." },
  { "en": "Apa Fungsi Kabel VGA?", "id": "Video Analog, Untuk Monitor Lama." },
  { "en": "Apa Itu USB Type A?", "id": "Konektor Kotak Persegi, Standar Komputer." },
  { "en": "Apa Itu USB Type B?", "id": "Konektor Kotak Persegi, Standar Printer." },
  { "en": "Apa Itu USB Type C?", "id": "Konektor Lonjong Bolak-Balik, Standar Baru." },
  { "en": "Apa Itu Micro USB?", "id": "Konektor Kecil Pipih, Standar HP Lama." },
  { "en": "Apa Itu Lightning Connector?", "id": "Konektor Khusus, Produk Apple." },
  { "en": "Apa Itu Core Fiber Optik?", "id": "Inti Kaca, Pengantar Cahaya." },
  { "en": "Apa Itu Cladding Fiber Optik?", "id": "Pelindung Inti, Pemantul Cahaya." },
  { "en": "Apa Itu Kabel UTP Cat5?", "id": "Kecepatan Hingga, 100 Mbps." },
  { "en": "Apa Itu Kabel UTP Cat6?", "id": "Kecepatan Hingga, 1000 Mbps." },
  { "en": "Apa Itu Kabel Coaxial 75 Ohm?", "id": "Untuk Antena TV, Dan CCTV." },
  { "en": "Apa Itu Kabel Coaxial 50 Ohm?", "id": "Untuk Radio Komunikasi, Dan WiFi." },
  { "en": "Apa Itu Resistor Metal Film?", "id": "Resistor Biru, Toleransi 1 Persen." },
  { "en": "Apa Itu Resistor Carbon Film?", "id": "Resistor Krem, Toleransi 5 Persen." },
  { "en": "Apa Itu Resistor Wirewound?", "id": "Resistor Lilitan Kawat, Daya Besar." },
  { "en": "Apa Itu Resistor Fuse?", "id": "Resistor Sekaligus Sekering, Pengaman." },
  { "en": "Apa Itu Kapasitor Poliester?", "id": "Kapasitor Hijau, Tegangan Menengah." },
  { "en": "Apa Itu Kapasitor MKM?", "id": "Kapasitor Kotak, Kualitas Lebih Baik." },
  { "en": "Apa Itu Tegangan Kerja Kapasitor?", "id": "Batas Maksimum Voltase, Sebelum Rusak." },
  { "en": "Apa Itu Jack DC 2.1mm?", "id": "Ukuran Standar, Lubang Colokan Adaptor." },
  { "en": "Apa Itu Jack DC 2.5mm?", "id": "Ukuran Besar, Lubang Colokan Adaptor." },
  { "en": "Apa Itu Kabel Shielded Audio?", "id": "Kabel Dengan, Pelindung Ground Anyam." },
  { "en": "Apa Fungsi Ferit Bead Kabel?", "id": "Meredam Noise, Frekuensi Tinggi." },
  { "en": "Apa Cara Pakai Solder Wick?", "id": "Tempelkan Pada Timah, Lalu Panaskan." },
  { "en": "Apa Itu Lifted Pad?", "id": "Jalur Tembaga Terangkat, Akibat Panas." },
  { "en": "Apa Itu Dry Joint?", "id": "Sambungan Solder Kering, Tidak Nempel." },
  { "en": "Apa Itu Flux Rosin?", "id": "Getah Pinus, Pembersih Oksidasi Alami." },
  { "en": "Apa Itu Timah Eutectic?", "id": "Timah Cepat Beku, Tanpa Fase Lembek." },
  { "en": "Apa Itu Multimeter Analog Zero?", "id": "Kalibrasi Jarum, Ke Angka Nol." },
  { "en": "Apa Itu Kabel NYMHY?", "id": "Kabel Serabut Putih, Fleksibel." },
  { "en": "Apa Itu Kabel NYAF?", "id": "Kabel Serabut Tunggal, Panel Kontrol." },
  { "en": "Apa Itu Skun Ring M4?", "id": "Sepatu Kabel Bulat, Baut 4mm." },
  { "en": "Apa Itu Skun Ring M6?", "id": "Sepatu Kabel Bulat, Baut 6mm." },
  { "en": "Apa Itu Terminal Blok 12 Way?", "id": "Terminal Sambung, Dua Belas Lubang." },
  { "en": "Apa Itu Din Rail 35mm?", "id": "Rel Standar, Pemasangan MCB." },
  { "en": "Apa Itu MCB 1 Pole?", "id": "Pengaman Fasa, Satu Jalur." },
  { "en": "Apa Itu MCB 2 Pole?", "id": "Pengaman Fasa, Dan Netral." },
  { "en": "Apa Itu ELCB 30mA?", "id": "Sensitivitas Trip, Tiga Puluh Miliampere." },
  { "en": "Apa Itu Lampu Indikator RST?", "id": "Lampu Panel, Penanda Tiga Fasa." },
  { "en": "Apa Itu Volt Meter Analog?", "id": "Pengukur Tegangan, Sistem Jarum." },
  { "en": "Apa Itu Ampere Meter Analog?", "id": "Pengukur Arus, Sistem Jarum." },
  { "en": "Apa Itu Current Transformer 50/5A?", "id": "Trafo Arus, Rasio Lima Puluh Lima." },
  { "en": "Apa Itu Push Button NC?", "id": "Tombol Tekan, Normal Tertutup." },
  { "en": "Apa Itu Push Button NO?", "id": "Tombol Tekan, Normal Terbuka." },
  { "en": "Apa Itu Selector Switch 3 Posisi?", "id": "Sakelar Putar, Kiri Tengah Kanan." },
  { "en": "Apa Itu Emergency Stop Button?", "id": "Tombol Darurat, Kunci Saat Ditekan." },
  { "en": "Apa Itu Dudukan Kabel Ties?", "id": "Tempelan Kabel Ties, Di Dinding." },
  { "en": "Apa Itu Spiral Wrap?", "id": "Pelindung Kabel, Lilitan Plastik." },
  { "en": "Apa Itu Grommet Karet?", "id": "Pelindung Kabel, Lubang Box Besi." },
  { "en": "Apa Itu Baut JP M3?", "id": "Baut Kepala Bulat, Obeng Plus." },
  { "en": "Apa Itu Baut JF M3?", "id": "Baut Kepala Rata, Obeng Plus." },
  { "en": "Apa Itu Spacer PCB 1cm?", "id": "Tiang PCB, Tinggi Satu Senti." },
  { "en": "Apa Itu Spacer PCB 2cm?", "id": "Tiang PCB, Tinggi Dua Senti." },
  { "en": "Apa Itu Kipas 12V 8cm?", "id": "Pendingin Ukuran, Delapan Senti." },
  { "en": "Apa Itu Grill Kipas 8cm?", "id": "Jaring Pelindung, Kipas Delapan Senti." },
  { "en": "Apa Itu Fuse Kaca 20mm?", "id": "Sekering Tabung, Panjang Dua Senti." },
  { "en": "Apa Itu Fuse Kaca 30mm?", "id": "Sekering Tabung, Panjang Tiga Senti." },
  { "en": "Apa Itu Fuse Holder Panel?", "id": "Rumah Sekering, Pasang Di Box." },
  { "en": "Apa Itu Toggle Switch 2 Posisi?", "id": "Sakelar Tuas, On Dan Off." },
  { "en": "Apa Itu Toggle Switch 3 Posisi?", "id": "Sakelar Tuas, On Off On." },
  { "en": "Apa Itu Rocker Switch Neon?", "id": "Sakelar Ada Lampu, Saat Nyala." },
  { "en": "Apa Itu Micro Switch Limit?", "id": "Sakelar Batas, Dengan Lengan Plat." },
  { "en": "Apa Itu Kabel Power AC Angka 8?", "id": "Kabel Listrik, Radio Lubang Dua." },
  { "en": "Apa Itu Kabel Power AC CPU?", "id": "Kabel Listrik, Komputer Lubang Tiga." },
  { "en": "Apa Itu Adaptor 12V 2A?", "id": "Catu Daya, Dua Puluh Empat Watt." },
  { "en": "Apa Itu Adaptor 12V 10A?", "id": "Catu Daya Jaring, 120 Watt." },
  { "en": "Apa Itu Jack DC Male?", "id": "Colokan Power, Ke Alat Elektronik." },
  { "en": "Apa Itu Jack DC Female Panel?", "id": "Lubang Power, Pasang Di Box." },
  { "en": "Apa Itu IC 4017?", "id": "Penghitung Desimal, Lampu Berjalan." },
  { "en": "Apa Itu IC 555?", "id": "Pewaktu, Pembangkit Pulsa Kotak." },
  { "en": "Apa Itu Transistor BC547?", "id": "Transistor NPN, Penguat Sinyal Kecil." },
  { "en": "Apa Itu Transistor TIP31?", "id": "Transistor NPN, Daya Menengah." },
  { "en": "Apa Itu Transistor TIP41?", "id": "Transistor NPN, Daya Menengah." },
  { "en": "Apa Itu Transistor 2N3055?", "id": "Transistor Power, Kemasan Logam Jengkol." },
  { "en": "Apa Itu Heatsink Sirip?", "id": "Pendingin Aluminium, Banyak Lembaran." },
  { "en": "Apa Itu Isolator Mika?", "id": "Penyekat Listrik, Transistor Dan Heatsink." },
  { "en": "Apa Itu Ring Isolator Baut?", "id": "Cincin Plastik, Baut Transistor." },
  { "en": "Apa Itu Thermal Grease?", "id": "Pasta Pendingin, Abu-Abu Atau Putih." },
  { "en": "Apa Itu Resistor 5 Watt?", "id": "Resistor Kotak Putih, Daya Besar." },
  { "en": "Apa Itu Resistor 1/4 Watt?", "id": "Resistor Biasa, Gelang Warna." },
  { "en": "Apa Itu Dioda 1N4148?", "id": "Dioda Kaca, Sinyal Kecepatan Tinggi." },
  { "en": "Apa Itu Dioda Zener 12V?", "id": "Penstabil Tegangan, Dua Belas Volt." },
  { "en": "Apa Itu LED Super Bright?", "id": "Lampu Indikator, Cahaya Sangat Terang." },
  { "en": "Apa Itu LED HPL 1 Watt?", "id": "High Power LED, Perlu Pendingin." },
  { "en": "Apa Itu Driver LED?", "id": "Catu Daya, Arus Konstan LED." },
  { "en": "Apa Itu Lensa LED HPL?", "id": "Pemusat Cahaya, Lampu Daya Tinggi." },
  { "en": "Apa Itu PCB Matrix?", "id": "Papan Lubang, Jalur Kotak-Kotak." },
  { "en": "Apa Itu Timah Solder 0.8mm?", "id": "Kawat Timah, Ukuran Standar." },
  { "en": "Apa Itu Solder 40W?", "id": "Pemanas Timah, Untuk Elektronik Ringan." },
  { "en": "Apa Itu Solder 60W?", "id": "Pemanas Timah, Lebih Cepat Panas." },
  { "en": "Apa Itu Tang Potong Plato?", "id": "Tang Biru, Potong Kaki Komponen." },
  { "en": "Apa Itu Pinset Vetus ST-11?", "id": "Pinset Lurus, Ujung Sangat Runcing." },
  { "en": "Apa Itu Pinset Vetus ST-15?", "id": "Pinset Bengkok, Ujung Sangat Runcing." },
  { "en": "Apa Itu Obeng Set 31 in 1?", "id": "Satu Gagang, Tiga Puluh Mata." },
  { "en": "Apa Itu Multimeter Digital DT830?", "id": "Alat Ukur, Murah Untuk Pemula." },
  { "en": "Apa Itu Kabel Probe Jarum?", "id": "Kabel Multimeter, Ujung Sangat Lancip." },
  { "en": "Apa Itu Baterai Li-Ion 18650?", "id": "Baterai Laptop, Tegangan 3.7 Volt." },
  { "en": "Apa Itu Holder Baterai 1 Slot?", "id": "Tempat Satu Baterai, 18650." },
  { "en": "Apa Itu Modul TP4056?", "id": "Charger Baterai Lithium, Dengan Proteksi." },
  { "en": "Apa Itu Modul XL6009?", "id": "Penaik Tegangan DC, Adjustable." },
  { "en": "Apa Itu Modul LM2596?", "id": "Penurun Tegangan DC, Adjustable." },
  { "en": "Apa Itu Sensor DHT11?", "id": "Sensor Suhu, Dan Kelembapan Udara." },
  { "en": "Apa Itu Sensor Ultrasonik?", "id": "Pengukur Jarak, Gelombang Suara." },
  { "en": "Apa Itu Arduino Uno R3?", "id": "Mikrokontroler, Chip ATmega328P." },
  { "en": "Apa Itu Kabel USB Printer?", "id": "Kabel Data, Arduino Uno." },
  { "en": "Apa Itu Breadboard Mini?", "id": "Papan Percobaan, 170 Titik Lubang." },
  { "en": "Apa Itu Kabel Jumper Male-Male?", "id": "Penghubung Titik, Di Breadboard." },
  { "en": "Apa Itu LED Strip 12V?", "id": "Lampu Pita, Tiga Mata Potong." },
  { "en": "Apa Itu Adaptor 12V 5A?", "id": "Power Supply, Lampu LED Strip." },
  { "en": "Apa Itu Jack DC Female Baut?", "id": "Konektor Power, Tanpa Solder." },
  { "en": "Apa Itu Sakelar On-Off Kecil?", "id": "Sakelar Hitam, Dua Kaki." },
  { "en": "Apa Itu Resistor 33 Ohm?", "id": "Hambatan Tiga Puluh Tiga Ohm." },
  { "en": "Apa Itu Resistor 56 Ohm?", "id": "Hambatan Lima Puluh Enam Ohm." },
  { "en": "Apa Itu Resistor 68 Ohm?", "id": "Hambatan Enam Puluh Delapan Ohm." },
  { "en": "Apa Itu Resistor 82 Ohm?", "id": "Hambatan Delapan Puluh Dua Ohm." },
  { "en": "Apa Itu Resistor 100K 1/2W?", "id": "Resistor Setengah Watt Seratus Ribu." },
  { "en": "Apa Itu Kapasitor Mylar 104?", "id": "Kapasitor Hijau Seratus Nano Farad." },
  { "en": "Apa Itu Kapasitor Mylar 473?", "id": "Kapasitor Hijau Empat Puluh Tujuh Nano." },
  { "en": "Apa Itu Elco 2200uF 25V?", "id": "Kapasitor Besar Dua Ribu Dua Ratus." },
  { "en": "Apa Itu Elco 3300uF 35V?", "id": "Kapasitor Besar Tiga Ribu Tiga Ratus." },
  { "en": "Apa Itu Dioda Bridge KBP206?", "id": "Penyearah Dua Ampere Enam Ratus Volt." },
  { "en": "Apa Itu Transistor IRFZ44N?", "id": "Mosfet N-Channel Daya Besar." },
  { "en": "Apa Itu Transistor IRF540?", "id": "Mosfet N-Channel Seratus Volt." },
  { "en": "Apa Itu IC L7805CV?", "id": "Regulator Lima Volt Kemasan TO-220." },
  { "en": "Apa Itu IC L7812CV?", "id": "Regulator Dua Belas Volt TO-220." },
  { "en": "Apa Fungsi Heatsink TO-220?", "id": "Pendingin Standar Untuk Transistor Mosfet." },
  { "en": "Apa Fungsi Isolator Mika?", "id": "Penyekat Listrik Transistor Dan Heatsink." },
  { "en": "Apa Itu Baut M3 x 10mm?", "id": "Sekrup Kecil Panjang Satu Senti." },
  { "en": "Apa Itu Mur M3?", "id": "Pengunci Baut Ukuran Tiga Mili." },
  { "en": "Apa Itu Ring Plat M3?", "id": "Cincin Penguat Baut Tiga Mili." },
  { "en": "Apa Itu Spacer PCB 10mm?", "id": "Tiang Penyangga Papan Satu Senti." },
  { "en": "Apa Itu Terminal Blok 2 Pin?", "id": "Konektor Kabel Biru Dua Lubang." },
  { "en": "Apa Itu Terminal Blok 3 Pin?", "id": "Konektor Kabel Biru Tiga Lubang." },
  { "en": "Apa Itu Pin Header Male Lurus?", "id": "Deretan Jarum Tegak Lurus." },
  { "en": "Apa Itu Pin Header Male Bengkok?", "id": "Deretan Jarum Sudut Siku." },
  { "en": "Apa Itu Soket IC 8 Pin?", "id": "Dudukan Chip Kaki Delapan." },
  { "en": "Apa Itu Soket IC 14 Pin?", "id": "Dudukan Chip Kaki Empat Belas." },
  { "en": "Apa Itu Soket IC 16 Pin?", "id": "Dudukan Chip Kaki Enam Belas." },
  { "en": "Apa Itu Kabel Jumper Male Female?", "id": "Kabel Tusuk Ke Lubang Breadboard." },
  { "en": "Apa Itu Kabel Jumper Female Female?", "id": "Kabel Lubang Ke Lubang Breadboard." },
  { "en": "Apa Itu Box Hitam X1?", "id": "Kotak Plastik Ukuran Paling Kecil." },
  { "en": "Apa Itu Box Hitam X5?", "id": "Kotak Plastik Ukuran Paling Besar." },
  { "en": "Apa Itu Switch Push On Off?", "id": "Sakelar Tekan Mengunci Kotak Kecil." },
  { "en": "Apa Itu Switch Toggle SPDT?", "id": "Sakelar Tuas Tiga Kaki." },
  { "en": "Apa Itu Switch Toggle DPDT?", "id": "Sakelar Tuas Enam Kaki." },
  { "en": "Apa Itu Potensiometer 10K Mono?", "id": "Resistor Putar Satu Kanal." },
  { "en": "Apa Itu Potensiometer 50K Stereo?", "id": "Resistor Putar Dua Kanal." },
  { "en": "Apa Fungsi Knob Potensiometer?", "id": "Tutup Plastik Putaran Resistor." },
  { "en": "Apa Itu LED 3mm Merah?", "id": "Lampu Indikator Kecil Warna Merah." },
  { "en": "Apa Itu LED 3mm Hijau?", "id": "Lampu Indikator Kecil Warna Hijau." },
  { "en": "Apa Itu LED 3mm Kuning?", "id": "Lampu Indikator Kecil Warna Kuning." },
  { "en": "Apa Itu LED 5mm RGB?", "id": "Lampu Tiga Warna Satu Benda." },
  { "en": "Apa Itu Batu Baterai 9V?", "id": "Sumber Daya Kotak Multimeter." },
  { "en": "Apa Itu Kancing Baterai 9V?", "id": "Konektor Kabel Baterai Kotak." },
  { "en": "Apa Itu Holder Baterai AAx2?", "id": "Tempat Dua Baterai Tiga Volt." },
  { "en": "Apa Itu Holder Baterai AAx4?", "id": "Tempat Empat Baterai Enam Volt." },
  { "en": "Apa Itu Alat Solder 40W?", "id": "Pemanas Timah Daya Rendah." },
  { "en": "Apa Itu Alat Solder 60W?", "id": "Pemanas Timah Daya Sedang." },
  { "en": "Apa Fungsi Spons Pembersih?", "id": "Busa Basah Pembersih Ujung Solder." },
  { "en": "Apa Fungsi Penyedot Timah?", "id": "Alat Hisap Sisa Timah Cair." },
  { "en": "Apa Fungsi Tang Potong Kabel?", "id": "Alat Pemotong Kawat Tembaga." },
  { "en": "Apa Fungsi Tang Kupas Kabel?", "id": "Alat Pengupas Isolasi Kabel." },
  { "en": "Apa Fungsi Tang Lancip?", "id": "Alat Penjepit Komponen Kecil." },
  { "en": "Apa Fungsi Obeng Plus Kecil?", "id": "Pembuka Baut Kembang Ukuran Kecil." },
  { "en": "Apa Fungsi Obeng Minus Kecil?", "id": "Pembuka Baut Pipih Ukuran Kecil." },
  { "en": "Apa Itu Multimeter Digital?", "id": "Alat Ukur Listrik Layar Angka." },
  { "en": "Apa Itu Kabel Probe Multimeter?", "id": "Kabel Ukur Merah Dan Hitam." },
  { "en": "Apa Fungsi Tespen Listrik?", "id": "Detektor Tegangan Fasa AC." },
  { "en": "Apa Itu Isolasi Bakar 3mm?", "id": "Pelindung Sambungan Kabel Kecil." },
  { "en": "Apa Itu Isolasi Bakar 5mm?", "id": "Pelindung Sambungan Kabel Sedang." },
  { "en": "Apa Itu Kabel Ties 20cm?", "id": "Pengikat Kabel Sedang Putih." },
  { "en": "Apa Itu PCB Polos 10x20?", "id": "Papan Tembaga Ukuran Sedang." },
  { "en": "Apa Itu Pelarut Ferri Chloride?", "id": "Bubuk Pengikis Tembaga PCB." },
  { "en": "Apa Fungsi Spidol Permanen?", "id": "Penanda Jalur PCB Tahan Air." },
  { "en": "Apa Itu Bor Mini PCB?", "id": "Alat Lubang Papan Rangkaian." },
  { "en": "Apa Itu Mata Bor 0.8mm?", "id": "Ukuran Lubang Kaki Resistor." },
  { "en": "Apa Itu Mata Bor 1.0mm?", "id": "Ukuran Lubang Kaki Dioda Besar." },
  { "en": "Apa Itu Adaptor 12V 1A?", "id": "Catu Daya Dua Belas Watt." },
  { "en": "Apa Itu Adaptor 12V 2A?", "id": "Catu Daya Dua Puluh Empat." },
  { "en": "Apa Itu Jack DC Male?", "id": "Colokan Power Ke Alat Elektronik." },
  { "en": "Apa Itu Jack DC Female?", "id": "Lubang Power Pada Box Alat." },
  { "en": "Apa Itu Sakelar Lampu Gantung?", "id": "Pemutus Arus Pada Kabel Lampu." },
  { "en": "Apa Itu Steker Gepeng?", "id": "Colokan Listrik Pipih Tanpa Ground." },
  { "en": "Apa Itu Steker Arde?", "id": "Colokan Listrik Bulat Dengan Ground." },
  { "en": "Apa Itu Lampu LED 5 Watt?", "id": "Penerangan Hemat Energi Kecil." },
  { "en": "Apa Itu Lampu LED 9 Watt?", "id": "Penerangan Hemat Energi Sedang." },
  { "en": "Apa Itu Fitting Lampu E27?", "id": "Dudukan Bohlam Ulir Standar." },
  { "en": "Apa Itu Kabel NYM 2x1.5?", "id": "Kabel Putih Isi Dua Kawat." },
  { "en": "Apa Itu Kabel NYM 3x1.5?", "id": "Kabel Putih Isi Tiga Kawat." },
  { "en": "Apa Itu Klem Kabel No 10?", "id": "Paku Pengikat Kabel Sedang." },
  { "en": "Apa Itu Klem Kabel No 12?", "id": "Paku Pengikat Kabel Besar." },
  { "en": "Apa Itu Isolasi Listrik Hitam?", "id": "Selotip PVC Pembungkus Sambungan." },
  { "en": "Apa Itu Box MCB 2 Grup?", "id": "Kotak Pelindung Dua Breaker." },
  { "en": "Apa Itu Box MCB 4 Grup?", "id": "Kotak Pelindung Empat Breaker." },
  { "en": "Apa Itu Kipas DC 12V 4cm?", "id": "Pendingin Kecil Peralatan Elektronik." },
  { "en": "Apa Itu Kipas DC 12V 8cm?", "id": "Pendingin Sedang Peralatan Elektronik." },
  { "en": "Apa Itu Grill Kipas 8cm?", "id": "Jaring Besi Pelindung Kipas." },
  { "en": "Apa Itu Kabel Audio RCA 2?", "id": "Kabel Merah Putih Stereo." },
  { "en": "Apa Itu Kabel Audio RCA 3?", "id": "Kabel Merah Putih Kuning Video." },
  { "en": "Apa Itu Konektor BNC Drat?", "id": "Konektor CCTV Tanpa Crimping." },
  { "en": "Apa Itu Konektor F Drat?", "id": "Konektor Antena TV Parabola." },
  { "en": "Apa Itu Splitter Antena TV?", "id": "Pembagi Sinyal Satu Ke Dua." },
  { "en": "Apa Itu Booster Antena TV?", "id": "Penguat Sinyal Televisi UHF." },
  { "en": "Apa Itu Remote TV Universal?", "id": "Pengendali TV Segala Merek." },
  { "en": "Apa Itu Resistor 1K 1Watt?", "id": "Resistor Satu Kilo, Daya Satu Watt." },
  { "en": "Apa Itu Resistor 10 Ohm 5Watt?", "id": "Resistor Kapur, Sepuluh Ohm." },
  { "en": "Apa Itu Kapasitor 100nF 275V?", "id": "Kapasitor X2, Penekan Gangguan." },
  { "en": "Apa Itu Induktor 100uH?", "id": "Kumparan Seratus, Mikro Henry." },
  { "en": "Apa Itu Induktor 330uH?", "id": "Kumparan Tiga Ratus, Tiga Puluh." },
  { "en": "Apa Itu Ferit Bead?", "id": "Induktor Penghilang Noise, Frekuensi Tinggi." },
  { "en": "Apa Itu Dioda 1N5819?", "id": "Dioda Schottky, Satu Ampere." },
  { "en": "Apa Itu Dioda 1N5822?", "id": "Dioda Schottky, Tiga Ampere." },
  { "en": "Apa Itu Transistor BD139?", "id": "Transistor NPN, Daya Menengah." },
  { "en": "Apa Itu Transistor BD140?", "id": "Transistor PNP, Daya Menengah." },
  { "en": "Apa Itu IC Regulator 7905?", "id": "Penstabil Tegangan, Negatif Lima Volt." },
  { "en": "Apa Itu IC Regulator 7912?", "id": "Penstabil Tegangan, Negatif Dua Belas." },
  { "en": "Apa Itu Soket IC 28 Pin?", "id": "Dudukan Chip, Lebar Dua Puluh Delapan." },
  { "en": "Apa Itu Kabel SATA Data?", "id": "Kabel Data, Harddisk Komputer." },
  { "en": "Apa Itu Kabel SATA Power?", "id": "Kabel Daya, Harddisk Komputer." },
  { "en": "Apa Itu Konektor Molex 4 Pin?", "id": "Konektor Power, Kipas Komputer Lama." },
  { "en": "Apa Itu Konektor ATX 24 Pin?", "id": "Konektor Power, Motherboard Komputer." },
  { "en": "Apa Itu Konektor CPU 4 Pin?", "id": "Konektor Daya, Prosesor Komputer." },
  { "en": "Apa Itu Konektor PCIe 6 Pin?", "id": "Konektor Daya, Kartu Grafis." },
  { "en": "Apa Itu Kabel VGA Male-Male?", "id": "Kabel Monitor, Komputer Ke Layar." },
  { "en": "Apa Itu Kabel HDMI 1.5 Meter?", "id": "Kabel Video Digital, Panjang Standar." },
  { "en": "Apa Itu Kabel Audio AUX?", "id": "Kabel Jack 3.5mm, Stereo." },
  { "en": "Apa Itu Kabel Fiber Patch Cord?", "id": "Kabel Optik, Penghubung Perangkat Jaringan." },
  { "en": "Apa Itu Tang Crimping RJ45?", "id": "Alat Pasang, Kepala Kabel LAN." },
  { "en": "Apa Itu Tang Crimping Skun?", "id": "Alat Jepit, Terminal Kabel Listrik." },
  { "en": "Apa Itu Obeng Presisi Bintang?", "id": "Obeng Kecil, Kepala Segi Enam." },
  { "en": "Apa Itu Obeng Presisi Y?", "id": "Obeng Kecil, Kepala Cabang Tiga." },
  { "en": "Apa Itu Pinset ESD Lurus?", "id": "Alat Capit, Anti Listrik Statis." },
  { "en": "Apa Itu Pinset ESD Bengkok?", "id": "Alat Capit Sudut, Anti Statis." },
  { "en": "Apa Itu Kaca Pembesar Lampu?", "id": "Lensa Pembesar, Dengan Penerangan LED." },
  { "en": "Apa Itu Flux Pasta Solder?", "id": "Krim Pelapis, Agar Timah Nempel." },
  { "en": "Apa Itu Timah Solder 60/40?", "id": "Komposisi Timah, Enam Puluh Persen." },
  { "en": "Apa Itu Multimeter Skala Buzzer?", "id": "Mode Cek Sambungan, Dengan Suara." },
  { "en": "Apa Itu Multimeter Skala Diode?", "id": "Mode Cek Tegangan, Jatuh Dioda." },
  { "en": "Apa Itu Multimeter Skala hFE?", "id": "Mode Cek Penguatan, Transistor Bipolar." },
  { "en": "Apa Itu Baterai CR2032?", "id": "Baterai Kancing, Tegangan Tiga Volt." },
  { "en": "Apa Itu Baterai CR2025?", "id": "Baterai Kancing, Lebih Tipis." },
  { "en": "Apa Itu Baterai LR44?", "id": "Baterai Kancing, Tegangan 1.5 Volt." },
  { "en": "Apa Itu Kotak Baterai 2xAA?", "id": "Wadah Dua Baterai, Tiga Volt." },
  { "en": "Apa Itu Kotak Baterai 3xAA?", "id": "Wadah Tiga Baterai, Empat Koma Lima." },
  { "en": "Apa Itu Kancing Baterai 9V?", "id": "Konektor Kabel, Baterai Kotak." },
  { "en": "Apa Itu Sakelar Push On Segi?", "id": "Tombol Tekan, Kotak Warna Merah." },
  { "en": "Apa Itu Sakelar Push On Bulat?", "id": "Tombol Tekan, Lingkaran Warna Warni." },
  { "en": "Apa Itu Sakelar Toggle 3 Pin?", "id": "Sakelar Tuas, Satu Induk Dua Anak." },
  { "en": "Apa Itu Sakelar Toggle 6 Pin?", "id": "Sakelar Tuas, Dua Induk Empat Anak." },
  { "en": "Apa Itu Lampu Pilot 220V?", "id": "Indikator Panel, Langsung Listrik PLN." },
  { "en": "Apa Itu Lampu Pilot 24V?", "id": "Indikator Panel, Tegangan DC." },
  { "en": "Apa Itu Buzzer 12V?", "id": "Alarm Suara, Tegangan Dua Belas." },
  { "en": "Apa Itu Buzzer 220V?", "id": "Alarm Suara, Tegangan Listrik PLN." },
  { "en": "Apa Itu Terminal Blok 12 Pole?", "id": "Konektor Kabel, Dua Belas Sambungan." },
  { "en": "Apa Itu Kabel Ties 100mm?", "id": "Pengikat Kabel, Panjang Sepuluh Senti." },
  { "en": "Apa Itu Kabel Ties 200mm?", "id": "Pengikat Kabel, Panjang Dua Puluh Senti." },
  { "en": "Apa Itu Spiral Wrap 6mm?", "id": "Pelindung Kabel, Diameter Enam Mili." },
  { "en": "Apa Itu Spiral Wrap 10mm?", "id": "Pelindung Kabel, Diameter Sepuluh Mili." },
  { "en": "Apa Itu Skun Garpu Merah?", "id": "Sepatu Kabel U, Ukuran Kabel Kecil." },
  { "en": "Apa Itu Skun Garpu Biru?", "id": "Sepatu Kabel U, Ukuran Kabel Sedang." },
  { "en": "Apa Itu Skun Garpu Kuning?", "id": "Sepatu Kabel U, Ukuran Kabel Besar." },
  { "en": "Apa Itu Skun Ring Merah?", "id": "Sepatu Kabel Bulat, Ukuran Kecil." },
  { "en": "Apa Itu Skun Ring Biru?", "id": "Sepatu Kabel Bulat, Ukuran Sedang." },
  { "en": "Apa Itu Skun Ring Kuning?", "id": "Sepatu Kabel Bulat, Ukuran Besar." },
  { "en": "Apa Itu Fuse Kaca 2A?", "id": "Sekering Tabung, Dua Ampere." },
  { "en": "Apa Itu Fuse Kaca 5A?", "id": "Sekering Tabung, Lima Ampere." },
  { "en": "Apa Itu Fuse Holder Kabel?", "id": "Rumah Sekering, Gantung Di Kabel." },
  { "en": "Apa Itu Stop Kontak 2 Lubang?", "id": "Terminal Listrik, Dua Colokan." },
  { "en": "Apa Itu Stop Kontak 3 Lubang?", "id": "Terminal Listrik, Tiga Colokan." },
  { "en": "Apa Itu Steker Arde Lurus?", "id": "Colokan Listrik, Standar Rumahan." },
  { "en": "Apa Itu Steker Arde Bengkok?", "id": "Colokan Listrik, Bentuk L." },
  { "en": "Apa Itu Steker Switch?", "id": "Colokan Listrik, Dengan Sakelar On-Off." },
  { "en": "Apa Itu Fitting E27 Gantung?", "id": "Dudukan Lampu, Kabel Dari Atas." },
  { "en": "Apa Itu Fitting E27 Tempel?", "id": "Dudukan Lampu, Baut Ke Plafon." },
  { "en": "Apa Itu MCB 1 Phase 4A?", "id": "Pengaman Listrik, 900 Volt Ampere." },
  { "en": "Apa Itu MCB 1 Phase 6A?", "id": "Pengaman Listrik, 1300 Volt Ampere." },
  { "en": "Apa Itu MCB 1 Phase 10A?", "id": "Pengaman Listrik, 2200 Volt Ampere." },
  { "en": "Apa Itu Box MCB 2 Grup?", "id": "Kotak Pelindung, Dua Buah MCB." },
  { "en": "Apa Itu Box MCB 4 Grup?", "id": "Kotak Pelindung, Empat Buah MCB." },
  { "en": "Apa Itu Klem Kabel No 9?", "id": "Paku Kabel, Ukuran Sembilan Mili." },
  { "en": "Apa Itu Klem Kabel No 10?", "id": "Paku Kabel, Ukuran Sepuluh Mili." },
  { "en": "Apa Itu Klem Kabel No 12?", "id": "Paku Kabel, Ukuran Dua Belas Mili." },
  { "en": "Apa Itu Pipa Conduit 20mm?", "id": "Pipa Pelindung Kabel, Standar Rumah." },
  { "en": "Apa Itu Klem Pipa Omega?", "id": "Pengikat Pipa Conduit, Ke Tembok." },
  { "en": "Apa Itu T-Dus Putih?", "id": "Kotak Cabang Pipa, Warna Putih." },
  { "en": "Apa Itu Inbow Dus Hitam?", "id": "Mangkok Sakelar, Tanam Tembok." },
  { "en": "Apa Itu Trafo 1A Non-CT?", "id": "Trafo Satu Ampere, Nol Dan Tegangan." },
  { "en": "Apa Itu Trafo 2A Non-CT?", "id": "Trafo Dua Ampere, Nol Dan Tegangan." },
  { "en": "Apa Itu Trafo 3A Non-CT?", "id": "Trafo Tiga Ampere, Nol Dan Tegangan." },
  { "en": "Apa Itu Trafo 5A Non-CT?", "id": "Trafo Lima Ampere, Nol Dan Tegangan." },
  { "en": "Apa Itu Adaptor 12V 1A?", "id": "Catu Daya, Dua Belas Watt." },
  { "en": "Apa Itu Adaptor 12V 3A?", "id": "Catu Daya, Tiga Puluh Enam Watt." },
  { "en": "Apa Itu Adaptor 12V 5A?", "id": "Catu Daya, Enam Puluh Watt." },
  { "en": "Apa Itu Kipas DC 8cm?", "id": "Pendingin Ukuran, Delapan Senti." },
  { "en": "Apa Itu Kipas DC 12cm?", "id": "Pendingin Ukuran, Dua Belas Senti." },
  { "en": "Apa Itu Grill Kipas 8cm?", "id": "Pelindung Jari, Kipas Delapan Senti." },
  { "en": "Apa Itu Grill Kipas 12cm?", "id": "Pelindung Jari, Kipas Dua Belas." },
  { "en": "Apa Itu Baut Kipas?", "id": "Sekrup Panjang, Pengikat Kipas Pendingin." },
  { "en": "Apa Itu Mur Kipas?", "id": "Pengunci Baut, Kipas Pendingin." },
  { "en": "Apa Itu Dioda 1N5399?", "id": "Penyearah Satu Setengah Ampere." },
  { "en": "Apa Itu Transistor TIP122?", "id": "Transistor NPN Darlington, Daya Menengah." },
  { "en": "Apa Itu Transistor TIP127?", "id": "Transistor PNP Darlington, Daya Menengah." },
  { "en": "Apa Itu IC LM386?", "id": "Penguat Audio Kecil, Low Voltage." },
  { "en": "Apa Itu IC LM324?", "id": "Empat Op-Amp, Dalam Satu Chip." },
  { "en": "Apa Itu Modul Joystick?", "id": "Pengendali Gerakan, Dua Sumbu Analog." },
  { "en": "Apa Itu Keypad Membran 4x4?", "id": "Tombol Matriks, Tipis Dan Fleksibel." },
  { "en": "Apa Itu Servo SG90?", "id": "Motor Servo Biru, Ukuran Mikro." },
  { "en": "Apa Itu Servo MG995?", "id": "Motor Servo Besar, Gear Logam." },
  { "en": "Apa Itu Sensor Gas MQ-2?", "id": "Sensor Deteksi, Asap Dan Gas." },
  { "en": "Apa Itu Sensor Hujan?", "id": "Pendeteksi Tetesan Air, Pada Papan." },
  { "en": "Apa Itu Sensor Suhu DS18B20?", "id": "Sensor Suhu Digital, Tahan Air." },
  { "en": "Apa Itu Kabel USB Mini?", "id": "Kabel Data, Perangkat Lama Tebal." },
  { "en": "Apa Itu Kabel Audio 2.5mm?", "id": "Jack Audio Kecil, Ponsel Lama." },
  { "en": "Apa Itu Kabel Optik Toslink?", "id": "Kabel Audio Digital, Serat Optik." },
  { "en": "Apa Itu Tang Crimping RJ11?", "id": "Alat Pasang, Kepala Kabel Telepon." },
  { "en": "Apa Itu Tang Crimping Coaxial?", "id": "Alat Pasang, Konektor Antena TV." },
  { "en": "Apa Itu Obeng Pentalobe?", "id": "Obeng Bintang Lima, Produk Apple." },
  { "en": "Apa Itu Flux Pen?", "id": "Cairan Solder, Bentuk Spidol Praktis." },
  { "en": "Apa Itu Kawat Jumper Perak?", "id": "Kawat Tembaga, Lapis Perak Mengkilap." },
  { "en": "Apa Itu Mata Solder Tembaga?", "id": "Ujung Solder, Penghantar Panas Baik." },
  { "en": "Apa Itu Box Panel 30x40?", "id": "Kotak Listrik, Ukuran Sedang Dinding." },
  { "en": "Apa Itu Kunci Panel Push?", "id": "Kunci Pintu Box, Model Tekan." },
  { "en": "Apa Itu Pilot Lamp Volt?", "id": "Lampu Indikator, Dengan Layar Tegangan." },
  { "en": "Apa Itu Pilot Lamp Ampere?", "id": "Lampu Indikator, Dengan Layar Arus." },
  { "en": "Apa Itu Kabel NYM 2x2.5?", "id": "Kabel Putih, Isi Dua Besar." },
  { "en": "Apa Itu Kabel NYM 3x2.5?", "id": "Kabel Putih, Isi Tiga Besar." },
  { "en": "Apa Itu Kabel NYY 2x1.5?", "id": "Kabel Tanah, Isi Dua Kecil." },
  { "en": "Apa Itu Kabel NYY 3x1.5?", "id": "Kabel Tanah, Isi Tiga Kecil." },
  { "en": "Apa Itu Klem Pipa 20mm?", "id": "Pengikat Pipa Conduit, Ke Tembok." },
  { "en": "Apa Itu Sock Pipa 20mm?", "id": "Sambungan Lurus, Pipa Listrik." },
  { "en": "Apa Itu Elbow Pipa 20mm?", "id": "Sambungan Siku, Pipa Listrik." },
  { "en": "Apa Itu T-Dus Cabang 3?", "id": "Kotak Simpang, Tiga Arah Pipa." },
  { "en": "Apa Itu Cross-Dus Cabang 4?", "id": "Kotak Simpang, Empat Arah Pipa." },
  { "en": "Apa Itu Inbow Dus Kotak?", "id": "Wadah Sakelar, Tanam Tembok Persegi." },
  { "en": "Apa Itu Steker Arde L?", "id": "Colokan Listrik, Bentuk Siku." },
  { "en": "Apa Itu Stop Kontak 6 Lubang?", "id": "Terminal Listrik, Enam Colokan." },
  { "en": "Apa Itu Lampu Bohlam 5 Watt?", "id": "Lampu Pijar, Daya Lima Watt." },
  { "en": "Apa Itu Lampu Bohlam 10 Watt?", "id": "Lampu Pijar, Daya Sepuluh Watt." },
  { "en": "Apa Itu Lampu LED 3 Watt?", "id": "Lampu Hemat, Daya Tiga Watt." },
  { "en": "Apa Itu Lampu LED 7 Watt?", "id": "Lampu Hemat, Daya Tujuh Watt." },
  { "en": "Apa Itu Fitting E14?", "id": "Dudukan Lampu, Ulir Sedang Kulkas." },
  { "en": "Apa Itu Baterai 14500?", "id": "Baterai Lithium, Ukuran Seperti AA." },
  { "en": "Apa Itu Baterai 10440?", "id": "Baterai Lithium, Ukuran Seperti AAA." },
  { "en": "Apa Itu Modul Step Down 3A?", "id": "Penurun Tegangan, Tiga Ampere LM2596." },
  { "en": "Apa Itu Modul Step Up 2A?", "id": "Penaik Tegangan, Dua Ampere MT3608." },
  { "en": "Apa Itu Modul Charger Micro USB?", "id": "Papan Cas, TP4056 Soket Micro." },
  { "en": "Apa Itu Modul Charger Type-C?", "id": "Papan Cas, TP4056 Soket Type-C." },
  { "en": "Apa Itu LCD 1602 Biru?", "id": "Layar Karakter, Latar Belakang Biru." },
  { "en": "Apa Itu LCD 1602 Hijau?", "id": "Layar Karakter, Latar Belakang Hijau." },
  { "en": "Apa Itu Kabel Pelangi 10 Jalur?", "id": "Kabel Pita, Sepuluh Warna Serabut." },
  { "en": "Apa Itu Kabel Pelangi 20 Jalur?", "id": "Kabel Pita, Dua Puluh Warna." },
  { "en": "Apa Itu Pin Header Bengkok?", "id": "Kaki Jarum, Sudut 90 Derajat." },
  { "en": "Apa Itu Terminal Blok 3 Pin?", "id": "Konektor Biru, Tiga Lubang Baut." },
  { "en": "Apa Itu Screw Terminal 5mm?", "id": "Jarak Antar Kaki, Lima Mili." },
  { "en": "Apa Itu Resistor Array?", "id": "Beberapa Resistor, Dalam Satu Paket." },
  { "en": "Apa Itu Dip Switch 8 Posisi?", "id": "Sakelar Geser, Delapan Kanal PCB." },
  { "en": "Apa Itu Buzzer 3V?", "id": "Alarm Suara, Tegangan Tiga Volt." },
  { "en": "Apa Itu Sakelar Limit Switch?", "id": "Sakelar Pembatas, Gerakan Mekanik." },
  { "en": "Apa Itu Sakelar Micro Switch?", "id": "Sakelar Kecil, Tombol Putih Kecil." },
  { "en": "Apa Itu Sakelar Slide 3 Pin?", "id": "Sakelar Geser, Tiga Kaki SPDT." },
  { "en": "Apa Itu Sakelar Slide 6 Pin?", "id": "Sakelar Geser, Enam Kaki DPDT." },
  { "en": "Apa Itu Jack DC Baut Female?", "id": "Lubang Power, Terminal Hijau." },
  { "en": "Apa Itu Jack DC Baut Male?", "id": "Colokan Power, Terminal Hijau." },
  { "en": "Apa Itu Adaptor 5V 1A?", "id": "Catu Daya, Lima Watt Standar." },
  { "en": "Apa Itu Adaptor 9V 1A?", "id": "Catu Daya, Sembilan Watt Arduino." },
  { "en": "Apa Itu Kipas 4cm 12V?", "id": "Pendingin Kecil, Arus Searah." },
  { "en": "Apa Itu Kipas 5cm 12V?", "id": "Pendingin Sedang, Arus Searah." },
  { "en": "Apa Itu Kipas 6cm 12V?" , "id": "Pendingin Tanggung, Arus Searah." },
  { "en": "Apa Itu Kipas 8cm 220V?", "id": "Pendingin Besar, Arus Bolak-Balik." },
  { "en": "Apa Itu Kipas 12cm 220V?", "id": "Pendingin Jumbo, Arus Bolak-Balik." },
  { "en": "Apa Itu Grill Kipas 4cm?", "id": "Jaring Besi, Pelindung Kipas Kecil." },
  { "en": "Apa Itu Grill Kipas 6cm?", "id": "Jaring Besi, Pelindung Kipas Tanggung." },
  { "en": "Apa Itu Kabel Ties Putih?", "id": "Pengikat Kabel, Warna Standar." },
  { "en": "Apa Itu Kabel Ties Hitam?", "id": "Pengikat Kabel, Tahan UV Matahari." },
  { "en": "Apa Itu Isolasi Kertas 1 Inci?", "id": "Selotip Masking, Lebar Satu Inci." },
  { "en": "Apa Itu Isolasi Bakar 2mm?", "id": "Pelindung Sambungan, Kabel Sangat Kecil." },
  { "en": "Apa Itu Isolasi Bakar 4mm?", "id": "Pelindung Sambungan, Kabel Audio Kecil." },
  { "en": "Apa Itu Isolasi Bakar 10mm?", "id": "Pelindung Sambungan, Kabel Power Tebal." },
  { "en": "Apa Itu Timah Pancing 1mm?", "id": "Timah Solder, Ukuran Agak Besar." },
  { "en": "Apa Itu Mata Bor 3mm?", "id": "Bor Lubang Baut, Ukuran M3." },
  { "en": "Apa Itu Mata Bor 4mm?", "id": "Bor Lubang Baut, Ukuran M4." },
  { "en": "Apa Itu Mata Bor 5mm?", "id": "Bor Lubang Baut, Ukuran M5." },
  { "en": "Apa Itu Baut JP M3x10?", "id": "Baut Kepala Bulat, Panjang 10mm." },
  { "en": "Apa Itu Baut JF M3x10?", "id": "Baut Kepala Rata, Panjang 10mm." },
  { "en": "Apa Itu Spacer Plastik?", "id": "Penyangga PCB, Bahan Putih Isolator." },
  { "en": "Apa Itu Spacer Logam?", "id": "Penyangga PCB, Bahan Kuningan Kuat." },
  { "en": "Apa Itu Heat Shrink 1mm?", "id": "Selongsong Bakar, Ukuran Satu Mili." },
  { "en": "Apa Itu Heat Shrink 2mm?", "id": "Selongsong Bakar, Ukuran Dua Mili." },
  { "en": "Apa Itu Heat Shrink 3mm?", "id": "Selongsong Bakar, Ukuran Tiga Mili." },
  { "en": "Apa Itu Heat Shrink 4mm?", "id": "Selongsong Bakar, Ukuran Empat Mili." },
  { "en": "Apa Itu Heat Shrink 5mm?", "id": "Selongsong Bakar, Ukuran Lima Mili." },
  { "en": "Apa Itu Heat Shrink 6mm?", "id": "Selongsong Bakar, Ukuran Enam Mili." },
  { "en": "Apa Itu Heat Shrink 8mm?", "id": "Selongsong Bakar, Ukuran Delapan Mili." },
  { "en": "Apa Itu Heat Shrink 10mm?", "id": "Selongsong Bakar, Ukuran Sepuluh Mili." },
  { "en": "Apa Itu Heat Shrink 20mm?", "id": "Selongsong Bakar, Ukuran Dua Puluh." },
  { "en": "Apa Itu Konektor XT60 Male?", "id": "Colokan Kuning, Jantan Arus Besar." },
  { "en": "Apa Itu Konektor XT60 Female?", "id": "Lubang Kuning, Betina Arus Besar." },
  { "en": "Apa Itu Konektor T-Dean Male?", "id": "Colokan Merah, Jantan Bentuk T." },
  { "en": "Apa Itu Konektor T-Dean Female?", "id": "Lubang Merah, Betina Bentuk T." },
  { "en": "Apa Itu Konektor USB Type-B?", "id": "Colokan Kabel Data, Untuk Printer." },
  { "en": "Apa Itu Konektor Mini USB?", "id": "Colokan Kabel Data, HP Jadul." },
  { "en": "Apa Itu Konektor Micro USB?", "id": "Colokan Kabel Data, Android Lama." },
  { "en": "Apa Itu Konektor USB Type-C?", "id": "Colokan Kabel Data, Android Baru." },
  { "en": "Apa Itu Soket AC Angka 8?", "id": "Lubang Kabel Power, Dua Pin." },
  { "en": "Apa Itu Soket AC Komputer?", "id": "Lubang Kabel Power, Tiga Pin." },
  { "en": "Apa Itu Sakelar Rocker 3 Pin?", "id": "Sakelar Lampu, Dengan Indikator Nyala." },
  { "en": "Apa Itu Sakelar Rocker 2 Pin?", "id": "Sakelar Standar, Tanpa Lampu Indikator." },
  { "en": "Apa Itu Tombol Tactile 2 Pin?", "id": "Tombol Tekan Kecil, Dua Kaki." },
  { "en": "Apa Itu Tombol Tactile 4 Pin?", "id": "Tombol Tekan Kecil, Empat Kaki." },
  { "en": "Apa Itu Tombol Mushroom?", "id": "Tombol Darurat, Kepala Jamur Merah." },
  { "en": "Apa Itu Kunci Kontak Panel?", "id": "Sakelar Putar, Menggunakan Anak Kunci." },
  { "en": "Apa Itu Penyedot Timah Plastik?", "id": "Alat Hisap Solder, Body Plastik." },
  { "en": "Apa Itu Penyedot Timah Aluminium?", "id": "Alat Hisap Solder, Body Logam." },
  { "en": "Apa Itu Tang Kupas Kabel Otomatis?", "id": "Alat Kelupas Kabel, Sekali Tekan." },
  { "en": "Apa Itu Tang Press Skun Hidrolik?", "id": "Alat Jepit Skun, Tenaga Minyak." },
  { "en": "Apa Itu Obeng Ketok Set?", "id": "Kumpulan Mata Obeng, Tahan Pukul." },
  { "en": "Apa Itu Lem Tembak 20 Watt?", "id": "Pemanas Lem Lilin, Ukuran Kecil." },
  { "en": "Apa Itu Lem Tembak 60 Watt?", "id": "Pemanas Lem Lilin, Ukuran Besar." },
  { "en": "Apa Itu Kabel Ties 150mm?", "id": "Pengikat Kabel, Panjang 15 Senti." },
  { "en": "Apa Itu Kabel Ties 250mm?", "id": "Pengikat Kabel, Panjang 25 Senti." },
  { "en": "Apa Itu Kabel Ties 300mm?", "id": "Pengikat Kabel, Panjang 30 Senti." },
  { "en": "Apa Itu Voltmeter Digital DC?", "id": "Layar Angka, Pengukur Tegangan DC." },
  { "en": "Apa Itu Amperemeter Digital DC?", "id": "Layar Angka, Pengukur Arus DC." },
  { "en": "Apa Itu Voltmeter AC Panel?", "id": "Layar Angka, Pengukur Tegangan PLN." },
  { "en": "Apa Itu Modul Step Up XL6009?", "id": "Penaik Tegangan, DC Arus Besar." },
  { "en": "Apa Itu Modul Step Down LM2596?", "id": "Penurun Tegangan, DC Arus Besar." },
  { "en": "Apa Itu Holder Baterai 1x18650?", "id": "Tempat Satu Baterai, Lithium Ion." },
  { "en": "Apa Itu Holder Baterai 2x18650?", "id": "Tempat Dua Baterai, Lithium Ion." },
  { "en": "Apa Itu Holder Baterai 3x18650?", "id": "Tempat Tiga Baterai, Lithium Ion." },
  { "en": "Apa Itu Holder Baterai 4x18650?", "id": "Tempat Empat Baterai, Lithium Ion." },
  { "en": "Apa Itu Fuse Kaca 0.5A?", "id": "Sekering Tabung, Setengah Ampere." },
  { "en": "Apa Itu Fuse Kaca 1A?", "id": "Sekering Tabung, Satu Ampere." },
  { "en": "Apa Itu Fuse Kaca 3A?", "id": "Sekering Tabung, Tiga Ampere." },
  { "en": "Apa Itu Fuse Kaca 10A?", "id": "Sekering Tabung, Sepuluh Ampere." },
  { "en": "Apa Itu Fuse Kaca 15A?", "id": "Sekering Tabung, Lima Belas Ampere." },
  { "en": "Apa Itu Fuse Holder Inline?", "id": "Rumah Sekering, Gantung Di Kabel." },
  { "en": "Apa Itu LED Strip 5050?", "id": "Lampu Pita, Chip LED Besar." },
  { "en": "Apa Itu LED Strip 3528?", "id": "Lampu Pita, Chip LED Kecil." },
  { "en": "Apa Itu LED Modul 3 Mata?", "id": "Blok Lampu, Tiga Titik LED." },
  { "en": "Apa Itu LED HPL 3 Watt?", "id": "High Power LED, Sangat Terang." },
  { "en": "Apa Itu Heatsink Star LED?", "id": "Plat Aluminium, Dudukan LED HPL." },
  { "en": "Apa Itu Pasta Solder (Lotfett)?", "id": "Lemak Pelapis, Agar Timah Nempel." },
  { "en": "Apa Itu Mata Solder Tembaga?", "id": "Ujung Solder, Penghantar Panas Cepat." },
  { "en": "Apa Itu Mata Solder Keramik?", "id": "Ujung Solder, Tahan Lama Awet." },
  { "en": "Apa Itu Flux Cair?", "id": "Cairan Bening, Pembersih Papan PCB." },
  { "en": "Apa Itu Thinner A?", "id": "Cairan Pelarut, Pembersih Sisa Flux." },
  { "en": "Apa Itu Kawat Email 0.1mm?", "id": "Kawat Tembaga, Sangat Halus." },
  { "en": "Apa Itu Kawat Email 0.5mm?", "id": "Kawat Tembaga, Ukuran Sedang." },
  { "en": "Apa Itu Kawat Email 1.0mm?", "id": "Kawat Tembaga, Ukuran Besar." },
  { "en": "Apa Itu Kawat Jumper PCB?", "id": "Kawat Perak, Penghubung Jalur PCB." },
  { "en": "Apa Itu Solder Wick 2mm?", "id": "Pita Tembaga, Penyerap Timah Kecil." },
  { "en": "Apa Itu Solder Wick 3mm?", "id": "Pita Tembaga, Penyerap Timah Besar." },
  { "en": "Apa Itu Tang Snap Ring?", "id": "Tang Pembuka, Ring Pengunci Poros." },
  { "en": "Apa Itu Tang Buaya Merah?", "id": "Penjepit Kabel, Kutub Positif." },
  { "en": "Apa Itu Tang Buaya Hitam?", "id": "Penjepit Kabel, Kutub Negatif." },
  { "en": "Apa Itu Kabel Audio 2x1.5?", "id": "Kabel Speaker, Ukuran Standar Rumahan." },
  { "en": "Apa Itu Kabel Audio 2x2.5?", "id": "Kabel Speaker, Ukuran Lapangan." },
  { "en": "Apa Itu Jack Banana Merah?", "id": "Colokan Speaker, Kutub Positif." },
  { "en": "Apa Itu Jack Banana Hitam?", "id": "Colokan Speaker, Kutub Negatif." },
  { "en": "Apa Itu Terminal Speaker Jepit?", "id": "Konektor Merah Hitam, Belakang Box." },
  { "en": "Apa Itu Terminal Speaker Putar?", "id": "Konektor Baut, Belakang Box Speaker." },
  { "en": "Apa Itu Trafo OTL?", "id": "Trafo Output, Amplifier Model Lama." },
  { "en": "Apa Itu Trafo Matching?", "id": "Trafo Penyesuai, Impedansi Speaker TOA." },
  { "en": "Apa Itu Corong TOA?", "id": "Speaker Horn, Pengeras Suara Masjid." },
  { "en": "Apa Itu Driver Unit TOA?", "id": "Mesin Suara, Di Belakang Corong." },
  { "en": "Apa Itu Spul Speaker?", "id": "Kumparan Kawat, Penggerak Daun Speaker." },
  { "en": "Apa Itu Daun Speaker?", "id": "Membran Kertas, Penghasil Getaran Suara." },
  { "en": "Apa Itu Magnet Speaker?", "id": "Logam Berani, Di Belakang Speaker." },
  { "en": "Apa Itu Box Speaker?", "id": "Kotak Kayu, Resonansi Suara Bass." },
  { "en": "Apa Itu Glass Wool?", "id": "Peredam Suara, Dalam Box Speaker." },
  { "en": "Apa Itu Ram Speaker?", "id": "Jaring Besi, Penutup Depan Speaker." },
  { "en": "Apa Itu Kaki Karet Box?", "id": "Alas Karet, Agar Box Stabil." },
  { "en": "Apa Itu Handle Box Speaker?", "id": "Pegangan Tangan, Untuk Angkat Box." },
  { "en": "Apa Itu Siku Box Speaker?", "id": "Pelindung Sudut, Kotak Speaker." },
  { "en": "Apa Itu Lem Kayu Fox?", "id": "Perekat Box Speaker, Bahan Kayu." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
