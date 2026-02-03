<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>سكنات مالك اللعبة الخارق</title>
    <style>
        body { margin: 0; background: #000; overflow: hidden; font-family: sans-serif; touch-action: none; color: #fff; }
        canvas { display: block; }
        
        /* شاشة اختيار السكنات */
        #skin-menu {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.9); display: flex; flex-direction: column;
            align-items: center; justify-content: center; z-index: 100;
        }
        .skin-options { display: flex; gap: 20px; margin-top: 20px; }
        .skin-card { 
            border: 2px solid #555; padding: 15px; border-radius: 10px; 
            text-align: center; cursor: pointer; transition: 0.3s;
        }
        .skin-card:hover { border-color: #ffd700; transform: scale(1.1); }
        .skin-preview { width: 40px; height: 40px; margin: 0 auto 10px; border-radius: 5px; }

        /* التحكم */
        .controls { position: absolute; bottom: 20px; width: 100%; display: flex; justify-content: space-around; }
        .btn { width: 65px; height: 65px; background: rgba(0,255,255,0.1); border: 2px solid #0ff; border-radius: 50%; display: flex; align-items: center; justify-content: center; color: #0ff; }
        .fire { width: 85px; height: 85px; background: rgba(255,0,0,0.3); border: 3px solid #f00; border-radius: 50%; color: #f00; display: flex; align-items: center; justify-content: center; box-shadow: 0 0 20px #f00; font-weight: bold; }
    </style>
</head>
<body>

    <div id="skin-menu">
        <h1 style="color: #ffd700; text-shadow: 0 0 15px #ffd700;">اختر سكن المالك</h1>
        <div class="skin-options">
            <div class="skin-card" onclick="selectSkin('#ffd700', 'الذهبي الملكي', 15)">
                <div class="skin-preview"

# pro
