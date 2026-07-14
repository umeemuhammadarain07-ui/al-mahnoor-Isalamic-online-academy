<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AL-MAHNOOR ISLAMIC ONLINE ACADEMY</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@700;800;900&family=Noto+Nastaliq+Urdu:wght@700;800&display=swap');
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Arial', sans-serif; 
            background: linear-gradient(135deg, #071007, #102010);
            color: #f5f5f5; 
            line-height: 2; 
            font-size: 17px;
        }
        .header {
            background: linear-gradient(135deg, #0a2a0a, #1a3a1a);
            color: white;
            text-align: center;
            padding: 45px 20px 55px 20px;
            border-bottom: 5px solid #FFD700;
            box-shadow: 0 5px 30px rgba(255,215,0,0.3);
        }
        
        /* Beautiful Name Frame */
        .name-frame {
            background: linear-gradient(135deg, rgba(255,215,0,0.25), rgba(255,215,0,0.1));
            border: 3px solid #FFD700;
            border-radius: 25px;
            padding: 22px 20px;
            margin: 15px auto;
            max-width: 680px;
            box-shadow: 0 0 35px rgba(255,215,0,0.6), inset 0 0 15px rgba(255,215,0,0.15);
            animation: frameGlow 2.5s ease-in-out infinite alternate;
        }
        @keyframes frameGlow {
            from { box-shadow: 0 0 25px rgba(255,215,0,0.5), inset 0 0 10px rgba(255,215,0,0.1); }
            to { box-shadow: 0 0 45px rgba(255,215,0,0.8), inset 0 0 20px rgba(255,215,0,0.25); }
        }

        .academy-name-en {
            font-family: 'Poppins', sans-serif;
            font-size: 36px;
            font-weight: 900;
            letter-spacing: 3px;
            background: linear-gradient(90deg, #FFD700, #FFF8DC, #FFA500, #FFD700);
            background-size: 300% 100%;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: textShine 3s linear infinite;
            margin-bottom: 8px;
        }
        @keyframes textShine {
            0% { background-position: 0% 50%; }
            100% { background-position: 100% 50%; }
        }

        .academy-name-urdu {
            font-family: 'Noto Nastaliq Urdu', serif;
            font-size: 28px;
            font-weight: 800;
            color: #FFFBCC;
            text-shadow: 0 0 12px #FFD700;
        }

        .bismillah { font-size: 32px; margin-bottom: 12px; color: #FFD700; font-weight: 800; text-shadow: 0 0 15px #FFD700; }
        .tagline { font-size: 17px; font-weight: 600; color: #FFD700; margin-top: 12px; }
        .highlight { background: linear-gradient(135deg, #FFD700, #FFC107); color: #0a140a; padding: 12px 28px; border-radius: 30px; display: inline-block; margin: 12px; font-weight: 800; font-size: 17px; box-shadow: 0 0 20px rgba(255,215,0,0.7); }
        .principal { color: #FFD700; font-size: 18px; margin-top: 10px; font-weight: 800; text-shadow: 0 0 8px #FFD700; }
        
        .container { max-width: 1050px; margin: 0 auto; padding: 20px; }
        .section { 
            background: linear-gradient(135deg, #152515, #1e321e); 
            margin: 30px 0; 
            padding: 35px; 
            border-radius: 25px; 
            box-shadow: 0 0 35px rgba(255,215,0,0.35);
            border-right: 8px solid #FFD700;
            transition: all 0.4s;
        }
        .section:hover { box-shadow: 0 0 45px rgba(255,215,0,0.5); }
        .section h3 { 
            color: #FFD700; 
            font-size: 28px; 
            margin-bottom: 20px; 
            border-bottom: 4px solid #FFD700;
            padding-bottom: 10px;
            text-align: center;
            font-weight: 800;
            text-shadow: 0 0 10px rgba(255,215,0,0.4);
        }

        /* Islamic Books Pic */
        .islamic-pic {
            width: 100%;
            height: 280px;
            object-fit: cover;
            border-radius: 20px;
            margin: 20px 0;
            box-shadow: 0 0 25px rgba(255,215,0,0.4);
            border: 3px solid #FFD700;
        }

        /* Beautiful Course Cards */
        .course {
            background: linear-gradient(135deg, #1e321e, #263d26);
            padding: 25px;
            margin: 18px 0;
            border-radius: 20px;
            border-left: 6px solid #FFD700;
            box-shadow: 0 0 20px rgba(255,215,0,0.25);
            transition: all 0.4s;
        }
        .course:hover { 
            background: linear-gradient(135deg, #263d26, #2e4a2e); 
            transform: translateX(-10px); 
            box-shadow: 0 0 30px rgba(255,215,0,0.6); 
        }
        .course h4 { 
            color: #FFD700; 
            margin-bottom: 12px; 
            font-size: 22px; 
            font-weight: 800; 
            text-shadow: 0 0 8px rgba(255,215,0,0.4);
        }
        .course h4::before { content: '📖 '; }
        .course p { font-size: 16px; font-weight: 500; color: #e8e8e8; margin: 8px 0; }
        .duration { 
            font-size: 15px; 
            color: #B8E8B8; 
            font-weight: 700; 
            background: rgba(255,215,0,0.15); 
            padding: 6px 16px; 
            border-radius: 15px; 
            display: inline-block; 
            border: 1px solid #FFD700; 
            margin-top: 10px;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 22px;
            margin-top: 25px;
        }
        .feature-box {
            background: linear-gradient(135deg, #1e321e, #263d26);
            border: 3px solid #FFD700;
            padding: 25px;
            border-radius: 20px;
            text-align: center;
            font-weight: 800;
            color: #FFD700;
            box-shadow: 0 0 20px rgba(255,215,0,0.3);
            transition: all 0.4s;
        }
        .feature-box:hover { transform: translateY(-8px); box-shadow: 0 0 30px rgba(255,215,0,0.6); }
        .feature-box span { font-size: 40px; display: block; margin-bottom: 10px; text-shadow: 0 0 15px #FFD700; }

        .timing-box {
            background: linear-gradient(135deg, #263d26, #2e4a2e);
            padding: 30px;
            border-radius: 20px;
            margin: 25px 0;
            border: 3px dashed #FFD700;
            text-align: center;
            box-shadow: 0 0 25px rgba(255,215,0,0.3);
        }
        .timing-box h4 { color: #FFD700; font-size: 24px; margin-bottom: 18px; }
        .time-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
        }
        .time-item { 
            background: rgba(255,215,0,0.1);
            padding: 15px;
            border-radius: 15px;
            font-size: 18px; 
            color: #FFD700; 
            font-weight: 800;
            border: 2px solid #FFD700;
            transition: all 0.3s;
        }
        .time-item:hover { background: rgba(255,215,0,0.2); transform: scale(1.08); }

        .contact {
            background: linear-gradient(135deg, #051005, #0f200f);
            color: #FFD700;
            text-align: center;
            padding: 40px 20px;
            border-radius: 25px;
            border: 4px solid #FFD700;
            box-shadow: 0 0 30px rgba(255,215,0,0.4);
        }
        .whatsapp-btn {
            display: inline-block;
            background: linear-gradient(135deg, #25D366, #1ebe5a);
            color: white;
            padding: 16px 38px;
            border-radius: 35px;
            margin-top: 20px;
            text-decoration: none;
            font-weight: 800;
            font-size: 18px;
            box-shadow: 0 0 25px rgba(37,211,102,0.6);
            transition: all 0.4s;
        }
        .whatsapp-btn:hover { transform: scale(1.1); }
        
        .footer {
            text-align: center;
            padding: 25px;
            color: #B8E8B8;
            background: #051005;
            border-top: 3px solid #FFD700;
        }
    </style>
</head>
<body>

    <div class="header">
        <div class="bismillah">🌙 بسم اللہ الرحمن الرحیم 🌙</div>
        
        <!-- Beautiful Name Frame - Ek Sath -->
        <div class="name-frame">
            <h1 class="academy-name-en">✨ AL-MAHNOOR ISLAMIC ONLINE ACADEMY ✨</h1>
            <h2 class="academy-name-urdu">المہنور اسلامک آن لائن اکیڈمی</h2>
        </div>
        
        <p class="tagline">📚 Illuminating Minds with Sacred Knowledge 📚</p>
        <p class="tagline">🏠 گھر بیٹھے پردے میں محفوظ رہ کر دین سیکھیں</p>
        <div class="highlight">👩‍🎓 صرف بچیوں اور اسلامی بہنوں کے لیے 👩‍🎓</div>
        <p class="principal">⭐ نگرانی: پرنسپل محترمہ مہنور قادری صاحبہ ⭐</p>
    </div>

    <div class="container">
        
        <div class="section">
            <h3>🌟 ABOUT US / ہمارے بارے میں 🌟</h3>
            <p>السلام علیکم ورحمة اللہ وبرکاتہ</p>
            <p>الْمہنور اسلامک آن لائن اکیڈمی کا مقصد ان بچیوں اور بڑی اسلامی بہنوں کو آسان اور معیاری طریقے سے قرآن و دین کی تعلیم دینا ہے جو گھر پر پردے میں رہ کر اپنی آخرت سنوارنا چاہتی ہیں۔</p>
            <p>تمام کلاسز ماہر عالمات کی نگرانی میں لی جاتی ہیں۔</p>
        </div>

        <!-- Islamic Kutob Pic Section -->
        <div class="section">
            <img src="https://images.unsplash.com/photo-1604863331845-384b3173b18f?q=80&w=1000" class="islamic-pic" alt="Islamic Books Quran">
            <h3>📖 OUR LEARNING RESOURCES / ہمارے تعلیمی وسائل 📖</h3>
            <p style="text-align:center; font-weight:600">اکیڈمی میں قرآن، حدیث، فقہ اور اسلامی کتب کی مدد سے آسان انداز میں پڑھایا جاتا ہے۔ ہر طالبہ کو علم کا نور عطا کیا جائے گا ان شاءاللہ</p>
        </div>

        <div class="section">
            <h3>📖 OUR COURSES / ہمارے کورسز 📖</h3>
            <p style="text-align:center; font-weight:700; color:#FFD700; margin-bottom:20px;">بنیادی علم سے لے کر اعلیٰ دینی تعلیم تک</p>

            <div class="course">
                <h4>TAJWEED O QIRAT / تجوید و قراءت</h4>
                <p>نورانی قاعدہ سے قرآن کی بنیاد۔ تجوید کے اصولوں کے ساتھ درست مخارج اور صفات سیکھیں۔ خوبصورت تلاوت کی مکمل تربیت دی جاتی ہے۔</p>
                <p class="duration">Duration: 6 Months / دورانیہ: 6 ماہ</p>
            </div>

            <div class="course">
                <h4>DARS E NIZAMI / درس نظامی</h4>
                <p>فقہ، حدیث، تفسیر، عربی گرامر اور اسلامی تاریخ پر مشتمل مکمل روایتی نصاب۔ عالمہ بننے کے لیے بہترین کورس۔</p>
                <p class="duration">Duration: 6 Years / دورانیہ: 6 سال</p>
            </div>

            <div class="course">
                <h4>FEZANY SHARIAT / فیضانِ شریعت</h4>
                <p>روزمرہ زندگی کے اسلامی احکامات۔ نماز، روزہ، زکوٰة، حج، نکاح، طلاق اور خرید و فروخت کے شرعی مسائل۔</p>
                <p class="duration">Duration: 2.5 Years / دورانیہ: 2.5 سال</p>
            </div>

            <div class="course">
                <h4>FARZ ULOOM / فرض علوم</h4>
                <p>ہر مسلمان خاتون کے لیے لازمی علم۔ عقائد، عبادات، طہارت، اور مسنون دعائیں۔ بنیادی دینی معلومات کا مکمل پیکج۔</p>
                <p class="duration">Duration: 3 Months / دورانیہ: 3 ماہ</p>
            </div>

            <div class="course">
                <h4>SHORT COURSES / مختصر کورسز</h4>
                <p>سیرت النبی ﷺ، مسنون دعائیں، اسلامی تاریخ اور عربی زبان کے مختصر لیکن فائدہ مند کورسز۔</p>
                <p class="duration">Duration: 1-3 Months / دورانیہ: 1-3 ماہ</p>
            </div>

            <div class="timing-box">
                <h4>⏰ CLASS TIMINGS / کلاس کا وقت ⏰</h4>
                <div class="time-grid">
                    <div class="time-item">🌅 Morning</div>
                    <div class="time-item">☀️ Afternoon</div>
                    <div class="time-item">🌆 Evening</div>
                    <div class="time-item">🌙 Night</div>
                </div>
                <p style="color:#FFD700; font-weight:800; margin-top:15px;">✨ Pick Your Convenient Time ✨</p>
            </div>

            <div class="features">
                <div class="feature-box">
                    <span>💰</span>
                    Affordable Fees<br>بہت مناسب فیس
                </div>
                <div class="feature-box">
                    <span>🎓</span>
                    Certificate<br>ہر کورس کا سرٹیفکیٹ
                </div>
                <div class="feature-box">
                    <span>👩‍🏫</span>
                    One to One Classes<br>ذاتی توجہ
                </div>
                <div class="feature-box">
                    <span>👥</span>
                    Group Classes<br>گروپ کلاس
                </div>
                <div class="feature-box">
                    <span>💻</span>
                    Google Meet<br>Zoom<br>WhatsApp
                </div>
                <div class="feature-box">
                    <span>📚</span>
                    Free Demo Class<br>مفت ڈیمو کلاس
                </div>
            </div>
        </div>

        <div class="contact">
            <h3>📞 CONTACT US / داخلے کے لیے رابطہ کریں 📞</h3>
            <p>داخلے اور فیس کی تفصیلات کے لیے ابھی رابطہ کریں:</p>
            <p>📱 WhatsApp: 0305-2701208</p>
            <p>📧 Email: umeemuhammadarain07@gmail.com</p>
            <p>🌍 Location: Punjab Pakistan - Online Worldwide</p>
            <a href="https://wa.me/923052701208" class="whatsapp-btn">🚀 WhatsApp پر کلک کریں 🚀</a>
        </div>

    </div>

    <div class="footer">
        © 2026 AL-MAHNOOR ISLAMIC ONLINE ACADEMY. All Rights Reserved. ✨<br>
        پرنسپل: محترمہ مہنور قادری صاحبہ
    </div>

</body>
</html>
