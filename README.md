# nursultan2
http://127.0.0.1:5500/index.html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Путешествия по Кыргызстану</title>
    <link rel="stylesheet" href="style.css">
    <!-- Подключаем иконки, например, Font Awesome -->
    <link rel="stylesheet" href="cdnjs.cloudflare.com">
</head>
<body class="light-theme" id="top">

    <header>
        <div class="container header-content">
            <div class="logo">Путешествия по КР</div>
            <nav class="main-nav" id="main-nav">
                <ul>
                    <li><a href="#">Главная</a></li>
                    <li><a href="tour.html">Туры</a></li>
                    <li><a href="#">О нас</a></li>
                    <li><a href="#subscribe" class="subscribe-link">Подписка</a></li>
                </ul>
            </nav>
            <button class="theme-toggle" id="theme-toggle" aria-label="Переключить тему">
                <i class="fas fa-moon"></i>
            </button>
            <button class="hamburger-menu" id="hamburger-menu" aria-label="Открыть меню">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </header>

    
    <main class="container page-layout">
        
        <!-- 6. Модуль "Фильтры" слева -->
        <aside class="left-sidebar">
            <h3>Фильтры</h3>
            <div class="filter-group">
                <h4>Регионы</h4>
                <label><input type="checkbox" name="region" value="issyk-kul"> Иссык-Куль</label>
                <label><input type="checkbox" name="region" value="naryn"> Нарын</label>
                <label><input type="checkbox" name="region" value="osh"> Ош</label>
            </div>
            <div class="filter-group">
                <h4>Тип тура</h4>
                <label><input type="radio" name="type" value="hiking"> Пеший</label>
                <label><input type="radio" name="type" value="horse"> Конный</label>
                <label><input type="radio" name="type" value="auto"> Авто</label>
            </div>
        </aside>

        <!-- 3. Центральная колонка (Контент: список карточек) -->
        <section class="main-content">
            <h1>Популярные туры</h1>
            <div class="card-grid">
                <!-- Пример карточки (минимум 6) -->
                <div class="card" style="animation-delay: 0.1s;">
                    <img src="картинки/ысык кол.webp"
                    <div class="card-content">
                        <h2>Озеро Иссык-Куль</h2>
                        <p>Краткое описание тура к жемчужине Тянь-Шаня. Отдых и приключения.</p>
                        <div class="tags">
                            <span>#озеро</span>
                            <span>#горы</span>
                        </div>
                        <button>Подробнее</button>
                    </div>
                </div>
                 <div class="card" style="animation-delay: 0.2s;">
                    <img src="картинки/Ala-Archa-2-1024x682-1.jpg" alt="Ала-Арча">
                    <div class="card-content">
                        <h2>Национальный парк Ала-Арча</h2>
                        <p>Пеший тур недалеко от Бишкека. Величественные вершины и свежий воздух.</p>
                        <div class="tags">
                            <span>#поход</span>
                            <span>#природа</span>
                        </div>
                        <button>Подробнее</button>
                    </div>
                </div>
                 <div class="card" style="animation-delay: 0.3s;">
                    <img src="картинки/таш рабат.jpg" alt="Таш-Рабат">
                    <div class="card-content">
                        <h2>Караван-сарай Таш-Рабат</h2>
                        <p>Путешествие по Шелковому пути. Историческое место в Нарынской области.</p>
                        <div class="tags">
                            <span>#история</span>
                            <span>#юрта</span>
                        </div>
                        <button>Подробнее</button>
                    </div>
                </div>
                 <div class="card" style="animation-delay: 0.4s;">
                    <img src="картинки/сулайман-тоо.jpg" alt="Сулайман-Тоо">
                    <div class="card-content">
                        <h2>Гора Сулайман-Тоо</h2>
                        <p>Священная гора в Оше. Объект Всемирного наследия ЮНЕСКО.</p>
                        <div class="tags">
                            <span>#ош</span>
                            <span>#святыня</span>
                        </div>
                        <button>Подробнее</button>
                    </div>
                </div>
                 <div class="card" style="animation-delay: 0.5s;">
                    <img src="картинки/кегети.webp" alt="Кегеты">
                    <div class="card-content">
                        <h2>Ущелье Кегеты</h2>
                        <p>Живописное ущелье с водопадами и альпийскими лугами.</p>
                        <div class="tags">
                            <span>#водопад</span>
                            <span>#горы</span>
                        </div>
                        <button>Подробнее</button>
                    </div>
                </div>
                 <div class="card" style="animation-delay: 0.6s;">
                    <img src="картинки/das-sind-die-jeti-oguz.jpg" alt="Джети-Огуз">
                    <div class="card-content">
                        <h2>Семь быков Джети-Огуз</h2>
                        <p>Уникальные красные скалы на южном берегу Иссык-Куля. Красивые пейзажи.</p>
                        <div class="tags">
                            <span>#скалы</span>
                            <span>#природа</span>
                        </div>
                        <button>Подробнее</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 1. Правый сайдбар (виджеты) -->
        <aside class="right-sidebar">
            <h3>Погода</h3>
            <p>Бишкек: солнечно, +25°C</p>
            <h3>Реклама</h3>
            <div class="ad-block">
                <p>Ваша реклама здесь!</p>
            </div>
        </aside>
    </main>

    <!-- 5. Футер -->
  <footer>
            <a href="#top">
        <div class="container footer-content">
            <div class="footer-col">
                <h4>О компании</h4>
                <p>Мы предлагаем лучшие туры по Кыргызстану.</p>
            </div>
            <div class="footer-col">
                <h4>Контакты</h4>
                <ul>
                    <li>Email: info@tourkg.com</li>
                    <li>Телефон: +996 123 456 789</li>
                </ul>
            </div>
            <div class="footer-col" id="subscribe">
                <h4>Подписка</h4>
                <form>
                    <input type="email" placeholder="Ваш Email">
                    <button type="submit">Подписаться</button>
                </form>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2025 Путешествия по Кыргызстану. Все права защищены.</p>
            <!-- Кнопка "Навеass="to-top-btn" id="to-top-btn" aria-label="Наверх">  рх" -->
                <i class="fas fa-arrow-up"></i>
            </a>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Путешествия по Кыргызстану</title>
    <link rel="stylesheet" href="C:\Users\319pc16\Desktop\интернет технология\styles.css">
    <!-- Подключаем иконки, например, Font Awesome -->
    <link rel="stylesheet" href="cdnjs.cloudflare.com">
</head>
<body class="light-theme" id="top">

    <!-- 2. Шапка -->
    <header>
        <div class="container header-content">
            <div class="logo">Путешествия по КР</div>
            <nav class="main-nav" id="main-nav">
                <ul>
                    <li><a href="index.html">Главная</a></li>
                    <li><a href="#">Туры</a></li>
                    <li><a href="#">О нас</a></li>
                    <li><a href="#subscribe" class="subscribe-link">Подписка</a></li>
                </ul>
            </nav>
            <button class="theme-toggle" id="theme-toggle" aria-label="Переключить тему">
                <i class="fas fa-moon"></i>
            </button>
            <button class="hamburger-menu" id="hamburger-menu" aria-label="Открыть меню">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </header>

        
       


<body>

    

    <main>
        <section id="issyk-kul">
            <h2>Иссык-Куль: Жемчужина Тянь-Шаня</h2>
            <!-- Тут можно добавить изображение. Placeholder 'path/to/issyk-kul.jpg' нужно заменить на реальный путь к файлу изображения -->
            <!-- <img src="path/to/issyk-kul.jpg" alt="Озеро Иссык-Куль"> -->
            <p>Погрузитесь в кристально чистые воды одного из крупнейших высокогорных озер мира. Иссык-Куль — это не просто озеро, это место силы, окруженное заснеженными хребтами Тянь-Шаня. Здесь вас ждут пляжный отдых, дайвинг, прогулки на катерах и посещение культурных достопримечательностей, таких как петроглифы Чолпон-Аты и ущелье Джети-Огуз.</p>
            <ul>
                <li><strong>Тип тура:</strong> Отдых на озере, экскурсионный.</li>
                <li><strong>Продолжительность:</strong> от 3 до 7 дней.</li>
                <li><strong>Сезон:</strong> Июнь — Сентябрь.</li>
            </ul>
            <div class="div">
                <div class="tour-images">
          <img src="картинки/issyk-kul-nauryz-2-1.jpg" alt="">
          </div>
        </section>

        <section id="ala-archa">
            <h2>Ала-Арча: Альпийский рай в часе езды от Бишкека</h2>
            <!-- <img src="path/to/ala-archa.jpg" alt="Ущелье Ала-Арча"> -->
            <p>Национальный парк Ала-Арча — идеальное место для любителей горного треккинга и альпинизма. Величественные ледники, бурные горные реки, хвойные леса и захватывающие дух панорамы ждут вас всего в 40 км от столицы. Это тур выходного дня, который подарит вам ощущение полного отрыва от цивилизации.</p>
            <ul>
                <li><strong>Тип тура:</strong> Хайкинг, треккинг, однодневный тур.</li>
                <li><strong>Продолжительность:</strong> 1 день.</li>
                <li><strong>Сезон:</strong> Круглый год (лучшее время для треккинга: Май — Октябрь).</li>
            </ul>
            <div class="tour-images">
            <img src="картинки/Ala-Archa-2-1024x682-1.jpg" alt="">
          </div>
        </section>

        <section id="tash-rabat">
            <h2>Таш-Рабат: Загадка Великого шелкового пути</h2>
             <!-- <img src="path/to/tash-rabat.jpg" alt="Караван-сарай Таш-Рабат"> -->
            <p>Погрузитесь в историю древних торговых путей, посетив уникальный каменный караван-сарай Таш-Рабат, расположенный глубоко в горах Нарынской области. Эта крепость, построенная в X веке, хранит множество секретов и является одним из наиболее хорошо сохранившихся памятников той эпохи. Это настоящее приключение для ценителей истории и нетронутой природы.</p>
            <ul>
                <li><strong>Тип тура:</strong> Исторический, культурный, приключенческий.</li>
                <li><strong>Продолжительность:</strong> 2-3 дня.</li>
                <li><strong>Сезон:</strong> Май — Октябрь.</li>
            </ul>
            <div class="tour-images">
           
            <img src="картинки/tash.webp" alt="">
            </div>
        </section>


<section id="kegeti">
            <h2>Кегети: Водопады и горные пастбища</h2>
            <!-- <img src="path/to/kegeti.jpg" alt="Водопад в ущелье Кегети"> -->
            <p>Ущелье Кегети предлагает удивительное сочетание легких пеших маршрутов, живописных водопадов и возможности познакомиться с бытом местных кочевников. Это отличное место для семейного отдыха или расслабляющего дня на природе, где можно устроить пикник и насладиться чистейшим горным воздухом.</p>
             <ul>
                <li><strong>Тип тура:</strong> Однодневный тур, семейный отдых, легкий хайкинг.</li>
                <li><strong>Продолжительность:</strong> 1 день.</li>
                <li><strong>Сезон:</strong> Апрель — Ноябрь.</li>
            </ul>
             <div class="tour-images">
          <img src="картинки/kegeti.jpg" alt="">
          </div>
        </section>

        <section id="sulaiman-too">
            <h2>Сулайман-Тоо: Священная гора Оша</h2>
             <!-- <img src="path/to/sulaiman-too.jpg" alt="Священная гора Сулайман-Тоо"> -->
            <p>Единственный объект Всемирного наследия ЮНЕСКО в Кыргызстане — гора Сулайман-Тоо в городе Ош. Эта священная гора является местом паломничества и обладает невероятной энергетикой. Вы посетите пещерные музеи, увидите древние наскальные рисунки и насладитесь панорамным видом на весь город.</p>
            <ul>
                <li><strong>Тип тура:</strong> Культурный, исторический, городской тур.</li>
                <li><strong>Продолжительность:</strong> 1 день (в рамках тура по Южному Кыргызстану).</li>
                <li><strong>Сезон:</strong> Круглый год.</li>
            </ul>
            <div class="tour-images"></div>
           <img src="картинки/sulaiman-too.jpg" alt="">
           </div>
        </section>
        </div>

        <!-- Раздел "Почему мы" и контакты можно добавить здесь, используя теги <div> или <section> -->

    </main>

    <footer>
        <p>&copy; 2024 Название Вашей Компании. Все права защищены.</p>
    </footer>

</body>
</html>


         <
   <footer>
            <a href="#top" >
        <div class="container footer-content">
            <div class="footer-col">
                <h4>О компании</h4>
                <p>Мы предлагаем лучшие туры по Кыргызстану.</p>
            </div>
            <div class="footer-col">
                <h4>Контакты</h4>
                <ul>
                    <li>Email: info@tourkg.com</li>
                    <li>Телефон: +996 123 456 789</li>
                </ul>
            </div>
            <div class="footer-col" id="subscribe">
                <h4>Подписка</h4>
                <form>
                    <input type="email" placeholder="Ваш Email">
                    <button type="submit">Подписаться</button>
                </form>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2025 Путешествия по Кыргызстану. Все права защищены.</p>
            <!-- Кнопка "Навеass="to-top-btn" id="to-top-btn" aria-label="Наверх"> рх" -->
                <i class="fas fa-arrow-up"></i>
            </a>
        </div>
              
    </footer>

    <script src="script.js"></script>
</body>
</html>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
:root {
    --bg-color: #ffffff;
    --text-color: #333333;
    --header-bg: hsl(211, 100%, 35%);
    --header-text: #ffffff;
    --card-bg: #f9f9f9;
    --card-border: #dddddd;
    --accent-color:hsl(211, 93%, 68%);
}

body.dark-theme {
    --bg-color: #121212;
    --text-color: #e0e0e0;
    --header-bg: #1e1e1e;
    --header-text: #ffffff;
    --card-bg: #1e1e1e;
    --card-border: #444444;
    --accent-color: #5ab5ff;
}


body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #333;
    background-color: #f4f4f4; /* Светло-серый фон страницы */
    padding: 0;
}

/* --- Хедер и навигация (в стиле вашего скриншота) --- */
header {
    background-color: var(--header-bg);
    color: var(--header-text);
    padding: 1rem 0;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 1.5rem;
    font-weight: bold;
}

nav ul {
    list-style: none;
    display: flex;
    margin: 0;
    padding: 0;
}

nav ul li a {
    color: var(--header-text);
    text-decoration: none;
    padding: 0.5rem 1rem;
    display: block;
}

.hamburger-menu {
    display: none; /* Скрыто на десктопе */
    background: none;
    border: none;
    color: var(--header-text);
    font-size: 1.5rem;
    cursor: pointer;
}

.theme-toggle {
    background: none;
    border: none;
    color: var(--header-text);
    font-size: 1.2rem;
    cursor: pointer;
    margin-left: 1rem;
}

/* --- Основное содержимое --- */
main {
    max-width: 1000px;
    margin: 20px auto;
    padding: 0 20px;
}

/* --- Секции туров (карточки) --- */
section {
    background: #fff;
    margin-bottom: 30px;
    padding: 25px;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

h2 {
    color: #007bff;
    margin-bottom: 15px;
    font-size: 22px;
}

p {
    margin-bottom: 15px;
}

/* --- Горизонтальное расположение изображений (как мы договорились) --- */
.tour-images {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 20px;
    flex-wrap: wrap;
}

.tour-images img {
    flex: 1 1 calc(33.333% - 10px); 
    height: 150px; /* Фиксированная высота для единообразия */
    object-fit: cover; /* Изображение будет обрезаться, но выглядеть аккуратно */
    border-radius: 5px;
    display: block;
    height: 500px;
    width: 400px;
}

/* --- Кнопки действия (зеленые, как на вашем сайте) --- */
.cta-button {
    display: inline-block;
    background-color: #28a745; /* Зеленый цвет кнопки */
    color: white;
    padding: 10px 20px;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
    transition: background-color 0.3s;
    border: none;
    cursor: pointer;
}

.img{
    width: 200px;
    height: 300px;
}

.cta-button:hover {
    background-color: #218838; /* Темнее при наведении */
}

footer {
    background-color: var(--header-bg);
    color: var(--header-text);
    padding: 2rem 0 1rem;
}

.footer-content {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
}

.footer-col h4 {
    margin-top: 0;
    color: var(--accent-color);
}

.footer-col ul {
    list-style: none;
    padding: 0;
}

.footer-col ul li {
    margin-bottom: 0.5rem;
}

.footer-col input[type="email"] {
    padding: 0.5rem;
    border-radius: 4px;
    border: none;
    width: calc(100% - 110px);
}

.footer-col button {
    padding: 0.5rem;
    background-color: var(--accent-color);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.footer-bottom {
    text-align: center;
    margin-top: 2rem;
    padding-top: 1rem;
    border-top: 1px solid var(--card-border);
    position: relative;
}

.to-top-btn {
    position: absolute;
    right: 20px;
    bottom: 20px;
    background-color: var(--accent-color);
    color: white;
    padding: 0.8rem;
    border-radius: 50%;
    text-decoration: none;
    display: none; /* Скрыто по умолчанию, показывается через JS при скролле */
    opacity: 0.7;
    transition: opacity 0.3s;
}

.to-top-btn:hover {
    opacity: 1;
}

/* --- Адаптивность --- */

/* Планшет (например, до 1024px) */
@media (max-width: 1024px) {
    .page-layout {
        grid-template-columns: 1fr 200px; /* Две колонки: контент и правый сайдбар */
    }

    .left-sidebar {
        /* Перемещаем левый сайдбар над контентом */
        grid-column: 1 / -1;
        margin-bottom: 1rem;
    }

    .footer-content {
        grid-template-columns: repeat(2, 1fr); /* Футер в 2 колонки */
    }
}

/* Мобильный (например, до 768px) */
@media (max-width: 768px) {
    .header-content {
        flex-wrap: wrap;
    }

    .main-nav {
        display: none; /* Скрываем основное меню */
        width: 100%;
    }

    .main-nav.active {
        display: block; /* Показываем при активации через JS */
    }

    .main-nav ul {
        flex-direction: column;
        width: 100%;
    }

    .hamburger-menu {
        display: block; /* Показываем гамбургер-меню */
    }

    .page-layout {
        grid-template-columns: 1fr; /* Одна колонка */
    }

    .left-sidebar, .right-sidebar {
        grid-column: 1 / -1;
        margin-bottom: 1rem;
    }

    .footer-content {
        grid-template-columns: 1fr; /* Футер в 1 колонку */
        text-align: center;
    }

    .footer-col form {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
    }

    .to-top-btn {
        right: 50%;
        transform: translateX(50%)
        
    }
}
/* 7. CSS переменные для тем */
:root {
    --bg-color: #ffffff;
    --text-color: #333333;
    --header-bg:hsl(211, 100%, 35%);
    --header-text: #ffffff;
    --card-bg: #f9f9f9;
    --card-border: #dddddd;
    --accent-color:hsl(211, 93%, 68%);
}

body.dark-theme {
    --bg-color: #121212;
    --text-color: #e0e0e0;
    --header-bg: #1e1e1e;
    --header-text: #ffffff;
    --card-bg: #1e1e1e;
    --card-border: #444444;
    --accent-color: #4dabf7;
}

body {
    font-family: sans-serif;
    margin: 0;
    padding: 0;
    background-color: var(--bg-color);
    color: var(--text-color);
    transition: background-color 0.3s, color 0.3s;
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* 2. Шапка */
header {
    background-color: var(--header-bg);
    color: var(--header-text);
    padding: 1rem 0;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 1.5rem;
    font-weight: bold;
}

nav ul {
    list-style: none;
    display: flex;
    margin: 0;
    padding: 0;
}

nav ul li a {
    color: var(--header-text);
    text-decoration: none;
    padding: 0.5rem 1rem;
    display: block;
}

.hamburger-menu {
    display: none; /* Скрыто на десктопе */
    background: none;
    border: none;
    color: var(--header-text);
    font-size: 1.5rem;
    cursor: pointer;
}

.theme-toggle {
    background: none;
    border: none;
    color: var(--header-text);
    font-size: 1.2rem;
    cursor: pointer;
    margin-left: 1rem;
}

/* 1. Макет из трёх колонок */
.page-layout {
    display: grid;
    grid-template-columns: 250px 1fr 200px; /* Десктоп: 3 колонки */
    gap: 2rem;
    padding-top: 2rem;
    padding-bottom: 2rem;
}

/* 3. Контент: сетка карточек */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); /* Авто подгонка */
    gap: 1.5rem;
}

.card {
    background-color: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    /* 4. Анимации */
    opacity: 0;
    transform: translateY(20px);
    animation: fadeIn 0.5s forwards;
    transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
}

@keyframes fadeIn {
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.card:hover {
    transform: scale(1.05) translateY(-5px); /* Эффект всплытия/масштабирования */
    box-shadow: 0 8px 12px rgba(0,0,0,0.2);
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card-content {
    padding: 1rem;
}

.card h2 {
    margin-top: 0;
    font-size: 1.2rem;
}

.card p {
    font-size: 0.9rem;
    color: var(--text-color);
}

.tags span {
    background-color: var(--accent-color);
    color: white;
    padding: 0.2rem 0.5rem;
    border-radius: 4px;
    font-size: 0.7rem;
    margin-right: 0.3rem;
}

.card button {
    margin-top: 1rem;
    padding: 0.5rem 1rem;
    background-color: var(--accent-color);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.filter-group label {
    display: block;
    margin-bottom: 0.5rem;
    cursor: pointer;
}

input[type="checkbox"], input[type="radio"] {
    /* Можно стилизовать через CSS, но для простоты используем стандартные */
    margin-right: 0.5rem;
    accent-color: var(--accent-color);
}

footer {
    background-color: var(--header-bg);
    color: var(--header-text);
    padding: 2rem 0 1rem;
}

.footer-content {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
}

.footer-col h4 {
    margin-top: 0;
    color: var(--accent-color);
}

.footer-col ul {
    list-style: none;
    padding: 0;
}

.footer-col ul li {
    margin-bottom: 0.5rem;
}

.footer-col input[type="email"] {
    padding: 0.5rem;
    border-radius: 4px;
    border: none;
    width: calc(100% - 110px);
}

.footer-col button {
    padding: 0.5rem;
    background-color: var(--accent-color);
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.footer-bottom {
    text-align: center;
    margin-top: 2rem;
    padding-top: 1rem;
    border-top: 1px solid var(--card-border);
    position: relative;
}

.to-top-btn {
    position: absolute;
    right: 20px;
    bottom: 20px;
    background-color: var(--accent-color);
    color: white;
    padding: 0.8rem;
    border-radius: 50%;
    text-decoration: none;
    display: none; /* Скрыто по умолчанию, показывается через JS при скролле */
    opacity: 0.7;
    transition: opacity 0.3s;
}

.to-top-btn:hover {
    opacity: 1;
}


@media (max-width: 1024px) {
    .page-layout {
        grid-template-columns: 1fr 200px; /* Две колонки: контент и правый сайдбар */
    }

    .left-sidebar {
        /* Перемещаем левый сайдбар над контентом */
        grid-column: 1 / -1;
        margin-bottom: 1rem;
    }

    .footer-content {
        grid-template-columns: repeat(2, 1fr); /* Футер в 2 колонки */
    }
}


@media (max-width: 768px) {
    .header-content {
        flex-wrap: wrap;
    }

    .main-nav {
        display: none; /* Скрываем основное меню */
        width: 100%;
    }

    .main-nav.active {
        display: block; /* Показываем при активации через JS */
    }

    .main-nav ul {
        flex-direction: column;
        width: 100%;
    }

    .hamburger-menu {
        display: block; /* Показываем гамбургер-меню */
    }

    .page-layout {
        grid-template-columns: 1fr; /* Одна колонка */
    }

    .left-sidebar, .right-sidebar {
        grid-column: 1 / -1;
        margin-bottom: 1rem;
    }

    .footer-content {
        grid-template-columns: 1fr; /* Футер в 1 колонку */
        text-align: center;
    }

    .footer-col form {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
    }

    .to-top-btn {
        right: 50%;
        transform: translateX(50%)
        
    }
}
document.addEventListener('DOMContentLoaded', () => {
  
    const hamburger = document.getElementById('hamburger-menu');
    const navMenu = document.getElementById('main-nav');

    hamburger.addEventListener('click', () => {
        navMenu.classList.toggle('active');
    });

    
    const themeToggleBtn = document.getElementById('theme-toggle');
    const body = document.body;

    themeToggleBtn.addEventListener('click', () => {
        body.classList.toggle('dark-theme');
        // Сохраняем выбор пользователя в localStorage
        if (body.classList.contains('dark-theme')) {
            localStorage.setItem('theme', 'dark');
            themeToggleBtn.querySelector('i').classList.replace('fa-moon', 'fa-sun');
        } else {
            localStorage.setItem('theme', 'light');
            themeToggleBtn.querySelector('i').classList.replace('fa-sun', 'fa-moon');
        }
    });

    if (localStorage.getItem('theme') === 'dark') {
        body.classList.add('dark-theme');
         themeToggleBtn.querySelector('i').classList.replace('fa-moon', 'fa-sun');
    }

    // 5. Кнопка "Наверх"
    const toTopBtn = document.getElementById('to-top-btn');

    window.addEventListener('scroll', () => {
       
        if (window.scrollY > 300) {
            toTopBtn.style.display = 'block';
        } else {
            toTopBtn.style.display = 'none';
        }
    });
});
