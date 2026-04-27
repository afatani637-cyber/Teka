<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Teka-Teki Keluarga Hilang</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 700px;
            margin: 20px auto;
            padding: 10px;
            background-color: #f7f7f7;
            border: 1px solid #ccc;
        }
        h1, h2 {
            text-align: center;
        }
        img {
            display: block;
            margin: 20px auto;
            max-width: 100%;
            height: auto;
            border-radius: 8px;
        }
        .story {
            background-color: #fff;
            border: 1px solid #ddd;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 6px;
        }
        .question {
            background-color: #fff;
            border: 1px solid #ddd;
            padding: 15px;
            border-radius: 6px;
        }
        button {
            display: block;
            width: 100%;
            margin: 8px 0;
            padding: 10px;
            font-size: 16px;
            cursor: pointer;
            border: none;
            border-radius: 5px;
            background-color: #4287f5;
            color: white;
            transition: background-color 0.3s;
        }
        button:hover:enabled {
            background-color: #2c5db7;
        }
        button:disabled {
            background-color: #aaa;
            cursor: not-allowed;
        }
        .message {
            text-align: center;
            margin-top: 15px;
            font-weight: bold;
            font-size: 18px;
        }
        .warning {
            color: red;
            font-weight: bold;
            margin-top: 10px;
            text-align: center;
        }
    </style>
</head>
<body>

    <h1>Teka-Teki: Mencari Nama Keluarga Terakhir yang Hilang</h1>

    <div class="story">
        <p>Suatu hari di desa terpencil, terdapat sebuah keluarga beranggotakan empat orang. Mereka sangat dekat dan suka menghabiskan waktu bersama. Namun, tiba-tiba nama anggota keluarga terakhir hilang dari segala catatan. Teka-teki pun dimulai.</p>
        <p>Kamu harus menemukan siapa anggota keluarga keempat berdasarkan petunjuk yang diberikan.</p>
        <p><strong>Petunjuk sulit:</strong> Anggota keluarga terakhir adalah yang paling muda, <em>tidak memiliki jenggot</em>, dan dikenal sebagai <em>seorang tiktoker</em>.</p>
    </div>

    <!-- GANTI LINK INI DENGAN LINK GAMBAR DARI ALBUM IMGUR ANDA -->
    <img src="https://i.imgur.com/XXXXXXX.jpg" alt="Keluarga Hilang">

    <div class="question">
        <h2>Siapa nama anggota keluarga yang keempat?</h2>
        <button onclick="checkAnswer('A')" id="btnA">A. Ebi</button>
        <button onclick="checkAnswer('B')" id="btnB">B. Roni</button>
        <button onclick="checkAnswer('C')" id="btnC">C. Arkan</button>
        <button onclick="checkAnswer('D')" id="btnD">D. Gusrak</button>
        <div class="warning" id="warning" style="display:none;">
            Sekali jawab saja!
        </div>
        <div class="message" id="message"></div>
    </div>

    <script>
        let answered = false;
        function checkAnswer(choice) {
            if (answered) return;
            
            answered = true;

            const correctAnswer = 'D';
            let message = document.getElementById('message');
            let warning = document.getElementById('warning');

            if (choice === correctAnswer) {
                message.style.color = 'green';
                message.innerText = "Selamat! Jawaban kamu benar, nama anggota keluarga keempat adalah Gusrak.";
            } else {
                message.style.color = 'red';
                message.innerText = "Jawaban salah. Soal sudah dimatikan.";
                warning.style.display = "block";
            }

            document.getElementById('btnA').disabled = true;
            document.getElementById('btnB').disabled = true;
            document.getElementById('btnC').disabled = true;
            document.getElementById('btnD').disabled = true;
        }
    </script>

</body>
</html>
