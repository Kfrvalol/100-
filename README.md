[Асхат.html](https://github.com/user-attachments/files/24900296/default.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Кнопка-ссылка</title>

<style>
body {
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: #ffffff;
    font-family: Arial, sans-serif;
}

/* Блок в левом верхнем углу */
.top-left {
    position: fixed;
    top: 20px;
    left: 20px;
    color: #1e3a8a;
    text-shadow: 0 0 8px rgba(37, 99, 235, 0.5);
}

.top-left .name {
    font-size: 20px;
    font-weight: 700;
}

.top-left .group {
    font-size: 14px;
    font-weight: 500;
    margin-top: 4px;
    color: #2563eb;
    text-shadow: 0 0 6px rgba(37, 99, 235, 0.4);
}

/* Кнопка */
.animated-button {
    text-decoration: none;
    padding: 16px 34px;
    font-size: 18px;
    font-weight: 600;
    color: #ffffff;
    background: linear-gradient(135deg, #2563eb, #1d4ed8);
    border-radius: 40px;
    box-shadow: 0 8px 20px rgba(37, 99, 235, 0.35);
    transition: all 0.3s ease;
    position: relative;
    overflow: hidden;
}

.animated-button::before {
    content: "";
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: rgba(255,255,255,0.25);
    transition: left 0.5s ease;
}

.animated-button:hover::before {
    left: 100%;
}

.animated-button:hover {
    transform: translateY(-3px) scale(1.05);
    box-shadow: 0 12px 28px rgba(37, 99, 235, 0.5);
}
</style>
</head>

<body>

<div class="top-left">
    <div class="name">Асхат Утекпаев</div>
    <div class="group">группа PO-231</div>
</div>

<a href="https://mueowq-maker.github.io/eurasia-agro-semey/"
   class="animated-button"
   target="_blank">
   Нажми сюда для перехода на сайт
</a>

</body>
</html>
