# Lise-ortaokul-dil-s-nav-hesaplama
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Sınav Yüzde Hesaplama</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap');

        body {
            margin: 0;
            padding: 0;
            font-family: 'Poppins', sans-serif;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(120deg, #2980b9, #6dd5fa, #ffffff);
            background-size: 600% 600%;
            animation: gradientBG 15s ease infinite;
        }

        @keyframes gradientBG {
            0%{background-position:0% 50%;}
            50%{background-position:100% 50%;}
            100%{background-position:0% 50%;}
        }

        .container {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(15px);
            padding: 30px 25px;
            border-radius: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.3);
            width: 100%;
            max-width: 400px;
            text-align: center;
            animation: pop 0.6s ease;
        }

        @keyframes pop {
            0% { transform: scale(0.9); opacity: 0;}
            100% { transform: scale(1); opacity: 1;}
        }

        h2 {
            font-size: 28px;
            color: #fff;
            margin-bottom: 10px;
        }

        .info {
            font-size: 14px;
            color: #e0e0e0;
            margin-bottom: 20px;
        }

        label {
            display: block;
            text-align: left;
            margin-top: 15px;
            color: #fff;
            font-weight: 500;
        }

        input {
            width: 100%;
            padding: 12px;
            margin-top: 5px;
            border-radius: 12px;
            border: none;
            outline: none;
            font-size: 16px;
            background: rgba(255,255,255,0.25);
            color: #fff;
            backdrop-filter: blur(10px);
            transition: 0.3s;
        }

        input:focus {
            background: rgba(255,255,255,0.35);
            box-shadow: 0 0 10px rgba(255,255,255,0.6);
        }

        button {
            width: 100%;
            padding: 14px;
            margin-top: 20px;
            border-radius: 15px;
            border: none;
            font-size: 18px;
            font-weight: 600;
            color: #fff;
            background: linear-gradient(135deg, #1abc9c, #16a085);
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            transform: scale(1.05);
            background: linear-gradient(135deg, #16a085, #1abc9c);
        }

        .result {
            margin-top: 20px;
            font-size: 22px;
            font-weight: bold;
            color: #fff;
            background: rgba(0,0,0,0.25);
            padding: 12px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            backdrop-filter: blur(10px);
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>Sınav Hesaplama 🎓</h2>
        <p class="info">Bilinmeyen notu boş bırakın, diğerlerini doldurun.</p>

        <label>Konuşma (25%)</label>
        <input type="number" id="konusma" placeholder="Bilinmiyorsa boş bırak" />

        <label>Yazılı (50%)</label>
        <input type="number" id="yazili" placeholder="Bilinmiyorsa boş bırak" />

        <label>Dinleme (25%)</label>
        <input type="number" id="dinleme" placeholder="Bilinmiyorsa boş bırak" />

        <label>Toplam Not</label>
        <input type="number" id="toplam" placeholder="Bilinmiyorsa boş bırak" />

        <button onclick="hesapla()">Hesapla</button>

        <div class="result" id="sonuc"></div>
    </div>
    <script>
        function hesapla() {
            const k = document.getElementById('konusma').value;
            const y = document.getElementById('yazili').value;
            const d = document.getElementById('dinleme').value;
            const t = document.getElementById('toplam').value;

            const known = [k, y, d, t].filter(v => v !== "").length;
            if (known !== 3) {
                document.getElementById('sonuc').innerText = "Lütfen sadece 1 tanesini boş bırakın";
                return;
            }

            const kon = parseFloat(k) || 0;
            const yaz = parseFloat(y) || 0;
            const din = parseFloat(d) || 0;
            const top = parseFloat(t) || 0;

            if (k === "") {
                const sonuc = (top - yaz*0.50 - din*0.25) / 0.25;
                return document.getElementById('sonuc').innerText = "Konuşma Notu: " + sonuc.toFixed(2);
            }
            if (y === "") {
                const sonuc = (top - kon*0.25 - din*0.25) / 0.50;
                return document.getElementById('sonuc').innerText = "Yazılı Notu: " + sonuc.toFixed(2);
            }
            if (d === "") {
                const sonuc = (top - kon*0.25 - yaz*0.50) / 0.25;
                return document.getElementById('sonuc').innerText = "Dinleme Notu: " + sonuc.toFixed(2);
            }
            if (t === "") {
                const sonuc = kon*0.25 + yaz*0.50 + din*0.25;
                return document.getElementById('sonuc').innerText = "Toplam Not: " + sonuc.toFixed(2);
            }
        }
    </script>
</body>
</html>
