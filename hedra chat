<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Hedra - هدرة | دردشة صوتية يمنية</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700;900&display=swap');
        * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        body { font-family: 'Tajawal', sans-serif; background: linear-gradient(180deg, #1a0a2e 0%, #2d1b4e 30%, #1a0a2e 100%); min-height: 100vh; color: white; padding-bottom: 80px; overflow-x: hidden; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes pulse { 0% { box-shadow: 0 0 0 0 rgba(255,0,0,0.4); } 70% { box-shadow: 0 0 0 20px rgba(255,0,0,0); } 100% { box-shadow: 0 0 0 0 rgba(255,0,0,0); } }
        @keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-5px); } }
        @keyframes micWave { 0% { transform: scale(1); } 50% { transform: scale(1.1); } 100% { transform: scale(1); } }
        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
        @keyframes giftFloat { 0% { transform: translateY(0) scale(1); opacity: 1; } 100% { transform: translateY(-100px) scale(1.5); opacity: 0; } }

        /* AUTH */
        .auth-screen { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: linear-gradient(180deg, #1a0a2e 0%, #2d1b4e 50%, #1a0a2e 100%); z-index: 9999; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 30px; }
        .auth-logo { width: 100px; height: 100px; background: linear-gradient(135deg, #ffd700, #ff6b6b); border-radius: 30px; display: flex; align-items: center; justify-content: center; font-size: 50px; box-shadow: 0 0 40px rgba(255,215,0,0.4); border: 3px solid rgba(255,215,0,0.5); margin-bottom: 20px; animation: float 3s ease-in-out infinite; }
        .auth-title { font-size: 32px; color: #ffd700; font-weight: 900; text-shadow: 0 0 15px rgba(255,215,0,0.5); margin-bottom: 5px; }
        .auth-subtitle { font-size: 14px; color: rgba(255,255,255,0.6); margin-bottom: 40px; }
        .auth-input { width: 100%; max-width: 320px; padding: 16px 20px; border-radius: 15px; border: 1px solid rgba(255,215,0,0.3); background: rgba(255,255,255,0.05); color: white; font-size: 16px; font-family: 'Tajawal', sans-serif; margin-bottom: 15px; text-align: center; direction: ltr; }
        .auth-input::placeholder { color: rgba(255,255,255,0.4); }
        .auth-btn { width: 100%; max-width: 320px; padding: 16px; border-radius: 15px; border: none; background: linear-gradient(135deg, #ffd700, #ff6b6b); color: #1a0a2e; font-size: 18px; font-weight: 900; font-family: 'Tajawal', sans-serif; cursor: pointer; margin-top: 10px; box-shadow: 0 4px 20px rgba(255,215,0,0.3); transition: transform 0.2s; }
        .auth-btn:active { transform: scale(0.98); }
        .auth-switch { margin-top: 20px; font-size: 14px; color: rgba(255,255,255,0.6); }
        .auth-switch span { color: #ffd700; font-weight: 700; cursor: pointer; }

        /* Google Sign-In Button */
        .google-btn {
            width: 100%;
            max-width: 320px;
            padding: 14px 20px;
            border-radius: 12px;
            border: none;
            background: white;
            color: #444;
            font-size: 16px;
            font-weight: 700;
            font-family: 'Tajawal', sans-serif;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transition: transform 0.2s, box-shadow 0.2s;
        }
        .google-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(0,0,0,0.4); }
        .google-btn:active { transform: scale(0.98); }
        .google-icon {
            width: 24px;
            height: 24px;
            background: linear-gradient(135deg, #4285f4, #34a853, #fbbc05, #ea4335);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 14px;
            font-weight: 900;
        }

        /* Guest Button */
        .guest-btn {
            width: 100%;
            max-width: 320px;
            padding: 14px 20px;
            border-radius: 12px;
            border: 1px solid rgba(255,255,255,0.3);
            background: rgba(255,255,255,0.08);
            color: white;
            font-size: 16px;
            font-weight: 700;
            font-family: 'Tajawal', sans-serif;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            transition: all 0.2s;
        }
        .guest-btn:hover { background: rgba(255,255,255,0.15); }
        .guest-btn:active { transform: scale(0.98); }

        .auth-flags { display: flex; gap: 15px; margin-bottom: 30px; }

        /* ===== BEAUTIFUL AUTH SCREEN ===== */
        .auth-content {
            position: relative;
            z-index: 10;
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
            max-width: 400px;
            padding: 20px;
        }

        /* Background Elements */
        .auth-bg-elements {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            overflow: hidden;
            pointer-events: none;
            z-index: 1;
        }

        .auth-bg-orb {
            position: absolute;
            font-size: 40px;
            opacity: 0.15;
            filter: blur(1px);
            animation: floatOrb 8s ease-in-out infinite;
        }

        .orb-1 { top: 10%; left: 10%; animation-delay: 0s; font-size: 50px; }
        .orb-2 { top: 20%; right: 15%; animation-delay: 1s; font-size: 35px; }
        .orb-3 { top: 50%; left: 5%; animation-delay: 2s; font-size: 45px; }
        .orb-4 { top: 60%; right: 10%; animation-delay: 3s; font-size: 30px; }
        .orb-5 { bottom: 20%; left: 20%; animation-delay: 4s; font-size: 40px; }
        .orb-6 { bottom: 30%; right: 20%; animation-delay: 5s; font-size: 55px; }
        .orb-7 { top: 35%; left: 80%; animation-delay: 2.5s; font-size: 35px; }
        .orb-8 { bottom: 15%; left: 50%; animation-delay: 1.5s; font-size: 45px; }

        @keyframes floatOrb {
            0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.15; }
            50% { transform: translateY(-30px) rotate(10deg); opacity: 0.25; }
        }

        /* Particles */
        .auth-particles {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            overflow: hidden;
            pointer-events: none;
            z-index: 2;
        }

        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: #ffd700;
            border-radius: 50%;
            animation: particleFloat 6s linear infinite;
            opacity: 0.6;
        }

        .p1 { left: 10%; top: 100%; animation-delay: 0s; }
        .p2 { left: 25%; top: 100%; animation-delay: 1s; width: 6px; height: 6px; }
        .p3 { left: 40%; top: 100%; animation-delay: 2s; }
        .p4 { left: 55%; top: 100%; animation-delay: 0.5s; width: 3px; height: 3px; }
        .p5 { left: 70%; top: 100%; animation-delay: 1.5s; }
        .p6 { left: 85%; top: 100%; animation-delay: 2.5s; width: 5px; height: 5px; }
        .p7 { left: 15%; top: 100%; animation-delay: 3s; }
        .p8 { left: 50%; top: 100%; animation-delay: 1.2s; width: 4px; height: 4px; }
        .p9 { left: 75%; top: 100%; animation-delay: 0.8s; }
        .p10 { left: 30%; top: 100%; animation-delay: 2.2s; width: 5px; height: 5px; }

        @keyframes particleFloat {
            0% { transform: translateY(0) scale(1); opacity: 0.6; }
            100% { transform: translateY(-100vh) scale(0.5); opacity: 0; }
        }

        /* Hero Section */
        .auth-hero {
            position: relative;
            width: 150px;
            height: 150px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .auth-hero-ring {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, #ffd700, #ff6b6b);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 40px rgba(255, 215, 0, 0.4), 0 0 80px rgba(255, 107, 107, 0.2);
            border: 3px solid rgba(255, 255, 255, 0.3);
            animation: heroPulse 3s ease-in-out infinite;
        }

        @keyframes heroPulse {
            0%, 100% { transform: scale(1); box-shadow: 0 0 40px rgba(255, 215, 0, 0.4); }
            50% { transform: scale(1.05); box-shadow: 0 0 60px rgba(255, 215, 0, 0.6); }
        }

        .auth-hero-center {
            font-size: 60px;
            filter: drop-shadow(0 0 10px rgba(0,0,0,0.3));
        }

        .auth-hero-waves {
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .wave {
            position: absolute;
            border-radius: 50%;
            border: 2px solid rgba(255, 215, 0, 0.3);
            animation: waveExpand 3s ease-out infinite;
        }

        .w1 { width: 140px; height: 140px; animation-delay: 0s; }
        .w2 { width: 170px; height: 170px; animation-delay: 0.5s; border-color: rgba(255, 215, 0, 0.2); }
        .w3 { width: 200px; height: 200px; animation-delay: 1s; border-color: rgba(255, 215, 0, 0.1); }

        @keyframes waveExpand {
            0% { transform: scale(0.8); opacity: 1; }
            100% { transform: scale(1.3); opacity: 0; }
        }

        /* Brand */
        .auth-brand {
            text-align: center;
            margin-bottom: 25px;
        }

        .auth-brand-title {
            font-size: 42px;
            font-weight: 900;
            color: #ffd700;
            text-shadow: 0 0 20px rgba(255, 215, 0, 0.5), 0 0 40px rgba(255, 215, 0, 0.3);
            letter-spacing: 3px;
            animation: fadeIn 1s ease;
        }

        .auth-brand-subtitle {
            font-size: 28px;
            font-weight: 900;
            color: white;
            margin-top: 5px;
            text-shadow: 0 0 15px rgba(255, 255, 255, 0.3);
        }

        .auth-brand-tagline {
            font-size: 14px;
            color: rgba(255, 255, 255, 0.6);
            margin-top: 8px;
            letter-spacing: 1px;
        }

        /* Feature Cards */
        .auth-features {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
            width: 100%;
            justify-content: center;
        }

        .auth-feature-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 215, 0, 0.2);
            border-radius: 14px;
            padding: 12px 8px;
            text-align: center;
            flex: 1;
            max-width: 80px;
            backdrop-filter: blur(10px);
            transition: all 0.3s;
        }

        .auth-feature-card:hover {
            transform: translateY(-3px);
            border-color: rgba(255, 215, 0, 0.5);
            background: rgba(255, 255, 255, 0.1);
        }

        .auth-feature-icon {
            font-size: 24px;
            margin-bottom: 5px;
        }

        .auth-feature-text {
            font-size: 10px;
            color: rgba(255, 255, 255, 0.8);
            font-weight: 700;
        }

        /* Buttons Area */
        .auth-buttons {
            width: 100%;
            max-width: 320px;
            margin-bottom: 20px;
        }

        .auth-divider {
            display: flex;
            align-items: center;
            gap: 15px;
            margin: 20px 0;
        }

        .auth-divider-line {
            flex: 1;
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
        }

        .auth-divider-text {
            font-size: 12px;
            color: rgba(255, 255, 255, 0.5);
        }

        .guest-icon {
            font-size: 18px;
        }

        /* Footer */
        .auth-footer {
            text-align: center;
            margin-top: 10px;
        }

        .auth-footer-text {
            font-size: 12px;
            color: rgba(255, 255, 255, 0.5);
            margin-bottom: 3px;
        }

        .auth-footer-sub {
            font-size: 11px;
            color: rgba(255, 255, 255, 0.3);
        }
        .auth-flag { width: 50px; height: 35px; border-radius: 5px; border: 2px solid transparent; cursor: pointer; transition: all 0.3s; display: flex; align-items: center; justify-content: center; font-size: 28px; }
        .auth-flag.active { border-color: #ffd700; box-shadow: 0 0 15px rgba(255,215,0,0.4); }

        /* APP */
        .app-container { display: none; }
        .app-container.active { display: block; }
        .header { padding: 15px; display: flex; align-items: center; justify-content: space-between; }
        .header-center { display: flex; align-items: center; gap: 12px; }
        .header-logo { width: 45px; height: 45px; background: linear-gradient(135deg, #ffd700, #ff6b6b); border-radius: 15px; display: flex; align-items: center; justify-content: center; font-size: 24px; box-shadow: 0 0 20px rgba(255,215,0,0.4); border: 2px solid rgba(255,215,0,0.5); }
        .header-title { font-size: 22px; color: #ffd700; font-weight: 900; text-shadow: 0 0 10px rgba(255,215,0,0.5); }
        .header-subtitle { font-size: 11px; color: rgba(255,255,255,0.6); }
        .header-icon { width: 40px; height: 40px; display: flex; align-items: center; justify-content: center; font-size: 22px; color: white; opacity: 0.8; cursor: pointer; }

        /* BANNERS */
        .banner-ad { margin: 10px 15px; border-radius: 16px; overflow: hidden; position: relative; height: 120px; border: 1px solid rgba(255,215,0,0.3); box-shadow: 0 5px 20px rgba(0,0,0,0.3); }
        .banner-ad.gold { background: linear-gradient(135deg, #1a0a00, #4a2c00, #1a0a00); }
        .banner-ad.purple { background: linear-gradient(135deg, #1a0033, #4a0080, #1a0033); }
        .banner-content { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; width: 100%; }
        .banner-title { font-size: 22px; font-weight: 900; color: #ffd700; text-shadow: 0 0 15px rgba(255,215,0,0.6); }
        .banner-subtitle { font-size: 14px; color: rgba(255,255,255,0.9); margin-top: 5px; }

        /* TOP BUTTONS */
        .top-buttons { display: flex; gap: 10px; padding: 10px 15px; justify-content: center; }
        .top-btn { flex: 1; padding: 12px 8px; border-radius: 14px; border: 1px solid rgba(255,215,0,0.3); color: white; font-size: 12px; font-weight: bold; text-align: center; backdrop-filter: blur(10px); box-shadow: 0 4px 15px rgba(0,0,0,0.2); cursor: pointer; transition: transform 0.2s; position: relative; }
        .top-btn:active { transform: scale(0.95); }
        .top-btn.green { background: linear-gradient(135deg, rgba(0,100,0,0.8), rgba(34,139,34,0.8)); }
        .top-btn.purple { background: linear-gradient(135deg, rgba(75,0,130,0.8), rgba(138,43,226,0.8)); }
        .top-btn.blue { background: linear-gradient(135deg, rgba(0,0,139,0.8), rgba(30,144,255,0.8)); }
        .top-btn-icon { font-size: 24px; display: block; margin-bottom: 5px; }

        /* SECTION TITLE */
        .section-title { padding: 15px; font-size: 18px; color: #ffd700; display: flex; align-items: center; gap: 10px; font-weight: 900; }
        .section-title::before { content: ''; width: 4px; height: 22px; background: linear-gradient(180deg, #ffd700, #ff6b6b); border-radius: 2px; }

        /* ROOM GRID */
        .room-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; padding: 0 15px; }
        .room-card { border-radius: 18px; overflow: hidden; border: 1px solid rgba(255,215,0,0.25); position: relative; aspect-ratio: 1; background: linear-gradient(135deg, rgba(0,0,0,0.6), rgba(30,30,60,0.8)); box-shadow: 0 5px 20px rgba(0,0,0,0.3); cursor: pointer; transition: transform 0.2s; }
        .room-card:active { transform: scale(0.97); }
        .room-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px; background: linear-gradient(90deg, #ffd700, #ff6b6b, #ffd700); }
        .room-bg { position: absolute; top: 0; left: 0; right: 0; bottom: 0; background: linear-gradient(135deg, #1a0a2e, #0d0518); opacity: 0.9; }
        .room-content { position: relative; z-index: 1; padding: 12px; height: 100%; display: flex; flex-direction: column; justify-content: space-between; }
        .room-header { display: flex; justify-content: space-between; align-items: flex-start; }
        .room-name { font-size: 14px; font-weight: 900; color: #ffd700; text-shadow: 0 0 5px rgba(255,215,0,0.3); }
        .room-status { background: rgba(0,255,0,0.2); padding: 3px 10px; border-radius: 12px; font-size: 11px; color: #00ff00; border: 1px solid rgba(0,255,0,0.3); font-weight: 700; display: flex; align-items: center; gap: 4px; }
        .room-status::before { content: ''; width: 6px; height: 6px; background: #00ff00; border-radius: 50%; animation: pulse 2s infinite; }
        .room-users { display: flex; margin-top: 8px; }
        .user-avatar-small { width: 28px; height: 28px; border-radius: 50%; border: 2px solid #ffd700; background: linear-gradient(135deg, #e94560, #ffd700); display: flex; align-items: center; justify-content: center; font-size: 12px; margin-left: -6px; box-shadow: 0 2px 8px rgba(0,0,0,0.3); }
        .room-footer { display: flex; justify-content: space-between; align-items: center; margin-top: auto; }
        .room-host { font-size: 11px; color: rgba(255,255,255,0.7); display: flex; align-items: center; gap: 4px; }
        .join-btn { background: linear-gradient(135deg, #ffd700, #ffed4e); color: #1a0a2e; border: none; padding: 6px 16px; border-radius: 15px; font-size: 12px; font-weight: 900; cursor: pointer; box-shadow: 0 4px 15px rgba(255,215,0,0.3); }

        /* PROFILE */
        .profile-header { padding: 10px 15px; display: flex; justify-content: flex-end; }
        .edit-btn { width: 40px; height: 40px; display: flex; align-items: center; justify-content: center; font-size: 20px; color: white; opacity: 0.8; cursor: pointer; }
        .profile-section { padding: 0 20px 20px; text-align: center; }
        .profile-avatar { width: 90px; height: 90px; border-radius: 50%; border: 3px solid #ffd700; margin: 0 auto 12px; background: linear-gradient(135deg, #e94560, #ffd700); display: flex; align-items: center; justify-content: center; font-size: 40px; box-shadow: 0 0 25px rgba(255,215,0,0.3); overflow: hidden; position: relative; }
        .profile-avatar .crown { position: absolute; top: -5px; right: -5px; font-size: 20px; filter: drop-shadow(0 0 5px rgba(255,215,0,0.8)); }
        .profile-info { display: flex; align-items: center; justify-content: center; gap: 8px; margin-bottom: 8px; }
        .gender-icon { width: 20px; height: 20px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 11px; background: #4a86ff; }
        .flag-icon { width: 22px; height: 15px; border-radius: 2px; background: linear-gradient(180deg, #ce1126 33%, #ffffff 33%, #ffffff 66%, #000000 66%); display: inline-block; border: 1px solid rgba(255,255,255,0.3); }
        .profile-name { font-size: 20px; font-weight: 900; color: white; }
        .profile-id { font-size: 13px; color: rgba(255,255,255,0.5); margin-bottom: 20px; display: flex; align-items: center; justify-content: center; gap: 5px; }
        .profile-id::before { content: '📋'; font-size: 11px; }
        .profile-stats { display: flex; justify-content: space-around; margin-bottom: 20px; padding: 0 5px; }
        .stat { text-align: center; position: relative; }
        .stat:first-child .stat-value { position: relative; }
        .stat:first-child .stat-value::before { content: ''; position: absolute; top: -6px; left: -8px; width: 7px; height: 7px; background: #ff4444; border-radius: 50%; }
        .stat-value { font-size: 26px; color: white; font-weight: 900; margin-bottom: 3px; }
        .stat-label { font-size: 11px; color: rgba(255,255,255,0.45); }
        .svip-banner { margin: 0 15px 18px; border-radius: 14px; overflow: hidden; position: relative; height: 90px; border: 1px solid rgba(255,215,0,0.3); background: linear-gradient(135deg, #1a0a00, #3d1f00, #1a0a00); display: flex; align-items: center; padding: 0 15px; cursor: pointer; }
        .svip-eagle { font-size: 45px; margin-left: 10px; filter: drop-shadow(0 0 10px rgba(255,165,0,0.5)); animation: float 3s ease-in-out infinite; }
        .svip-content { flex: 1; text-align: right; }
        .svip-title { font-size: 24px; font-weight: 900; color: #ffd700; text-shadow: 0 0 10px rgba(255,215,0,0.5); font-style: italic; letter-spacing: 1px; }
        .svip-subtitle { font-size: 12px; color: rgba(255,255,255,0.7); margin-top: 3px; }
        .cards-row { display: flex; gap: 10px; padding: 0 15px; margin-bottom: 18px; }
        .card { flex: 1; padding: 15px 12px; border-radius: 14px; display: flex; align-items: center; justify-content: space-between; border: 1px solid; position: relative; overflow: hidden; cursor: pointer; }
        .card-level { background: linear-gradient(135deg, #2d1b4e, #4a2c7a); border-color: rgba(138,43,226,0.4); }
        .card-vip { background: linear-gradient(135deg, #3d1f00, #5a3a00); border-color: rgba(255,215,0,0.4); }
        .card-left { font-size: 16px; font-weight: 900; color: #c084fc; }
        .card-right { font-size: 20px; font-weight: 900; color: #ffd700; font-style: italic; text-shadow: 0 0 8px rgba(255,215,0,0.4); }
        .card-vip .card-left { font-size: 26px; }
        .menu-list { padding: 0 15px; }
        .menu-item { display: flex; align-items: center; justify-content: space-between; padding: 14px 0; border-bottom: 1px solid rgba(255,255,255,0.06); cursor: pointer; transition: all 0.2s; }
        .menu-item:active { opacity: 0.7; }
        .menu-item-left { display: flex; align-items: center; gap: 12px; }
        .menu-icon { width: 26px; height: 26px; display: flex; align-items: center; justify-content: center; font-size: 18px; opacity: 0.85; }
        .menu-label { font-size: 14px; color: rgba(255,255,255,0.85); font-weight: 700; }
        .menu-arrow { font-size: 16px; color: rgba(255,255,255,0.35); }

        /* ROOM INTERIOR */
        .room-interior { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: linear-gradient(180deg, #1a0a2e 0%, #2d1b4e 40%, #1a0a2e 100%); z-index: 2000; display: none; flex-direction: column; overflow-y: auto; padding-bottom: 80px; }
        .room-interior.active { display: flex; }
        .room-top-bar { padding: 12px 15px; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid rgba(255,255,255,0.08); }
        .room-back { font-size: 22px; color: white; cursor: pointer; width: 40px; display: flex; align-items: center; }
        .room-top-title { font-size: 16px; font-weight: 900; color: #ffd700; flex: 1; text-align: center; }
        .room-top-actions { display: flex; gap: 12px; }
        .room-top-action { font-size: 20px; cursor: pointer; opacity: 0.8; }
        .room-announcement { margin: 10px 15px; padding: 10px 15px; background: rgba(255,215,0,0.1); border: 1px solid rgba(255,215,0,0.2); border-radius: 12px; font-size: 12px; color: rgba(255,255,255,0.8); display: flex; align-items: center; gap: 8px; }
        .room-announcement-icon { font-size: 16px; }
        .seats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; padding: 10px 15px; }
        .seat { aspect-ratio: 1; border-radius: 16px; display: flex; flex-direction: column; align-items: center; justify-content: center; position: relative; border: 2px solid rgba(255,255,255,0.1); background: rgba(255,255,255,0.03); cursor: pointer; transition: all 0.3s; }
        .seat.occupied { border-color: rgba(255,215,0,0.4); background: linear-gradient(135deg, rgba(255,215,0,0.1), rgba(255,107,107,0.1)); }
        .seat.mic-on { border-color: #00ff00; box-shadow: 0 0 15px rgba(0,255,0,0.3); animation: micWave 2s infinite; }
        .seat-avatar { width: 45px; height: 45px; border-radius: 50%; background: linear-gradient(135deg, #e94560, #ffd700); display: flex; align-items: center; justify-content: center; font-size: 20px; border: 2px solid rgba(255,255,255,0.2); margin-bottom: 4px; }
        .seat.occupied .seat-avatar { border-color: #ffd700; }
        .seat-name { font-size: 10px; color: rgba(255,255,255,0.7); max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; padding: 0 4px; }
        .seat-role { position: absolute; top: -5px; right: -5px; font-size: 14px; filter: drop-shadow(0 0 3px rgba(255,215,0,0.5)); }
        .seat-mic { position: absolute; bottom: 5px; left: 5px; font-size: 12px; opacity: 0.7; }
        .seat-number { position: absolute; top: 5px; left: 5px; font-size: 10px; color: rgba(255,255,255,0.3); font-weight: 700; }
        .chat-area { flex: 1; padding: 10px 15px; overflow-y: auto; max-height: 200px; }
        .chat-message { margin-bottom: 8px; font-size: 13px; line-height: 1.5; animation: fadeIn 0.3s ease; }
        .chat-user { color: #ffd700; font-weight: 700; }
        .chat-text { color: rgba(255,255,255,0.8); }
        .chat-gift { display: inline-flex; align-items: center; gap: 4px; background: rgba(255,215,0,0.15); padding: 2px 8px; border-radius: 10px; font-size: 12px; }
        .room-bottom { position: fixed; bottom: 0; left: 0; right: 0; background: linear-gradient(180deg, transparent 0%, rgba(26,10,46,0.98) 30%); padding: 10px 15px 25px; display: flex; align-items: center; gap: 10px; border-top: 1px solid rgba(255,255,255,0.08); z-index: 2001; }
        .room-action-btn { width: 45px; height: 45px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 20px; border: none; cursor: pointer; transition: transform 0.2s; }
        .room-action-btn:active { transform: scale(0.9); }
        .btn-gift { background: linear-gradient(135deg, #ffd700, #ff6b6b); box-shadow: 0 0 15px rgba(255,215,0,0.4); }
        .btn-chat { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); color: white; }
        .btn-mic { flex: 1; height: 45px; border-radius: 22px; background: linear-gradient(135deg, #e94560, #ff6b6b); border: 2px solid #ffd700; color: white; font-size: 16px; font-weight: 900; font-family: 'Tajawal', sans-serif; display: flex; align-items: center; justify-content: center; gap: 8px; cursor: pointer; box-shadow: 0 0 20px rgba(233,69,96,0.4); }
        .btn-mic.active { background: linear-gradient(135deg, #ff0000, #ff6b6b); animation: pulse 1.5s infinite; }
        .btn-hand { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); color: white; font-size: 22px; }
        .btn-hand.raised { background: linear-gradient(135deg, #ffd700, #ff6b6b); border-color: #ffd700; }

        /* GIFT PANEL */
        .gift-panel { position: fixed; bottom: 80px; left: 0; right: 0; background: linear-gradient(180deg, rgba(26,10,46,0.98), rgba(45,27,78,0.98)); border-top: 1px solid rgba(255,215,0,0.3); border-radius: 20px 20px 0 0; padding: 15px; z-index: 2002; display: none; animation: slideUp 0.3s ease; }
        .gift-panel.active { display: block; }
        .gift-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
        .gift-item { display: flex; flex-direction: column; align-items: center; padding: 10px 5px; border-radius: 12px; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); cursor: pointer; transition: all 0.2s; }
        .gift-item:active { transform: scale(0.95); background: rgba(255,215,0,0.1); }
        .gift-emoji { font-size: 32px; margin-bottom: 5px; }
        .gift-price { font-size: 11px; color: #ffd700; font-weight: 700; }
        .gift-panel-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
        .gift-panel-title { font-size: 16px; font-weight: 900; color: #ffd700; }
        .gift-panel-close { font-size: 20px; cursor: pointer; opacity: 0.6; }
        .gift-balance { font-size: 12px; color: rgba(255,255,255,0.6); display: flex; align-items: center; gap: 5px; }

        /* STORE */
        .store-tabs { display: flex; gap: 5px; padding: 10px 15px; overflow-x: auto; }
        .store-tab { padding: 8px 20px; border-radius: 20px; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); color: rgba(255,255,255,0.7); font-size: 13px; font-weight: 700; cursor: pointer; white-space: nowrap; transition: all 0.3s; }
        .store-tab.active { background: linear-gradient(135deg, #ffd700, #ff6b6b); color: #1a0a2e; border-color: transparent; }
        .store-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; padding: 10px 15px; }
        .store-item { background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); border-radius: 14px; padding: 15px 10px; text-align: center; cursor: pointer; transition: all 0.2s; }
        .store-item:active { transform: scale(0.95); }
        .store-item-emoji { font-size: 36px; margin-bottom: 8px; }
        .store-item-name { font-size: 12px; color: rgba(255,255,255,0.8); margin-bottom: 5px; }
        .store-item-price { font-size: 14px; color: #ffd700; font-weight: 900; }
        .coin-packages { padding: 10px 15px; }
        .coin-package { display: flex; align-items: center; justify-content: space-between; padding: 15px; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); border-radius: 14px; margin-bottom: 10px; cursor: pointer; transition: all 0.2s; }
        .coin-package:active { transform: scale(0.98); }
        .coin-package-left { display: flex; align-items: center; gap: 12px; }
        .coin-package-icon { font-size: 30px; }
        .coin-package-info { text-align: right; }
        .coin-package-amount { font-size: 18px; font-weight: 900; color: #ffd700; }
        .coin-package-bonus { font-size: 11px; color: #00ff00; }
        .coin-package-price { font-size: 18px; font-weight: 900; color: white; }

        /* FRIENDS */
        .friends-tabs { display: flex; padding: 0 15px; border-bottom: 1px solid rgba(255,255,255,0.08); }
        .friends-tab { flex: 1; padding: 12px; text-align: center; font-size: 14px; font-weight: 700; color: rgba(255,255,255,0.5); cursor: pointer; position: relative; transition: all 0.3s; }
        .friends-tab.active { color: #ffd700; }
        .friends-tab.active::after { content: ''; position: absolute; bottom: 0; left: 30%; right: 30%; height: 3px; background: linear-gradient(90deg, #ffd700, #ff6b6b); border-radius: 3px; }
        .friend-item { display: flex; align-items: center; gap: 12px; padding: 12px 15px; border-bottom: 1px solid rgba(255,255,255,0.06); cursor: pointer; }
        .friend-item:active { background: rgba(255,255,255,0.03); }
        .friend-avatar { width: 50px; height: 50px; border-radius: 50%; background: linear-gradient(135deg, #e94560, #ffd700); display: flex; align-items: center; justify-content: center; font-size: 22px; border: 2px solid rgba(255,255,255,0.15); }
        .friend-avatar.online { border-color: #00ff00; box-shadow: 0 0 10px rgba(0,255,0,0.3); }
        .friend-info { flex: 1; }
        .friend-name { font-size: 15px; font-weight: 700; color: white; margin-bottom: 3px; }
        .friend-status { font-size: 12px; color: rgba(255,255,255,0.5); }
        .friend-status.online { color: #00ff00; }
        .friend-action { font-size: 20px; opacity: 0.6; cursor: pointer; }

        /* CHAT SCREEN */
        .chat-screen { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: linear-gradient(180deg, #1a0a2e 0%, #2d1b4e 50%, #1a0a2e 100%); z-index: 3000; display: none; flex-direction: column; }
        .chat-screen.active { display: flex; }
        .chat-header { padding: 12px 15px; display: flex; align-items: center; gap: 12px; border-bottom: 1px solid rgba(255,255,255,0.08); }
        .chat-back { font-size: 22px; cursor: pointer; }
        .chat-avatar { width: 40px; height: 40px; border-radius: 50%; background: linear-gradient(135deg, #e94560, #ffd700); display: flex; align-items: center; justify-content: center; font-size: 18px; }
        .chat-user-info { flex: 1; }
        .chat-user-name { font-size: 15px; font-weight: 900; }
        .chat-user-status { font-size: 11px; color: #00ff00; }
        .chat-messages { flex: 1; padding: 15px; overflow-y: auto; display: flex; flex-direction: column; gap: 10px; }
        .chat-bubble { max-width: 75%; padding: 10px 14px; border-radius: 16px; font-size: 14px; line-height: 1.5; animation: fadeIn 0.3s ease; }
        .chat-bubble.sent { align-self: flex-end; background: linear-gradient(135deg, #ffd700, #ff6b6b); color: #1a0a2e; border-bottom-right-radius: 4px; }
        .chat-bubble.received { align-self: flex-start; background: rgba(255,255,255,0.1); color: white; border-bottom-left-radius: 4px; }
        .chat-bubble-time { font-size: 10px; opacity: 0.6; margin-top: 4px; text-align: left; }
        .chat-input-area { padding: 10px 15px 25px; display: flex; gap: 10px; align-items: center; border-top: 1px solid rgba(255,255,255,0.08); }
        .chat-input { flex: 1; padding: 12px 16px; border-radius: 22px; border: 1px solid rgba(255,255,255,0.15); background: rgba(255,255,255,0.08); color: white; font-size: 14px; font-family: 'Tajawal', sans-serif; }
        .chat-input::placeholder { color: rgba(255,255,255,0.4); }
        .chat-send { width: 45px; height: 45px; border-radius: 50%; background: linear-gradient(135deg, #ffd700, #ff6b6b); border: none; display: flex; align-items: center; justify-content: center; font-size: 18px; cursor: pointer; color: #1a0a2e; }

        /* BOTTOM NAV */
        .bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; background: linear-gradient(180deg, transparent 0%, rgba(26,10,46,0.98) 30%); padding: 12px 0 20px; display: flex; justify-content: space-around; align-items: center; border-top: 1px solid rgba(255,255,255,0.08); backdrop-filter: blur(10px); z-index: 1000; }
        .nav-item { text-align: center; color: rgba(255,255,255,0.4); text-decoration: none; font-size: 24px; transition: all 0.3s; display: flex; flex-direction: column; align-items: center; position: relative; padding: 5px 15px; }
        .nav-item.active { color: #c084fc; }
        .nav-item.active::after { content: ''; position: absolute; bottom: -8px; width: 6px; height: 6px; background: #ff4444; border-radius: 50%; }
        .nav-item .nav-icon { font-size: 26px; display: block; }

        /* SECTIONS */
        .section { display: none; animation: fadeIn 0.3s ease; }
        .section.active { display: block; }
        .empty-state { padding: 60px 20px; text-align: center; opacity: 0.5; }
        .empty-state-icon { font-size: 50px; margin-bottom: 15px; }
        .empty-state-text { font-size: 14px; }

        /* NOTIFICATION */
        .notification { position: fixed; top: 20px; left: 50%; transform: translateX(-50%) translateY(-100px); background: linear-gradient(135deg, #ffd700, #ff6b6b); color: #1a0a2e; padding: 12px 25px; border-radius: 25px; font-size: 14px; font-weight: 700; z-index: 9999; box-shadow: 0 5px 25px rgba(255,215,0,0.4); transition: transform 0.5s ease; }
        .notification.show { transform: translateX(-50%) translateY(0); }

        /* WALLET */
        .wallet-balance { margin: 15px; padding: 25px; background: linear-gradient(135deg, rgba(255,215,0,0.15), rgba(255,107,107,0.15)); border: 1px solid rgba(255,215,0,0.3); border-radius: 20px; text-align: center; }
        .wallet-balance-icon { font-size: 40px; margin-bottom: 10px; }
        .wallet-balance-amount { font-size: 36px; font-weight: 900; color: #ffd700; }
        .wallet-balance-label { font-size: 14px; color: rgba(255,255,255,0.6); margin-top: 5px; }
        .wallet-actions { display: flex; gap: 10px; padding: 0 15px; margin-top: 15px; }
        .wallet-action { flex: 1; padding: 15px; border-radius: 14px; background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1); text-align: center; cursor: pointer; }
        .wallet-action-icon { font-size: 24px; margin-bottom: 5px; }
        .wallet-action-label { font-size: 12px; color: rgba(255,255,255,0.8); }
    </style>
</head>
<body>

    <!-- AUTH SCREEN - Beautiful Login -->
    <div class="auth-screen" id="authScreen">
        <!-- Background Images / Decorative Elements -->
        <div class="auth-bg-elements">
            <div class="auth-bg-orb orb-1">🎙️</div>
            <div class="auth-bg-orb orb-2">💬</div>
            <div class="auth-bg-orb orb-3">🎵</div>
            <div class="auth-bg-orb orb-4">🎁</div>
            <div class="auth-bg-orb orb-5">🌟</div>
            <div class="auth-bg-orb orb-6">🔥</div>
            <div class="auth-bg-orb orb-7">🎮</div>
            <div class="auth-bg-orb orb-8">💎</div>
        </div>

        <!-- Floating Particles -->
        <div class="auth-particles">
            <div class="particle p1"></div>
            <div class="particle p2"></div>
            <div class="particle p3"></div>
            <div class="particle p4"></div>
            <div class="particle p5"></div>
            <div class="particle p6"></div>
            <div class="particle p7"></div>
            <div class="particle p8"></div>
            <div class="particle p9"></div>
            <div class="particle p10"></div>
        </div>

        <!-- Main Content -->
        <div class="auth-content">
            <!-- Hero Image -->
            <div class="auth-hero">
                <div class="auth-hero-ring">
                    <div class="auth-hero-center">🎙️</div>
                </div>
                <div class="auth-hero-waves">
                    <div class="wave w1"></div>
                    <div class="wave w2"></div>
                    <div class="wave w3"></div>
                </div>
            </div>

            <!-- Title -->
            <div class="auth-brand">
                <div class="auth-brand-title">Hedra</div>
                <div class="auth-brand-subtitle">هدرة</div>
                <div class="auth-brand-tagline">دردشة صوتية يمنية</div>
            </div>

            <!-- Feature Cards -->
            <div class="auth-features">
                <div class="auth-feature-card">
                    <div class="auth-feature-icon">🎙️</div>
                    <div class="auth-feature-text">غرف صوتية</div>
                </div>
                <div class="auth-feature-card">
                    <div class="auth-feature-icon">👥</div>
                    <div class="auth-feature-text">أصدقاء جدد</div>
                </div>
                <div class="auth-feature-card">
                    <div class="auth-feature-icon">🎁</div>
                    <div class="auth-feature-text">هدايا</div>
                </div>
                <div class="auth-feature-card">
                    <div class="auth-feature-icon">🏆</div>
                    <div class="auth-feature-text">مسابقات</div>
                </div>
            </div>

            <!-- Login Buttons -->
            <div class="auth-buttons">
                <button class="google-btn" onclick="googleLogin()">
                    <span class="google-icon">G</span>
                    <span>تسجيل الدخول بـ Google</span>
                </button>

                <div class="auth-divider">
                    <div class="auth-divider-line"></div>
                    <span class="auth-divider-text">أو</span>
                    <div class="auth-divider-line"></div>
                </div>

                <button class="guest-btn" onclick="guestLogin()">
                    <span class="guest-icon">👤</span>
                    <span>الدخول كزائر</span>
                </button>
            </div>

            <!-- Footer -->
            <div class="auth-footer">
                <div class="auth-footer-text">🔒 بياناتك محمية</div>
                <div class="auth-footer-sub">مجاني 100% - لا يحتاج رصيد</div>
            </div>
        </div>
    </div>

    <!-- MAIN APP -->
    <div class="app-container" id="appContainer">

    <!-- HOME SECTION -->
    <div id="homeSection" class="section active">
        <div class="header" style="justify-content:center;">
            <div class="header-center">
                <div class="header-logo">🎙️</div>
                <div><div class="header-title">Hedra</div><div class="header-subtitle">هدرة - دردشة صوتية يمنية</div></div>
            </div>
        </div>
        <div class="banner-ad gold">
            <div class="banner-content"><div class="banner-title">🎁 نشاط إعادة الشحن</div><div class="banner-subtitle">ثروة ثروة الغرف - اربح جوائز يومية</div></div>
        </div>
        <div class="top-buttons">
            <div class="top-btn green" onclick="showNotification('طلبات الصداقة الجديدة')"><span class="top-btn-icon">🎁</span>طلبات الصداقة</div>
            <div class="top-btn purple" onclick="showNotification('رسائل رسمية')"><span class="top-btn-icon">✉️</span>رسائل رسمية</div>
            <div class="top-btn blue" onclick="showNotification('رسائل النظام')"><span class="top-btn-icon">🔔</span>رسائل النظام</div>
        </div>
        <div class="banner-ad purple">
            <div class="banner-content"><div class="banner-title">🎙️ هدرة</div><div class="banner-subtitle">أفضل تطبيق دردشة صوتية يمني</div></div>
        </div>
        <div class="section-title">🔥 الغرف النشطة</div>
        <div class="room-grid">
            <div class="room-card" onclick="enterRoom('قهوة الصباح',24,'أحمد')"><div class="room-bg"></div><div class="room-content"><div class="room-header"><div class="room-name">☕ قهوة الصباح</div><div class="room-status">24</div></div><div class="room-users"><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div></div><div class="room-footer"><div class="room-host">👤 أحمد</div><button class="join-btn">دخول</button></div></div></div>
            <div class="room-card" onclick="enterRoom('تحدي الألعاب',18,'محمد')"><div class="room-bg"></div><div class="room-content"><div class="room-header"><div class="room-name">🎮 تحدي الألعاب</div><div class="room-status">18</div></div><div class="room-users"><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div></div><div class="room-footer"><div class="room-host">👤 محمد</div><button class="join-btn">دخول</button></div></div></div>
            <div class="room-card" onclick="enterRoom('أغاني يمنية',12,'فاطمة')"><div class="room-bg"></div><div class="room-content"><div class="room-header"><div class="room-name">🎵 أغاني يمنية</div><div class="room-status" style="background:rgba(255,165,0,0.2);color:#ffa500;">12</div></div><div class="room-users"><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div></div><div class="room-footer"><div class="room-host">👤 فاطمة</div><button class="join-btn">دخول</button></div></div></div>
            <div class="room-card" onclick="enterRoom('دردشة عامة',156,'النظام')"><div class="room-bg"></div><div class="room-content"><div class="room-header"><div class="room-name">💬 دردشة عامة</div><div class="room-status">156</div></div><div class="room-users"><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div></div><div class="room-footer"><div class="room-host">👤 النظام</div><button class="join-btn">دخول</button></div></div></div>
            <div class="room-card" onclick="enterRoom('شيلات وطنية',45,'خالد')"><div class="room-bg"></div><div class="room-content"><div class="room-header"><div class="room-name">🎤 شيلات وطنية</div><div class="room-status">45</div></div><div class="room-users"><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div></div><div class="room-footer"><div class="room-host">👤 خالد</div><button class="join-btn">دخول</button></div></div></div>
            <div class="room-card" onclick="enterRoom('مسابقات وجوائز',32,'سارة')"><div class="room-bg"></div><div class="room-content"><div class="room-header"><div class="room-name">🏆 مسابقات وجوائز</div><div class="room-status">32</div></div><div class="room-users"><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div><div class="user-avatar-small">👤</div></div><div class="room-footer"><div class="room-host">👤 سارة</div><button class="join-btn">دخول</button></div></div></div>
        </div>
    </div>

    <!-- PROFILE SECTION -->
    <div id="profileSection" class="section">
        <div class="profile-header"><div class="edit-btn" onclick="showNotification('تعديل الملف الشخصي')">✏️</div></div>
        <div class="profile-section">
            <div class="profile-avatar">👤<span class="crown">👑</span></div>
            <div class="profile-info"><div class="gender-icon">♂</div><div class="flag-icon"></div><div class="profile-name">مريوش</div></div>
            <div class="profile-id">ID:5959564</div>
            <div class="profile-stats">
                <div class="stat"><div class="stat-value">86</div><div class="stat-label">الزائرون</div></div>
                <div class="stat"><div class="stat-value">12</div><div class="stat-label">المعجبين</div></div>
                <div class="stat"><div class="stat-value">27</div><div class="stat-label">يتابعون</div></div>
                <div class="stat"><div class="stat-value">11</div><div class="stat-label">الأصدقاء</div></div>
            </div>
        </div>
        <div class="svip-banner" onclick="showNotification('فتح مميزات SVIP')"><div class="svip-eagle">🦅</div><div class="svip-content"><div class="svip-title">SVIP Club</div><div class="svip-subtitle"><< فتح المزيد من الامتيازات</div></div></div>
        <div class="cards-row">
            <div class="card card-level" onclick="showNotification('مستوى Lv9')"><div class="card-left">Lv9</div><div class="card-right">Level</div></div>
            <div class="card card-vip" onclick="showNotification('تفعيل VIP')"><div class="card-left">👑</div><div class="card-right">VIP</div></div>
        </div>
        <div class="menu-list">
            <div class="menu-item" onclick="showSection('walletSection',null)"><div class="menu-item-left"><div class="menu-icon">💳</div><div class="menu-label">المحفظة</div></div><div class="menu-arrow">‹</div></div>
            <div class="menu-item" onclick="showNotification('غرفتي')"><div class="menu-item-left"><div class="menu-icon">🏠</div><div class="menu-label">غرفتي</div></div><div class="menu-arrow">‹</div></div>
            <div class="menu-item" onclick="showNotification('الوكالة')"><div class="menu-item-left"><div class="menu-icon">🛡️</div><div class="menu-label">الوكالة</div></div><div class="menu-arrow">‹</div></div>
            <div class="menu-item" onclick="showSection('storeSection',null)"><div class="menu-item-left"><div class="menu-icon">🛒</div><div class="menu-label">متجر</div></div><div class="menu-arrow">‹</div></div>
            <div class="menu-item" onclick="showNotification('الإعدادات')"><div class="menu-item-left"><div class="menu-icon">⚙️</div><div class="menu-label">الإعدادات</div></div><div class="menu-arrow">‹</div></div>
        </div>
    </div>

    <!-- MESSAGES SECTION -->
    <div id="messagesSection" class="section">
        <div class="section-title">💬 الرسائل</div>
        <div class="friends-tabs">
            <div class="friends-tab active" onclick="switchMsgTab(this,'all')">الكل</div>
            <div class="friends-tab" onclick="switchMsgTab(this,'unread')">غير مقروء</div>
            <div class="friends-tab" onclick="switchMsgTab(this,'system')">النظام</div>
        </div>
        <div class="friend-item" onclick="openChat('أحمد',true)"><div class="friend-avatar online">👤</div><div class="friend-info"><div class="friend-name">أحمد</div><div class="friend-status online">● متصل الآن</div></div><div class="friend-action">💬</div></div>
        <div class="friend-item" onclick="openChat('محمد',false)"><div class="friend-avatar">👤</div><div class="friend-info"><div class="friend-name">محمد</div><div class="friend-status">منذ 2 ساعة</div></div><div class="friend-action">💬</div></div>
        <div class="friend-item" onclick="openChat('فاطمة',true)"><div class="friend-avatar online">👤</div><div class="friend-info"><div class="friend-name">فاطمة</div><div class="friend-status online">● متصلة الآن</div></div><div class="friend-action">💬</div></div>
    </div>

    <!-- MOMENTS SECTION -->
    <div id="momentsSection" class="section">
        <div class="section-title">📸 لحظات</div>
        <div class="empty-state"><div class="empty-state-icon">📷</div><div class="empty-state-text">شارك لحظاتك مع الأصدقاء</div></div>
    </div>

    <!-- STORE SECTION -->
    <div id="storeSection" class="section">
        <div class="header">
            <div class="header-icon" onclick="showSection('profileSection',document.querySelectorAll('.nav-item')[0])">←</div>
            <div class="header-title" style="flex:1;text-align:center;">🛒 المتجر</div>
            <div style="width:40px;"></div>
        </div>
        <div class="store-tabs">
            <div class="store-tab active" onclick="switchStoreTab(this,'coins')">💎 جواهر</div>
            <div class="store-tab" onclick="switchStoreTab(this,'gifts')">🎁 هدايا</div>
            <div class="store-tab" onclick="switchStoreTab(this,'vip')">👑 VIP</div>
            <div class="store-tab" onclick="switchStoreTab(this,'frames')">🖼️ إطارات</div>
        </div>
        <div id="storeCoins">
            <div class="coin-packages">
                <div class="coin-package" onclick="showNotification('شراء 1000 جوهرة')"><div class="coin-package-left"><div class="coin-package-icon">💎</div><div class="coin-package-info"><div class="coin-package-amount">1000 جوهرة</div><div class="coin-package-bonus">+100 هدية</div></div></div><div class="coin-package-price">$4.99</div></div>
                <div class="coin-package" onclick="showNotification('شراء 5000 جوهرة')"><div class="coin-package-left"><div class="coin-package-icon">💎</div><div class="coin-package-info"><div class="coin-package-amount">5000 جوهرة</div><div class="coin-package-bonus">+800 هدية</div></div></div><div class="coin-package-price">$19.99</div></div>
                <div class="coin-package" onclick="showNotification('شراء 10000 جوهرة')"><div class="coin-package-left"><div class="coin-package-icon">💎</div><div class="coin-package-info"><div class="coin-package-amount">10000 جوهرة</div><div class="coin-package-bonus">+2000 هدية</div></div></div><div class="coin-package-price">$39.99</div></div>
                <div class="coin-package" onclick="showNotification('شراء 50000 جوهرة')"><div class="coin-package-left"><div class="coin-package-icon">💎</div><div class="coin-package-info"><div class="coin-package-amount">50000 جوهرة</div><div class="coin-package-bonus">+15000 هدية</div></div></div><div class="coin-package-price">$99.99</div></div>
            </div>
        </div>
        <div id="storeGifts" style="display:none;">
            <div class="store-grid">
                <div class="store-item" onclick="showNotification('شراء وردة')"><div class="store-item-emoji">🌹</div><div class="store-item-name">وردة حمراء</div><div class="store-item-price">10 💎</div></div>
                <div class="store-item" onclick="showNotification('شراء سيارة')"><div class="store-item-emoji">🚗</div><div class="store-item-name">سيارة فاخرة</div><div class="store-item-price">500 💎</div></div>
                <div class="store-item" onclick="showNotification('شراء تاج')"><div class="store-item-emoji">👑</div><div class="store-item-name">تاج ذهبي</div><div class="store-item-price">1000 💎</div></div>
                <div class="store-item" onclick="showNotification('شراء قلوب')"><div class="store-item-emoji">💕</div><div class="store-item-name">قلوب متناثرة</div><div class="store-item-price">50 💎</div></div>
                <div class="store-item" onclick="showNotification('شراء نجوم')"><div class="store-item-emoji">⭐</div><div class="store-item-name">نجوم لامعة</div><div class="store-item-price">100 💎</div></div>
                <div class="store-item" onclick="showNotification('شراء دب')"><div class="store-item-emoji">🧸</div><div class="store-item-name">دب كبير</div><div class="store-item-price">200 💎</div></div>
            </div>
        </div>
        <div id="storeVip" style="display:none;">
            <div class="coin-packages">
                <div class="coin-package" onclick="showNotification('VIP شهر')"><div class="coin-package-left"><div class="coin-package-icon">👑</div><div class="coin-package-info"><div class="coin-package-amount">VIP شهر واحد</div><div class="coin-package-bonus">مميزات حصرية</div></div></div><div class="coin-package-price">$9.99</div></div>
                <div class="coin-package" onclick="showNotification('VIP 3 أشهر')"><div class="coin-package-left"><div class="coin-package-icon">👑</div><div class="coin-package-info"><div class="coin-package-amount">VIP 3 أشهر</div><div class="coin-package-bonus">خصم 20%</div></div></div><div class="coin-package-price">$24.99</div></div>
                <div class="coin-package" onclick="showNotification('VIP سنة')"><div class="coin-package-left"><div class="coin-package-icon">👑</div><div class="coin-package-info"><div class="coin-package-amount">VIP سنة كاملة</div><div class="coin-package-bonus">خصم 40%</div></div></div><div class="coin-package-price">$79.99</div></div>
            </div>
        </div>
        <div id="storeFrames" style="display:none;">
            <div class="store-grid">
                <div class="store-item" onclick="showNotification('إطار ذهبي')"><div class="store-item-emoji">🖼️</div><div class="store-item-name">إطار ذهبي</div><div class="store-item-price">300 💎</div></div>
                <div class="store-item" onclick="showNotification('إطار ناري')"><div class="store-item-emoji">🔥</div><div class="store-item-name">إطار ناري</div><div class="store-item-price">500 💎</div></div>
                <div class="store-item" onclick="showNotification('إطار ملكي')"><div class="store-item-emoji">👑</div><div class="store-item-name">إطار ملكي</div><div class="store-item-price">800 💎</div></div>
            </div>
        </div>
    </div>

    <!-- WALLET SECTION -->
    <div id="walletSection" class="section">
        <div class="header">
            <div class="header-icon" onclick="showSection('profileSection',document.querySelectorAll('.nav-item')[0])">←</div>
            <div class="header-title" style="flex:1;text-align:center;">💳 المحفظة</div>
            <div style="width:40px;"></div>
        </div>
        <div class="wallet-balance">
            <div class="wallet-balance-icon">💎</div>
            <div class="wallet-balance-amount">2,450</div>
            <div class="wallet-balance-label">الجواهر المتاحة</div>
        </div>
        <div class="wallet-actions">
            <div class="wallet-action" onclick="showSection('storeSection',null)"><div class="wallet-action-icon">💎</div><div class="wallet-action-label">شحن</div></div>
            <div class="wallet-action" onclick="showNotification('سجل المعاملات')"><div class="wallet-action-icon">📋</div><div class="wallet-action-label">السجل</div></div>
            <div class="wallet-action" onclick="showNotification('التحويل')"><div class="wallet-action-icon">🔄</div><div class="wallet-action-label">تحويل</div></div>
        </div>
        <div class="section-title">📊 إحصائيات</div>
        <div class="menu-list">
            <div class="menu-item"><div class="menu-item-left"><div class="menu-icon">💰</div><div class="menu-label">إجمالي الشحن</div></div><div style="color:#ffd700;font-weight:900;">$150</div></div>
            <div class="menu-item"><div class="menu-item-left"><div class="menu-icon">🎁</div><div class="menu-label">الهدايا المرسلة</div></div><div style="color:#ffd700;font-weight:900;">1,240</div></div>
            <div class="menu-item"><div class="menu-item-left"><div class="menu-icon">📈</div><div class="menu-label">الهدايا المستلمة</div></div><div style="color:#ffd700;font-weight:900;">856</div></div>
        </div>
    </div>

    <!-- ROOM INTERIOR -->
    <div class="room-interior" id="roomInterior">
        <div class="room-top-bar">
            <div class="room-back" onclick="leaveRoom()">←</div>
            <div class="room-top-title" id="roomTitle">الغرفة</div>
            <div class="room-top-actions">
                <div class="room-top-action" onclick="showNotification('مشاركة الغرفة')">🔗</div>
                <div class="room-top-action" onclick="showNotification('إعدادات الغرفة')">⚙️</div>
            </div>
        </div>
        <div class="room-announcement"><div class="room-announcement-icon">📢</div><div>مرحباً بكم في الغرفة! احترام الآخرين وعدم الإساءة 🎙️</div></div>
        <div class="seats-grid" id="seatsGrid">
            <div class="seat occupied mic-on"><div class="seat-number">1</div><div class="seat-role">👑</div><div class="seat-avatar">👤</div><div class="seat-name">أحمد</div><div class="seat-mic">🎤</div></div>
            <div class="seat occupied"><div class="seat-number">2</div><div class="seat-avatar">👤</div><div class="seat-name">محمد</div></div>
            <div class="seat occupied"><div class="seat-number">3</div><div class="seat-avatar">👤</div><div class="seat-name">خالد</div></div>
            <div class="seat occupied"><div class="seat-number">4</div><div class="seat-avatar">👤</div><div class="seat-name">علي</div></div>
            <div class="seat"><div class="seat-number">5</div><div class="seat-avatar" style="opacity:0.3;">+</div></div>
            <div class="seat"><div class="seat-number">6</div><div class="seat-avatar" style="opacity:0.3;">+</div></div>
            <div class="seat occupied"><div class="seat-number">7</div><div class="seat-avatar">👤</div><div class="seat-name">سارة</div></div>
            <div class="seat"><div class="seat-number">8</div><div class="seat-avatar" style="opacity:0.3;">+</div></div>
        </div>
        <div class="chat-area" id="roomChat">
            <div class="chat-message"><span class="chat-user">أحمد:</span> <span class="chat-text">أهلاً بالجميع! ☕</span></div>
            <div class="chat-message"><span class="chat-user">محمد:</span> <span class="chat-text">صباح الخير يا شباب 🌅</span></div>
            <div class="chat-message"><span class="chat-user">سارة:</span> <span class="chat-gift">🌹 أرسلت وردة</span></div>
            <div class="chat-message"><span class="chat-user">خالد:</span> <span class="chat-text">اليوم الجو حلو في صنعاء</span></div>
        </div>
        <div class="room-bottom">
            <button class="room-action-btn btn-gift" onclick="toggleGiftPanel()">🎁</button>
            <button class="room-action-btn btn-chat" onclick="showNotification('الدردشة')">💬</button>
            <button class="btn-mic" id="roomMicBtn" onclick="toggleRoomMic()">🎤 رفع اليد</button>
            <button class="room-action-btn btn-hand" id="handBtn" onclick="toggleHand()">✋</button>
        </div>
    </div>

    <!-- GIFT PANEL -->
    <div class="gift-panel" id="giftPanel">
        <div class="gift-panel-header">
            <div class="gift-panel-title">🎁 إرسال هدية</div>
            <div class="gift-panel-close" onclick="toggleGiftPanel()">✕</div>
        </div>
        <div class="gift-balance">رصيدك: <span style="color:#ffd700;font-weight:900;">2,450 💎</span></div>
        <div class="gift-grid" style="margin-top:10px;">
            <div class="gift-item" onclick="sendGift('🌹',10)"><div class="gift-emoji">🌹</div><div class="gift-price">10 💎</div></div>
            <div class="gift-item" onclick="sendGift('💕',50)"><div class="gift-emoji">💕</div><div class="gift-price">50 💎</div></div>
            <div class="gift-item" onclick="sendGift('⭐',100)"><div class="gift-emoji">⭐</div><div class="gift-price">100 💎</div></div>
            <div class="gift-item" onclick="sendGift('🧸',200)"><div class="gift-emoji">🧸</div><div class="gift-price">200 💎</div></div>
            <div class="gift-item" onclick="sendGift('🚗',500)"><div class="gift-emoji">🚗</div><div class="gift-price">500 💎</div></div>
            <div class="gift-item" onclick="sendGift('👑',1000)"><div class="gift-emoji">👑</div><div class="gift-price">1000 💎</div></div>
            <div class="gift-item" onclick="sendGift('🏰',2000)"><div class="gift-emoji">🏰</div><div class="gift-price">2000 💎</div></div>
            <div class="gift-item" onclick="sendGift('🚀',5000)"><div class="gift-emoji">🚀</div><div class="gift-price">5000 💎</div></div>
        </div>
    </div>

    <!-- CHAT SCREEN -->
    <div class="chat-screen" id="chatScreen">
        <div class="chat-header">
            <div class="chat-back" onclick="closeChat()">←</div>
            <div class="chat-avatar" id="chatAvatar">👤</div>
            <div class="chat-user-info"><div class="chat-user-name" id="chatUserName">اسم المستخدم</div><div class="chat-user-status" id="chatUserStatus">● متصل</div></div>
        </div>
        <div class="chat-messages" id="chatMessages">
            <div class="chat-bubble received">أهلاً! كيف حالك؟<div class="chat-bubble-time">10:30</div></div>
            <div class="chat-bubble sent">الحمدلله بخير، وأنت؟<div class="chat-bubble-time">10:31</div></div>
            <div class="chat-bubble received">تمام، تعال ندخل غرفة سوياً<div class="chat-bubble-time">10:32</div></div>
        </div>
        <div class="chat-input-area">
            <input type="text" class="chat-input" id="chatInput" placeholder="اكتب رسالة..." onkeypress="if(event.key==='Enter')sendMessage()">
            <button class="chat-send" onclick="sendMessage()">➤</button>
        </div>
    </div>

    <!-- NOTIFICATION -->
    <div class="notification" id="notification"></div>

    <!-- BOTTOM NAV -->
    <div class="bottom-nav">
        <a href="#" class="nav-item" onclick="showSection('profileSection',this); return false;"><span class="nav-icon">👤</span></a>
        <a href="#" class="nav-item" onclick="showSection('messagesSection',this); return false;"><span class="nav-icon">✉️</span></a>
        <a href="#" class="nav-item active" onclick="showSection('homeSection',this); return false;"><span class="nav-icon">🏠</span></a>
        <a href="#" class="nav-item" onclick="showSection('momentsSection',this); return false;"><span class="nav-icon">⭐</span></a>
    </div>

    </div> <!-- end app-container -->

    <script>
        // Auth - Google Sign-In
        function googleLogin() {
            // Google OAuth 2.0 - Client ID (free, no SMS cost)
            const clientId = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';
            const redirectUri = window.location.origin + window.location.pathname;
            const scope = 'email profile';

            // For demo: simulate login (in production, use real Google OAuth)
            showNotification('جاري الاتصال بـ Google...');

            setTimeout(() => {
                // Simulate successful Google login
                document.getElementById('authScreen').style.display = 'none';
                document.getElementById('appContainer').classList.add('active');

                // Update profile with Google info (simulated)
                document.querySelector('.profile-name').textContent = 'أحمد';
                document.querySelector('.profile-id').textContent = 'ID:7854321';
                document.querySelector('.profile-avatar').innerHTML = '👤<span class="crown">👑</span>';

                showNotification('✅ تم تسجيل الدخول بنجاح!');
                showNotification('📧 تأكيد من Google وصل!');
            }, 1500);
        }

        function guestLogin() {
            document.getElementById('authScreen').style.display = 'none';
            document.getElementById('appContainer').classList.add('active');
            showNotification('مرحباً زائر! سجل دخولك للمميزات الكاملة');
        }

        // Navigation
        function showSection(sectionId, element) {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.getElementById(sectionId).classList.add('active');
            document.querySelectorAll('.nav-item').forEach(item => item.classList.remove('active'));
            if (element) element.classList.add('active');
        }

        // Notification
        function showNotification(text) {
            const notif = document.getElementById('notification');
            notif.textContent = text;
            notif.classList.add('show');
            setTimeout(() => notif.classList.remove('show'), 2500);
        }

        // Room
        function enterRoom(name, users, host) {
            document.getElementById('roomTitle').textContent = name;
            document.getElementById('roomInterior').classList.add('active');
            showNotification('دخلت غرفة: ' + name);
        }
        function leaveRoom() {
            document.getElementById('roomInterior').classList.remove('active');
            document.getElementById('giftPanel').classList.remove('active');
        }

        // Mic
        let isMicOn = false;
        function toggleRoomMic() {
            isMicOn = !isMicOn;
            const btn = document.getElementById('roomMicBtn');
            if (isMicOn) {
                btn.classList.add('active');
                btn.innerHTML = '🔴 إيقاف';
                showNotification('🎤 الميكروفون مفتوح');
            } else {
                btn.classList.remove('active');
                btn.innerHTML = '🎤 رفع اليد';
            }
        }

        // Hand
        let isHandRaised = false;
        function toggleHand() {
            isHandRaised = !isHandRaised;
            const btn = document.getElementById('handBtn');
            btn.classList.toggle('raised', isHandRaised);
            showNotification(isHandRaised ? '✋ تم رفع اليد' : 'تم إنزال اليد');
        }

        // Gift Panel
        function toggleGiftPanel() {
            document.getElementById('giftPanel').classList.toggle('active');
        }
        function sendGift(emoji, price) {
            showNotification('تم إرسال ' + emoji + ' بـ ' + price + ' جوهرة');
            toggleGiftPanel();
            const chat = document.getElementById('roomChat');
            chat.innerHTML += '<div class="chat-message" style="animation:fadeIn 0.3s ease;"><span class="chat-user">أنت:</span> <span class="chat-gift">' + emoji + ' أرسلت هدية</span></div>';
            chat.scrollTop = chat.scrollHeight;
        }

        // Store Tabs
        function switchStoreTab(el, tab) {
            document.querySelectorAll('.store-tab').forEach(t => t.classList.remove('active'));
            el.classList.add('active');
            document.getElementById('storeCoins').style.display = 'none';
            document.getElementById('storeGifts').style.display = 'none';
            document.getElementById('storeVip').style.display = 'none';
            document.getElementById('storeFrames').style.display = 'none';
            document.getElementById('store' + tab.charAt(0).toUpperCase() + tab.slice(1)).style.display = 'block';
        }

        // Message Tabs
        function switchMsgTab(el, tab) {
            document.querySelectorAll('.friends-tab').forEach(t => t.classList.remove('active'));
            el.classList.add('active');
        }

        // Chat
        let currentChatUser = '';
        function openChat(name, online) {
            currentChatUser = name;
            document.getElementById('chatUserName').textContent = name;
            document.getElementById('chatUserStatus').textContent = online ? '● متصل' : '● غير متصل';
            document.getElementById('chatUserStatus').style.color = online ? '#00ff00' : '#888';
            document.getElementById('chatAvatar').textContent = '👤';
            document.getElementById('chatScreen').classList.add('active');
        }
        function closeChat() {
            document.getElementById('chatScreen').classList.remove('active');
        }
        function sendMessage() {
            const input = document.getElementById('chatInput');
            const text = input.value.trim();
            if (!text) return;
            const now = new Date();
            const time = now.getHours() + ':' + String(now.getMinutes()).padStart(2, '0');
            const messages = document.getElementById('chatMessages');
            messages.innerHTML += '<div class="chat-bubble sent">' + text + '<div class="chat-bubble-time">' + time + '</div></div>';
            messages.scrollTop = messages.scrollHeight;
            input.value = '';
            // Auto reply
            setTimeout(() => {
                messages.innerHTML += '<div class="chat-bubble received">حلو! 👍<div class="chat-bubble-time">' + time + '</div></div>';
                messages.scrollTop = messages.scrollHeight;
            }, 1500);
        }
    </script>
</body>
</html>
