<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="preconnect" href="https://fonts.googleapis.com"&gt;>
    <link rel="stylesheet" href="assets/style.css">
    <link rel="preconnect" href="https://fonts.gstatic.com&quot; crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Bai+Jamjuree:ital,wght@0,200;0,300;0,400;0,500;0,600;0,700;1,200;1,300;1,400;1,500;1,600;1,700&display=swap&quot;
        rel="stylesheet">
    <title>Flashcards</title>
</head>

<body>
    <main>
        <section id="container">

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Perguntas gerais</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>Qual é a capital de Sergipe?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> Aracaju</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Perguntas gerais</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p> Qual é a raiz de 144?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p>12</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Perguntas gerais</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p> Qual capital de Espirito Santo</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> Vitória</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Perguntas gerais</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>Qual a raiz de 1.296?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p>36</p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Perguntas gerais</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>Qual animal que muda de cor com as emoções?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p>Camaleão </p>
                    </div>
                </div>
            </article>

            <article class="cartao">
                <div class="cartao-conteudo">
                    <h3>Perguntas gerais</h3>
                    <div class="cartao-conteudo-pergunta">
                        <p>O que é com o tempo diminui?</p>
                    </div>
                    <div class="cartao-conteudo-resposta">
                        <p> Lápis</p>
                    </div>
                </div>

            </article>
        </section>

    </main>
    <footer>
        <p>Projeto desenvolvido pela Alura, sem fins lucrativos</p>
    </footer>
    <script src="perguntas.js"></script>
    <script src="app.js"></script>

</body>

</html> 







:root {
    --text-color: #000000;/*Cor de texto mudado para preto*/
    --card-front-color: #9b005f;/*Cor mudada para um rosa forte*/
    --card-back-color: #0fcae2;/* Cor mudada para um tom de azul*/
}

body{
    background: url(img/fundo.jpg);
    color: rgb(187, 24, 133);/*Cor alterada para rosa*/
    font-family: bai-Jamjuree;
}

footer{
    background-color: rgb(21, 19, 22);/*Cor mudada para preto*/
    color: rgb(202, 72, 202);/*Cor alterada para roxo*/
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 2rem;
}
footer p{
    text-align: center;
    font-size: 0,7rem;
    margin-top: 1.0rem;/* metragem alterada*/
}

#container {
    display: flex;
     flex-wrap: wrap;
     justify-content: space-between;
     padding: 4rem;
     gap: 3rem;
}

.cartao {
    margin: 1rem 1rem;
    background-color: rgb(223, 124, 190);/*cor alterada para rosa claro*/
    height: 20rem;
    flex-grow: 1;
    flex-basis: calc(33% - 6rem);
}

.cartao-conteudo {
    background-color: var(--card-front-color);
    text-align: center;
    height: 100%;
    transform-style: preserve-3d;
    font-size: large;
    transition: transform 300ms ease-in-out;
}

.cartao-conteudo h3 {
    color: var(--text-color);
    border: 1px solid var(--text-color);
    text-align: left;
    padding: 0.5rem;
    position: absolute;
    margin: 0.9rem;/*metragem alterada*/
    border-radius: 0.6rem;
    font-size: 1vw;
    backface-visibility: hidden;
}

.cartao-conteudo-pergunta p{
    color: var(--text-color);
    font-weight: 500;
}

.cartao-conteudo-resposta p{
    color: var(--card-back-color);
    font-weight: 700;
}

.cartao:hover .cartao-conteudo {
    transform: rotateY(180deg);
}

.cartao-conteudo-pergunta,
.cartao-conteudo-resposta {
    backface-visibility: hidden;
    position: absolute;
    height: 100%;
    width: 100%;
}

.cartao-conteudo-resposta {
    transform: rotateY(180deg);
}
.cartao-conteudo p {
    margin-top: 1rem;
    padding: 2rem;
    margin-top: 4rem;
}
