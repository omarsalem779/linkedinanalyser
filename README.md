<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>محلل LinkedIn - عمر سالم</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #0077b5 0%, #00a0dc 100%);
            color: #333;
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            overflow: hidden;
        }
        
        header {
            background: #0077b5;
            color: white;
            padding: 30px;
            text-align: center;
        }
        
        header h1 {
            font-size: 32px;
            margin-bottom: 10px;
        }
        
        .expert-section {
            padding: 30px;
            text-align: center;
            background: #f8f9fa;
        }
        
        .expert-avatar {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            margin: 0 auto 15px;
            background: #0077b5;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 40px;
        }
        
        .analyzer-section {
            padding: 30px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #0077b5;
        }
        
        input, select {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
        }
        
        .btn {
            width: 100%;
            padding: 15px;
            background: #0077b5;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            margin: 10px 0;
        }
        
        .btn:hover {
            background: #005885;
        }
        
        .btn-linkedin {
            background: #0077b5;
        }
        
        .result {
            display: none;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 10px;
            margin-top: 20px;
        }
        
        .score {
            font-size: 36px;
            font-weight: bold;
            color: #0077b5;
            margin: 15px 0;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            background: #2d3748;
            color: white;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🚀 محلل LinkedIn</h1>
            <p>حلل حسابك واحصل على نصائح مجانية</p>
        </header>
        
        <section class="expert-section">
            <div class="expert-avatar">
                👨‍💼
            </div>
            <h2>عمر سالم</h2>
            <p>خبير LinkedIn معتمد</p>
            <button class="btn btn-linkedin" onclick="window.open('https://linkedin.com/in/omarsalem779', '_blank')">
                تواصل معي على LinkedIn
            </button>
        </section>
        
        <section class="analyzer-section">
            <div class="form-group">
                <label>رابط حساب LinkedIn</label>
                <input type="url" id="linkedinUrl" placeholder="https://linkedin.com/in/اسمك">
            </div>
            
            <div class="form-group">
                <label>هدفك من التحليل</label>
                <select id="userGoal">
                    <option value="">اختر هدفك</option>
                    <option value="job">البحث عن وظيفة</option>
                    <option value="clients">جذب عملاء</option>
                    <option value="network">توسيع الشبكة</option>
                </select>
            </div>
            
            <button class="btn" onclick="analyzeProfile()">حلل حسابي</button>
            
            <div class="result" id="result">
                <h3>نتيجة التحليل:</h3>
                <div class="score" id="score">8.2/10</div>
                <div id="feedback">
                    <p><strong>نقاط القوة:</strong></p>
                    <ul>
                        <li>صورة شخصية احترافية</li>
                        <li>العنوان واضح وجذاب</li>
                    </ul>
                    <p><strong>نقاط التحسين:</strong></p>
                    <ul>
                        <li>أضف المزيد من الخبرات</li>
                        <li>اطلب توصيات من زملائك</li>
                    </ul>
                </div>
                <button class="btn" onclick="resetAnalysis()">تحليل حساب آخر</button>
            </div>
        </section>
        
        <footer>
            <p>© 2024 عمر سالم - جميع الحقوق محفوظة</p>
        </footer>
    </div>

    <script>
        function analyzeProfile() {
            const url = document.getElementById('linkedinUrl').value;
            const goal = document.getElementById('userGoal').value;
            
            if (!url) {
                alert('يرجى إدخال رابط حساب LinkedIn');
                return;
            }
            
            // محاكاة التحليل
            const scores = [7.2, 7.8, 8.2, 8.5, 7.9, 8.1];
            const randomScore = scores[Math.floor(Math.random() * scores.length)];
            
            document.getElementById('score').textContent = randomScore + '/10';
            document.getElementById('result').style.display = 'block';
        }
        
        function resetAnalysis() {
            document.getElementById('linkedinUrl').value = '';
            document.getElementById('userGoal').value = '';
            document.getElementById('result').style.display = 'none';
        }
    </script>
</body>
</html>
