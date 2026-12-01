# Fuga-
Dar fuga e não morrer
const canvas = document.getElementById("jogo");
const ctx = canvas.getContext("2d");

let carro = {
    x: 180,
    y: 480,
    largura: 40,
    altura: 70,
    velocidade: 5
};

let moedas = [];
let inimigos = [];
let tiros = [];

let pontos = 0;
let vida = 100;
let teclas = {};

document.addEventListener("keydown", e => {
    teclas[e.key.toLowerCase()] = true;
});

document.addEventListener("keyup", e => {
    teclas[e.key.toLowerCase()] = false;
});

function criarMoeda() {
    moedas.push({
        x: Math.random() * 360,
        y: -20
    });
}

function criarInimigo() {
    inimigos.push({
        x: Math.random() * 340,
        y: -80
    });
}

function desenharCarro() {
    ctx.fillStyle = "red";
    ctx.fillRect(
        carro.x,
        carro.y,
        carro.largura,
        carro.altura
    );

    ctx.fillStyle = "black";
    ctx.fillRect(carro.x + 5, carro.y + 10, 30, 15);
    ctx.fillRect(carro.x + 5, carro.y + 45, 30, 15);
}

function desenharMoedas() {
    ctx.fillStyle = "gold";

    moedas.forEach(m => {
        ctx.beginPath();
        ctx.arc(m.x, m.y, 10, 0, Math.PI * 2);
        ctx.fill();
    });
}

function desenharInimigos() {
    inimigos.forEach(i => {
        ctx.fillStyle = "purple";
        ctx.fillRect(i.x, i.y, 40, 55);

        ctx.fillStyle = "white";
        ctx.fillRect(i.x + 8, i.y + 8, 24, 12);
    });
}

function desenharTiros() {
    ctx.fillStyle = "cyan";

    tiros.forEach(t => {
        ctx.beginPath();
        ctx.arc(t.x, t.y, 6, 0, Math.PI * 2);
        ctx.fill();
    });
}

function atualizar() {

    if (teclas["arrowleft"] || teclas["a"]) {
        carro.x -= carro.velocidade;
    }

    if (teclas["arrowright"] || teclas["d"]) {
        carro.x += carro.velocidade;
    }

    carro.x = Math.max(0, Math.min(360, carro.x));

    moedas.forEach(m => m.y += 4);
    inimigos.forEach(i => i.y += 2);

    tiros.forEach(t => {
        t.y += 5;

        if (
            t.x > carro.x &&
            t.x < carro.x + carro.largura &&
            t.y > carro.y &&
            t.y < carro.y + carro.altura
        ) {
            vida -= 10;
            t.y = 700;
        }
    });

    moedas = moedas.filter(m => {
        if (
            m.x > carro.x - 10 &&
            m.x < carro.x + carro.largura + 10 &&
            m.y > carro.y &&
            m.y < carro.y + carro.altura
        ) {
            pontos++;
            return false;
        }

        return m.y < 620;
    });

    inimigos.forEach(i => {
        if (i.y > 0 && Math.random() < 0.015) {
            tiros.push({
                x: i.x + 20,
                y: i.y + 55
            });
        }
    });

    tiros = tiros.filter(t => t.y < 620);

    document.getElementById("moedas").textContent = pontos;
    document.getElementById("vida").textContent = vida;
}

function desenharEstrada() {
    ctx.fillStyle = "#444";
    ctx.fillRect(0, 0, 400, 600);

    ctx.fillStyle = "white";

    for (let y = 0; y < 600; y += 100) {
        ctx.fillRect(195, y, 10, 50);
    }
}

function jogo() {
    ctx.clearRect(0, 0, 400, 600);

    if (vida <= 0) {
        ctx.fillStyle = "red";
        ctx.font = "35px Arial";
        ctx.fillText("FIM DE JOGO", 75, 280);

        ctx.font = "20px Arial";
        ctx.fillText("Moedas: " + pontos, 145, 320);
        return;
    }

    atualizar();
    desenharEstrada();
    desenharMoedas();
    desenharInimigos();
    desenharTiros();
    desenharCarro();

    requestAnimationFrame(jogo);
}

setInterval(criarMoeda, 1200);
setInterval(criarInimigo, 2500);

jogo();
