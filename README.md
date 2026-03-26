# Deerananda-Collage-
Deerananda collage official website 
<!DOCTYPE html>
<html lang="si">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ගා/ශ්‍රී ධීරානන්ද විද්‍යාලය | Official Web</title>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Sinhala:wght@400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --rich-green: #00331a;
            --rich-gold: #FFD700;
            --white: #ffffff;
            --light-bg: #f8f9fa;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Noto Sans Sinhala', sans-serif; }
        body { background-color: var(--light-bg); color: #333; }

        /* Header */
        header { 
            background: var(--white); 
            padding: 15px 0; 
            text-align: center; 
            border-bottom: 5px solid var(--rich-green);
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            position: sticky; top: 0; z-index: 1000;
        }
        .logo img { width: 80px; }
        header h1 { font-size: 1.5rem; color: var(--rich-green); margin-top: 5px; }

        /* Next Level Banner with Gradient */
        .banner {
            height: 350px;
            background: linear-gradient(135deg, rgba(0,51,26,0.9), rgba(0,26,13,0.85)), url('IMG-20260325-WA0004.jpg');
            background-size: cover; background-position: center;
            display: flex; align-items: center; justify-content: center; color: white; text-align: center;
        }
        .banner h2 { font-size: 2.5rem; text-shadow: 0 0 20px rgba(0,255,136,0.5); padding: 0 20px; }

        .container { max-width: 1000px; margin: 0 auto; padding: 0 20px; }

        /* Principal Section */
        .principal-msg {
            background: var(--white);
            display: flex; align-items: center;
            padding: 35px; border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            margin: 40px 0; border-left: 10px solid var(--rich-gold);
        }
        .p-img img { 
            width: 200px; height: auto; border-radius: 8px; 
            margin-right: 35px; border: 4px solid #eee; 
        }
        .p-text h3 { color: var(--rich-green); margin-bottom: 10px; }
        .p-text p { font-style: italic; line-height: 1.8; color: #444; }

        /* School Song Section */
        .school-song {
            background: var(--white);
            padding: 40px; border-radius: 15px;
            text-align: center; border-top: 5px solid var(--rich-green);
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
            margin-bottom: 40px;
        }
        .song-title { color: var(--rich-green); margin-bottom: 20px; font-size: 1.6rem; }
        .song-lyrics { line-height: 2.2; font-size: 1.1rem; color: #333; }

        /* Navigation Button */
        .btn-container { display: flex; justify-content: center; padding-bottom: 60px; }
        .nav-btn {
            background: var(--white); padding: 25px 60px;
            text-decoration: none; color: var(--rich-green);
            font-weight: bold; font-size: 1.3rem; border-radius: 8px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            border-bottom: 6px solid var(--rich-gold); transition: 0.3s;
        }
        .nav-btn:hover { transform: translateY(-8px); background: var(--rich-green); color: white; }

        footer { background: #111; color: white; padding: 40px; text-align: center; }
        .motto { color: var(--rich-gold); font-weight: bold; margin-bottom: 10px; font-size: 1.2rem; }

        @media (max-width: 768px) {
            .principal-msg { flex-direction: column; text-align: center; }
            .p-img img { margin-right: 0; margin-bottom: 20px; width: 100%; max-width: 200px; }
            .banner h2 { font-size: 1.8rem; }
        }
    </style>
</head>
<body>

<header>
    <div class="logo"><img src="IMG-20260325-WA0003.jpg" alt="Logo"></div>
    <h1>ගා/ශ්‍රී ධීරානන්ද විද්‍යාලය</h1>
</header>

<section class="banner">
    <h2>නැණ පහනින් ලොව දිනන දිරිය දරුවන්</h2>
</section>

<div class="container">
    
    <div class="principal-msg">
        <div class="p-img"><img src="IMG-20260325-WA0005.jpg" alt="Principal"></div>
        <div class="p-text">
            <h3>කේ.ටී.සී. අබ්‍රෙව් මහතා</h3>
            <p style="font-weight: bold; color: #777; margin-bottom: 10px;">විදුහල්පති</p>
            <p>"පොත පතින් ලබාගන්නා විෂය දැනුම තවත් අර්ථවත් කර ගැනීමට අමතරව ප්‍රායෝගිකත්වය, ආකල්ප හා ශාරීරික හැකියාවන් සංවර්ධනය කිරීම ද පූර්ණ පෞරුෂයකින් හෙබි දරුවෙකු බිහි කිරීම ද අත්‍යවශ්‍ය වේ."</p>
        </div>
    </div>

    <div class="school-song">
        <h3 class="song-title">පාසල් ගීතය</h3>
        <div class="song-lyrics">
            සැරදේ විදුහල් මව ශ්‍රී ධීරා - නන්ද මිහිරි නාමේ <br>
            තුඩ තුඩ කියවා දිය දද ලෙලවා - පෙරටම යමු මාතා... <br><br>
            
            ඇසුරේ සම-මෙත ලබැඳී - පා සිප් සතරේ රස ඇසඳී <br>
            යහ ගති ගුණ ඇති සූරු විරූ - දරු කැළ දැඩි කරවන මැණි... <br><br>
            
            දැනුමෙන් ගුණයෙන් සන්නද්ධව - ලොව ජය ගන්නට සැරසෙමු අපි <br>
            ධීරානන්ද විද්‍යාලය දිනේවා - සදාකල් වැජඹේවා...
        </div>
    </div>

    <div class="btn-container">
        <a href="sports.html" class="nav-btn">🏆 ක්‍රීඩා (Sports Meet 2026)</a>
    </div>

</div>

<footer>
    <p class="motto">"ආලෝකෝ උදපාදී"</p>
    <p>ගා/ශ්‍රී ධීරානන්ද විද්‍යාලය - බුස්ස, ගාල්ල</p>
</footer>

</body>
</html>
