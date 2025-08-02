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


  { "en": "Apa itu YOLO?", "id": "Sistem deteksi objek real-time." },
  { "en": "Kepanjangan YOLO?", "id": "You Only Look Once." },
  { "en": "Tujuan utama YOLO?", "id": "Mendeteksi objek dalam gambar." },
  { "en": "Keunggulan utama YOLO?", "id": "Kecepatan deteksi sangat tinggi." },
  { "en": "Bagaimana YOLO memproses gambar?", "id": "Hanya dengan sekali lihat saja." },
  { "en": "Siapa pengembang asli YOLO?", "id": "Joseph Redmon dan rekan-rekannya." },
  { "en": "Apa itu bounding box?", "id": "Kotak yang menandai lokasi objek." },
  { "en": "Apa fungsi grid cell?", "id": "Membagi gambar menjadi beberapa bagian." },
  { "en": "Setiap grid cell memprediksi apa?", "id": "Bounding box dan probabilitas kelas." },
  { "en": "Apa itu confidence score?", "id": "Keyakinan ada objek dalam box." },
  { "en": "Apa itu class probability?", "id": "Probabilitas objek dari kelas tertentu." },
  { "en": "Apa singkatan dari 'IoU'?", "id": "Intersection over Union." },
  { "en": "Apa yang diukur IoU?", "id": "Tingkat tumpang tindih dua kotak." },
  { "en": "Apa fungsi Non-Max Suppression (NMS)?", "id": "Menghapus prediksi kotak yang tumpang tindih." },
  { "en": "YOLO termasuk jenis jaringan apa?", "id": "Convolutional Neural Network (CNN)." },
  { "en": "Apa nama arsitektur YOLOv1?", "id": "Darknet." },
  { "en": "Berapa FPS yang dicapai YOLOv1?", "id": "Sekitar 45 frame per detik." },
  { "en": "Kelemahan YOLO versi awal?", "id": "Sulit deteksi objek sangat kecil." },
  { "en": "Apa itu 'anchor boxes'?", "id": "Box referensi dengan ukuran tertentu." },
  { "en": "Kapan anchor boxes diperkenalkan?", "id": "Sejak versi YOLOv2." },
  { "en": "Apa nama lain YOLOv2?", "id": "YOLO9000." },
  { "en": "Mengapa disebut YOLO9000?", "id": "Mampu mendeteksi lebih 9000 kelas." },
  { "en": "Peningkatan utama di YOLOv3?", "id": "Deteksi pada tiga skala berbeda." },
  { "en": "Apa fungsi deteksi multi-skala?", "id": "Mendeteksi objek besar dan kecil." },
  { "en": "Jaringan backbone di YOLOv3?", "id": "Darknet-53." },
  { "en": "Apa itu 'backbone' model?", "id": "Bagian ekstraksi fitur utama." },
  { "en": "Apa itu 'neck' model?", "id": "Menghubungkan backbone dan head." },
  { "en": "Apa itu 'head' model?", "id": "Bagian yang melakukan prediksi akhir." },
  { "en": "Siapa pengembang YOLOv4?", "id": "Alexey Bochkovskiy dan lainnya." },
  { "en": "Fitur baru di YOLOv4?", "id": "Bag of Freebies, Bag of Specials." },
  { "en": "Contoh 'Bag of Freebies'?", "id": "Augmentasi data seperti CutMix." },
  { "en": "Siapa yang merilis YOLOv5?", "id": "Ultralytics." },
  { "en": "Dalam bahasa apa YOLOv5 ditulis?", "id": "PyTorch." },
  { "en": "Dataset umum untuk training YOLO?", "id": "COCO (Common Objects in Context)." },
  { "en": "Apa itu file 'weights'?", "id": "Berisi parameter model yang terlatih." },
  { "en": "Apa itu file 'config'?", "id": "Mendefinisikan arsitektur model jaringan." },
  { "en": "Apa itu 'loss function'?", "id": "Mengukur error prediksi model." },
  { "en": "YOLO termasuk 'one-stage' atau 'two-stage'?", "id": "Detector satu tahap (one-stage)." },
  { "en": "Apa bedanya dengan R-CNN?", "id": "R-CNN adalah detector dua tahap." },
  { "en": "Mana yang lebih cepat, YOLO atau Faster R-CNN?", "id": "YOLO jauh lebih cepat." },
  { "en": "Apa output dari model YOLO?", "id": "Vektor berisi prediksi bounding box." },
  { "en": "Apa itu mAP?", "id": "Mean Average Precision, metrik akurasi." },
  { "en": "Bagaimana cara kerja training YOLO?", "id": "Dengan labeled images dan backpropagation." },
  { "en": "Apa itu 'labeled image'?", "id": "Gambar dengan anotasi bounding box." },
  { "en": "Perangkat keras apa yang ideal?", "id": "GPU dengan VRAM yang cukup." },
  { "en": "Apa itu 'inference'?", "id": "Proses menggunakan model untuk prediksi." },
  { "en": "Apa itu 'real-time' detection?", "id": "Deteksi objek secara langsung." },
  { "en": "Mengapa kecepatan penting dalam deteksi?", "id": "Untuk aplikasi video langsung." },
  { "en": "Contoh aplikasi YOLO?", "id": "Mobil otonom, pengawasan keamanan." },
  { "en": "Apa itu 'feature extraction'?", "id": "Proses mendapatkan fitur dari gambar." },
  { "en": "Lapisan apa yang melakukan feature extraction?", "id": "Lapisan konvolusi (convolutional layers)." },
  { "en": "Apa itu 'fully connected layer'?", "id": "Lapisan akhir untuk membuat prediksi." },
  { "en": "Bagaimana YOLO menangani objek tumpang tindih?", "id": "Menggunakan Non-Max Suppression (NMS)." },
  { "en": "Apakah YOLO bisa mendeteksi banyak objek?", "id": "Ya, bisa mendeteksi banyak objek." },
  { "en": "Apa itu 'objectness score'?", "id": "Sama dengan confidence score." },
  { "en": "Parameter bounding box apa saja?", "id": "Koordinat x, y, lebar, tinggi." },
  { "en": "Bagaimana koordinat (x,y) direpresentasikan?", "id": "Sebagai pusat dari bounding box." },
  { "en": "Apa itu 'width' dan 'height'?", "id": "Lebar dan tinggi bounding box." },
  { "en": "Resolusi input gambar mempengaruhi apa?", "id": "Akurasi dan kecepatan deteksi." },
  { "en": "Resolusi lebih tinggi berarti?", "id": "Lebih akurat tetapi lebih lambat." },
  { "en": "Resolusi lebih rendah berarti?", "id": "Lebih cepat tetapi kurang akurat." },
  { "en": "Kerangka kerja (framework) populer untuk YOLO?", "id": "Darknet, PyTorch, dan TensorFlow." },
  { "en": "Apa itu 'pre-trained model'?", "id": "Model yang sudah dilatih sebelumnya." },
  { "en": "Keuntungan menggunakan pre-trained model?", "id": "Menghemat waktu dan sumber daya." },
  { "en": "Apa itu 'fine-tuning'?", "id": "Melatih ulang model untuk tugas spesifik." },
  { "en": "Kapan kita butuh fine-tuning?", "id": "Saat dataset kita berbeda signifikan." },
  { "en": "Apa itu 'batch size'?", "id": "Jumlah gambar diproses per iterasi." },
  { "en": "Apa itu 'epoch'?", "id": "Satu siklus training penuh." },
  { "en": "Apa itu 'learning rate'?", "id": "Ukuran langkah penyesuaian bobot." },
  { "en": "Bagaimana YOLO menangani berbagai rasio aspek?", "id": "Dengan menggunakan anchor boxes berbeda." },
  { "en": "Struktur YOLOv3 memiliki berapa 'head'?", "id": "Tiga head untuk tiga skala." },
  { "en": "Apa itu 'upsampling'?", "id": "Meningkatkan resolusi peta fitur." },
  { "en": "Mengapa upsampling penting di YOLO?", "id": "Membantu mendeteksi objek yang kecil." },
  { "en": "Bagaimana YOLO mengkodekan outputnya?", "id": "Sebagai sebuah tensor tiga dimensi." },
  { "en": "Dimensi tensor output merepresentasikan apa?", "id": "Grid, anchor box, dan prediksi." },
  { "en": "Masalah utama YOLOv1?", "id": "Lokalisasi objek yang kurang akurat." },
  { "en": "Apa itu 'Batch Normalization'?", "id": "Menstabilkan dan mempercepat proses training." },
  { "en": "Di versi mana Batch Normalization ditambahkan?", "id": "Diperkenalkan di YOLOv2." },
  { "en": "Apa itu 'leaky ReLU'?", "id": "Fungsi aktivasi yang digunakan YOLO." },
  { "en": "Mengapa pakai leaky ReLU?", "id": "Menghindari masalah 'dying ReLU'." },
  { "en": "Apa tantangan terbesar deteksi objek?", "id": "Variasi skala, pose, dan pencahayaan." },
  { "en": "Bagaimana YOLO mengatasi variasi skala?", "id": "Dengan prediksi di beberapa layer." },
  { "en": "YOLO adalah pendekatan berbasis 'regression' atau 'classification'?", "id": "Berbasis regresi untuk bounding box." },
  { "en": "Apakah YOLO sumber terbuka?", "id": "Ya, kodenya tersedia untuk publik." },
  { "en": "Apa itu 'CSPNet'?", "id": "Cross Stage Partial Network." },
  { "en": "Di mana CSPNet digunakan?", "id": "Sebagai backbone di YOLOv4." },
  { "en": "Apa itu 'PANet'?", "id": "Path Aggregation Network." },
  { "en": "Apa fungsi PANet di YOLO?", "id": "Sebagai 'neck' untuk agregasi fitur." },
  { "en": "Apa itu 'Spatial Pyramid Pooling'?", "id": "Membantu menangani berbagai ukuran input." },
  { "en": "Apakah YOLO perlu 'region proposal'?", "id": "Tidak, YOLO tidak memerlukannya." },
  { "en": "Apa itu 'data augmentation'?", "id": "Memperbanyak data training secara artifisial." },
  { "en": "Contoh data augmentation?", "id": "Memutar, memotong, mengubah warna gambar." },
  { "en": "Mengapa data augmentation penting?", "id": "Meningkatkan generalisasi model." },
  { "en": "Apakah versi YOLO terbaru selalu lebih baik?", "id": "Umumnya iya, tapi tergantung aplikasi." },
  { "en": "Komponen utama loss function YOLO?", "id": "Localization, confidence, dan classification loss." },
  { "en": "Apa itu 'localization loss'?", "id": "Error dalam prediksi posisi box." },
  { "en": "Apa itu 'confidence loss'?", "id": "Error dalam prediksi 'objectness'." },
  { "en": "Apa itu 'classification loss'?", "id": "Error dalam prediksi kelas objek." },
  { "en": "Apa itu 'transfer learning'?", "id": "Menggunakan model terlatih untuk tugas baru." },
  { "en": "YOLO cocok untuk platform apa?", "id": "Desktop, mobile, dan perangkat embedded." },
  { "en": "Bagaimana YOLO mengukur lebar box?", "id": "Relatif terhadap lebar gambar total." },
  { "en": "Bagaimana YOLO mengukur tinggi box?", "id": "Relatif terhadap tinggi gambar total." },
  { "en": "Apa itu 'grid sensitivity issue'?", "id": "Kesulitan deteksi objek di batas grid." },
  { "en": "Framework mana yang dipakai Darknet?", "id": "Ditulis dalam bahasa C dan CUDA." },
  { "en": "Apa itu 'YOLO-lite'?", "id": "Versi YOLO yang lebih ringan." },
  { "en": "Untuk apa YOLO-lite digunakan?", "id": "Perangkat dengan komputasi terbatas." },
  { "en": "Apa itu 'Mosaic augmentation'?", "id": "Menggabungkan empat gambar menjadi satu." },
  { "en": "Keuntungan augmentasi Mosaic?", "id": "Meningkatkan kemampuan deteksi objek kecil." },
  { "en": "Apa perbedaan utama YOLOv5 dan v4?", "id": "YOLOv5 menggunakan framework PyTorch." },
  { "en": "Apa itu 'anchor-free' detector?", "id": "Detektor tanpa anchor box pre-defined." },
  { "en": "Contoh detector anchor-free?", "id": "YOLOX, FCOS, atau CenterNet." },
  { "en": "Kelebihan pendekatan anchor-free?", "id": "Lebih sederhana dan seringkali lebih cepat." },
  { "en": "Siapa pengembang YOLOX?", "id": "Tim dari Megvii Technology." },
  { "en": "Apa itu 'decoupled head'?", "id": "Head terpisah untuk klasifikasi dan lokasi." },
  { "en": "Di mana decoupled head digunakan?", "id": "Diperkenalkan dalam arsitektur YOLOX." },
  { "en": "Apa itu 'SimOTA'?", "id": "Strategi pencocokan label dinamis." },
  { "en": "Siapa yang memperkenalkan YOLOv6?", "id": "Meituan, sebuah perusahaan teknologi China." },
  { "en": "Siapa pengembang YOLOv7?", "id": "Tim yang sama dengan YOLOv4." },
  { "en": "Inovasi utama di YOLOv7?", "id": "Extended efficient layer aggregation networks." },
  { "en": "Siapa yang membuat YOLOv8?", "id": "Ultralytics, sama seperti YOLOv5." },
  { "en": "Selain deteksi, apa kemampuan YOLOv8?", "id": "Segmentasi, klasifikasi, dan pelacakan pose." },
  { "en": "Apa itu 'instance segmentation'?", "id": "Mendeteksi dan memisahkan setiap objek." },
  { "en": "Bagaimana hasil segmentasi direpresentasikan?", "id": "Dengan sebuah 'mask' atau poligon." },
  { "en": "Apa itu 'false positive'?", "id": "Model salah mendeteksi adanya objek." },
  { "en": "Apa itu 'false negative'?", "id": "Model gagal mendeteksi objek ada." },
  { "en": "Tingkat IoU berapa yang dianggap 'baik'?", "id": "Biasanya di atas 0.5." },
  { "en": "Apa itu 'optimizer'?", "id": "Algoritma untuk update bobot model." },
  { "en": "Optimizer umum untuk YOLO?", "id": "Adam atau SGD (Stochastic Gradient Descent)." },
  { "en": "Apa itu 'learning rate schedule'?", "id": "Strategi mengubah learning rate." },
  { "en": "Mengapa learning rate perlu diubah?", "id": "Untuk training yang lebih stabil." },
  { "en": "Apa itu 'overfitting'?", "id": "Model terlalu hafal data training." },
  { "en": "Bagaimana cara menghindari overfitting?", "id": "Dengan augmentasi dan regularisasi." },
  { "en": "Apa itu 'underfitting'?", "id": "Model gagal belajar dari data." },
  { "en": "Bagaimana mengatasi underfitting?", "id": "Menambah kompleksitas model atau data." },
  { "en": "Apa itu 'FPN'?", "id": "Feature Pyramid Network." },
  { "en": "Fungsi utama FPN?", "id": "Menggabungkan fitur dari berbagai skala." },
  { "en": "Bagaimana cara kerja FPN?", "id": "Membangun piramida fitur top-down." },
  { "en": "Bagaimana PANet berbeda dari FPN?", "id": "Menambahkan jalur bottom-up tambahan." },
  { "en": "Apa itu 'activation function'?", "id": "Menentukan output dari sebuah neuron." },
  { "en": "Aktivasi apa yang dipakai YOLOv5?", "id": "SiLU (Sigmoid Linear Unit)." },
  { "en": "Apa itu 'model quantization'?", "id": "Mengurangi presisi bobot model." },
  { "en": "Tujuan kuantisasi model?", "id": "Mempercepat inference dan mengurangi ukuran." },
  { "en": "Apa itu 'TensorRT'?", "id": "Library NVIDIA untuk optimasi inference." },
  { "en": "Bagaimana TensorRT mempercepat YOLO?", "id": "Dengan optimasi layer dan kuantisasi." },
  { "en": "Dapatkah YOLO berjalan di CPU?", "id": "Bisa, tetapi jauh lebih lambat." },
  { "en": "Apa itu 'object tracking'?", "id": "Mendeteksi dan mengikuti objek." },
  { "en": "Bagaimana YOLO digunakan untuk tracking?", "id": "Dikombinasikan dengan algoritma seperti DeepSORT." },
  { "en": "Apa input untuk proses tracking?", "id": "Urutan frame video." },
  { "en": "Apa itu 'class-agnostic' NMS?", "id": "NMS yang tidak membedakan kelas." },
  { "en": "File anotasi umum?", "id": "Format XML atau TXT." },
  { "en": "Apa isi file anotasi TXT YOLO?", "id": "ID kelas dan koordinat box." },
  { "en": "Bagaimana koordinat dinormalisasi?", "id": "Dibagi dengan lebar dan tinggi gambar." },
  { "en": "Mengapa koordinat perlu dinormalisasi?", "id": "Agar independen dari ukuran gambar." },
  { "en": "Apa itu 'CIOU Loss'?", "id": "Variasi loss IoU yang lebih baik." },
  { "en": "Apa yang dipertimbangkan CIOU Loss?", "id": "Jarak pusat dan rasio aspek." },
  { "en": "Apakah YOLO bisa untuk gambar medis?", "id": "Ya, untuk deteksi tumor, sel." },
  { "en": "Apakah YOLO bisa untuk teks?", "id": "Ya, untuk deteksi plat nomor." },
  { "en": "Apa itu 'latency'?", "id": "Waktu yang dibutuhkan untuk satu prediksi." },
  { "en": "Apa itu 'throughput'?", "id": "Jumlah gambar diproses per detik." },
  { "en": "Bagaimana arsitektur YOLO berkembang?", "id": "Menjadi lebih efisien dan akurat." },
  { "en": "Apa itu 'hard-swish' activation?", "id": "Versi 'swish' yang lebih efisien." },
  { "en": "Apakah YOLO dapat dilatih dari nol?", "id": "Bisa, tapi butuh data besar." },
  { "en": "Apa itu 'label smoothing'?", "id": "Teknik regularisasi untuk klasifikasi." },
  { "en": "Bagaimana YOLO menangani pencahayaan buruk?", "id": "Dengan augmentasi data yang bervariasi." },
  { "en": "YOLOv5 punya berapa ukuran model?", "id": "N, S, M, L, X." },
  { "en": "Apa beda model S dan X?", "id": "Model X lebih besar dan akurat." },
  { "en": "Apa beda model N dan S?", "id": "Model N (nano) paling kecil." },
  { "en": "Mana yang dipilih untuk edge device?", "id": "Model kecil seperti Nano (N)." },
  { "en": "Mana yang dipilih untuk cloud server?", "id": "Model besar seperti Xtra-Large (X)." },
  { "en": "Apa itu 'dropout'?", "id": "Teknik regularisasi mematikan neuron acak." },
  { "en": "Apakah YOLO banyak menggunakan dropout?", "id": "Tidak terlalu, Batch Normalization lebih umum." },
  { "en": "Apa itu 'convolutional layer'?", "id": "Lapisan yang menerapkan filter (kernel)." },
  { "en": "Apa itu 'filter' atau 'kernel'?", "id": "Matriks kecil untuk deteksi fitur." },
  { "en": "Apa itu 'stride' dalam konvolusi?", "id": "Jumlah piksel pergeseran filter." },
  { "en": "Apa itu 'padding' dalam konvolusi?", "id": "Menambahkan piksel di tepi gambar." },
  { "en": "Tujuan padding?", "id": "Menjaga ukuran output dan informasi tepi." },
  { "en": "Apa itu 'pooling layer'?", "id": "Mengurangi dimensi spasial (downsampling)." },
  { "en": "Contoh pooling layer?", "id": "Max pooling atau average pooling." },
  { "en": "Fungsi max pooling?", "id": "Mengambil nilai maksimum dalam satu area." },
  { "en": "Apa itu 'feature map'?", "id": "Output dari sebuah convolutional layer." },
  { "en": "Bagaimana YOLO mendeteksi objek berotasi?", "id": "Dengan augmentasi dan dataset bervariasi." },
  { "en": "Apakah YOLO bisa untuk deteksi 3D?", "id": "Perlu modifikasi, bukan standar." },
  { "en": "Apa itu 'heatmap'?", "id": "Visualisasi area penting dalam gambar." },
  { "en": "Apa itu 'attention mechanism'?", "id": "Mekanisme untuk fokus pada fitur relevan." },
  { "en": "Apakah YOLO menggunakan attention?", "id": "Beberapa varian baru mulai menggunakannya." },
  { "en": "Apa itu 'knowledge distillation'?", "id": "Melatih model kecil dari model besar." },
  { "en": "Tujuan knowledge distillation?", "id": "Transfer 'pengetahuan' ke model efisien." },
  { "en": "YOLO adalah model 'supervised' atau 'unsupervised'?", "id": "Supervised, butuh data berlabel." },
  { "en": "Bisakah YOLO berjalan di browser?", "id": "Ya, dengan TensorFlow.js atau ONNX.js." },
  { "en": "Apa itu format 'ONNX'?", "id": "Format pertukaran model AI terbuka." },
  { "en": "Mengapa ONNX berguna untuk YOLO?", "id": "Memudahkan deployment di berbagai platform." },
  { "en": "Apa itu 'vanishing gradient problem'?", "id": "Gradien menjadi sangat kecil saat backpropagation." },
  { "en": "Apa itu 'exploding gradient problem'?", "id": "Gradien menjadi sangat besar (NaN)." },
  { "en": "Bagaimana Batch Normalization membantu gradien?", "id": "Menjaga distribusi aktivasi tetap stabil." },
  { "en": "Apa batasan utama YOLO?", "id": "Kesulitan pada objek sangat berdekatan." },
  { "en": "Masa depan deteksi objek?", "id": "Lebih cepat, akurat, dan efisien." },
  { "en": "Apa itu 'precision'?", "id": "Rasio deteksi benar dari total deteksi." },
  { "en": "Apa itu 'recall'?", "id": "Rasio deteksi benar dari total objek." },
  { "en": "Hubungan precision dan recall?", "id": "Seringkali bersifat trade-off (berkebalikan)." },
  { "en": "Apa itu 'F1-Score'?", "id": "Rata-rata harmonik precision dan recall." },
  { "en": "Apa itu 'validation set'?", "id": "Data untuk evaluasi selama training." },
  { "en": "Apa itu 'test set'?", "id": "Data untuk evaluasi final model." },
  { "en": "Mengapa butuh validation set?", "id": "Untuk memantau overfitting dan tuning." },
  { "en": "Apa itu 'class imbalance'?", "id": "Jumlah sampel antar kelas tidak seimbang." },
  { "en": "Dampak class imbalance?", "id": "Model cenderung bias ke kelas mayoritas." },
  { "en": "Bagaimana mengatasi class imbalance?", "id": "Dengan pembobotan loss atau augmentasi." },
  { "en": "Software populer untuk anotasi gambar?", "id": "LabelImg, CVAT, atau Roboflow." },
  { "en": "Apa itu file '.pt' atau '.pth'?", "id": "File bobot model dari PyTorch." },
  { "en": "Apa itu 'weight decay'?", "id": "Teknik regularisasi mencegah bobot besar." },
  { "en": "Apa itu 'momentum' dalam optimizer?", "id": "Membantu percepat konvergensi di arah benar." },
  { "en": "Apa fungsi 'SPPF'?", "id": "Versi cepat dari Spatial Pyramid Pooling." },
  { "en": "Di mana 'SPPF' digunakan?", "id": "Pada bagian neck di YOLOv5 keatas." },
  { "en": "Apa itu 'C3 module'?", "id": "Modul utama di arsitektur YOLOv5." },
  { "en": "Apa pengganti C3 di YOLOv8?", "id": "Modul C2f (C3 dengan 2 convolutions)." },
  { "en": "Apa itu 'ELAN' di YOLOv7?", "id": "Efficient Layer Aggregation Network." },
  { "en": "Apa itu 're-parameterization'?", "id": "Mengubah struktur model setelah training." },
  { "en": "Tujuan re-parameterization?", "id": "Mempercepat inference tanpa mengurangi akurasi." },
  { "en": "Model YOLO mana yang memakainya?", "id": "YOLOv6 dan YOLOv7." },
  { "en": "Apa itu 'zero-shot detection'?", "id": "Deteksi kelas yang tak pernah dilihat." },
  { "en": "Apakah YOLO bisa zero-shot?", "id": "Tidak secara default, butuh model khusus." },
  { "en": "Apa itu 'GIoU Loss'?", "id": "Generalized IoU, variasi dari IoU." },
  { "en": "Kelebihan GIoU dari IoU?", "id": "Memberi sinyal meski box tak tumpang tindih." },
  { "en": "Apa itu 'DIoU Loss'?", "id": "Distance IoU, perbaikan dari GIoU." },
  { "en": "Apa yang DIoU pertimbangkan?", "id": "Jarak antara pusat kedua box." },
  { "en": "Apa itu 'Roboflow'?", "id": "Platform untuk manajemen dataset dan model." },
  { "en": "Apa itu 'NVIDIA Jetson Nano'?", "id": "Komputer mini untuk aplikasi AI." },
  { "en": "Bisakah YOLO berjalan di Jetson Nano?", "id": "Ya, sangat umum digunakan." },
  { "en": "Bisakah YOLO berjalan di Raspberry Pi?", "id": "Bisa, tapi performanya sangat terbatas." },
  { "en": "Apa itu 'CoreML'?", "id": "Framework machine learning dari Apple." },
  { "en": "Bagaimana deploy YOLO di iOS?", "id": "Dengan mengkonversi model ke format CoreML." },
  { "en": "Apa itu 'TensorFlow Lite (TFLite)'?", "id": "Framework untuk deploy model di mobile." },
  { "en": "Apa itu 'post-processing'?", "id": "Langkah setelah inference, seperti NMS." },
  { "en": "Apa itu 'pre-processing'?", "id": "Persiapan gambar sebelum masuk model." },
  { "en": "Contoh pre-processing?", "id": "Resize gambar, normalisasi nilai piksel." },
  { "en": "Nilai piksel dinormalisasi ke rentang apa?", "id": "Biasanya antara 0 hingga 1." },
  { "en": "Bagaimana cara menormalisasi nilai piksel?", "id": "Membagi setiap nilai piksel dengan 255." },
  { "en": "Apa itu 'EMA'?", "id": "Exponential Moving Average untuk bobot model." },
  { "en": "Manfaat EMA dalam training?", "id": "Membuat training lebih stabil dan robust." },
  { "en": "Apa itu 'DenseNet'?", "id": "Arsitektur CNN dengan koneksi padat." },
  { "en": "Apa itu 'ResNet'?", "id": "Arsitektur dengan 'residual connections'." },
  { "en": "Fungsi 'residual connection'?", "id": "Memudahkan training jaringan yang sangat dalam." },
  { "en": "Apakah Darknet-53 menggunakan residual connections?", "id": "Ya, terinspirasi dari arsitektur ResNet." },
  { "en": "Apa itu 'training from scratch'?", "id": "Melatih model tanpa bobot pre-trained." },
  { "en": "Apa tantangan training dari nol?", "id": "Butuh dataset sangat besar dan lama." },
  { "en": "Apa itu 'learning rate warmup'?", "id": "Menaikkan LR perlahan di awal training." },
  { "en": "Tujuan LR warmup?", "id": "Menghindari ketidakstabilan di awal training." },
  { "en": "Apa itu 'cosine annealing schedule'?", "id": "Jadwal penurunan LR mengikuti kurva kosinus." },
  { "en": "Apa itu 'YOLO-NAS'?", "id": "Versi YOLO yang ditemukan oleh NAS." },
  { "en": "Apa singkatan 'NAS'?", "id": "Neural Architecture Search." },
  { "en": "Apa itu 'tiling' untuk inferensi?", "id": "Memotong gambar besar, deteksi per bagian." },
  { "en": "Kapan tiling digunakan?", "id": "Untuk gambar resolusi sangat tinggi." },
  { "en": "Apa itu 'ensemble' model?", "id": "Menggabungkan prediksi dari beberapa model." },
  { "en": "Tujuan ensemble model?", "id": "Meningkatkan akurasi dan keandalan prediksi." },
  { "en": "Apa itu 'Test-Time Augmentation (TTA)'?", "id": "Augmentasi gambar saat waktu inferensi." },
  { "en": "Tujuan TTA?", "id": "Meningkatkan akurasi dengan sedikit biaya komputasi." },
  { "en": "Format video apa yang didukung?", "id": "Hampir semua, seperti MP4, AVI." },
  { "en": "Bagaimana YOLO memproses video?", "id": "Frame demi frame secara berurutan." },
  { "en": "Apa itu 'bottleneck layer'?", "id": "Layer yang mengurangi jumlah fitur." },
  { "en": "Tujuan bottleneck layer?", "id": "Mengurangi komputasi dan jumlah parameter." },
  { "en": "Berapa jumlah kelas di COCO?", "id": "80 kelas objek yang berbeda." },
  { "en": "Berapa jumlah kelas di Pascal VOC?", "id": "20 kelas objek yang berbeda." },
  { "en": "Bagaimana cara menambah kelas baru?", "id": "Dengan melakukan fine-tuning pada dataset baru." },
  { "en": "Apa itu 'hyperparameter tuning'?", "id": "Proses mencari kombinasi hyperparameter terbaik." },
  { "en": "Contoh hyperparameter yang di-tune?", "id": "Learning rate, batch size, optimizer." },
  { "en": "Apa itu 'gradient'?", "id": "Menunjukkan arah perubahan loss function." },
  { "en": "Apa itu 'backpropagation'?", "id": "Algoritma menghitung gradien loss function." },
  { "en": "Apa itu 'aspect ratio'?", "id": "Rasio antara lebar dan tinggi." },
  { "en": "Bagaimana anchor box menangani rasio aspek?", "id": "Dengan mendefinisikan beberapa rasio aspek." },
  { "en": "Apa itu 'object permanence' dalam video?", "id": "Objek tetap ada meski tak terdeteksi." },
  { "en": "Bagaimana tracking membantu object permanence?", "id": "Dengan memprediksi posisi objek yang hilang." },
  { "en": "Apa itu 'IoU threshold' di NMS?", "id": "Batas tumpang tindih untuk menghapus box." },
  { "en": "Apa itu 'confidence threshold'?", "id": "Batas keyakinan untuk mempertimbangkan deteksi." },
  { "en": "Menaikkan confidence threshold akan?", "id": "Mengurangi false positive, menaikkan false negative." },
  { "en": "Menurunkan confidence threshold akan?", "id": "Menaikkan recall, mungkin juga false positive." },
  { "en": "Menaikkan IoU threshold NMS akan?", "id": "Menghasilkan lebih banyak box tumpang tindih." },
  { "en": "Menurunkan IoU threshold NMS akan?", "id": "Menghapus lebih banyak box tumpang tindih." },
  { "en": "Apa itu 'hard negative mining'?", "id": "Fokus training pada background yang salah." },
  { "en": "Apa itu 'YOLO-World'?", "id": "Model YOLO untuk open-vocabulary detection." },
  { "en": "Apa itu 'open-vocabulary detection'?", "id": "Mendeteksi objek berdasarkan deskripsi teks." },
  { "en": "Apakah YOLO dapat berjalan secara offline?", "id": "Ya, setelah model di-deploy." },
  { "en": "Apa itu 'edge computing'?", "id": "Pemrosesan data dekat sumber data." },
  { "en": "Mengapa YOLO cocok untuk edge computing?", "id": "Karena kecepatan dan efisiensinya tinggi." },
  { "en": "Apa itu 'Vision Transformer (ViT)'?", "id": "Arsitektur berbasis transformer untuk gambar." },
  { "en": "Bagaimana ViT berbeda dari CNN?", "id": "Memproses gambar sebagai urutan patch." },
  { "en": "Apakah ada YOLO berbasis transformer?", "id": "Ya, seperti model YOLOS." },
  { "en": "Kelebihan CNN untuk gambar?", "id": "Inductive bias spasial yang kuat." },
  { "en": "Apa itu 'flops'?", "id": "Floating point operations per second." },
  { "en": "Apa yang diukur oleh FLOPs?", "id": "Kompleksitas komputasi sebuah model." },
  { "en": "Model dengan FLOPs lebih rendah?", "id": "Biasanya lebih cepat dan efisien." },
  { "en": "Apa itu 'GFLOPs'?", "id": "Giga FLOPs (miliar FLOPs)." },
  { "en": "Apa itu 'model pruning'?", "id": "Menghapus bobot atau koneksi tidak penting." },
  { "en": "Tujuan pruning?", "id": "Membuat model lebih kecil dan cepat." },
  { "en": "Apakah YOLO dapat di-pruning?", "id": "Ya, ini adalah teknik optimasi umum." },
  { "en": "Apa itu 'label noise'?", "id": "Kesalahan atau ketidakakuratan dalam label." },
  { "en": "Dampak label noise?", "id": "Dapat menurunkan performa model secara signifikan." },
  { "en": "Apa itu 'AP50'?", "id": "Average Precision pada IoU 0.5." },
  { "en": "Apa itu 'AP75'?", "id": "Average Precision pada IoU 0.75." },
  { "en": "Apa arti 'AP@[.5:.95]'?", "id": "Rata-rata AP pada IoU 0.5-0.95." },
  { "en": "Metrik mana yang paling ketat?", "id": "AP@[.5:.95] atau AP75." },
  { "en": "Apa itu 'confusion matrix'?", "id": "Tabel visualisasi performa klasifikasi." },
  { "en": "Apa itu 'true positive' (TP)?", "id": "Deteksi benar dari objek yang ada." },
  { "en": "Apa itu 'true negative' (TN)?", "id": "Benar tidak mendeteksi objek absen." },
  { "en": "Apa itu 'EIoU Loss'?", "id": "Enhanced IoU, perbaikan dari CIoU." },
  { "en": "Pesaing utama arsitektur YOLO?", "id": "SSD (Single Shot MultiBox Detector)." },
  { "en": "Perbedaan utama YOLO dan SSD?", "id": "YOLO memakai grid, SSD default boxes." },
  { "en": "Apa itu 'RetinaNet'?", "id": "Detector one-stage dengan Focal Loss." },
  { "en": "Apa itu 'Focal Loss'?", "id": "Mengatasi class imbalance (easy vs hard)." },
  { "en": "Apa itu 'Copy-Paste augmentation'?", "id": "Menempelkan objek ke gambar lain." },
  { "en": "Apa itu 'Albumentations'?", "id": "Library Python untuk augmentasi gambar." },
  { "en": "Keunggulan Albumentations?", "id": "Sangat cepat dan punya banyak teknik." },
  { "en": "Apa itu 'half-precision' atau 'FP16'?", "id": "Menggunakan presisi 16-bit untuk angka." },
  { "en": "Keuntungan inferensi FP16?", "id": "Lebih cepat dan hemat VRAM GPU." },
  { "en": "Apa itu 'INT8 quantization'?", "id": "Menggunakan presisi integer 8-bit." },
  { "en": "Kapan INT8 quantization digunakan?", "id": "Untuk deployment di edge device." },
  { "en": "Apa itu 'unstructured pruning'?", "id": "Menghapus bobot individu secara acak." },
  { "en": "Apa itu 'structured pruning'?", "id": "Menghapus seluruh filter atau neuron." },
  { "en": "Mana yang lebih mudah diakselerasi?", "id": "Structured pruning lebih mudah." },
  { "en": "Pesan error 'CUDA out of memory'?", "id": "VRAM GPU tidak cukup menampung data." },
  { "en": "Solusi 'out of memory'?", "id": "Kurangi batch size atau resolusi gambar." },
  { "en": "Apa itu 'batch normalization folding'?", "id": "Menggabungkan layer BN ke Conv." },
  { "en": "Tujuan BN folding?", "id": "Mempercepat inferensi dengan mengurangi operasi." },
  { "en": "Apa itu 'SORT'?", "id": "Algoritma tracking objek yang simpel." },
  { "en": "Kepanjangan SORT?", "id": "Simple Online and Realtime Tracking." },
  { "en": "Bagaimana SORT bekerja?", "id": "Menggunakan filter Kalman dan Hungarian algorithm." },
  { "en": "Apa itu 'DeepSORT'?", "id": "Perbaikan dari SORT dengan fitur deep." },
  { "en": "Fitur apa yang ditambahkan DeepSORT?", "id": "Fitur penampilan untuk re-identifikasi." },
  { "en": "Apa itu 're-ID'?", "id": "Re-identification, mengenali kembali objek." },
  { "en": "Apa format anotasi Pascal VOC?", "id": "Menggunakan file XML per gambar." },
  { "en": "Apa format anotasi COCO?", "id": "Menggunakan satu file JSON besar." },
  { "en": "Mana format yang lebih modern?", "id": "Format COCO lebih fleksibel." },
  { "en": "Apa itu 'SAM'?", "id": "Spatial Attention Module." },
  { "en": "Fungsi SAM dalam CNN?", "id": "Membantu model fokus ke area penting." },
  { "en": "Apa itu 'channel attention'?", "id": "Membantu model fokus ke channel penting." },
  { "en": "Apa itu 'EfficientNet'?", "id": "Keluarga model dengan penskalaan efisien." },
  { "en": "Apakah EfficientNet bisa jadi backbone YOLO?", "id": "Ya, beberapa varian menggunakannya." },
  { "en": "Apa itu 'GhostNet'?", "id": "Arsitektur backbone yang sangat ringan." },
  { "en": "Tujuan GhostNet?", "id": "Mengurangi komputasi pada lapisan konvolusi." },
  { "en": "Apa itu 'hard-sigmoid'?", "id": "Aproksimasi fungsi sigmoid yang efisien." },
  { "en": "Apa itu 'memory-mapped file'?", "id": "Teknik efisien memuat data dari disk." },
  { "en": "Dapatkah YOLO mendeteksi di gambar thermal?", "id": "Ya, jika dilatih dengan data thermal." },
  { "en": "Dapatkah YOLO mendeteksi di citra satelit?", "id": "Ya, dengan fine-tuning yang sesuai." },
  { "en": "Apa itu 'sliding window'?", "id": "Pendekatan deteksi objek yang lama." },
  { "en": "Mengapa YOLO lebih baik dari sliding window?", "id": "Karena melihat gambar secara keseluruhan." },
  { "en": "Apa itu 'receptive field'?", "id": "Area di input yang dilihat neuron." },
  { "en": "Bagaimana receptive field membesar?", "id": "Dengan menumpuk lapisan konvolusi/pooling." },
  { "en": "Apa itu 'dilation' dalam konvolusi?", "id": "Memperbesar receptive field tanpa pooling." },
  { "en": "Apa itu 'image pyramid'?", "id": "Membuat beberapa versi skala gambar." },
  { "en": "Apa beda 'image pyramid' & 'feature pyramid'?", "id": "Feature pyramid lebih efisien." },
  { "en": "Apa itu 'WBF'?", "id": "Weighted Boxes Fusion." },
  { "en": "Fungsi WBF?", "id": "Alternatif NMS untuk menggabungkan box." },
  { "en": "Apa itu 'stochastic' dalam SGD?", "id": "Menggunakan subset data acak (batch)." },
  { "en": "Apa itu 'mini-batch'?", "id": "Sama dengan batch, subset data." },
  { "en": "Apa itu 'domain adaptation'?", "id": "Adaptasi model ke domain data baru." },
  { "en": "Contoh domain adaptation?", "id": "Adaptasi dari gambar siang ke malam." },
  { "en": "Apa itu 'self-supervised learning'?", "id": "Belajar dari data tanpa label manual." },
  { "en": "Apa itu 'pseudo-labeling'?", "id": "Memberi label otomatis ke data unlabeled." },
  { "en": "Bagaimana cara memilih ukuran input?", "id": "Trade-off antara kecepatan dan akurasi." },
  { "en": "Ukuran input umum untuk YOLO?", "id": "320, 416, atau 640 piksel." },
  { "en": "Apakah ukuran input harus persegi?", "id": "Tidak harus, tapi umumnya persegi." },
  { "en": "Apa itu 'letterboxing' atau 'padding'?", "id": "Menjaga rasio aspek saat resize." },
  { "en": "Mengapa letterboxing penting?", "id": "Mencegah distorsi bentuk objek." },
  { "en": "Apa itu 'reproducibility' dalam AI?", "id": "Kemampuan mendapatkan hasil yang sama persis." },
  { "en": "Bagaimana cara mencapai reproducibility?", "id": "Dengan mengatur 'random seeds'." },
  { "en": "Apa itu 'random seed'?", "id": "Nilai awal untuk generator angka acak." },
  { "en": "Apa itu 'headless' YOLO?", "id": "Hanya bagian backbone untuk ekstraksi fitur." },
  { "en": "Apa itu 'global average pooling'?", "id": "Menggantikan fully connected layer." },
  { "en": "Keuntungan global average pooling?", "id": "Mengurangi parameter dan overfitting." },
  { "en": "Apa itu 'model calibration'?", "id": "Menyesuaikan confidence score agar lebih akurat." },
  { "en": "Mengapa kalibrasi model penting?", "id": "Untuk aplikasi yang butuh kepercayaan tinggi." },
  { "en": "Apa itu 'adversarial attack'?", "id": "Input yang dirancang untuk menipu model." },
  { "en": "Apakah YOLO rentan terhadap adversarial attack?", "id": "Ya, seperti kebanyakan model deep learning." },
  { "en": "Apa itu 'model interpretability'?", "id": "Memahami mengapa model membuat prediksi." },
  { "en": "Teknik untuk interpretability?", "id": "Grad-CAM atau SHAP." },
  { "en": "Apa itu 'Grad-CAM'?", "id": "Membuat heatmap aktivasi dari gradien." },
  { "en": "Apa itu 'semantic segmentation'?", "id": "Memberi label kelas ke setiap piksel." },
  { "en": "Beda semantic & instance segmentation?", "id": "Instance membedakan antar objek sekelas." },
  { "en": "YOLOv8 mendukung segmentasi apa?", "id": "Instance segmentation." },
  { "en": "Apa itu 'panoptic segmentation'?", "id": "Gabungan semantic dan instance segmentation." },
  { "en": "Apa itu 'dynamic graph'?", "id": "Graf komputasi yang dibuat saat runtime." },
  { "en": "Framework mana yang memakai dynamic graph?", "id": "PyTorch." },
  { "en": "Apa itu 'static graph'?", "id": "Graf komputasi yang dibuat sebelum runtime." },
  { "en": "Framework mana yang memakai static graph?", "id": "TensorFlow (versi lama) dan Caffe." },
  { "en": "Keuntungan dynamic graph?", "id": "Lebih fleksibel untuk debugging dan riset." },
  { "en": "Keuntungan static graph?", "id": "Lebih mudah dioptimalkan untuk deployment." },
  { "en": "Apa itu 'JIT compilation'?", "id": "Just-In-Time compilation." },
  { "en": "Bagaimana JIT membantu model PyTorch?", "id": "Mengoptimalkan dan serialisasi model (TorchScript)." },
  { "en": "Apa itu 'TorchScript'?", "id": "Representasi model PyTorch yang bisa dioptimalkan." },
  { "en": "Apa itu 'convolutional kernel size'?", "id": "Ukuran filter, misal 3x3 atau 1x1." },
  { "en": "Fungsi konvolusi 1x1?", "id": "Mengurangi jumlah channel secara efisien." },
  { "en": "Apa itu 'depthwise separable convolution'?", "id": "Konvolusi yang lebih efisien." },
  { "en": "Bagaimana cara kerjanya?", "id": "Memisahkan operasi spasial dan channel." },
  { "en": "Di mana ini banyak digunakan?", "id": "Arsitektur model mobile seperti MobileNet." },
  { "en": "Apa itu 'label assignment'?", "id": "Proses mencocokkan ground truth ke anchor." },
  { "en": "Apa itu 'TAL'?", "id": "Task-Aligned Label Assignment." },
  { "en": "Di mana TAL digunakan?", "id": "Model seperti TOOD dan PP-YOLOE." },
  { "en": "Apa itu 'PP-YOLO'?", "id": "Versi YOLO dari PaddlePaddle (Baidu)." },
  { "en": "Apa itu 'active learning'?", "id": "Memilih data paling berguna untuk dilabeli." },
  { "en": "Tujuan active learning?", "id": "Mengurangi biaya anotasi data manual." },
  { "en": "Apa itu 'data-centric AI'?", "id": "Fokus pada peningkatan kualitas data." },
  { "en": "Mengapa kualitas data penting?", "id": "Data buruk menghasilkan model buruk." },
  { "en": "Apa itu 'TPU'?", "id": "Tensor Processing Unit, buatan Google." },
  { "en": "Fungsi utama TPU?", "id": "Akselerasi beban kerja machine learning." },
  { "en": "Apa itu 'VPU'?", "id": "Vision Processing Unit." },
  { "en": "Fungsi utama VPU?", "id": "Akselerasi tugas computer vision (CV)." },
  { "en": "Contoh VPU?", "id": "Intel Movidius Myriad X." },
  { "en": "Apa itu 'bias' dalam dataset AI?", "id": "Representasi data yang tidak seimbang." },
  { "en": "Contoh bias dalam deteksi wajah?", "id": "Akurasi lebih rendah pada etnis tertentu." },
  { "en": "Bagaimana mengurangi bias?", "id": "Dengan dataset yang lebih beragam." },
  { "en": "Apa itu 'yolo train'?", "id": "Perintah CLI untuk memulai training." },
  { "en": "Apa itu 'yolo predict'?", "id": "Perintah CLI untuk melakukan inferensi." },
  { "en": "Apa itu 'yolo val'?", "id": "Perintah CLI untuk validasi model." },
  { "en": "Apa itu 'yolo export'?", "id": "Perintah CLI untuk konversi format model." },
  { "en": "Apa isi folder 'runs/train'?", "id": "Hasil eksperimen training (bobot, log)." },
  { "en": "Apa file 'results.csv'?", "id": "Log metrik training per epoch." },
  { "en": "Apa beda 'best.pt' dan 'last.pt'?", "id": "Best.pt punya metrik validasi terbaik." },
  { "en": "Apa itu 'last.pt'?", "id": "Bobot model dari epoch terakhir." },
  { "en": "Apa itu 'inductive bias'?", "id": "Asumsi yang dibuat model tentang data." },
  { "en": "Inductive bias utama CNN?", "id": "Lokalitas spasial dan invarian translasi." },
  { "en": "Apa itu 'translational invariance'?", "id": "Objek terdeteksi di manapun posisinya." },
  { "en": "Apa itu 'translational equivariance'?", "id": "Pergeseran input menggeser output fitur." },
  { "en": "Lapisan mana yang equivariant?", "id": "Lapisan konvolusi (convolutional layers)." },
  { "en": "Lapisan mana yang invariant?", "id": "Lapisan pooling dan global pooling." },
  { "en": "Apa itu 'information bottleneck'?", "id": "Kehilangan informasi saat data diproses." },
  { "en": "Bagaimana YOLOv9 mengatasinya?", "id": "Dengan Programmable Gradient Information (PGI)." },
  { "en": "Apa itu 'PGI'?", "id": "Programmable Gradient Information." },
  { "en": "Apa itu 'GELAN'?", "id": "Generalized Efficient Layer Aggregation Network." },
  { "en": "Di mana GELAN digunakan?", "id": "Sebagai arsitektur backbone di YOLOv9." },
  { "en": "Apa itu 'auxiliary head'?", "id": "Head tambahan selama training." },
  { "en": "Fungsi auxiliary head?", "id": "Membantu gradien mengalir lebih baik." },
  { "en": "Apakah auxiliary head dipakai saat inferensi?", "id": "Tidak, biasanya hanya saat training." },
  { "en": "Apa itu 'Distribution Focal Loss' (DFL)?", "id": "Loss untuk regresi box sebagai distribusi." },
  { "en": "Di mana DFL digunakan?", "id": "Diperkenalkan di GFL, dipakai YOLOv8." },
  { "en": "Apa itu 'Talented-YOLO'?", "id": "Varian YOLO dengan label assignment baru." },
  { "en": "Apa itu 'DAMO-YOLO'?", "id": "Varian YOLO dari Alibaba Group." },
  { "en": "Inovasi DAMO-YOLO?", "id": "Neural Architecture Search (NAS) yang efisien." },
  { "en": "Apa itu 'RTMDet'?", "id": "Real-Time Object Detector dari MMLab." },
  { "en": "Apa itu 'MMLab'?", "id": "Laboratorium riset AI terkemuka." },
  { "en": "Apa itu 'MMDetection'?", "id": "Toolbox deteksi objek open-source." },
  { "en": "Kapan model disebut 'real-time'?", "id": "Biasanya jika melebihi 30 FPS." },
  { "en": "Apa itu 'SOTA'?", "id": "State-of-the-Art (tercanggih saat ini)." },
  { "en": "Apa itu 'benchmark'?", "id": "Standar untuk mengukur performa model." },
  { "en": "Contoh benchmark deteksi objek?", "id": "Evaluasi pada dataset COCO." },
  { "en": "Apa itu 'ablation study'?", "id": "Menganalisis kontribusi setiap komponen model." },
  { "en": "Bagaimana cara melakukan ablation study?", "id": "Menghapus/mengganti komponen satu per satu." },
  { "en": "Mengapa mAP bisa sangat rendah?", "id": "Learning rate, data, atau anotasi buruk." },
  { "en": "Mengapa model tidak 'converge'?", "id": "Masalah pada data atau hyperparameter." },
  { "en": "Apa itu 'exploratory data analysis' (EDA)?", "id": "Analisis awal untuk memahami dataset." },
  { "en": "Apa itu 'regression loss'?", "id": "Sama dengan localization loss (box loss)." },
  { "en": "Apa itu 'object-centric' approach?", "id": "Pendekatan yang berfokus pada objek." },
  { "en": "Apa itu 'image stitching'?", "id": "Menggabungkan beberapa gambar menjadi satu panorama." },
  { "en": "Bisakah YOLO dipakai setelah stitching?", "id": "Ya, untuk deteksi di gambar panorama." },
  { "en": "Apa itu 'cyclical learning rate'?", "id": "Jadwal LR yang naik turun berkala." },
  { "en": "Apa itu '1-cycle policy'?", "id": "Jadwal LR populer untuk training cepat." },
  { "en": "Bagaimana memilih backbone yang tepat?", "id": "Tergantung kebutuhan kecepatan vs akurasi." },
  { "en": "Apa itu 'multi-task learning'?", "id": "Satu model mengerjakan beberapa tugas." },
  { "en": "Contoh multi-task di YOLOv8?", "id": "Deteksi, segmentasi, dan pose estimation." },
  { "en": "Apa itu 'pose estimation'?", "id": "Mendeteksi pose/kerangka tubuh manusia." },
  { "en": "Apa itu 'keypoints'?", "id": "Titik-titik sendi pada pose estimation." },
  { "en": "Bagaimana YOLO menangani oklusi?", "id": "Dengan belajar dari data yang beragam." },
  { "en": "Apa itu 'occlusion'?", "id": "Objek yang sebagian terhalang objek lain." },
  { "en": "Apa itu 'hard example'?", "id": "Contoh data yang sulit diprediksi." },
  { "en": "Bagaimana 'hard example mining' bekerja?", "id": "Fokus training pada contoh yang sulit." },
  { "en": "Apa itu 'scale jittering'?", "id": "Augmentasi dengan mengubah skala gambar." },
  { "en": "Apa itu 'color jittering'?", "id": "Augmentasi dengan mengubah warna, kontras." },
  { "en": "Apa itu 'dropout path'?", "id": "Teknik regularisasi seperti dropout pada layer." },
  { "en": "Apa itu 'stochastic depth'?", "id": "Sama dengan dropout path." },
  { "en": "Apa itu 'feature fusion'?", "id": "Proses menggabungkan peta fitur." },
  { "en": "Di mana feature fusion terjadi?", "id": "Di bagian 'neck' (FPN, PANet)." },
  { "en": "Apa itu 'concatenation'?", "id": "Menggabungkan tensor di sepanjang dimensi." },
  { "en": "Apa itu 'element-wise addition'?", "id": "Menjumlahkan nilai-nilai tensor." },
  { "en": "Apa itu 'GPU utilization'?", "id": "Persentase penggunaan kapasitas komputasi GPU." },
  { "en": "Bagaimana memaksimalkan GPU utilization?", "id": "Dengan menaikkan batch size." },
  { "en": "Apa itu 'I/O bottleneck'?", "id": "Proses loading data lebih lambat." },
  { "en": "Solusi I/O bottleneck?", "id": "Memuat data ke RAM, SSD cepat." },
  { "en": "Apa itu 'data parallelism'?", "id": "Training satu model di beberapa GPU." },
  { "en": "Bagaimana data parallelism bekerja?", "id": "Setiap GPU memproses batch berbeda." },
  { "en": "Apa itu 'model parallelism'?", "id": "Membagi satu model ke beberapa GPU." },
  { "en": "Kapan model parallelism digunakan?", "id": "Jika model terlalu besar untuk satu GPU." },
  { "en": "Apa itu 'learning rate finder'?", "id": "Alat untuk menemukan LR optimal." },
  { "en": "Bagaimana cara kerjanya?", "id": "Menaikkan LR dan memantau loss." },
  { "en": "Apa itu 'gradient clipping'?", "id": "Membatasi nilai maksimum gradien." },
  { "en": "Tujuan gradient clipping?", "id": "Mencegah masalah exploding gradients." },
  { "en": "Apa itu 'mixed-precision training'?", "id": "Menggunakan FP16 dan FP32 saat training." },
  { "en": "Keuntungan mixed-precision training?", "id": "Mempercepat training dan hemat memori." },
  { "en": "Apa itu 'label smoothing'?", "id": "Mencegah model terlalu percaya diri." },
  { "en": "Bagaimana label smoothing bekerja?", "id": "Mengubah label 1 dan 0 sedikit." },
  { "en": "Apa itu 'YOLO-Face'?", "id": "Varian YOLO khusus untuk deteksi wajah." },
  { "en": "Apa itu 'data.yaml'?", "id": "File konfigurasi path dataset dan kelas." },
  { "en": "Apa isi wajib `data.yaml`?", "id": "Path train/val, jumlah kelas, nama kelas." },
  { "en": "Apa argumen `imgsz` saat training?", "id": "Mengatur resolusi gambar untuk training." },
  { "en": "Apa argumen `patience`?", "id": "Menghentikan training jika tak ada progres." },
  { "en": "Apa argumen `resume`?", "id": "Melanjutkan training dari checkpoint terakhir." },
  { "en": "Apa argumen `project`?", "id": "Menentukan folder utama penyimpanan hasil." },
  { "en": "Apa argumen `name`?", "id": "Menentukan nama subfolder eksperimen." },
  { "en": "Apa itu `box_loss` di log?", "id": "Error prediksi lokasi dan ukuran box." },
  { "en": "Apa itu `cls_loss` di log?", "id": "Error dalam prediksi klasifikasi objek." },
  { "en": "Apa itu `dfl_loss` di log?", "id": "Bagian dari loss untuk regresi box." },
  { "en": "Mengapa `cls_loss` bisa tinggi?", "id": "Objek mirip atau label salah." },
  { "en": "Mengapa `box_loss` bisa tinggi?", "id": "Ukuran objek bervariasi atau IoU rendah." },
  { "en": "Grafik loss yang baik seperti apa?", "id": "Menurun secara stabil lalu mendatar." },
  { "en": "Apa artinya jika mAP tetap nol?", "id": "Kemungkinan besar path data salah." },
  { "en": "Apa artinya jika loss menjadi 'NaN'?", "id": "Learning rate terlalu tinggi (exploding)." },
  { "en": "Siapa Glenn Jocher?", "id": "Pendiri Ultralytics, pembuat YOLOv5/v8." },
  { "en": "Apa itu 'Ultralytics Hub'?", "id": "Platform untuk melatih dan mengelola model." },
  { "en": "Bagaimana NMS bekerja secara detail?", "id": "Sortir box, hapus yang IoU tinggi." },
  { "en": "Fungsi aktivasi Sigmoid untuk apa?", "id": "Menghasilkan probabilitas antara 0 dan 1." },
  { "en": "Di mana Sigmoid digunakan di YOLO?", "id": "Pada confidence score dan class probability." },
  { "en": "Apa itu 'background images'?", "id": "Gambar tanpa objek untuk dilatih." },
  { "en": "Manfaat melatih dengan background images?", "id": "Mengurangi deteksi false positive." },
  { "en": "Bagaimana format anotasi background image?", "id": "File teks kosong tanpa anotasi." },
  { "en": "Apa itu 'model zoo'?", "id": "Kumpulan model pre-trained yang tersedia." },
  { "en": "Apa itu 'single-class detection'?", "id": "Mendeteksi hanya satu jenis objek." },
  { "en": "Apa itu 'multi-class detection'?", "id": "Mendeteksi beberapa jenis objek sekaligus." },
  { "en": "Apa itu 'worker' dalam data loader?", "id": "Proses paralel untuk memuat data." },
  { "en": "Menambah worker mempercepat apa?", "id": "Mempercepat loading data dari CPU ke GPU." },
  { "en": "Kapan tidak perlu fine-tuning?", "id": "Jika objek sama dengan dataset COCO." },
  { "en": "Apa itu 'heatmap visualization'?", "id": "Visualisasi area fokus dari model." },
  { "en": "Apa itu 'auto-anchor'?", "id": "Fitur untuk menyesuaikan anchor box otomatis." },
  { "en": "Bagaimana 'auto-anchor' bekerja?", "id": "Dengan algoritma K-Means pada dataset." },
  { "en": "Kapan auto-anchor perlu dijalankan?", "id": "Jika objek punya rasio aspek unik." },
  { "en": "Apa itu 'freeze' layers?", "id": "Mencegah bobot layer agar tidak diupdate." },
  { "en": "Kapan layer perlu di-freeze?", "id": "Saat fine-tuning dengan data sedikit." },
  { "en": "Layer mana yang biasanya di-freeze?", "id": "Layer backbone untuk ekstraksi fitur." },
  { "en": "Bagaimana format output segmentasi?", "id": "Koordinat poligon yang menutupi objek." },
  { "en": "Bagaimana format output pose estimation?", "id": "Koordinat x, y, dan keyakinan keypoints." },
  { "en": "Apa itu 'mask' dalam segmentasi?", "id": "Matriks biner penanda piksel objek." },
  { "en": "Apa itu 'mask IoU'?", "id": "IoU yang dihitung pada level piksel." },
  { "en": "Apa itu 'Docker'?", "id": "Platform untuk membuat dan menjalankan kontainer." },
  { "en": "Mengapa Docker berguna untuk YOLO?", "id": "Menjamin lingkungan kerja yang konsisten." },
  { "en": "Apa itu 'API'?", "id": "Application Programming Interface." },
  { "en": "Bagaimana YOLO bisa diakses via API?", "id": "Dengan membungkusnya dalam web service." },
  { "en": "Framework web populer untuk API YOLO?", "id": "Flask atau FastAPI di Python." },
  { "en": "Apa itu 'end-to-end' model?", "id": "Satu model dari input ke output." },
  { "en": "Apakah YOLO model end-to-end?", "id": "Ya, untuk deteksi objek." },
  { "en": "Apa itu 'inference time'?", "id": "Total waktu dari input ke output." },
  { "en": "Apa saja yang termasuk inference time?", "id": "Pre-processing, model forward, post-processing." },
  { "en": "Bagaimana cara mengukur FPS?", "id": "Satu dibagi dengan total inference time." },
  { "en": "Apa itu 'bounding box regression'?", "id": "Proses memprediksi koordinat bounding box." },
  { "en": "Apa itu 'class-aware' NMS?", "id": "NMS yang dijalankan per kelas." },
  { "en": "Apa itu 'model distillation'?", "id": "Sama dengan knowledge distillation." },
  { "en": "Apa itu 'teacher-student' model?", "id": "Model besar (teacher) mengajari model kecil (student)." },
  { "en": "Apa itu 'zero-padding'?", "id": "Menambahkan piksel bernilai nol." },
  { "en": "Apa itu 'reflection padding'?", "id": "Menambahkan piksel cerminan dari tepi." },
  { "en": "Apa itu 'YOLO-World'?", "id": "Model YOLO untuk deteksi open-vocabulary." },
  { "en": "Apa itu 'open-vocabulary detection'?", "id": "Mendeteksi objek berdasarkan deskripsi teks." },
  { "en": "Apa itu 'few-shot learning'?", "id": "Belajar dari sangat sedikit contoh." },
  { "en": "Apakah YOLO bisa few-shot learning?", "id": "Perlu adaptasi, bukan kemampuan standar." },
  { "en": "Apa itu 'image annotation'?", "id": "Proses melabeli gambar dengan informasi." },
  { "en": "Kualitas anotasi yang baik?", "id": "Konsisten, ketat, dan akurat." },
  { "en": "Apa itu 'label leakage'?", "id": "Informasi dari test set bocor." },
  { "en": "Apa itu 'model robustness'?", "id": "Kemampuan model menangani variasi input." },
  { "en": "Cara meningkatkan robustness?", "id": "Dengan augmentasi data yang ekstensif." },
  { "en": "Apa itu 'grid search'?", "id": "Metode mencari hyperparameter terbaik." },
  { "en": "Apa itu 'random search'?", "id": "Metode lain untuk tuning hyperparameter." },
  { "en": "Mana lebih efisien, grid atau random?", "id": "Random search seringkali lebih efisien." },
  { "en": "Apa itu 'Bayesian optimization'?", "id": "Metode tuning hyperparameter yang cerdas." },
  { "en": "Apa itu 'model checkpointing'?", "id": "Menyimpan bobot model secara berkala." },
  { "en": "Tujuan checkpointing?", "id": "Agar bisa melanjutkan jika training gagal." },
  { "en": "Apa itu 'greedy' algorithm?", "id": "Algoritma yang memilih solusi lokal terbaik." },
  { "en": "Bagian mana dari YOLO yang greedy?", "id": "Proses Non-Max Suppression." },
  { "en": "Apa itu 'Hungarian algorithm'?", "id": "Algoritma untuk masalah assignment." },
  { "en": "Di mana Hungarian algorithm digunakan?", "id": "Dalam beberapa algoritma tracking (SORT)." },
  { "en": "Apa itu 'Kalman filter'?", "id": "Memprediksi state berdasarkan pengukuran." },
  { "en": "Di mana Kalman filter digunakan?", "id": "Dalam tracking untuk memprediksi gerakan." },
  { "en": "Apa itu 'MobileNet'?", "id": "Keluarga backbone yang efisien untuk mobile." },
  { "en": "Apa itu 'ShuffleNet'?", "id": "Backbone efisien lain untuk perangkat mobile." },
  { "en": "Apa itu 'channel shuffling'?", "id": "Teknik untuk pertukaran informasi channel." },
  { "en": "Apa itu 'group convolution'?", "id": "Membagi channel menjadi grup-grup." },
  { "en": "Tujuan group convolution?", "id": "Mengurangi parameter dan komputasi." },
  { "en": "Apa itu 'model registry'?", "id": "Tempat terpusat untuk menyimpan model." },
  { "en": "Contoh platform dengan model registry?", "id": "MLflow, Weights & Biases." },
  { "en": "Apa itu 'experiment tracking'?", "id": "Mencatat semua parameter dan hasil." },
  { "en": "Mengapa experiment tracking penting?", "id": "Untuk reproduktifitas dan analisis hasil." },
  { "en": "Apa itu 'convolutional stride' 2?", "id": "Menggeser filter 2 piksel." },
  { "en": "Apa efek stride 2?", "id": "Mengurangi ukuran feature map (downsampling)." },
  { "en": "Apa itu 'transposed convolution'?", "id": "Lapisan untuk menaikkan resolusi (upsampling)." },
  { "en": "Nama lain transposed convolution?", "id": "Deconvolution, tapi kurang tepat." },
  { "en": "Apa itu 'bilinear interpolation'?", "id": "Metode upsampling yang lebih halus." },
  { "en": "Apa itu 'nearest-neighbor interpolation'?", "id": "Metode upsampling yang paling sederhana." },
  { "en": "Apa itu 'Git'?", "id": "Sistem kontrol versi untuk kode." },
  { "en": "Apa itu 'GitHub'?", "id": "Platform hosting untuk repositori Git." },
  { "en": "Peran GitHub untuk YOLO?", "id": "Tempat kode sumber dikembangkan/didistribusikan." },
  { "en": "Apa itu 'pip'?", "id": "Manajer paket untuk Python." },
  { "en": "Cara instalasi library YOLO?", "id": "Biasanya dengan perintah 'pip install'." },
  { "en": "Apa itu 'conda'?", "id": "Manajer paket dan lingkungan." },
  { "en": "Apa itu 'inter-annotator agreement'?", "id": "Tingkat kesepakatan antar pelabel data." },
  { "en": "Mengapa agreement ini penting?", "id": "Menjamin konsistensi dan kualitas label." },
  { "en": "Apa itu 'model calibration curve'?", "id": "Grafik untuk melihat kalibrasi confidence." },
  { "en": "Apa itu 'over-confident' model?", "id": "Model yang keyakinannya terlalu tinggi." },
  { "en": "Apa itu 'under-confident' model?", "id": "Model yang keyakinannya terlalu rendah." },
  { "en": "Apa fungsi `torch.no_grad()`?", "id": "Menonaktifkan perhitungan gradien saat inferensi." },
  { "en": "Manfaat `torch.no_grad()`?", "id": "Menghemat memori dan mempercepat evaluasi." },
  { "en": "Apa yang dilakukan `model.eval()`?", "id": "Mengubah perilaku layer seperti Dropout/BN." },
  { "en": "Apa yang dilakukan `model.train()`?", "id": "Mengembalikan model ke mode training." },
  { "en": "Apa beda file `.pt` dan `.pth`?", "id": "Hanya konvensi penamaan, isinya sama." },
  { "en": "Apa itu file `.engine`?", "id": "Model yang dioptimalkan oleh TensorRT." },
  { "en": "Apakah file `.engine` portabel?", "id": "Tidak, spesifik untuk satu jenis GPU." },
  { "en": "Tantangan deteksi objek panjang/tipis?", "id": "Anchor box standar tidak cocok." },
  { "en": "Solusi untuk objek panjang/tipis?", "id": "Membuat anchor box kustom." },
  { "en": "Dampak artefak kompresi JPG?", "id": "Dapat mengganggu deteksi fitur kecil." },
  { "en": "Apa itu 'affine transformation'?", "id": "Transformasi geometris (rotasi, skala)." },
  { "en": "Contoh affine augmentation?", "id": "Rotasi, shear (geser), dan scaling." },
  { "en": "Apa itu 'perspective transformation'?", "id": "Mengubah sudut pandang gambar." },
  { "en": "Apa itu 'convolution' secara matematis?", "id": "Operasi integral geser (dot product)." },
  { "en": "Apa itu 'padding mode'?", "id": "Jenis padding (zero, reflect, replicate)." },
  { "en": "Bagaimana cara mem-parsing output mentah?", "id": "Decode tensor koordinat dan probabilitas." },
  { "en": "Struktur output mentah YOLO?", "id": "Grid, prediksi per grid, data box." },
  { "en": "Fungsi `exp()` pada output box?", "id": "Memastikan lebar/tinggi selalu positif." },
  { "en": "Apa itu 'Gold-YOLO'?", "id": "Varian YOLO dengan agregasi fitur baru." },
  { "en": "Apa itu 'YOLO-R'?", "id": "Varian dengan pemahaman implisit dan eksplisit." },
  { "en": "Apa itu 'implicit knowledge'?", "id": "Pengetahuan yang dipelajari secara laten." },
  { "en": "Apa itu 'multimodal detection'?", "id": "Deteksi menggunakan beberapa jenis data." },
  { "en": "Contoh multimodal detection?", "id": "Menggunakan gambar dan deskripsi teks." },
  { "en": "Apa itu 'CLIP'?", "id": "Model dari OpenAI untuk menghubungkan teks-gambar." },
  { "en": "Bagaimana CLIP bisa membantu YOLO?", "id": "Untuk deteksi zero-shot atau open-vocabulary." },
  { "en": "Apa itu 'linear bottleneck'?", "id": "Bagian dari arsitektur MobileNetV2." },
  { "en": "Apa itu 'inverted residual block'?", "id": "Blok utama dalam arsitektur MobileNetV2." },
  { "en": "Apa itu 'label smoothing factor'?", "id": "Hyperparameter yang mengatur kekuatan smoothing." },
  { "en": "Berapa nilai smoothing factor umum?", "id": "Sekitar 0.1." },
  { "en": "Apa itu 'image normalization'?", "id": "Mengubah mean dan standar deviasi piksel." },
  { "en": "Mean dan std umum untuk normalisasi?", "id": "Biasanya dari dataset ImageNet." },
  { "en": "Apa itu 'model surgery'?", "id": "Memodifikasi arsitektur model yang sudah dilatih." },
  { "en": "Contoh model surgery?", "id": "Menghapus atau menambah layer output." },
  { "en": "Apa itu 'weighted random sampling'?", "id": "Sampling data dengan pembobotan tertentu." },
  { "en": "Kapan ini digunakan?", "id": "Untuk mengatasi masalah class imbalance." },
  { "en": "Apa itu 'label verification'?", "id": "Proses memeriksa kebenaran anotasi." },
  { "en": "Dampak 'noisy labels'?", "id": "Menurunkan batas atas performa model." },
  { "en": "Apa itu 'semi-supervised learning'?", "id": "Training dengan sedikit data berlabel." },
  { "en": "Bagaimana cara kerjanya?", "id": "Menggunakan data tak berlabel untuk regularisasi." },
  { "en": "Apa itu 'consistency regularization'?", "id": "Memaksa prediksi konsisten pada augmentasi." },
  { "en": "Apa itu 'mean teacher'?", "id": "Teknik populer untuk semi-supervised learning." },
  { "en": "Apa itu 'curriculum learning'?", "id": "Melatih model dari contoh mudah ke sulit." },
  { "en": "Keuntungan curriculum learning?", "id": "Dapat mempercepat konvergensi dan performa." },
  { "en": "Apa itu 'gradient accumulation'?", "id": "Menjumlahkan gradien dari beberapa batch kecil." },
  { "en": "Tujuan gradient accumulation?", "id": "Mensimulasikan batch size yang lebih besar." },
  { "en": "Kapan gradient accumulation berguna?", "id": "Saat VRAM GPU sangat terbatas." },
  { "en": "Apa itu 'synchronous batch norm'?", "id": "Normalisasi batch di semua GPU bersamaan." },
  { "en": "Manfaat synchronous batch norm?", "id": "Menstabilkan training pada multi-GPU." },
  { "en": "Apa itu 'world size'?", "id": "Jumlah total proses dalam training terdistribusi." },
  { "en": "Apa itu 'rank'?", "id": "ID unik dari setiap proses." },
  { "en": "Apa itu 'DETR'?", "id": "DEtection TRansformer, model deteksi objek." },
  { "en": "Bagaimana DETR berbeda dari YOLO?", "id": "Menggunakan transformer, tanpa NMS." },
  { "en": "Apa itu 'object queries'?", "id": "Vektor input yang dipelajari di DETR." },
  { "en": "Apa itu 'bipartite matching'?", "id": "Mencocokkan prediksi dengan ground truth." },
  { "en": "Loss apa yang memakai bipartite matching?", "id": "Hungarian loss di DETR." },
  { "en": "Apa itu 'look-ahead optimizer'?", "id": "Optimizer yang 'melihat ke depan'." },
  { "en": "Apa itu 'activation checkpointing'?", "id": "Teknik menghemat memori saat training." },
  { "en": "Bagaimana cara kerjanya?", "id": "Tidak menyimpan semua aktivasi, tapi menghitung ulang." },
  { "en": "Apa itu 'tensor parallelism'?", "id": "Bentuk model parallelism di level tensor." },
  { "en": "Apa itu 'pipeline parallelism'?", "id": "Membagi layer model ke GPU berbeda." },
  { "en": "Apa itu 'FLOPS profiling'?", "id": "Menganalisis kebutuhan komputasi per layer." },
  { "en": "Apa itu 'memory profiling'?", "id": "Menganalisis penggunaan memori per operasi." },
  { "en": "Apa itu 'dead ReLU'?", "id": "Neuron ReLU yang selalu output nol." },
  { "en": "Penyebab dead ReLU?", "id": "Learning rate tinggi atau bias buruk." },
  { "en": "Fungsi aktivasi 'GeLU'?", "id": "Gaussian Error Linear Unit." },
  { "en": "Di mana GeLU sering dipakai?", "id": "Model transformer seperti BERT dan GPT." },
  { "en": "Apa itu 'Swin Transformer'?", "id": "Arsitektur transformer efisien untuk vision." },
  { "en": "Apa itu 'shifted window attention'?", "id": "Inovasi utama dalam Swin Transformer." },
  { "en": "Apa itu 'tokenization' dalam vision?", "id": "Proses membagi gambar menjadi patch." },
  { "en": "Apa itu 'model serving'?", "id": "Proses mendeploy model untuk inferensi." },
  { "en": "Platform model serving populer?", "id": "TensorFlow Serving, TorchServe, Triton." },
  { "en": "Apa itu 'NVIDIA Triton Inference Server'?", "id": "Server inferensi performa tinggi." },
  { "en": "Keunggulan Triton?", "id": "Mendukung banyak framework dan dynamic batching." },
  { "en": "Apa itu 'dynamic batching'?", "id": "Mengelompokkan request inferensi secara dinamis." },
  { "en": "Apa itu 'model versioning'?", "id": "Mengelola versi berbeda dari satu model." },
  { "en": "Apa itu 'A/B testing' model?", "id": "Membandingkan performa dua model di produksi." },
  { "en": "Apa itu 'canary deployment'?", "id": "Merilis model baru ke sebagian kecil user." },
  { "en": "Apa itu 'attention head'?", "id": "Komponen dari multi-head attention." },
  { "en": "Apa itu 'self-attention'?", "id": "Attention antar posisi dalam satu sekuens." },
  { "en": "Apa itu 'cross-attention'?", "id": "Attention antara dua sekuens berbeda." },
  { "en": "Apa itu 'label smoothing'?", "id": "Teknik regularisasi untuk target klasifikasi." },
  { "en": "Apa itu 'vanishing gradient'?", "id": "Gradien menjadi sangat kecil saat backprop." },
  { "en": "Apa itu 'exploding gradient'?", "id": "Gradien menjadi sangat besar (NaN)." },
  { "en": "Bagaimana 'gradient clipping' bekerja?", "id": "Membatasi norma (panjang) vektor gradien." },
  { "en": "Apa itu 'learnable parameter'?", "id": "Parameter yang diupdate saat training." },
  { "en": "Apa itu 'non-learnable parameter'?", "id": "Parameter yang tidak diupdate (hyperparameter)." },
  { "en": "Apa itu 'PyTorch Lightning'?", "id": "Wrapper level tinggi untuk PyTorch." },
  { "en": "Manfaat PyTorch Lightning?", "id": "Menyederhanakan dan merapikan kode training." },
  { "en": "Apa itu 'Hugging Face'?", "id": "Perusahaan dan hub untuk model AI." },
  { "en": "Apa itu 'timm' library?", "id": "Kumpulan model gambar PyTorch." },
  { "en": "Apa itu 'manifold' dalam ML?", "id": "Ruang berdimensi rendah tempat data berada." },
  { "en": "Apa itu 'feature space'?", "id": "Representasi vektor dari data input." },
  { "en": "Apa itu hyperparameter `hsv_h`?", "id": "Augmentasi warna pada spektrum hue." },
  { "en": "Apa itu hyperparameter `hsv_s`?", "id": "Augmentasi warna pada spektrum saturasi." },
  { "en": "Apa itu `hsv_v`?", "id": "Augmentasi warna pada spektrum value/brightness." },
  { "en": "Apa itu hyperparameter `degrees`?", "id": "Augmentasi rotasi gambar acak." },
  { "en": "Apa itu hyperparameter `translate`?", "id": "Augmentasi pergeseran gambar acak." },
  { "en": "Apa itu hyperparameter `scale`?", "id": "Augmentasi skala/zoom gambar acak." },
  { "en": "Apa itu hyperparameter `shear`?", "id": "Augmentasi pemotongan miring gambar." },
  { "en": "Apa itu `fliplr` dan `flipud`?", "id": "Augmentasi flip horizontal dan vertikal." },
  { "en": "Apa itu `mosaic` hyperparameter?", "id": "Probabilitas menerapkan augmentasi mosaic." },
  { "en": "Apa itu `mixup` hyperparameter?", "id": "Probabilitas menerapkan augmentasi mixup." },
  { "en": "Apa tujuan 'warmup epochs'?", "id": "Menstabilkan training di awal-awal." },
  { "en": "Apa itu `warmup_momentum`?", "id": "Momentum awal yang rendah saat warmup." },
  { "en": "Apa itu 'box' loss gain?", "id": "Bobot pengali untuk komponen box loss." },
  { "en": "Apa itu 'cls' loss gain?", "id": "Bobot pengali untuk komponen class loss." },
  { "en": "Apa itu file `.wts`?", "id": "File bobot sederhana untuk konversi." },
  { "en": "Apa itu 'Netron'?", "id": "Alat untuk visualisasi arsitektur model." },
  { "en": "Manfaat menggunakan Netron?", "id": "Memahami struktur dan parameter model." },
  { "en": "Apa itu 'Weights & Biases' (W&B)?", "id": "Platform untuk melacak eksperimen ML." },
  { "en": "Bagaimana W&B terintegrasi dengan YOLO?", "id": "Sebagai logger untuk visualisasi training." },
  { "en": "Apa itu 'ClearML'?", "id": "Platform MLOps, alternatif W&B." },
  { "en": "Apa itu 'MLflow'?", "id": "Platform open-source untuk siklus hidup ML." },
  { "en": "Apa itu 'Focus' layer?", "id": "Layer efisien di awal YOLOv5." },
  { "en": "Bagaimana Focus layer bekerja?", "id": "Mengiris gambar menjadi beberapa bagian." },
  { "en": "Mengapa Focus layer diganti?", "id": "Layer Conv 6x6 lebih efisien." },
  { "en": "Apa itu aktivasi 'SiLU'?", "id": "Sigmoid Linear Unit (x * sigmoid(x))." },
  { "en": "Nama lain untuk SiLU?", "id": "Swish activation function." },
  { "en": "Apa itu 'Conv2d'?", "id": "Lapisan konvolusi 2D standar." },
  { "en": "Apa itu 'static quantization'?", "id": "Kuantisasi model setelah training." },
  { "en": "Apa itu 'dynamic quantization'?", "id": "Kuantisasi bobot saat runtime." },
  { "en": "Apa itu 'quantization-aware training' (QAT)?", "id": "Mensimulasikan kuantisasi selama training." },
  { "en": "Hasil mana yang paling akurat?", "id": "Quantization-aware training (QAT)." },
  { "en": "Apa itu 'calibration data'?", "id": "Data untuk menentukan rentang kuantisasi." },
  { "en": "Mengapa deteksi kelas bisa salah?", "id": "Fitur antar kelas sangat mirip." },
  { "en": "Solusi untuk kelas yang salah?", "id": "Tambah data, perbaiki label, augmentasi." },
  { "en": "Mengapa box sering bergeser?", "id": "Masalah pada anotasi atau augmentasi." },
  { "en": "Apa itu 'YOLO-MS'?", "id": "Varian YOLO untuk multi-stream/multi-camera." },
  { "en": "Apa itu 'panoptic quality' (PQ)?", "id": "Metrik untuk evaluasi panoptic segmentation." },
  { "en": "Apa itu 'recognition quality' (RQ)?", "id": "Bagian dari PQ, mengukur klasifikasi." },
  { "en": "Apa itu 'segmentation quality' (SQ)?", "id": "Bagian dari PQ, mengukur IoU mask." },
  { "en": "Bisakah YOLO digabung dengan LiDAR?", "id": "Ya, untuk fusi sensor (sensor fusion)." },
  { "en": "Tujuan fusi sensor?", "id": "Meningkatkan keandalan deteksi objek." },
  { "en": "Filosofi utama YOLO?", "id": "Melihat gambar sekali untuk semua prediksi." },
  { "en": "Apa itu 'inference pipeline'?", "id": "Seluruh langkah dari input ke output." },
  { "en": "Apa itu 'CPU pinning'?", "id": "Mengikat proses ke inti CPU tertentu." },
  { "en": "Apa itu 'multi-scale training'?", "id": "Melatih model dengan berbagai resolusi." },
  { "en": "Manfaat multi-scale training?", "id": "Membuat model robust terhadap skala." },
  { "en": "Apa itu 'YOLOv10'?", "id": "Varian YOLO dengan label assignment baru." },
  { "en": "Inovasi utama YOLOv10?", "id": "Dual label assignments & konsistensi." },
  { "en": "Apa itu 'YOLO-NAS'?", "id": "YOLO yang dirancang oleh Neural Architecture Search." },
  { "en": "Apa itu 'RepVGG'?", "id": "Arsitektur yang menggunakan re-parameterization." },
  { "en": "Di mana RepVGG digunakan?", "id": "Menginspirasi backbone model seperti YOLOv6." },
  { "en": "Apa itu 'model soup'?", "id": "Teknik menggabungkan bobot beberapa model." },
  { "en": "Tujuan model soup?", "id": "Meningkatkan performa tanpa biaya inferensi." },
  { "en": "Apa itu 'stochastic weight averaging' (SWA)?", "id": "Merata-ratakan bobot dari beberapa epoch." },
  { "en": "Apa itu 'label assignment ambiguity'?", "id": "Ketidakpastian saat mencocokkan label." },
  { "en": "Apa itu 'spatial resolution'?", "id": "Ukuran detail dalam sebuah gambar." },
  { "en": "Apa itu 'temporal information'?", "id": "Informasi yang berkaitan dengan waktu." },
  { "en": "Bagaimana model video menggunakan temporal info?", "id": "Dengan layer seperti 3D Conv atau RNN." },
  { "en": "Apa itu 'Conv-LSTM'?", "id": "Gabungan CNN dan LSTM untuk data video." },
  { "en": "Apa itu 'knowledge graph'?", "id": "Representasi pengetahuan dalam bentuk graf." },
  { "en": "Apa itu 'graceful degradation'?", "id": "Penurunan performa secara bertahap." },
  { "en": "Apa itu 'catastrophic forgetting'?", "id": "Model lupa tugas lama saat belajar baru." },
  { "en": "Masalah ini terjadi di mana?", "id": "Dalam continual atau lifelong learning." },
  { "en": "Apa itu 'continual learning'?", "id": "Kemampuan model belajar secara terus-menerus." },
  { "en": "Apa itu 'orthogonal initialization'?", "id": "Teknik inisialisasi bobot matriks." },
  { "en": "Apa itu 'Xavier/Glorot initialization'?", "id": "Teknik inisialisasi bobot populer lainnya." },
  { "en": "Apa itu 'Kaiming/He initialization'?", "id": "Inisialisasi yang cocok untuk aktivasi ReLU." },
  { "en": "Tujuan inisialisasi bobot yang baik?", "id": "Membantu training agar lebih cepat konvergen." },
  { "en": "Apa itu 'bias term'?", "id": "Parameter yang dipelajari di sebuah neuron." },
  { "en": "Apa itu 'feature hierarchy'?", "id": "Fitur dari simpel ke kompleks." },
  { "en": "Bagaimana CNN membentuk feature hierarchy?", "id": "Melalui tumpukan lapisan konvolusi." },
  { "en": "Layer awal mendeteksi apa?", "id": "Fitur sederhana seperti tepi dan sudut." },
  { "en": "Layer akhir mendeteksi apa?", "id": "Fitur kompleks seperti bagian objek." },
  { "en": "Apa itu 'sparse representation'?", "id": "Representasi di mana banyak elemen nol." },
  { "en": "Apa itu 'dense representation'?", "id": "Representasi di mana elemennya padat." },
  { "en": "Apa itu 'one-hot encoding'?", "id": "Representasi kategori sebagai vektor biner." },
  { "en": "Di mana one-hot encoding dipakai?", "id": "Untuk merepresentasikan target kelas." },
  { "en": "Apa itu 'embedding'?", "id": "Representasi vektor padat dari kategori." },
  { "en": "Apa itu 'proximal policy optimization' (PPO)?", "id": "Algoritma dalam reinforcement learning." },
  { "en": "Apa itu 'model compression'?", "id": "Teknik mengecilkan ukuran model." },
  { "en": "Contoh model compression?", "id": "Pruning, kuantisasi, dan knowledge distillation." },
  { "en": "Apa itu 'filter pruning'?", "id": "Sama dengan structured pruning." },
  { "en": "Apa itu 'weight sharing'?", "id": "Menggunakan bobot yang sama di beberapa tempat." },
  { "en": "Apa itu 'model parallelism'?", "id": "Membagi model besar ke beberapa GPU." },
  { "en": "Apa itu 'data parallelism'?", "id": "Membagi data ke beberapa GPU." },
  { "en": "Mana yang lebih umum untuk YOLO?", "id": "Data parallelism lebih umum." },
  { "en": "Apa itu 'CUDA streams'?", "id": "Urutan operasi yang dieksekusi di GPU." },
  { "en": "Apa itu 'asynchronous execution'?", "id": "CPU lanjut bekerja tanpa menunggu GPU." },
  { "en": "Apa itu 'CPU-GPU data transfer'?", "id": "Memindahkan data antara memori CPU-GPU." },
  { "en": "Bagaimana ini bisa jadi bottleneck?", "id": "Jika transfer data lebih lambat." },
  { "en": "Apa itu 'pinned memory'?", "id": "Memori CPU yang tidak bisa di-page out." },
  { "en": "Manfaat pinned memory?", "id": "Mempercepat transfer data ke GPU." },
  { "en": "Apa itu 'Torch Hub'?", "id": "Repositori untuk memuat model PyTorch." },
  { "en": "YOLO itu 'supervised' atau 'unsupervised'?", "id": "Supervised, karena butuh data berlabel." },
  { "en": "Apa itu 'ground truth'?", "id": "Label atau anotasi yang benar." },
  { "en": "Input untuk loss function?", "id": "Prediksi model dan ground truth." },
  { "en": "Output dari backbone?", "id": "Peta fitur (feature maps) gambar." },
  { "en": "Output dari neck?", "id": "Peta fitur yang telah digabungkan." },
  { "en": "Output dari head?", "id": "Prediksi final bounding box/kelas." },
  { "en": "Beda `stride` dan `padding`?", "id": "Stride pergeseran, padding penambahan tepi." },
  { "en": "Beda `mAP` dan `accuracy`?", "id": "mAP untuk deteksi, akurasi klasifikasi." },
  { "en": "Beda `fine-tuning` dan `transfer learning`?", "id": "Fine-tuning adalah bagian dari transfer learning." },
  { "en": "Beda `overfitting` dan `underfitting`?", "id": "Overfitting terlalu hafal, underfitting gagal belajar." },
  { "en": "Mengapa butuh backbone pre-trained?", "id": "Belajar fitur visual yang umum." },
  { "en": "Mengapa NMS menggunakan IoU?", "id": "Mengukur tumpang tindih antar box." },
  { "en": "Mengapa normalisasi gambar penting?", "id": "Membuat training lebih stabil." },
  { "en": "Mengapa augmentasi data diperlukan?", "id": "Membuat model lebih general dan robust." },
  { "en": "Mengapa GPU lebih cepat dari CPU?", "id": "Memiliki ribuan core untuk paralelisme." },
  { "en": "Mengapa menggunakan Leaky ReLU?", "id": "Menghindari masalah 'dying ReLU'." },
  { "en": "Penyebab utama 'false positive'?", "id": "Confidence threshold terlalu rendah." },
  { "en": "Penyebab utama 'false negative'?", "id": "Confidence threshold terlalu tinggi." },
  { "en": "Penyebab inferensi lambat?", "id": "Model besar atau resolusi tinggi." },
  { "en": "Penyebab VRAM tidak cukup?", "id": "Batch size atau resolusi terlalu besar." },
  { "en": "Hyperparameter pengatur durasi training?", "id": "Jumlah `epochs`." },
  { "en": "Hyperparameter pengatur kecepatan belajar?", "id": "Learning rate." },
  { "en": "Hyperparameter pengatur ukuran model?", "id": "Varian model (n, s, m, l, x)." },
  { "en": "Hyperparameter pengatur regularisasi?", "id": "Weight decay." },
  { "en": "Bagaimana grid cell seperti peta?", "id": "Membagi area gambar menjadi zona." },
  { "en": "Bagaimana bounding box seperti bingkai?", "id": "Menandai batas-batas sebuah objek." },
  { "en": "Bagaimana CNN seperti mata manusia?", "id": "Melihat pola dari simpel ke kompleks." },
  { "en": "Bagaimana loss function seperti guru?", "id": "Memberi tahu seberapa salah prediksi." },
  { "en": "Bagaimana optimizer seperti murid?", "id": "Memperbaiki diri berdasarkan masukan guru." },
  { "en": "Bagaimana dataset seperti buku pelajaran?", "id": "Sumber pengetahuan untuk dipelajari." },
  { "en": "Apa yang dilakukan 'neck'?", "id": "Mengumpulkan informasi dari berbagai level." },
  { "en": "Apa yang dilakukan 'backbone'?", "id": "Memahami konten visual sebuah gambar." },
  { "en": "Empat angka yang mendefinisikan box?", "id": "Koordinat pusat (x,y), lebar, tinggi." },
  { "en": "Dua output utama YOLO per box?", "id": "Lokasi box dan probabilitas kelas." },
  { "en": "Apa langkah pertama dalam deteksi YOLO?", "id": "Membagi gambar menjadi grid." },
  { "en": "Apa langkah terakhir setelah prediksi?", "id": "Menerapkan Non-Max Suppression (NMS)." },
  { "en": "YOLO lebih fokus pada kecepatan atau akurasi?", "id": "Keseimbangan, tapi unggul di kecepatan." },
  { "en": "Beda deteksi dan klasifikasi?", "id": "Deteksi menemukan 'di mana', klasifikasi 'apa'." },
  { "en": "Beda deteksi dan segmentasi?", "id": "Segmentasi menandai piksel, bukan box." },
  { "en": "Apa itu 'confidence' secara sederhana?", "id": "Seberapa yakin ada objek di box." },
  { "en": "Jika IoU=1, artinya apa?", "id": "Kedua box tumpang tindih sempurna." },
  { "en": "Jika IoU=0, artinya apa?", "id": "Kedua box sama sekali tidak bersentuhan." },
  { "en": "Bisakah class probability tinggi tapi confidence rendah?", "id": "Ya, model ragu ada objek." },
  { "en": "Apa keuntungan pendekatan 'single-pass'?", "id": "Sangat cepat dan efisien." },
  { "en": "Apa nama arsitektur backbone YOLOv3?", "id": "Darknet-53." },
  { "en": "Apa nama arsitektur backbone YOLOv4?", "id": "CSPDarknet53." },
  { "en": "Kerangka kerja (framework) YOLOv5?", "id": "PyTorch." },
  { "en": "Apa itu 'inference' dalam satu kata?", "id": "Prediksi." },
  { "en": "Apa itu 'training' dalam satu kata?", "id": "Belajar." },
  { "en": "Tugas utama 'anchor box'?", "id": "Menjadi referensi ukuran dan rasio." },
  { "en": "Di versi mana anchor box diperkenalkan?", "id": "YOLOv2 (YOLO9000)." },
  { "en": "Apa itu 'multi-scale detection'?", "id": "Deteksi pada beberapa resolusi fitur." },
  { "en": "Mengapa multi-scale penting?", "id": "Agar bisa deteksi objek kecil/besar." },
  { "en": "Apa itu 'downsampling'?", "id": "Proses mengurangi resolusi feature map." },
  { "en": "Layer apa yang melakukan downsampling?", "id": "Pooling layer atau conv stride 2." },
  { "en": "Apa itu 'upsampling'?", "id": "Proses menaikkan resolusi feature map." },
  { "en": "Mengapa upsampling penting di neck?", "id": "Menggabungkan fitur detail dengan semantik." },
  { "en": "Format file bobot paling umum?", "id": "File .pt (PyTorch) atau .weights." },
  { "en": "Format model untuk deployment?", "id": "ONNX, TensorRT, TFLite, CoreML." },
  { "en": "Tujuan utama kuantisasi (quantization)?", "id": "Membuat model lebih cepat dan kecil." },
  { "en": "Tujuan utama pruning?", "id": "Membuat model lebih efisien." },
  { "en": "Apa itu 'parameter' model?", "id": "Bobot (weights) yang dipelajari." },
  { "en": "Apa itu 'hyperparameter' model?", "id": "Pengaturan yang kita tentukan sebelum training." },
  { "en": "Contoh hyperparameter paling penting?", "id": "Learning rate dan batch size." },
  { "en": "Bahasa pemrograman utama untuk YOLO?", "id": "Python." },
  { "en": "Library deep learning utama?", "id": "PyTorch atau TensorFlow." },
  { "en": "Mengapa Darknet (C) ditinggalkan?", "id": "PyTorch lebih fleksibel untuk riset." },
  { "en": "Bagaimana YOLO menangani banyak kelas?", "id": "Dengan output klasifikasi multi-kelas." },
  { "en": "Aktivasi untuk klasifikasi multi-kelas?", "id": "Biasanya Sigmoid per kelas." },
  { "en": "Apa itu 'sigmoid'?", "id": "Fungsi yang memetakan nilai ke (0,1)." },
  { "en": "Apa itu 'softmax'?", "id": "Fungsi yang membuat total probabilitas jadi 1." },
  { "en": "Kapan softmax digunakan?", "id": "Untuk klasifikasi satu label (multi-class, single-label)." },
  { "en": "Apakah YOLO pakai softmax di head?", "id": "Tidak, karena objek bisa punya banyak label." },
  { "en": "Apa itu 'loss landscape'?", "id": "Visualisasi permukaan fungsi loss." },
  { "en": "Apa itu 'local minima'?", "id": "Titik terendah loss di sekitar area." },
  { "en": "Apa itu 'global minima'?", "id": "Titik terendah loss di seluruh landscape." },
  { "en": "Tujuan optimizer dalam loss landscape?", "id": "Menemukan titik minima (terendah)." },
  { "en": "Bagaimana 'momentum' membantu optimizer?", "id": "Membantu melewati local minima." },
  { "en": "Apa itu 'learning rate decay'?", "id": "Penurunan learning rate seiring waktu." },
  { "en": "Mengapa LR perlu diturunkan?", "id": "Agar bisa konvergen ke minima." },
  { "en": "Apa itu 'epoch' secara sederhana?", "id": "Satu kali melihat seluruh dataset." },
  { "en": "Apa itu 'batch' secara sederhana?", "id": "Satu kelompok kecil data." },
  { "en": "Apa itu 'iteration'?", "id": "Satu kali proses update bobot." },
  { "en": "Berapa iterasi dalam satu epoch?", "id": "Jumlah data dibagi batch size." },
  { "en": "Apa arti 'real-time' secara praktis?", "id": "Memproses lebih dari 24-30 FPS." },
  { "en": "Mengapa 30 FPS jadi patokan?", "id": "Standar umum untuk video yang mulus." },
  { "en": "Apa itu 'latency'?", "id": "Waktu tunda dari input ke output." },
  { "en": "Apa itu 'throughput'?", "id": "Jumlah data yang diproses per detik." },
  { "en": "Mana lebih penting, latency atau throughput?", "id": "Tergantung pada aplikasi spesifik." },
  { "en": "Contoh aplikasi butuh latency rendah?", "id": "Mobil otonom (self-driving cars)." },
  { "en": "Contoh aplikasi butuh throughput tinggi?", "id": "Analisis video secara offline." },
  { "en": "Apa itu 'edge device'?", "id": "Perangkat komputasi di lokasi (non-cloud)." },
  { "en": "Contoh edge device?", "id": "Jetson Nano, Raspberry Pi, smartphone." },
  { "en": "Tantangan utama di edge device?", "id": "Sumber daya komputasi yang terbatas." },
  { "en": "Solusi untuk tantangan edge?", "id": "Kuantisasi, pruning, model yang kecil." },
  { "en": "Apakah YOLO bisa tanpa koneksi internet?", "id": "Ya, setelah model di-deploy." },
  { "en": "Apa itu 'API endpoint'?", "id": "URL untuk mengakses layanan model." },
  { "en": "Bagian YOLO mana yang memprediksi kelas?", "id": "Bagian 'head' atau kepala." },
  { "en": "Bagian YOLO mana yang mengekstrak fitur?", "id": "Bagian 'backbone' atau tulang punggung." },
  { "en": "Bagian YOLO mana yang menggabungkan fitur?", "id": "Bagian 'neck' atau leher." },
  { "en": "Model gagal deteksi objek kecil, solusinya?", "id": "Naikkan resolusi gambar atau augmentasi." },
  { "en": "Model mendeteksi box kosong, mengapa?", "id": "Confidence threshold terlalu rendah." },
  { "en": "Box yang dihasilkan terlalu besar/kecil, mengapa?", "id": "Anchor box atau loss regresi." },
  { "en": "Apakah mAP tinggi selalu lebih baik?", "id": "Tidak, kecepatan bisa lebih penting." },
  { "en": "Apakah model yang lebih besar selalu lebih baik?", "id": "Lebih akurat, tapi lebih lambat." },
  { "en": "Apa itu 'baseline' model?", "id": "Model standar untuk perbandingan awal." },
  { "en": "Apa itu 'vanilla' YOLO?", "id": "Versi dasar tanpa modifikasi apapun." },
  { "en": "Apa itu 'virtual environment'?", "id": "Lingkungan Python yang terisolasi." },
  { "en": "Mengapa pakai virtual environment?", "id": "Menghindari konflik antar versi library." },
  { "en": "Apa isi file `requirements.txt`?", "id": "Daftar library Python yang dibutuhkan." },
  { "en": "Apa tujuan utama dari 'head'?", "id": "Melakukan prediksi akhir (lokasi, kelas)." },
  { "en": "Apa tujuan utama dari 'neck'?", "id": "Meningkatkan kualitas peta fitur." },
  { "en": "Apa tujuan utama 'backbone'?", "id": "Memahami isi gambar secara umum." },
  { "en": "Apa yang terjadi sebelum epoch pertama?", "id": "Data dimuat, augmentasi disiapkan." },
  { "en": "Apa yang terjadi setelah epoch terakhir?", "id": "Model final disimpan dan dievaluasi." },
  { "en": "Beda utama YOLOv3 dan YOLOv2?", "id": "YOLOv3 punya deteksi multi-skala." },
  { "en": "Beda utama YOLOv5 dan YOLOv4?", "id": "YOLOv5 dibuat di PyTorch." },
  { "en": "Apa itu 'grid' dalam konteks YOLO?", "id": "Kisi-kisi imajiner di atas gambar." },
  { "en": "Setiap sel grid bertanggung jawab untuk?", "id": "Mendeteksi objek yang pusatnya masuk." },
  { "en": "Dua komponen utama 'loss' YOLO?", "id": "Loss lokasi (box) dan klasifikasi (class)." },
  { "en": "Kapan IoU digunakan saat training?", "id": "Dalam perhitungan loss regresi box." },
  { "en": "Kapan IoU digunakan saat inferensi?", "id": "Dalam proses Non-Max Suppression (NMS)." },
  { "en": "Apa itu 'image size'?", "id": "Resolusi input gambar ke model." },
  { "en": "Apa itu 'batch size'?", "id": "Jumlah gambar diproses dalam satu iterasi." },
  { "en": "Menaikkan batch size biasanya?", "id": "Mempercepat training, butuh lebih banyak VRAM." },
  { "en": "Menurunkan learning rate biasanya?", "id": "Memperlambat training, tapi lebih stabil." },
  { "en": "Apa itu 'one-stage detector'?", "id": "Detektor yang langsung memprediksi box." },
  { "en": "Apa itu 'two-stage detector'?", "id": "Membuat proposal region, lalu klasifikasi." },
  { "en": "Contoh two-stage detector?", "id": "R-CNN, Fast R-CNN, Faster R-CNN." },
  { "en": "Mana yang lebih simpel, one-stage atau two-stage?", "id": "One-stage jauh lebih simpel." },
  { "en": "Bagaimana cara memilih varian YOLO?", "id": "Berdasarkan trade-off kecepatan dan akurasi." },
  { "en": "Untuk deteksi cepat di mobile, pilih?", "id": "Varian kecil (n/s) atau lite." },
  { "en": "Untuk akurasi maksimal di server, pilih?", "id": "Varian besar (l/x)." },
  { "en": "Apa tugas `train.py`?", "id": "Skrip untuk menjalankan proses training." },
  { "en": "Apa tugas `detect.py` atau `predict.py`?", "id": "Skrip untuk menjalankan proses inferensi." },
  { "en": "Apa tugas `val.py`?", "id": "Skrip untuk mengevaluasi model." },
  { "en": "Apa itu 'source' dalam inferensi?", "id": "Input bisa berupa gambar, video, webcam." },
  { "en": "Apa itu 'annotated image'?", "id": "Gambar output dengan bounding box." },
  { "en": "Mengapa training dihentikan oleh 'patience'?", "id": "Karena tidak ada peningkatan performa." },
  { "en": "Bagaimana cara visualisasi hasil training?", "id": "Dengan melihat grafik loss dan mAP." },
  { "en": "Grafik `val_loss` naik artinya apa?", "id": "Tanda-tanda model mulai overfitting." },
  { "en": "Apa yang direpresentasikan oleh 'weights'?", "id": "Pengetahuan yang dipelajari oleh model." },
  { "en": "Bisakah bobot YOLO dipakai di framework lain?", "id": "Perlu dikonversi ke format yang sesuai." },
  { "en": "Proses konversi model disebut apa?", "id": "Exporting atau exporting model." },
  { "en": "Format ONNX untuk apa?", "id": "Format universal untuk interoperabilitas model." },
  { "en": "Format TensorRT untuk apa?", "id": "Optimasi performa di GPU NVIDIA." },
  { "en": "Format TFLite untuk apa?", "id": "Deployment di perangkat Android dan mobile." },
  { "en": "Format CoreML untuk apa?", "id": "Deployment di perangkat Apple (iOS/macOS)." },
  { "en": "Apa itu 'width' dan 'height' box?", "id": "Lebar dan tinggi dari bounding box." },
  { "en": "Apa itu 'x_center' dan 'y_center'?", "id": "Koordinat titik tengah bounding box." },
  { "en": "Satuan koordinat box di file label?", "id": "Dinormalisasi relatif terhadap ukuran gambar." },
  { "en": "Mengapa koordinat harus dinormalisasi?", "id": "Agar independen dari resolusi gambar." },
  { "en": "Apa itu 'class ID'?", "id": "Angka integer yang mewakili kelas." },
  { "en": "Urutan class ID dimulai dari mana?", "id": "Dimulai dari angka 0." },
  { "en": "Apa tugas utama sebuah 'dataset'?", "id": "Menyediakan contoh untuk model belajar." },
  { "en": "Apa tugas 'validation set'?", "id": "Mengukur performa model secara objektif." },
  { "en": "Mengapa tidak evaluasi di training set?", "id": "Karena akan menghasilkan skor bias." },
  { "en": "Apa itu 'data leakage'?", "id": "Informasi dari data validasi/tes bocor." },
  { "en": "Bagaimana cara mencegah data leakage?", "id": "Pastikan pemisahan data benar-benar acak." },
  { "en": "Apa itu 'regression problem'?", "id": "Memprediksi nilai kontinu (angka)." },
  { "en": "Bagian mana dari YOLO yang regresi?", "id": "Prediksi koordinat bounding box." },
  { "en": "Apa itu 'classification problem'?", "id": "Memprediksi label kategori diskrit." },
  { "en": "Bagian mana dari YOLO yang klasifikasi?", "id": "Prediksi kelas dari objek." },
  { "en": "Apa itu 'binary classification'?", "id": "Klasifikasi dengan hanya dua kelas." },
  { "en": "Contoh binary classification di YOLO?", "id": "Prediksi confidence score (objek/bukan objek)." },
  { "en": "Apa itu 'feature' dalam gambar?", "id": "Pola yang dapat dikenali (tepi, tekstur)." },
  { "en": "Apa itu 'convolutional filter'?", "id": "Detektor fitur kecil yang bisa dilatih." },
  { "en": "Bagaimana model belajar filter?", "id": "Melalui proses training dengan backpropagation." },
  { "en": "Apa itu 'pooling'?", "id": "Mengurangi ukuran fitur, mengambil informasi penting." },
  { "en": "Jenis pooling paling umum?", "id": "Max pooling." },
  { "en": "Apa itu 'fully connected layer'?", "id": "Layer di mana setiap neuron terhubung." },
  { "en": "Apakah YOLO modern banyak memakainya?", "id": "Tidak, digantikan oleh konvolusi dan pooling." },
  { "en": "Apa itu 'global average pooling' (GAP)?", "id": "Mengambil rata-rata setiap feature map." },
  { "en": "Kelebihan GAP?", "id": "Mengurangi parameter dan lebih robust." },
  { "en": "Apa itu 'latency-accuracy trade-off'?", "id": "Kompromi antara kecepatan dan akurasi." },
  { "en": "Jika butuh cepat, korbankan apa?", "id": "Biasanya mengorbankan sedikit akurasi." },
  { "en": "Jika butuh akurat, korbankan apa?", "id": "Biasanya mengorbankan kecepatan inferensi." },
  { "en": "Apa itu 'pre-processing'?", "id": "Semua persiapan sebelum gambar masuk model." },
  { "en": "Apa itu 'post-processing'?", "id": "Semua langkah setelah model memberi output." },
  { "en": "Contoh langkah post-processing paling penting?", "id": "Non-Max Suppression (NMS)." },
  { "en": "Apa itu 'real-time object detection'?", "id": "Deteksi objek pada video langsung." },
  { "en": "Aplikasi paling umum YOLO?", "id": "Pengawasan, mobil otonom, robotika." },
  { "en": "Apakah YOLO bisa mendeteksi suara?", "id": "Tidak, YOLO untuk data visual." },
  { "en": "Apakah YOLO bisa mendeteksi teks?", "id": "Ya, jika dilatih pada dataset teks." },
  { "en": "Apa itu 'optical character recognition' (OCR)?", "id": "Proses mengenali karakter dalam gambar." },
  { "en": "Bagaimana YOLO membantu OCR?", "id": "Mendeteksi lokasi teks terlebih dahulu." },
  { "en": "Apa itu 'model inference'?", "id": "Proses menggunakan model untuk prediksi." },
  { "en": "Apa itu 'model training'?", "id": "Proses melatih model dengan data." },
  { "en": "Apa itu 'model evaluation'?", "id": "Proses mengukur performa model." },
  { "en": "Metrik utama untuk evaluasi deteksi?", "id": "mAP (mean Average Precision)." },
  { "en": "Metrik utama untuk kecepatan?", "id": "FPS (Frames Per Second) atau latency." },
  { "en": "Apa itu 'computer vision'?", "id": "Bidang AI untuk memahami gambar/video." },
  { "en": "Di mana posisi YOLO dalam computer vision?", "id": "Sebagai algoritma fundamental deteksi objek." },
  { "en": "YOLO memprediksi 'apa' dan 'di mana'?", "id": "Kelas objek dan lokasi bounding box." },
  { "en": "Apa analogi dari 'backbone'?", "id": "Sistem visual yang mengenali bentuk." },
  { "en": "Apa analogi dari 'neck'?", "id": "Otak yang memproses informasi visual." },
  { "en": "Apa analogi dari 'head'?", "id": "Mulut yang menyebutkan nama dan lokasi." },
  { "en": "Mana yang terjadi lebih dulu, klasifikasi atau regresi?", "id": "Keduanya diprediksi secara bersamaan." },
  { "en": "Kenapa disebut 'You Only Look Once'?", "id": "Karena gambar hanya diproses sekali." },
  { "en": "Jika model hanya deteksi objek terbesar?", "id": "Mungkin kurang fitur multi-skala." },
  { "en": "Apa unit dasar dari grid?", "id": "Sebuah 'sel' atau 'cell'." },
  { "en": "Prediksi box relatif terhadap apa?", "id": "Tepi grid cell yang bertanggung jawab." },
  { "en": "Nilai output mentah diaktivasi oleh apa?", "id": "Fungsi aktivasi seperti Sigmoid." },
  { "en": "Apa perbedaan 'training' dan 'inference'?", "id": "Training untuk belajar, inference untuk menebak." },
  { "en": "Input dari NMS?", "id": "Semua prediksi bounding box mentah." },
  { "en": "Output dari NMS?", "id": "Prediksi bounding box yang sudah disaring." },
  { "en": "Apa itu 'confidence score' secara intuisi?", "id": "Tingkat kepercayaan diri si model." },
  { "en": "Apa itu 'class score' secara intuisi?", "id": "Tebakan terbaik model untuk jenis objek." },
  { "en": "Jika box tidak muncul, coba apa?", "id": "Turunkan confidence threshold terlebih dahulu." },
  { "en": "Jika terlalu banyak box muncul?", "id": "Naikkan confidence atau IoU threshold." },
  { "en": "Apa keuntungan utama arsitektur Darknet?", "id": "Sangat efisien dan cepat." },
  { "en": "Apa keuntungan utama arsitektur PyTorch?", "id": "Sangat fleksibel untuk riset dan pengembangan." },
  { "en": "Apa itu 'label' dalam dataset?", "id": "Jawaban yang benar untuk satu gambar." },
  { "en": "Apa itu 'annotation'?", "id": "Proses membuat label (menggambar box)." },
  { "en": "Data apa yang paling penting untuk YOLO?", "id": "Gambar dan file anotasi/labelnya." },
  { "en": "Apa representasi akhir dari sebuah objek?", "id": "Satu baris teks dalam file label." },
  { "en": "Bagaimana YOLO menangani rotasi objek?", "id": "Melalui augmentasi data rotasi." },
  { "en": "Bagaimana YOLO menangani pencahayaan berbeda?", "id": "Melalui augmentasi perubahan warna/kecerahan." },
  { "en": "Apa itu 'default anchor boxes'?", "id": "Anchor box yang dihitung dari COCO." },
  { "en": "Apa itu 'custom anchor boxes'?", "id": "Anchor box yang dihitung dari dataset kita." },
  { "en": "Kapan perlu custom anchor?", "id": "Jika bentuk objek sangat spesifik." },
  { "en": "Apa yang dioptimalkan oleh optimizer?", "id": "Fungsi loss agar nilainya minimum." },
  { "en": "Apa yang diukur oleh fungsi loss?", "id": "Seberapa jauh prediksi dari kebenaran." },
  { "en": "Apa tujuan membagi data (train/val)?", "id": "Untuk evaluasi yang jujur dan adil." },
  { "en": "Bisakah set validasi dipakai untuk training?", "id": "Tidak, itu akan menyebabkan evaluasi bias." },
  { "en": "Apa arti 'generalisasi' model?", "id": "Kemampuan model bekerja pada data baru." },
  { "en": "Overfitting adalah tanda generalisasi yang?", "id": "Buruk, karena terlalu menghafal." },
  { "en": "Apa itu 'learning curve'?", "id": "Grafik performa model seiring waktu." },
  { "en": "Apa yang harus diperiksa pertama kali jika mAP rendah?", "id": "Kebenaran path data dan format label." },
  { "en": "Apa itu 'image path'?", "id": "Lokasi file gambar di dalam komputer." },
  { "en": "Apa itu 'label path'?", "id": "Lokasi file label di dalam komputer." },
  { "en": "Struktur folder yang baik untuk YOLO?", "id": "Folder terpisah untuk gambar dan label." },
  { "en": "Apa itu 'class name'?", "id": "Nama tekstual dari setiap kelas objek." },
  { "en": "Jumlah class name harus sama dengan?", "id": "Jumlah kelas (nc) di file `data.yaml`." },
  { "en": "Apa itu 'trade-off'?", "id": "Situasi mengorbankan satu hal demi lain." },
  { "en": "Trade-off utama dalam deteksi objek?", "id": "Kecepatan versus akurasi." },
  { "en": "YOLO berada di sisi mana trade-off?", "id": "Sisi yang mengutamakan kecepatan tinggi." },
  { "en": "Model seperti Faster R-CNN ada di sisi?", "id": "Sisi yang mengutamakan akurasi tinggi." },
  { "en": "Apa itu 'backpropagation' secara sederhana?", "id": "Proses menyalahkan error ke belakang." },
  { "en": "Apa itu 'gradient' secara sederhana?", "id": "Arah untuk memperbaiki kesalahan." },
  { "en": "Apa itu 'batch normalization' secara sederhana?", "id": "Menjaga proses belajar tetap stabil." },
  { "en": "Apa itu 'deployment'?", "id": "Proses menggunakan model di aplikasi nyata." },
  { "en": "Apa itu 'production environment'?", "id": "Lingkungan di mana aplikasi dijalankan." },
  { "en": "Apa itu 'local environment'?", "id": "Lingkungan di komputer kita sendiri." },
  { "en": "Langkah sebelum deployment?", "id": "Export model ke format yang sesuai." },
  { "en": "Apa itu 'SDK'?", "id": "Software Development Kit." },
  { "en": "Apa itu 'framework'?", "id": "Kerangka kerja yang menyederhanakan pengembangan." },
  { "en": "PyTorch adalah contoh dari?", "id": "Sebuah framework deep learning." },
  { "en": "Ultralytics YOLO adalah contoh dari?", "id": "Implementasi populer dari algoritma YOLO." },
  { "en": "Apa itu 'open source'?", "id": "Kode sumbernya terbuka untuk publik." },
  { "en": "Keuntungan open source?", "id": "Transparansi, kolaborasi, dan gratis." },
  { "en": "Siapa yang bisa menggunakan kode YOLO?", "id": "Siapa saja, sesuai lisensinya." },
  { "en": "Beda 'object detection' dan 'image recognition'?", "id": "Recognition hanya bilang 'ada kucing'." },
  { "en": "Beda 'object detection' dan 'localization'?", "id": "Detection juga memberitahu jenis objeknya." },
  { "en": "Apa itu 'bounding box overlap'?", "id": "Tumpang tindih antara dua kotak." },
  { "en": "Apa itu 'redundant detections'?", "id": "Deteksi berlebihan pada objek yang sama." },
  { "en": "Bagaimana NMS mengatasi deteksi berlebih?", "id": "Memilih box terbaik, menghapus sisanya." },
  { "en": "Apa itu 'hard thresholding'?", "id": "Keputusan tegas berdasarkan nilai batas." },
  { "en": "NMS adalah contoh dari?", "id": "Sebuah algoritma hard thresholding." },
  { "en": "Apa itu 'convolutional layer' secara sederhana?", "id": "Filter yang mencari pola di gambar." },
  { "en": "Apa itu 'feature map' secara sederhana?", "id": "Hasil pencarian pola oleh filter." },
  { "en": "Semakin dalam jaringan, fiturnya semakin?", "id": "Semakin kompleks dan abstrak." },
  { "en": "Apa itu 'parameter count'?", "id": "Jumlah total bobot yang bisa dilatih." },
  { "en": "Parameter count menandakan apa?", "id": "Kompleksitas dan ukuran sebuah model." },
  { "en": "Model dengan parameter lebih banyak, cenderung?", "id": "Lebih akurat tetapi lebih berat." },
  { "en": "Apa itu 'floating point operations' (FLOPs)?", "id": "Ukuran beban komputasi sebuah model." },
  { "en": "FLOPs lebih rendah berarti?", "id": "Model lebih cepat dan lebih efisien." },
  { "en": "Apa itu 'CPU'?", "id": "Central Processing Unit, otak komputer." },
  { "en": "Apa itu 'GPU'?", "id": "Graphics Processing Unit, untuk grafis/paralel." },
  { "en": "Apa itu 'VRAM'?", "id": "Video RAM, memori di kartu GPU." },
  { "en": "Mengapa VRAM penting untuk YOLO?", "id": "Menampung model, data, dan perhitungan." },
  { "en": "Apa itu 'bottleneck' dalam komputasi?", "id": "Bagian paling lambat dari suatu proses." },
  { "en": "Apa bottleneck paling umum saat training?", "id": "Proses memuat data (I/O) atau GPU." },
  { "en": "Apa itu 'data pipeline'?", "id": "Alur proses data dari disk ke model." },
  { "en": "Tujuan optimasi data pipeline?", "id": "Agar GPU tidak pernah 'menganggur'." },
  { "en": "Apa itu 'debugging'?", "id": "Proses mencari dan memperbaiki kesalahan." },
  { "en": "Langkah pertama debugging mAP nol?", "id": "Verifikasi path dataset dan format label." },
  { "en": "Apa itu 'command-line interface' (CLI)?", "id": "Antarmuka berbasis teks di terminal." },
  { "en": "Bagaimana YOLO seringkali dijalankan?", "id": "Melalui perintah-perintah di CLI." },
  { "en": "Apa itu 'API'?", "id": "Application Programming Interface." },
  { "en": "Manfaat API untuk YOLO?", "id": "Mengintegrasikan model ke aplikasi lain." },
  { "en": "Apa itu 'webcam stream'?", "id": "Aliran video langsung dari webcam." },
  { "en": "Bisakah YOLO berjalan pada webcam stream?", "id": "Ya, itu adalah salah satu demo umum." },
  { "en": "Apa itu 'video file'?", "id": "Rekaman video yang disimpan." },
  { "en": "Apa itu 'image folder'?", "id": "Direktori yang berisi banyak gambar." },
  { "en": "Apa itu 'model architecture'?", "id": "Rancangan atau cetak biru sebuah model." },
  { "en": "Apa itu 'model weights'?", "id": "Isi atau pengetahuan dari model." },
  { "en": "Arsitektur dan bobot bersama-sama membentuk?", "id": "Sebuah model yang siap digunakan." },
  { "en": "Apa itu 'final layer'?", "id": "Lapisan terakhir sebelum output." },
  { "en": "Apa itu 'input layer'?", "id": "Lapisan pertama yang menerima data." },
  { "en": "Ukuran input layer ditentukan oleh?", "id": "Resolusi gambar input (imgsz)." },
  { "en": "Ukuran output layer ditentukan oleh?", "id": "Jumlah grid, box, dan kelas." }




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
