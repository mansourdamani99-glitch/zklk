<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>الحقني | المساعدة العاجلة على الطريق - الفضاء الذكي</title>
    <!-- Fonts & Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Supabase JS -->
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background: radial-gradient(ellipse at 30% 40%, #0a0f1e, #03050b);
            color: #eef5ff;
            scroll-behavior: smooth;
            overflow-x: hidden;
            position: relative;
        }

        /* Stars background dynamic - moving stars */
        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .star {
            position: absolute;
            background-color: #fff;
            border-radius: 50%;
            opacity: 0.8;
            box-shadow: 0 0 8px rgba(255,255,200,0.8);
            animation: floatStar linear infinite;
        }

        @keyframes floatStar {
            0% {
                transform: translateY(0vh) translateX(0) rotate(0deg);
                opacity: 0.3;
            }
            50% {
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) translateX(20px) rotate(360deg);
                opacity: 0.2;
            }
        }

        @keyframes twinkle {
            0% { opacity: 0.2; transform: scale(1);}
            100% { opacity: 1; transform: scale(1.3);}
        }

        /* Main content layer */
        .container {
            position: relative;
            z-index: 2;
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
        }

        /* Glowing text & borders */
        .glow-text {
            text-shadow: 0 0 6px #b0f0ff, 0 0 12px #4effdc, 0 0 20px #00a6c4;
            transition: all 0.3s ease;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            border-right: 4px solid #0ff;
            padding-right: 1rem;
            display: inline-block;
            text-shadow: 0 0 5px cyan;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            background: rgba(0,0,0,0.65);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 0.8rem 2rem;
            margin-bottom: 2rem;
            border: 1px solid rgba(0,255,255,0.2);
            box-shadow: 0 0 20px rgba(0,180,220,0.2);
        }

        .logo i {
            font-size: 2rem;
            color: #0ff;
            margin-left: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: #eef5ff;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 40px;
            transition: 0.2s;
            letter-spacing: 0.5px;
            position: relative;
            cursor: pointer;
        }

        .nav-links a:hover, .nav-links a.active {
            background: rgba(0, 255, 255, 0.2);
            text-shadow: 0 0 6px cyan;
            box-shadow: 0 0 10px rgba(0,255,255,0.4);
        }

        /* Page sections */
        .page {
            display: none;
            animation: fadeSlide 0.5s ease-out;
            background: rgba(8, 12, 25, 0.55);
            backdrop-filter: blur(2px);
            border-radius: 2rem;
            padding: 2rem;
            margin-top: 1rem;
            border: 1px solid rgba(0, 255, 255, 0.25);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .active-page {
            display: block;
        }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(15px);}
            to { opacity: 1; transform: translateY(0);}
        }

        /* Cards */
        .services-grid, .features-grid, .faq-grid, .solutions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 1.8rem;
            margin-top: 2rem;
        }

        .card {
            background: rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(5px);
            border-radius: 1.5rem;
            padding: 1.5rem;
            transition: 0.25s;
            border: 1px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 8px 20px rgba(0,0,0,0.5);
        }

        .card i {
            font-size: 2.5rem;
            color: #0ff;
            margin-bottom: 1rem;
        }

        .card h3 {
            margin-bottom: 0.8rem;
            font-size: 1.5rem;
        }

        .card p {
            color: #ccddf8;
            line-height: 1.5;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: #0ff;
            box-shadow: 0 0 25px rgba(0,255,255,0.4);
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 1.8rem;
            margin-top: 2rem;
        }
        .benefit-card {
            background: rgba(15, 25, 45, 0.35);
            backdrop-filter: blur(12px);
            border-radius: 1.8rem;
            padding: 1.5rem;
            text-align: center;
            border: 1px solid rgba(0, 255, 255, 0.4);
            transition: all 0.3s;
            animation: glowPulse 2.5s infinite ease-in-out;
        }
        @keyframes glowPulse {
            0% { border-color: rgba(0, 255, 255, 0.2); box-shadow: 0 0 5px rgba(0, 255, 255, 0.1);}
            50% { border-color: rgba(0, 255, 255, 0.9); box-shadow: 0 0 25px rgba(0, 255, 255, 0.6);}
            100% { border-color: rgba(0, 255, 255, 0.2); box-shadow: 0 0 5px rgba(0, 255, 255, 0.1);}
        }
        .benefit-card p { font-size: 1rem; color: #eef5ff; }

        .btn {
            background: linear-gradient(95deg, #00b8b0, #0088aa);
            border: none;
            padding: 0.7rem 1.4rem;
            border-radius: 2rem;
            font-family: 'Cairo', sans-serif;
            font-weight: bold;
            color: white;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 0 8px cyan;
            font-size: 1rem;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid #0ff;
            color: #0ff;
        }
        .btn:hover {
            transform: scale(1.02);
            background: #00d4ff;
            color: #010101;
            box-shadow: 0 0 15px cyan;
        }

        .modern-input, .modern-textarea {
            width: 100%;
            padding: 0.9rem 1.5rem;
            margin: 0.8rem 0;
            background: rgba(20, 30, 55, 0.5);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(0, 255, 200, 0.6);
            border-radius: 60px;
            color: #ffffff;
            font-family: 'Cairo', sans-serif;
            font-size: 1rem;
            outline: none;
        }
        .modern-textarea { border-radius: 2rem; }

        .footer-social {
            margin-top: 3rem;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(12px);
            border-radius: 2rem;
            padding: 2rem;
            text-align: center;
            border: 1px solid rgba(0,255,255,0.3);
        }
        .social-icons { display: flex; justify-content: center; gap: 2rem; margin: 1.5rem 0; flex-wrap: wrap; }
        .social-icons a { color: #0ff; font-size: 2rem; transition: 0.2s; }
        .social-icons a:hover { transform: scale(1.2); text-shadow: 0 0 15px cyan; }

        .order-list { background: rgba(0,0,0,0.5); border-radius: 1rem; padding: 1rem; }
        .order-item { border-bottom: 1px solid cyan; padding: 1rem; margin-bottom: 0.5rem; }
        .status-badge { display: inline-block; padding: 0.2rem 1rem; border-radius: 30px; font-size: 0.75rem; }
        .status-pending { background: #f0b400; color: #1e1a00; }

        .extra-sections { margin-top: 3rem; display: flex; flex-direction: column; gap: 2rem; }
        .info-block { background: rgba(5, 10, 25, 0.7); border-radius: 1.8rem; padding: 1.8rem; border: 1px solid rgba(0, 255, 255, 0.2); }
        .info-block h3 { font-size: 1.8rem; margin-bottom: 1rem; color: #0ff; }

        .developers-section { display: flex; justify-content: center; gap: 2rem; flex-wrap: wrap; margin: 1rem 0; }
        .dev-card { display: flex; align-items: center; gap: 0.8rem; background: rgba(0,20,40,0.6); padding: 0.5rem 1.5rem; border-radius: 3rem; border: 1px solid cyan; }
        .fading-star { animation: starFade 1.8s infinite; font-size: 1.3rem; }
        @keyframes starFade { 0% { opacity: 0.2; transform: scale(0.8); } 50% { opacity: 1; transform: scale(1.2); } 100% { opacity: 0.2; transform: scale(0.8); } }
        .dev-name { font-size: 1.2rem; font-weight: bold; color: #0ff; }

        /* Modal styles */
        .modal {
            display: flex;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.95);
            backdrop-filter: blur(12px);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            animation: fadeIn 0.3s;
        }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .modal-content {
            background: rgba(10, 20, 40, 0.98);
            border-radius: 2rem;
            padding: 2rem;
            width: 90%;
            max-width: 480px;
            border: 1px solid #0ff;
            box-shadow: 0 0 50px rgba(0,255,255,0.4);
        }
        .auth-tabs { display: flex; gap: 1rem; margin-bottom: 1.5rem; border-bottom: 1px solid rgba(0,255,255,0.3); }
        .auth-tab { background: transparent; border: none; padding: 0.5rem 1rem; font-size: 1rem; cursor: pointer; color: #ccddf8; border-radius: 30px; transition: 0.2s; }
        .auth-tab.active { background: rgba(0,255,255,0.2); color: #0ff; text-shadow: 0 0 5px cyan; }
        .close-modal { float: left; font-size: 1.8rem; cursor: pointer; color: #0ff; transition: 0.2s; }
        .close-modal:hover { transform: scale(1.2); }
        .user-info { display: flex; align-items: center; gap: 1rem; background: rgba(0,255,255,0.1); padding: 0.3rem 1rem; border-radius: 40px; }
        #navUserStatus .btn-outline { padding: 0.2rem 0.8rem; font-size: 0.8rem; }
    </style>
</head>
<body>
<div class="stars" id="starsContainer"></div>
<div class="container">
    <nav>
        <div class="logo glow-text"><i class="fas fa-car-crash"></i> الحقني</div>
        <div class="nav-links" id="navLinks">
            <a data-page="home" class="active">🏠 الرئيسية</a>
            <a data-page="services">🛠️ الخدمات</a>
            <a data-page="request">📢 طلب مساعدة</a>
            <a data-page="myorders">📋 طلباتي</a>
            <a data-page="features">✨ الميزات</a>
            <a data-page="faq">❓ الأسئلة</a>
            <a data-page="contact">📞 تواصل</a>
        </div>
        <div id="navUserStatus"></div>
    </nav>

    <!-- الصفحات -->
    <div id="home" class="page active-page">
        <h2 class="glow-text">⭐ مرحباً بك في الحقني</h2>
        <p style="font-size:1.2rem; margin-top:1rem;">تطبيق المساعدة العاجلة للسيارات والشاحنات في الجزائر — 24 ساعة، سرعة فائقة.</p>
        <div class="services-grid" style="margin-top:2rem;">
            <div class="card"><i class="fas fa-wrench"></i><h3>ميكانيكي متنقل</h3><p>إصلاح عاجل في موقع العطل.</p></div>
            <div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل وقود</h3><p>نوصل الوقود أينما كنت.</p></div>
            <div class="card"><i class="fas fa-oil-can"></i><h3>زيوت وقطع غيار</h3><p>توصيل الزيوت المناسبة.</p></div>
            <div class="card"><i class="fas fa-truck"></i><h3>ديبناج (سحب)</h3><p>شاحنة رفع لنقل سيارتك.</p></div>
        </div>
        <div style="margin-top:2rem;text-align:center;">
            <button class="btn" id="quickRequestBtnHome">📱 اطلب المساعدة الآن</button>
        </div>
        <div class="extra-sections">
            <div class="info-block"><h3><i class="fas fa-lightbulb"></i> فكرة الموقع</h3><p>منصة جزائرية ذكية تربط السائقين بأسرع مزودي خدمات الطوارئ على الطريق.</p></div>
            <div class="info-block"><h3><i class="fas fa-mobile-alt"></i> شرح التطبيق</h3><p>اختر الخدمة، حدد موقعك، أرسل الطلب - وسيتم إرسال المساعدة فوراً.</p></div>
            <div class="info-block"><h3><i class="fas fa-chart-line"></i> فوائد التطبيق</h3><div class="benefits-grid"><div class="benefit-card"><p>سرعة الاستجابة - وصول المساعدة في أقل من 20 دقيقة</p></div><div class="benefit-card"><p>توفير الوقت والجهد - لا حاجة للبحث عن أرقام الورش</p></div><div class="benefit-card"><p>خدمة 24 ساعة طوال أيام الأسبوع</p></div><div class="benefit-card"><p>دقة تحديد الموقع عبر GPS</p></div></div></div>
            <div class="info-block"><h3><i class="fas fa-exclamation-triangle"></i> المشكلات التي يعالجها</h3><div class="solutions-grid" style="grid-template-columns: repeat(auto-fill, minmax(200px,1fr));"><div>🔧 تعطل السيارات</div><div>⛽ نفاد الوقود</div><div>🛢️ نقص الزيوت</div><div>🚚 أعطال ميكانيكية</div><div>🔩 الحاجة إلى سحب السيارة</div><div>📍 صعوبة تحديد الموقع</div></div></div>
        </div>
    </div>

    <div id="services" class="page"><h2 class="glow-text">🚛 الخدمات</h2><div class="services-grid"><div class="card"><i class="fas fa-tools"></i><h3>إصلاح ميكانيكي</h3></div><div class="card"><i class="fas fa-tint"></i><h3>توصيل الزيوت</h3></div><div class="card"><i class="fas fa-gas-pump"></i><h3>توصيل الوقود</h3></div><div class="card"><i class="fas fa-car-battery"></i><h3>قطع غيار</h3></div><div class="card"><i class="fas fa-map-marked-alt"></i><h3>توجيه إلى ورشات</h3></div><div class="card"><i class="fas fa-truck-moving"></i><h3>خدمة السحب</h3></div></div></div>
    <div id="request" class="page"><h2 class="glow-text">📢 طلب مساعدة</h2><div class="card"><form id="helpRequestForm"><select id="serviceType" class="modern-input"><option>ميكانيكي متنقل</option><option>توصيل وقود</option><option>توصيل زيوت</option><option>ديبناج (سحب)</option></select><textarea id="problemDesc" class="modern-textarea" placeholder="وصف المشكلة"></textarea><input type="tel" id="phoneReq" placeholder="رقم هاتفك" class="modern-input" required><button type="button" id="getLocationBtn" class="btn-outline btn" style="margin:0.5rem 0;">📍 تحديد موقعي</button><input type="text" id="locationLink" placeholder="رابط الموقع" class="modern-input"><button type="submit" class="btn">إرسال الطلب</button></form></div></div>
    <div id="myorders" class="page"><h2 class="glow-text">📋 طلباتي</h2><div id="ordersContainer" class="order-list"></div><button id="refreshOrdersBtn" class="btn-outline btn">تحديث</button></div>
    <div id="features" class="page"><h2 class="glow-text">💎 الميزات</h2><div class="features-grid"><div class="card"><i class="fas fa-bolt"></i><h3>هز الهاتف للتبليغ</h3></div><div class="card"><i class="fas fa-moon"></i><h3>وضع ليلي بنجوم متحركة</h3></div><div class="card"><i class="fas fa-chart-line"></i><h3>متابعة الطلبات</h3></div></div></div>
    <div id="faq" class="page"><h2 class="glow-text">❓ الأسئلة</h2><div class="faq-grid"><div class="card"><h3>كيف أطلب المساعدة؟</h3><p>اختر الخدمة وأرسل موقعك</p></div><div class="card"><h3>هل التطبيق مجاني؟</h3><p>نعم بالكامل</p></div></div></div>
    <div id="contact" class="page"><h2 class="glow-text">📞 تواصل</h2><div class="card"><p><i class="fas fa-envelope"></i> support@alhaqni.com</p><p><i class="fas fa-phone-alt"></i> 1555</p><div class="developers-section"><div class="dev-card"><span class="fading-star">⭐</span><span class="dev-name">دماني نعيمة</span></div><div class="dev-card"><span class="fading-star">⭐</span><span class="dev-name">بلعدل فاطيمة</span></div></div><hr><h3>الإبلاغ عن مشكلة</h3><form id="reportIssue"><textarea id="reportMsg" class="modern-textarea" placeholder="تفاصيل المشكلة"></textarea><button type="submit" class="btn">إرسال</button></form></div></div>

    <div class="footer-social"><div class="social-icons"><a href="#"><i class="fab fa-facebook-f"></i></a><a href="#"><i class="fab fa-instagram"></i></a><a href="#"><i class="fab fa-twitter"></i></a></div><p>© 2025 الحقني</p></div>
</div>

<!-- Modal تسجيل الدخول / إنشاء حساب -->
<div id="authModal" class="modal" style="display: flex;">
    <div class="modal-content">
        <span class="close-modal" id="closeModalBtn">&times;</span>
        <div class="auth-tabs">
            <button class="auth-tab active" id="modalLoginTab">تسجيل الدخول</button>
            <button class="auth-tab" id="modalSignupTab">إنشاء حساب جديد</button>
        </div>
        <div id="modalLoginForm">
            <input type="email" id="modalLoginEmail" placeholder="البريد الإلكتروني" class="modern-input">
            <input type="password" id="modalLoginPassword" placeholder="كلمة المرور" class="modern-input">
            <button id="modalLoginBtn" class="btn" style="width:100%">دخول</button>
        </div>
        <div id="modalSignupForm" style="display:none;">
            <input type="text" id="modalSignupName" placeholder="الاسم الكامل" class="modern-input">
            <input type="email" id="modalSignupEmail" placeholder="البريد الإلكتروني" class="modern-input">
            <input type="tel" id="modalSignupPhone" placeholder="رقم الهاتف" class="modern-input">
            <input type="password" id="modalSignupPassword" placeholder="كلمة المرور" class="modern-input">
            <button id="modalSignupBtn" class="btn" style="width:100%">إنشاء حساب</button>
        </div>
        <div id="modalAuthMsg" style="margin-top: 1rem; text-align: center; font-size: 0.8rem; color: #ffaa66;"></div>
    </div>
</div>

<script>
    // Supabase
    const SUPABASE_URL = 'https://mpbnwlzlxnqkhugdxmtb.supabase.co';
    const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im1wYm53bHpseG5xa2h1Z2R4bXRiIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzc1NTE4MjEsImV4cCI6MjA5MzEyNzgyMX0.l5GJ4Wiol38evG7GSX8GzENwyC_tKWd0-P4Y1gZ9kyI';
    const supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    let currentUser = null;

    // Modal elements
    const authModal = document.getElementById('authModal');
    const modalLoginForm = document.getElementById('modalLoginForm');
    const modalSignupForm = document.getElementById('modalSignupForm');
    const modalLoginTab = document.getElementById('modalLoginTab');
    const modalSignupTab = document.getElementById('modalSignupTab');
    const modalAuthMsg = document.getElementById('modalAuthMsg');

    function showModal() { authModal.style.display = 'flex'; }
    function closeModal() { authModal.style.display = 'none'; }
    document.getElementById('closeModalBtn').addEventListener('click', closeModal);
    // إظهار المودال في بداية الموقع إذا لم يكن مستخدم مسجل
    window.addEventListener('load', () => { 
        setTimeout(() => { 
            if(!currentUser) showModal(); 
        }, 300); 
    });

    modalLoginTab.addEventListener('click', () => {
        modalLoginTab.classList.add('active');
        modalSignupTab.classList.remove('active');
        modalLoginForm.style.display = 'block';
        modalSignupForm.style.display = 'none';
        modalAuthMsg.innerHTML = '';
    });
    modalSignupTab.addEventListener('click', () => {
        modalSignupTab.classList.add('active');
        modalLoginTab.classList.remove('active');
        modalLoginForm.style.display = 'none';
        modalSignupForm.style.display = 'block';
        modalAuthMsg.innerHTML = '';
    });

    // تسجيل الدخول
    document.getElementById('modalLoginBtn').addEventListener('click', async () => {
        const email = document.getElementById('modalLoginEmail').value;
        const password = document.getElementById('modalLoginPassword').value;
        if (!email || !password) { modalAuthMsg.innerHTML = '⚠️ الرجاء ملء البريد وكلمة المرور'; return; }
        modalAuthMsg.innerHTML = '⏳ جاري تسجيل الدخول...';
        const { data, error } = await supabase.auth.signInWithPassword({ email, password });
        if (error) { modalAuthMsg.innerHTML = '❌ ' + error.message; return; }
        modalAuthMsg.innerHTML = '✅ تم تسجيل الدخول بنجاح!';
        currentUser = data.user;
        updateUserUI();
        closeModal();
        // تفريغ الحقول
        document.getElementById('modalLoginEmail').value = '';
        document.getElementById('modalLoginPassword').value = '';
    });

    // إنشاء حساب مع إدراج البيانات في جدول users
    document.getElementById('modalSignupBtn').addEventListener('click', async () => {
        const fullName = document.getElementById('modalSignupName').value.trim();
        const email = document.getElementById('modalSignupEmail').value.trim();
        const phone = document.getElementById('modalSignupPhone').value.trim();
        const password = document.getElementById('modalSignupPassword').value;
        
        if (!fullName || !email || !phone || !password) { 
            modalAuthMsg.innerHTML = '⚠️ الرجاء ملء جميع الحقول (الاسم، البريد، الهاتف، كلمة المرور)'; 
            return; 
        }
        
        modalAuthMsg.innerHTML = '⏳ جاري إنشاء الحساب...';
        
        // 1. إنشاء المستخدم في Supabase Auth
        const { data, error } = await supabase.auth.signUp({ 
            email, 
            password,
            options: {
                data: { full_name: fullName, phone: phone }
            }
        });
        
        if (error) { 
            modalAuthMsg.innerHTML = '❌ ' + error.message; 
            return; 
        }
        
        if (data.user) {
            // 2. إدراج البيانات في جدول users (id, email, full_name, phone)
            const { error: insertError } = await supabase
                .from('users')
                .insert([{ 
                    id: data.user.id, 
                    email: email, 
                    full_name: fullName, 
                    phone: phone 
                }]);
            if (insertError) {
                console.error('Insert error:', insertError);
                modalAuthMsg.innerHTML = '⚠️ تم إنشاء الحساب ولكن حدث خطأ في حفظ البيانات الإضافية، يمكنك تسجيل الدخول.';
            } else {
                modalAuthMsg.innerHTML = '✅ تم إنشاء الحساب بنجاح! يمكنك الآن تسجيل الدخول.';
            }
        } else {
            modalAuthMsg.innerHTML = '✅ تم إنشاء الحساب بنجاح! يرجى التحقق من بريدك الإلكتروني (إذا لزم الأمر) ثم تسجيل الدخول.';
        }
        
        // تفريغ حقول التسجيل
        document.getElementById('modalSignupName').value = '';
        document.getElementById('modalSignupEmail').value = '';
        document.getElementById('modalSignupPhone').value = '';
        document.getElementById('modalSignupPassword').value = '';
        
        // التبديل إلى تبويب تسجيل الدخول بعد 1.5 ثانية
        setTimeout(() => {
            modalLoginTab.click();
            modalAuthMsg.innerHTML = '✨ قم بتسجيل الدخول باستخدام بريدك وكلمة المرور ✨';
        }, 1500);
    });

    async function logout() {
        await supabase.auth.signOut();
        currentUser = null;
        updateUserUI();
        showModal();
        // تفريغ الطلبات المعروضة
        renderOrders();
    }

    function updateUserUI() {
        const navStatus = document.getElementById('navUserStatus');
        if (currentUser) {
            navStatus.innerHTML = `<div class="user-info"><span>👤 ${currentUser.email}</span><button class="btn-outline" onclick="logout()" style="padding:0.2rem 0.8rem;">تسجيل خروج</button></div>`;
        } else {
            navStatus.innerHTML = `<button class="btn-outline" id="showLoginBtn" style="padding:0.2rem 1rem;">🔐 دخول / تسجيل</button>`;
            const showBtn = document.getElementById('showLoginBtn');
            if(showBtn) showBtn.addEventListener('click', () => showModal());
        }
    }

    async function checkSession() {
        const { data: { session } } = await supabase.auth.getSession();
        if (session) {
            currentUser = session.user;
            updateUserUI();
            if (authModal.style.display === 'flex') closeModal();
        } else {
            updateUserUI();
        }
        renderOrders(); // تحديث الطلبات بناءً على المستخدم
    }
    checkSession();

    // Stars generation
    function generateMovingStars() {
        const starsDiv = document.getElementById('starsContainer');
        starsDiv.innerHTML = '';
        for(let i=0;i<250;i++) {
            let star = document.createElement('div');
            star.classList.add('star');
            star.style.width = (Math.random()*3+1)+'px';
            star.style.height = star.style.width;
            star.style.left = Math.random()*100+'%';
            star.style.top = Math.random()*100+'%';
            star.style.animation = `floatStar ${8+Math.random()*15}s linear infinite`;
            star.style.animationDelay = Math.random()*10+'s';
            starsDiv.appendChild(star);
        }
    }
    generateMovingStars();

    // Page navigation
    const pages = ['home','services','request','myorders','features','faq','contact'];
    function showPage(pageId) {
        pages.forEach(p => document.getElementById(p).classList.remove('active-page'));
        document.getElementById(pageId).classList.add('active-page');
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.classList.remove('active');
            if(link.getAttribute('data-page') === pageId) link.classList.add('active');
        });
        window.scrollTo({ top: 0 });
    }
    document.querySelectorAll('.nav-links a').forEach(link => {
        link.addEventListener('click', (e) => { e.preventDefault(); showPage(link.getAttribute('data-page')); });
    });
    document.getElementById('quickRequestBtnHome')?.addEventListener('click', () => showPage('request'));

    // Orders (local storage for demo, مرتبطة بالمستخدم)
    let orders = JSON.parse(localStorage.getItem('haqni_orders')) || [];
    function saveOrders() { localStorage.setItem('haqni_orders', JSON.stringify(orders)); }
    function renderOrders() {
        const container = document.getElementById('ordersContainer');
        if(!container) return;
        const userOrders = orders.filter(o => o.userId === currentUser?.id);
        if(userOrders.length === 0) { container.innerHTML = '<p style="text-align:center;">✨ لا توجد طلبات بعد. قم بتقديم طلب جديد ✨</p>'; return; }
        container.innerHTML = '';
        userOrders.slice().reverse().forEach(order => {
            const div = document.createElement('div'); div.className = 'order-item';
            div.innerHTML = `<strong>${order.service}</strong><br>📞 ${order.phone}<br>📍 ${order.location}<br><span class="status-badge status-pending">${order.status}</span><br><small>${new Date(order.timestamp).toLocaleString('ar-DZ')}</small>`;
            container.appendChild(div);
        });
    }
    function addOrder(service, phone, location, desc) {
        if(!currentUser) { alert('الرجاء تسجيل الدخول أولاً'); showModal(); return false; }
        orders.push({ id: Date.now(), userId: currentUser.id, service, phone, location, description: desc, status: 'قيد الانتظار', timestamp: new Date().toISOString() });
        saveOrders(); renderOrders(); return true;
    }
    document.getElementById('helpRequestForm')?.addEventListener('submit', (e) => {
        e.preventDefault();
        if(!currentUser) { alert('يرجى تسجيل الدخول لتقديم طلب'); showModal(); return; }
        const service = document.getElementById('serviceType').value;
        const phone = document.getElementById('phoneReq').value;
        if(!phone) { alert('الرجاء إدخال رقم الهاتف'); return; }
        const location = document.getElementById('locationLink').value || 'موقع غير محدد';
        const desc = document.getElementById('problemDesc').value;
        if(addOrder(service, phone, location, desc)) {
            alert('✅ تم إرسال الطلب بنجاح!');
            e.target.reset();
            showPage('myorders');
        }
    });
    document.getElementById('getLocationBtn')?.addEventListener('click', () => {
        if(navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(pos => {
                document.getElementById('locationLink').value = `https://maps.google.com/?q=${pos.coords.latitude},${pos.coords.longitude}`;
                alert('تم تحديد موقعك بنجاح');
            }, () => alert('تعذر تحديد الموقع'));
        } else alert('المتصفح لا يدعم تحديد الموقع');
    });
    document.getElementById('refreshOrdersBtn')?.addEventListener('click', () => renderOrders());
    document.getElementById('reportIssue')?.addEventListener('submit', (e) => {
        e.preventDefault();
        const msg = document.getElementById('reportMsg').value;
        if(msg.trim()) alert('شكراً لك، تم استلام بلاغك وسنقوم بمراجعته قريباً');
        else alert('الرجاء كتابة تفاصيل المشكلة');
        e.target.reset();
    });
    
    window.logout = logout;
    renderOrders();
</script>
</body>
</html>
