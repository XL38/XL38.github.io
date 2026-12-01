allora sito sulla conversione peso/costo per le compagnie aeree


come lo strutturo
    immagine di sfondo 
        -in alto a sinistra -> immagine sito (schiacci = refresh)
        -in alto a destra -|--> e valuta
                           |--> cambia tema(chiaro/scuro) -> facoltativo
                           |--> 3 linee con apertura a tendina di(account;impostazioni;informazioni;licenze/copirate)
                           
        -in centro un po sopra  -> nome sito "FlyWeight"

        -in centro -> una barra di ricerca dove scegli la tratta 
            ti sposta su un altra pagina dove scegli
            -la compagnia/e del volo/i e il peso/volume del bagaglio 
            -aggiungi bagaglio 



FlyWeight/
│
├── index.html
├── style.css
├── script.js
│
├── assets/
│   ├── logo.png
│   └── airplanes/
│
└── data/
    └── airlines.js




FlyWeight/
│
├── index.html
├── search.html
├── results.html
│
├── css/
│   ├── style.css
│   ├── home.css
│   └── search.css
│
├── js/
│   ├── main.js
│   ├── search.js
│   ├── results.js
│   ├── settings.js
│   └── baggage.js
│
├── data/
│   ├── airlines.js
│   └── baggage-rules.js
│
├── assets/
│   ├── logo.png
│   ├── background.jpg
│   ├── icons/
│   └── airlines/
│
└── README.md







js

(
    /* =========================
    MENU HAMBURGER
    ========================= */

    const menuButton = document.getElementById("menu-toggle");

    const dropdownMenu = document.getElementById("dropdown-menu");

    menuButton.addEventListener("click", () => {

        dropdownMenu.classList.toggle("active");

    });


    /* =========================
    CAMBIO TEMA
    ========================= */

    const themeButton = document.getElementById("theme-toggle");

    themeButton.addEventListener("click", () => {

        document.body.classList.toggle("light-theme");

        const isLight = document.body.classList.contains("light-theme");

        themeButton.textContent = isLight ? "☾" : "☀";

    });


    /* =========================
    INVERSIONE TRATTE
    ========================= */

    const swapButton = document.getElementById("swap-button");

    swapButton.addEventListener("click", () => {

        const departure = document.getElementById("departure");

        const destination = document.getElementById("destination");

        const temp = departure.value;

        departure.value = destination.value;

        destination.value = temp;

    });


    /* =========================
    RICERCA VOLI
    ========================= */

    const searchButton = document.getElementById("search-button");

    searchButton.addEventListener("click", () => {

        const departure = document.getElementById("departure").value.trim();

        const destination = document.getElementById("destination").value.trim();


        if (departure === "" || destination === "") {

            alert("Inserisci sia la partenza che la destinazione!");

            return;

        }


        if (departure.toLowerCase() === destination.toLowerCase()) {

            alert("La partenza e la destinazione devono essere diverse!");

            return;

        }


        // Salviamo i dati della tratta

        sessionStorage.setItem("departure", departure);

        sessionStorage.setItem("destination", destination);


        // Passiamo alla pagina successiva

        window.location.href = "search.html";

    });
)

css
(
        
    /* =========================
    IMPOSTAZIONI GENERALI
    ========================= */

    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: Arial, sans-serif;

        min-height: 100vh;

        background:
            linear-gradient(
                rgba(10, 25, 45, 0.65),
                rgba(10, 25, 45, 0.65)
            ),
            url("../assets/background.jpg");

        background-size: cover;
        background-position: center;
        background-attachment: fixed;

        color: white;

        display: flex;
        flex-direction: column;
    }


    /* =========================
    HEADER
    ========================= */

    .header {
        display: flex;
        justify-content: space-between;
        align-items: center;

        padding: 20px 40px;
    }

    .logo img {
        width: 65px;
        height: auto;
    }

    .header-actions {
        display: flex;
        gap: 20px;
    }

    .header-actions button {
        background: none;
        border: none;

        color: white;
        font-size: 28px;

        cursor: pointer;
    }


    /* =========================
    MENU A TENDINA
    ========================= */

    .dropdown-menu {
        position: absolute;

        top: 75px;
        right: 40px;

        background: #142B45;

        display: none;
        flex-direction: column;

        min-width: 190px;

        border-radius: 10px;
        overflow: hidden;

        z-index: 10;
    }

    .dropdown-menu.active {
        display: flex;
    }

    .dropdown-menu a {
        padding: 15px;

        color: white;
        text-decoration: none;

        transition: background 0.2s;
    }

    .dropdown-menu a:hover {
        background: #254766;
    }


    /* =========================
    CONTENUTO CENTRALE
    ========================= */

    .main-content {
        flex: 1;

        display: flex;
        flex-direction: column;

        justify-content: center;
        align-items: center;

        padding: 30px 20px;
    }

    .main-content h1 {
        font-size: 65px;
        letter-spacing: 3px;
    }

    .subtitle {
        font-size: 18px;
        margin-top: 10px;
        margin-bottom: 50px;

        opacity: 0.8;
    }


    /* =========================
    BARRA DI RICERCA
    ========================= */

    .search-container {
        display: flex;
        align-items: center;

        gap: 15px;

        background: white;
        color: #142B45;

        padding: 20px;

        border-radius: 15px;

        width: 90%;
        max-width: 1000px;
    }

    .input-group {
        display: flex;
        flex-direction: column;

        flex: 1;
    }

    .input-group label {
        font-size: 13px;
        font-weight: bold;

        margin-bottom: 8px;
    }

    .input-group input {
        padding: 12px;

        border: 1px solid #ccc;
        border-radius: 8px;

        font-size: 15px;

        outline: none;
    }

    .input-group input:focus {
        border-color: #55B9AD;
    }


    /* PULSANTI */

    #swap-button {
        background: #E7EEF5;
        color: #142B45;

        border: none;
        border-radius: 50%;

        width: 40px;
        height: 40px;

        cursor: pointer;
        font-size: 20px;
    }

    #search-button {
        background: #142B45;
        color: white;

        border: none;
        border-radius: 8px;

        padding: 15px 20px;

        cursor: pointer;

        font-weight: bold;

        transition: background 0.2s;
    }

    #search-button:hover {
        background: #254766;
    }


    /* =========================
    FOOTER
    ========================= */

    footer {
        text-align: center;

        padding: 20px;

        font-size: 13px;

        opacity: 0.7;
    }


    /* =========================
    TEMA CHIARO
    ========================= */

    body.light-theme {
        background: #E7EEF5;
        color: #142B45;
    }

    body.light-theme .header-actions button {
        color: #142B45;
    }


    /* =========================
    RESPONSIVE DESIGN
    ========================= */

    @media (max-width: 700px) {

        .header {
            padding: 15px 20px;
        }

        .main-content h1 {
            font-size: 45px;
        }

        .search-container {
            flex-direction: column;
            align-items: stretch;
        }

        .input-group {
            width: 100%;
        }

        #swap-button {
            align-self: center;
            transform: rotate(90deg);
        }

        #search-button {
            width: 100%;
        }

    }

)

html
(
    <!DOCTYPE html>
    <html lang="it">

    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">

        <title>FlyWeight - Travel light</title>

        <link rel="stylesheet" href="css/style.css">
    </head>

    <body>

        <!-- HEADER -->
        <header class="header">

            <!-- LOGO -->
            <div class="logo">
                <a href="index.html">
                    <img src="assets/logo.png" alt="FlyWeight Logo">
                </a>
            </div>

            <!-- MENU DESTRO -->
            <div class="header-actions">

                <button id="theme-toggle" title="Cambia tema">
                    ☀
                </button>

                <button id="menu-toggle" title="Apri menu">
                    ☰
                </button>

            </div>

        </header>


        <!-- MENU A TENDINA -->
        <nav id="dropdown-menu" class="dropdown-menu">

            <a href="#">Account</a>
            <a href="#">Impostazioni</a>
            <a href="#">Informazioni</a>
            <a href="#">Licenze e Copyright</a>

        </nav>


        <!-- CONTENUTO PRINCIPALE -->
        <main class="main-content">

            <h1>FlyWeight</h1>

            <p class="subtitle">
                Travel light. Fly smart.
            </p>

            <!-- BARRA DI RICERCA -->
            <section class="search-container">

                <div class="input-group">
                    <label for="departure">Partenza</label>

                    <input
                        type="text"
                        id="departure"
                        placeholder="Es. Milano (MXP)"
                    >
                </div>


                <button id="swap-button" title="Inverti tratte">
                    ⇄
                </button>


                <div class="input-group">
                    <label for="destination">Destinazione</label>

                    <input
                        type="text"
                        id="destination"
                        placeholder="Es. Londra (LHR)"
                    >
                </div>


                <button id="search-button">
                    Cerca voli →
                </button>

            </section>

        </main>


        <!-- FOOTER -->
        <footer>
            <p>© 2026 FlyWeight - All rights reserved</p>
        </footer>


        <script src="js/script.js"></script>

    </body>
    </html>
)