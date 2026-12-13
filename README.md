<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>for the love of my dream!!</title>
    <style>
        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
            background:
                radial-gradient(circle at 20% 20%, rgba(255, 255, 255, 0.65), transparent 28%),
                linear-gradient(135deg, #f7d6d4, #fdf0e7, #e9d8df);
            font-family: "Trebuchet MS", Arial, sans-serif;
            color: #4f3b3f;
        }

        .decoraciones {
            position: fixed;
            inset: 0;
            overflow: hidden;
            pointer-events: none;
            z-index: 0;
        }

        .decoracion {
            position: absolute;
            color: rgba(185, 95, 104, 0.72);
            font-size: 26px;
            text-shadow: 0 2px 8px rgba(255, 255, 255, 0.9);
        }

        .decoracion:nth-child(1) { top: 8%; left: 7%; animation-delay: -1s; }
        .decoracion:nth-child(2) { top: 18%; right: 8%; font-size: 38px; animation-delay: -3s; }
        .decoracion:nth-child(3) { top: 42%; left: 4%; font-size: 18px; animation-delay: -5s; }
        .decoracion:nth-child(4) { top: 68%; right: 5%; font-size: 30px; animation-delay: -2s; }
        .decoracion:nth-child(5) { bottom: 7%; left: 10%; font-size: 42px; animation-delay: -4s; }
        .decoracion:nth-child(6) { top: 7%; left: 24%; font-size: 15px; animation-delay: -6s; }
        .decoracion:nth-child(7) { top: 25%; right: 24%; font-size: 20px; animation-delay: -1.5s; }
        .decoracion:nth-child(8) { bottom: 20%; left: 21%; font-size: 16px; animation-delay: -4.5s; }
        .decoracion:nth-child(9) { bottom: 8%; right: 22%; font-size: 19px; animation-delay: -2.5s; }
        .decoracion:nth-child(10) { top: 55%; right: 15%; font-size: 17px; animation-delay: -5.5s; }

        .carta {
            position: relative;
            z-index: 1;
            max-width: 650px;
            padding: 48px 52px;
            background: rgba(255, 252, 247, 0.94);
            border: 1px solid rgba(142, 100, 105, 0.22);
            border-radius: 8px;
            box-shadow: 0 18px 45px rgba(92, 63, 67, 0.16);
            transform: rotate(-0.35deg);
        }

        .corazon {
            display: inline-block;
            margin-bottom: 8px;
            color: #b95f68;
            font-size: 42px;
            animation: latido 2s ease-in-out infinite;
        }

        h1 {
            margin: 0 0 26px;
            color: #7d4248;
            font-family: Georgia, "Times New Roman", serif;
            font-size: 34px;
            font-weight: normal;
            line-height: 1.35;
        }

        p {
            margin: 0;
            font-family: Georgia, "Times New Roman", serif;
            font-size: 20px;
            line-height: 1.9;
        }

        .firma {
            margin-top: 30px;
            color: #7d4248;
            font-family: Georgia, "Times New Roman", serif;
            font-size: 21px;
            text-align: right;
        }

        .juego-contenedor {
            margin-top: 45px;
            padding-top: 35px;
            border-top: 1px solid rgba(142, 100, 105, 0.22);
            text-align: center;
        }

        .juego-contenedor h2 {
            margin: 0;
            color: #7d4248;
            font-family: Georgia, "Times New Roman", serif;
            font-size: 18px;
        }

        .juego-contenedor .cabecera {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .juego-contenedor #marcador {
            padding: 4px 12px;
            background: #b95f68;
            border-radius: 15px;
            color: #fff;
            font-size: 15px;
            font-weight: bold;
        }

        .juego-contenedor p {
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 38px;
            margin: 0 0 18px;
            font-family: "Trebuchet MS", Arial, sans-serif;
            font-size: 15px;
            line-height: 1.5;
        }

        .juego-contenedor canvas {
            display: block;
            width: 100%;
            height: auto;
            touch-action: none;
            background: radial-gradient(circle, #591c3b 0%, #2e0a1c 100%);
            border: 3px solid #ff85a2;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(255, 133, 162, 0.4);
        }

        .controles-celular {
            display: none;
            grid-template-columns: repeat(3, 60px);
            grid-template-rows: repeat(2, 60px);
            justify-content: center;
            gap: 8px;
            margin-top: 18px;
        }

        .controles-celular button {
            border: 0;
            border-radius: 14px;
            background: #b95f68;
            color: #fff;
            font-size: 28px;
            font-weight: bold;
            touch-action: none;
            user-select: none;
        }

        .controles-celular button:active {
            background: #7d4248;
            transform: scale(0.96);
        }

        .boton-arriba {
            grid-column: 2;
            grid-row: 1;
        }

        .boton-izquierda {
            grid-column: 1;
            grid-row: 2;
        }

        .boton-abajo {
            grid-column: 2;
            grid-row: 2;
        }

        .boton-derecha {
            grid-column: 3;
            grid-row: 2;
        }

        @keyframes latido {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.12); }
        }

        @media (max-width: 600px) {
            .carta {
                padding: 34px 28px;
                transform: none;
            }

            h1 {
                font-size: 28px;
            }

            p {
                font-size: 18px;
            }

            .decoracion {
                color: rgba(185, 95, 104, 0.65);
                text-shadow: 0 2px 6px rgba(255, 255, 255, 0.85);
            }

            .decoracion:nth-child(3),
            .decoracion:nth-child(6),
            .decoracion:nth-child(8),
            .decoracion:nth-child(10) {
                font-size: 24px;
            }

            .controles-celular {
                display: grid;
            }
        }
    </style>
</head>
<body>
    <div class="decoraciones" aria-hidden="true">
        <span class="decoracion">♥</span>
        <span class="decoracion">♡</span>
        <span class="decoracion">✦</span>
        <span class="decoracion">♥</span>
        <span class="decoracion">♡</span>
        <span class="decoracion">✿</span>
        <span class="decoracion">✦</span>
        <span class="decoracion">♥</span>
        <span class="decoracion">✿</span>
        <span class="decoracion">♡</span>
    </div>

    <main class="carta">
        <div class="corazon">♡</div>
        <h1>Mi terroncito de coca, quiero decirte algo...</h1>
        <p>No sé cómo explicar todo lo que siento por ti sin que parezca que las palabras se quedan cortas. Quererte desde lejos no siempre es fácil. Hay días en los que la distancia parece solamente un número, porque te siento tan cerca de mí que casi puedo imaginarte a mi lado. Pero también hay noches en las que me gustaría tenerte aquí, abrazarte sin decir nada y sentir que, por un momento, no existe ningún kilómetro entre nosotros.
<br><br>
Te extraño en los momentos más inesperados. Te extraño cuando me pasa algo y mi primer impulso es buscarte
 para contártelo. Te extraño cuando tengo un día difícil y quisiera escuchar tu voz, cuando veo algo
  bonito y pienso que me gustaría compartirlo contigo, o cuando llega la noche y me doy cuenta de que
   lo único que quiero es tenerte cerca. A veces incluso te extraño mientras hablamos, porque un mensaje
   nunca será igual que poder mirarte a los ojos y tenerte frente a mí.
 <br><br>
Aun así, me haces sentir acompañado de una forma muy especial. Estás presente en mis días, en mis
 pensamientos y en mis plans. Te encuentro en las canciones, en los lugares que algún día quisiera 
 conocer contigo y en cada pequeño detalle que me recuerda a ti. Me gusta imaginar todo lo que haremos 
 cuando podamos estar juntos: salir a caminar sin mirar la hora, comer algo en cualquier lugar, reírnos
  por tonterías y quedarnos hablando hasta que el sueño nos venza.
 <br><br>
Sé que una relación a distancia requiere paciencia, confianza y mucho esfuerzo. Hay momentos en los que
 los horarios no coinciden, en los que una respuesta tarda más de lo que quisiéramos o en los que la
  soledad hace que todo parezca más difícil. También puede haber dudas, inseguridades y días en los que
   uno necesita más cariño del que el otro puede dar en ese instante. Pero, a pesar de todo, sigo
    creyendo en nosotros. Sigo creyendo que lo que sentimos es más fuerte que la distancia.
 <br><br>
Gracias por quedarte. Gracias por cada mensaje, por cada palabra de cariño y por hacerme un espacio en
 tu vida aunque no podamos compartir el mismo lugar. Gracias por contarme tus cosas, por escucharme y
  por permitirme conocerte cada día un poco más. Valoro cada momento contigo, incluso los más sencillos,
   porque vienen de ti.
 <br><br>
Quiero que sepas que no te quiero solamente cuando todo está bien. También te quiero en tus días
 difíciles, cuando estás cansado, cuando tienes dudas o cuando necesitas alejarte un poco para ordenar
  tus pensamientos. No espero que seas perfecto ni que siempre tengas las palabras correctas. Solo
   quiero que seas tú, con todo lo que eres, porque eso es precisamente lo que me hace quererte tanto.
 <br><br>
No te prometo que nunca voy a extrañarte, porque sé que lo haré muchas veces. Tampoco te prometo que
 esperar siempre será fácil. Pero sí puedo prometerte que mis sentimientos son sinceros, que voy a cuidar
  lo nuestro y que no dejaré que unos kilómetros decidan por nosotros. Quiero seguir construyendo esta
   historia, paso a paso, con paciencia y con la seguridad de que algún día podremos vivir todo aquello
    que ahora solo imaginamos.
 <br><br>
Cuando por fin nos encontremos, quiero abrazarte durante mucho tiempo, como si pudiera recuperar en ese
 instante todos los abrazos que la distancia nos ha quitado. Quiero mirarte y recordar que cada espera,
  cada noche de extrañarte y cada momento difícil valieron la pena. Hasta que llegue ese día, seguiré
  llevándote conmigo en cada parte de mi vida.
 <br><br>
Te quiero desde lejos, pero nunca te siento lejos de mi corazón. Te quiero en cada mensaje, en cada
 recuerdo y en cada sueño de nuestro futuro. Y aunque hoy no pueda tenerte a mi lado,
  quiero que nunca dudes de algo: eres una de las personas más importantes para mí, y 
  siempre voy a encontrar una manera de acercarme a ti.
 <br><br>
        </p>
        <div class="firma">Con todo mi amor,<br>tu pendejito omega kawaii favoritx jsjsj ♥</div>

        <section class="juego-contenedor">
            <div class="cabecera">
                <h2 id="titulo-estado">Misión: haceme un hijo</h2>
                <span id="marcador">Puntos: 0</span>
            </div>
            <p id="dato-educativo">
                Mueve el óvulo con las flechas del teclado
                para atrapar un espermatozoide. sera nuestro hijo amor jsjssjsjjs
            </p>
            <canvas id="juego" width="600" height="400"></canvas>
            <div class="controles-celular" aria-label="Controles del juego">
                <button class="boton-arriba" data-tecla="ArrowUp" aria-label="Mover arriba">↑</button>
                <button class="boton-izquierda" data-tecla="ArrowLeft" aria-label="Mover izquierda">←</button>
                <button class="boton-abajo" data-tecla="ArrowDown" aria-label="Mover abajo">↓</button>
                <button class="boton-derecha" data-tecla="ArrowRight" aria-label="Mover derecha">→</button>
            </div>
        </section>
    </main>

    <script>
        const canvas = document.getElementById("juego");
        const ctx = canvas.getContext("2d");
        const datoTexto = document.getElementById("dato-educativo");
        const tituloEstado = document.getElementById("titulo-estado");
        const marcadorTexto = document.getElementById("marcador");

        let juegoTerminado = false;
        let frame = 0;
        let puntos = 0;

        const datosBiologicos = [
            "pendejada curiosa: mi record en el juego es de 24 puntos...",
            "mamada q no sabias: realmente eres la unica que me hace felix",
            "nose que poner: son  las 5 am y aun no duermo",
            "hola",
            "sabias que para plantar una semilla se recomienda una pala pequeña y no una retroexcavadora caterpilar?",
            "joto qlo nunca se olvida..."
        ];

        const ovulo = {
            x: 100,
            y: 200,
            radio: 28,
            velocidad: 6.5
        };

        let espermatozoides = [];
        let obstaculos = [];
        const teclas = {};

        const teclasMovimiento = [
            "ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight",
            "w", "W", "s", "S", "a", "A", "d", "D"
        ];

        window.addEventListener("keydown", event => {
            if (teclasMovimiento.includes(event.key)) {
                event.preventDefault();
                teclas[event.key] = true;
            }
        });

        window.addEventListener("keyup", event => {
            if (teclasMovimiento.includes(event.key)) {
                event.preventDefault();
                teclas[event.key] = false;
            }
        });

        document.querySelectorAll("[data-tecla]").forEach(boton => {
            const tecla = boton.dataset.tecla;

            boton.addEventListener("pointerdown", event => {
                event.preventDefault();
                boton.setPointerCapture(event.pointerId);
                teclas[tecla] = true;
            });

            boton.addEventListener("pointerup", () => teclas[tecla] = false);
            boton.addEventListener("pointercancel", () => teclas[tecla] = false);
            boton.addEventListener("lostpointercapture", () => teclas[tecla] = false);
        });

        function crearEspermatozoide(dificultad) {
            espermatozoides.push({
                x: canvas.width + 20,
                y: Math.random() * (canvas.height - 40) + 20,
                velocidad: (2 + Math.random() * 2) * dificultad,
                faseCola: Math.random() * Math.PI * 2,
                especial: Math.floor(Math.random() * 10) === 0
            });
        }

        function crearObstaculo(dificultad) {
            obstaculos.push({
                x: canvas.width + 20,
                y: Math.random() * (canvas.height - 40) + 20,
                radio: 15,
                velocidad: 3 * dificultad
            });
        }

        function actualizar() {
            if (juegoTerminado) return;
            frame++;

            if (frame % 240 === 0) {
                const indice = Math.floor(Math.random() * datosBiologicos.length);
                datoTexto.innerText = datosBiologicos[indice];
            }

            const dificultad = 1 + puntos * 0.004;
            const frecuenciaEsperma = Math.max(45, Math.floor(90 - puntos * 0.25));
            const frecuenciaObstaculo = Math.max(55, Math.floor(130 - puntos * 0.35));
            const cantidadObstaculos = 1 + Math.floor(puntos / 20);
            ovulo.velocidad = 6.5 + puntos * 0.02;

            const arriba = teclas.ArrowUp || teclas.w || teclas.W;
            const abajo = teclas.ArrowDown || teclas.s || teclas.S;
            const izquierda = teclas.ArrowLeft || teclas.a || teclas.A;
            const derecha = teclas.ArrowRight || teclas.d || teclas.D;
            let movimientoX = (derecha ? 1 : 0) - (izquierda ? 1 : 0);
            let movimientoY = (abajo ? 1 : 0) - (arriba ? 1 : 0);

            if (movimientoX !== 0 && movimientoY !== 0) {
                movimientoX *= 0.7071;
                movimientoY *= 0.7071;
            }

            ovulo.x = Math.max(
                ovulo.radio,
                Math.min(canvas.width - ovulo.radio, ovulo.x + movimientoX * ovulo.velocidad)
            );
            ovulo.y = Math.max(
                ovulo.radio,
                Math.min(canvas.height - ovulo.radio, ovulo.y + movimientoY * ovulo.velocidad)
            );

            if (frame % frecuenciaEsperma === 0) crearEspermatozoide(dificultad);
            if (frame % frecuenciaObstaculo === 0) {
                for (let i = 0; i < cantidadObstaculos; i++) {
                    crearObstaculo(dificultad);
                }
            }

            for (let i = espermatozoides.length - 1; i >= 0; i--) {
                const esp = espermatozoides[i];
                esp.x -= esp.velocidad;
                esp.faseCola += 0.3;

                const dist = Math.hypot(ovulo.x - esp.x, ovulo.y - esp.y);
                if (dist < ovulo.radio + 8) {
                    puntos += esp.especial ? 20 : 1;
                    marcadorTexto.innerText = "Puntos: " + puntos;
                    espermatozoides.splice(i, 1);
                    continue;
                }

                if (esp.x < -30) espermatozoides.splice(i, 1);
            }

            for (let i = obstaculos.length - 1; i >= 0; i--) {
                const obs = obstaculos[i];
                obs.x -= obs.velocidad;

                const dist = Math.hypot(ovulo.x - obs.x, ovulo.y - obs.y);
                if (dist < ovulo.radio + obs.radio) {
                    juegoTerminado = true;
                    tituloEstado.innerText = "¡chocaste contra una pelota morada(???)!";
                    tituloEstado.style.color = "#ff4d6d";
                     datoTexto.innerHTML ="las pelotas  moradas son peruanitos pe!!! <br><br><button onclick='location.reload()' style='margin-top:8px; padding:5px 10px; cursor:pointer;'>Intentar de nuevo</button>";
                }

                if (obs.x < -30) obstaculos.splice(i, 1);
            }
        }

        function dibujar() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            ctx.beginPath();
            ctx.arc(ovulo.x, ovulo.y, ovulo.radio, 0, Math.PI * 2);
            ctx.fillStyle = "rgba(255, 179, 198, 0.4)";
            ctx.fill();
            ctx.lineWidth = 3;
            ctx.strokeStyle = "#ff85a2";
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(ovulo.x, ovulo.y, ovulo.radio * 0.45, 0, Math.PI * 2);
            ctx.fillStyle = "#ff4d6d";
            ctx.fill();

            espermatozoides.forEach(esp => {
                ctx.beginPath();
                ctx.ellipse(esp.x, esp.y, 8, 5, 0, 0, Math.PI * 2);
                ctx.fillStyle = esp.especial ? "#4da6ff" : "#ffffff";
                ctx.fill();

                ctx.beginPath();
                ctx.moveTo(esp.x + 8, esp.y);
                ctx.quadraticCurveTo(
                    esp.x + 18,
                    esp.y + Math.sin(esp.faseCola) * 8,
                    esp.x + 28,
                    esp.y
                );
                ctx.strokeStyle = esp.especial ? "#4da6ff" : "#ffffff";
                ctx.lineWidth = 2;
                ctx.stroke();
            });

            obstaculos.forEach(obs => {
                ctx.beginPath();
                ctx.arc(obs.x, obs.y, obs.radio, 0, Math.PI * 2);
                ctx.fillStyle = "#9b5de5";
                ctx.fill();
                ctx.strokeStyle = "#f15bb5";
                ctx.stroke();
            });
        }

        function bucle() {
            actualizar();
            dibujar();
            requestAnimationFrame(bucle);
        }

        bucle();
    </script>
</body>
</html>
