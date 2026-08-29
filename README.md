# Ontook-nuruuuul
Biar gak bad mood lagi

<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Jangan Bad Mood</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Arial, sans-serif;
      background: #fff1f5;

      display: flex;
      justify-content: center;
      align-items: flex-start;

      padding-top: 80px;

      overflow: hidden;
    }

    /* =========================
       HALAMAN AWAL
    ========================= */

    .card {
      width: 90%;
      max-width: 500px;

      background: white;

      padding: 30px 22px;

      border-radius: 25px;

      text-align: center;

      box-shadow:
        0 10px 30px rgba(0, 0, 0, 0.1);

      position: relative;
      z-index: 2;
    }

    .card h1 {
      font-size: 30px;
      margin: 0 0 15px;
    }

    .card p {
      font-size: 17px;
      line-height: 1.6;
    }

    /* =========================
       AREA TOMBOL
    ========================= */

    .arena {
      position: relative;
      height: 150px;
      margin-top: 15px;
    }

    button {
      border: none;

      padding: 13px 22px;

      border-radius: 13px;

      font-size: 17px;

      cursor: pointer;
    }

    #masih {
      position: absolute;

      left: 20%;
      top: 45px;

      background: #ddd;
    }

    #gak {
      position: absolute;

      right: 20%;
      top: 45px;

      background: #ff9db8;
    }

    /* =========================
       HALAMAN AKHIR
    ========================= */

    #ending {
      display: none;

      position: fixed;

      inset: 0;

      background:
        linear-gradient(
          135deg,
          #fff0f5,
          #ffd8e5
        );

      justify-content: center;

      align-items: center;

      text-align: center;

      overflow-y: auto;

      z-index: 10;

      padding: 30px 15px;
    }

    #ending.show {
      display: flex;
    }

    .ending-content {
      position: relative;

      z-index: 5;

      width: 90%;

      max-width: 650px;

      padding: 20px;
    }

    /* =========================
       TULISAN AKHIR
    ========================= */

    .ending-text {
      font-size: clamp(
        34px,
        9vw,
        60px
      );

      font-weight: bold;

      line-height: 1.15;

      color: #ff5f91;

      text-shadow:
        2px 2px white;

      animation:
        muncul 0.8s ease;
    }

    .subtext {
      margin-top: 18px;

      font-size: 19px;

      color: #555;

      animation:
        muncul 1s ease;
    }

    /* =========================
       PESAN
    ========================= */

    .message-box {
      margin-top: 25px;

      background: white;

      padding: 20px;

      border-radius: 20px;

      box-shadow:
        0 8px 25px rgba(0, 0, 0, 0.1);

      animation:
        muncul 1.2s ease;
    }

    .message-box h2 {
      margin-top: 0;

      font-size: 22px;

      color: #ff5f91;
    }

    textarea {
      width: 100%;

      min-height: 110px;

      resize: none;

      border: 2px solid #ffd0df;

      border-radius: 14px;

      padding: 13px;

      font-size: 16px;

      font-family: Arial, sans-serif;

      outline: none;
    }

    textarea:focus {
      border-color: #ff9db8;
    }

    #send {
      margin-top: 12px;

      width: 100%;

      background: #ff9db8;

      color: #111;
    }

    #status {
      margin-top: 10px;

      font-size: 14px;

      color: #777;
    }

    /* =========================
       EMOJI 🥳
    ========================= */

    #cat {
      position: absolute;

      font-size: 150px;

      bottom: -300px;

      left: 50%;

      transform:
        translateX(-50%);

      z-index: 3;

      animation:
        catNaik 1s ease forwards;
    }

    /* =========================
       EMOJI 🌹
    ========================= */

    #rose {
      position: absolute;

      font-size: 150px;

      right: -200px;

      top: 12%;

      z-index: 4;

      animation:
        roseMasuk 1s ease 0.3s forwards;
    }

    /* =========================
       HATI
    ========================= */

    .heart {
      position: absolute;

      top: -50px;

      font-size: 25px;

      animation:
        jatuh 3s linear forwards;

      z-index: 2;

      pointer-events: none;
    }

    /* =========================
       ANIMASI
    ========================= */

    @keyframes muncul {

      from {
        opacity: 0;

        transform:
          scale(0.7);
      }

      to {
        opacity: 1;

        transform:
          scale(1);
      }
    }

    @keyframes catNaik {

      from {
        bottom: -300px;
      }

      to {
        bottom: -20px;
      }
    }

    @keyframes roseMasuk {

      from {
        right: -200px;

        transform:
          rotate(20deg);
      }

      to {
        right: 5%;

        transform:
          rotate(-8deg);
      }
    }

    @keyframes jatuh {

      from {
        transform:
          translateY(0)
          rotate(0deg);

        opacity: 1;
      }

      to {
        transform:
          translateY(110vh)
          rotate(360deg);

        opacity: 0;
      }
    }

  </style>
</head>

<body>


  <!-- =========================
       HALAMAN AWAL
  ========================= -->

  <div
    class="card"
    id="card"
  >

    <h1>
      Masih bad mood gakk? 🥺
    </h1>


    <p>
      aku tadi fokus main jadi gak tauu
      kamu mau nyuruh apaa
    </p>


    <div
      class="arena"
      id="arena"
    >

      <button
        id="masih"
      >
        Masih
      </button>


      <button
        id="gak"
      >
        Gak doong
      </button>

    </div>

  </div>



  <!-- =========================
       HALAMAN AKHIR
  ========================= -->

  <section
    id="ending"
  >


    <div
      class="ending-content"
    >

      <div
        class="ending-text"
      >
        akhirnya bad mood nya ilanggg
      </div>


      <div
        class="subtext"
      >
        jadi jangan bad mood lagi ya ruuul
      </div>


      <!-- PESAN -->

      <div
        class="message-box"
      >

        <h2>
          Ada pesan buat gwe? 💌
        </h2>


        <form
          action="https://docs.google.com/forms/d/e/1FAIpQLSd3kmnLlO19Zw7GTO-pHueuyVLPDqLQ-5SSZ5SV0Na67_eYNA/formResponse"
          method="POST"
          target="hiddenFrame"
          onsubmit="pesanTerkirim()"
        >

          <textarea
            name="entry.1015223448"
            placeholder="Tulis pesan buat gwe..."
            required
          ></textarea>


          <button
            id="send"
            type="submit"
          >
            Kirim pesan 💌
          </button>

        </form>


        <iframe
          name="hiddenFrame"
          style="display:none;"
        ></iframe>


        <div id="status"></div>

      </div>

    </div>


    <!-- 🥳 -->

    <div
      id="cat"
    >
      🥳
    </div>


    <!-- 🌹 -->

    <div
      id="rose"
    >
      🌹
    </div>


  </section>



  <script>

    const masih =
      document.getElementById(
        "masih"
      );


    const gak =
      document.getElementById(
        "gak"
      );


    const ending =
      document.getElementById(
        "ending"
      );


    const arena =
      document.getElementById(
        "arena"
      );


    /* =========================
       TOMBOL "MASIH" KABUR
    ========================= */

    function kabur(event) {

      event.preventDefault();


      const maxX =
        arena.clientWidth
        -
        masih.offsetWidth;


      const maxY =
        arena.clientHeight
        -
        masih.offsetHeight;


      const randomX =
        Math.random()
        *
        Math.max(
          0,
          maxX
        );


      const randomY =
        Math.random()
        *
        Math.max(
          0,
          maxY
        );


      masih.style.left =
        randomX + "px";


      masih.style.top =
        randomY + "px";

    }


    masih.addEventListener(
      "pointerenter",
      kabur
    );


    masih.addEventListener(
      "pointerdown",
      kabur
    );



    /* =========================
       TOMBOL "GAK DOONG"
    ========================= */

    gak.addEventListener(
      "click",
      function() {


        document
          .getElementById("card")
          .style.display = "none";


        ending.classList.add(
          "show"
        );


        /* HATI BERJATUHAN */

        for (
          let i = 0;
          i < 30;
          i++
        ) {


          const heart =
            document.createElement(
              "div"
            );


          heart.className =
            "heart";


          heart.textContent =
            Math.random() > 0.5
              ? "💗"
              : "💖";


          heart.style.left =
            Math.random()
            * 100
            + "%";


          heart.style.animationDelay =
            Math.random()
            * 2
            + "s";


          heart.style.fontSize =
            (
              18
              +
              Math.random() * 20
            )
            + "px";


          ending.appendChild(
            heart
          );

        }

      }

    );


    /* =========================
       PESAN TERKIRIM
    ========================= */

    function pesanTerkirim() {

      const status =
        document.getElementById(
          "status"
        );


      status.textContent =
        "Pesannya udah masuk 💗";


      document.querySelector(
        "textarea"
      ).value = "";

    }

  </script>

</body>
</html>
