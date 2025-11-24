[site.html](https://github.com/user-attachments/files/23725369/site.html)
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Coisas que eu precisava te dizer, Manu</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Inter:wght@400;500&display=swap" rel="stylesheet">
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: 'Inter', sans-serif; background: #fafafa; color: #333; }

/* Home */
.home { height: 100vh; display: flex; flex-direction: column; justify-content: center; align-items: center; background: linear-gradient(to bottom, #c9b8ff, #f8f9fb); text-align: center; padding: 20px; }
.home h1 { font-family: 'Playfair Display', serif; font-size: 2.2rem; margin-bottom: 20px; }
.password-container { display: flex; flex-direction: column; align-items: center; }
.password-container input { padding: 12px; font-size: 1.1rem; border-radius: 10px; border: 1px solid #ccc; margin-bottom: 10px; width: 200px; text-align: center; }
.password-container button { padding: 12px 24px; font-size: 1.1rem; background-color: #d9b47c; color: #fff; border: none; border-radius: 10px; cursor: pointer; transition: 0.3s; }
.password-container button:hover { background-color: #c8a064; }
.password-container small { color: #555; margin-bottom: 15px; }

/* Seção cards */
.cards-section { position: relative; display: flex; justify-content: center; align-items: center; overflow: hidden; padding: 40px 0; }
.cards-container { display: flex; transition: transform 0.5s ease; }
.card { flex: 0 0 90%; margin: 0 5%; background: #fff; border-radius: 20px; box-shadow: 0px 4px 20px rgba(0,0,0,0.1); padding: 30px; opacity: 0; transform: translateY(20px); transition: all 0.6s ease; }
.card.active { opacity: 1; transform: translateY(0); }
.card h2 { font-family: 'Playfair Display', serif; font-size: 1.3rem; margin-bottom: 15px; color: #8c61ff; }
.card p { line-height: 1.6; font-size: 1rem; }

/* Setas */
.arrow { position: absolute; top: 50%; transform: translateY(-50%); background: rgba(217,180,124,0.9); color: #fff; border: none; font-size: 1.8rem; padding: 12px; border-radius: 50%; cursor: pointer; z-index: 10; transition: 0.3s; }
.arrow:hover { background: rgba(217,180,124,1); }
.arrow-left { left: 10px; }
.arrow-right { right: 10px; }

/* Última janela */
.last-window { padding: 50px 20px; text-align: center; display: none; }
.last-window h2 { font-family: 'Playfair Display', serif; font-size: 1.8rem; margin-bottom: 30px; }
.mini-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px,1fr)); gap: 20px; }
.mini-card { background: #fff; border-radius: 15px; box-shadow: 0px 4px 15px rgba(0,0,0,0.08); padding: 20px; opacity: 0; transform: scale(0.95); transition: all 0.5s ease; }
.mini-card.active { opacity: 1; transform: scale(1); }
.mini-card h3 { font-family: 'Playfair Display', serif; font-size: 1.1rem; margin-bottom: 10px; color: #8c61ff; }
.mini-card p { font-size: 0.9rem; line-height: 1.4; }

/* Fechamento */
.closing { padding: 80px 20px; text-align: center; font-size: 1rem; line-height: 1.6; color: #333; display: none; }
.closing span { display: block; margin-top: 20px; font-size: 0.9rem; color: #a5a5a5; }

/* Responsivo */
@media(max-width:600px){
    .home h1 { font-size:1.8rem; }
    .card { padding: 20px; }
    .last-window h2 { font-size:1.5rem; }
    .arrow { font-size:1.5rem; padding: 10px; }
}
</style>
</head>
<body>

<!-- Home -->
<div class="home" id="home">
    <h1>Coisas que eu precisava te dizer, Manu</h1>
    <div class="password-container">
        <small>Dia e mês em que começamos a namorar</small>
        <input type="password" id="passwordInput" placeholder="Digite a senha">
        <button id="enterBtn">Entrar</button>
    </div>
</div>

<!-- Cards -->
<div class="cards-section" id="cardsSection">
    <button class="arrow arrow-left" id="prevBtn">&#10094;</button>
    <div class="cards-container" id="cardsContainer">
        <div class="card"><h2>📌 CARD 1 — O abraço</h2><p>Desde aquele primeiro abraço que a gente deu, eu percebi que tinha alguma coisa diferente acontecendo. Você começou a rir da situação do nada — e é exatamente isso que eu acho tão bom em você. Você tem um jeito leve, espontâneo, que deixa tudo mais fácil. E, pra ser sincero, eu adoro quando você ri. Gosto do seu sorriso, do seu riso, do jeito que seu rosto muda quando você fica feliz. É uma das coisas que eu mais gosto em você. Aquele abraço foi simples, mas me marcou de um jeito que eu nem esperava. A partir dali, comecei a perceber que você estava ficando importante pra mim.</p></div>
        <div class="card"><h2>📌 CARD 2 — A gente aos poucos</h2><p>O que eu mais curto entre nós é que nada foi forçado. A gente foi se aproximando devagar, entendendo um ao outro no nosso tempo. Você com essa energia leve, divertida e aberta; eu no meu ritmo, mais quieto. E mesmo assim deu certo. A gente sempre encontrou um jeito de se entender. Essas conversas, as brincadeiras, os momentos que parecem bobos mas ficam na cabeça… tudo isso foi construindo algo que, pelo menos pra mim, é real.</p></div>
        <div class="card"><h2>📌 CARD 3 — O que você significa pra mim</h2><p>Você virou alguém especial sem fazer esforço. É pelo jeito que você fala comigo, pelo cuidado que você tem, pelo sorriso que eu já reconheço de longe. Eu admiro muito quem você é: sua forma de ver o mundo, sua personalidade, seu jeito de trazer vida pros lugares. Você é daquelas pessoas que fazem falta quando não estão perto. E eu gosto da gente. Gosto do que estamos construindo, mesmo que seja aos poucos. Não precisa pressa — só sinceridade. E a minha é simples: você faz eu querer que isso aqui continue.</p></div>
        <div class="card"><h2>📌 CARD 4 — O que já aconteceu entre nós</h2><p>A gente já passou por coisa pra caramba. Teve fase boa, fase complicada, risada, saudade, aquele medo besta de perder… e mesmo assim, sempre existiu algo entre nós que não apagou de verdade. Não tô dizendo isso pra reabrir ferida ou pra fazer promessa — é só a verdade. Tudo o que rolou entre a gente foi real pra mim. Cada conversa de madrugada, cada saída, cada momento bobo que virou memória. São coisas que carregam peso porque foram importantes. E mesmo agora, com a gente distante, não tem como fingir que nada disso existiu.</p></div>
        <div class="card"><h2>📌 CARD 5 — Depois do fim</h2><p>A gente não tá mais junto, eu sei disso. E não tô fingindo que é normal, porque pra mim não é. Só que, mesmo depois do fim, o carinho que tenho por você não sumiu. Não virou indiferença, não virou raiva, não virou aquela coisa amarga que acontece depois de alguns términos. Virou saudade boa. Da tua presença, do teu sorriso, do jeito como tu me deixava mais tranquilo sem nem perceber. E admitir isso não é drama — é só reconhecer que você marcou uma parte da minha vida de um jeito que ninguém tinha marcado antes.</p></div>
        <div class="card"><h2>📌 CARD 6 — Minha verdade</h2><p>Eu não quero te pressionar, não quero te colocar contra a parede, não quero te prender a algo que você não quer. Eu só quero ser sincero contigo, como fui desde o começo. E a minha verdade é simples: eu ainda gosto de você. Não porque me apeguei ao passado, mas porque tudo que a gente viveu foi especial o bastante pra continuar ecoando agora. E se você me disser que não quer tentar de novo, eu vou aceitar. Não vou insistir, não vou implorar, não vou ficar te machucando com isso. Mas eu precisava te falar tudo isso pelo menos uma última vez, do jeito certo, sem medo.</p></div>
        <div class="card"><h2>📌 CARD 7 — Independente da resposta</h2><p>Se um dia a gente voltar a se falar como antes, eu vou ficar feliz. Se você disser que prefere seguir outro caminho, eu vou ficar triste, claro… mas vou respeitar. Porque eu realmente quero que você fique bem — comigo ou sem mim. Só quero que você saiba que tudo o que rolou entre a gente foi verdadeiro da minha parte. E mesmo que isso aqui seja só uma lembrança pra você, pra mim foi uma das melhores fases da minha vida. E eu vou guardar isso com carinho, sempre.</p></div>
    </div>
    <button class="arrow arrow-right" id="nextBtn">&#10095;</button>
</div>

<!-- Última janela personalizada -->
<div class="last-window" id="lastWindow">
    <h2>Coisas Sobre Você Que Me Marcaram</h2>
    <div class="mini-cards">
        <div class="mini-card"><h3>Aquele dia da “gata-monstro”</h3><p>Até hoje eu lembro de você toda bobona por causa dos remédios, assustada achando que a gata era um monstro kkkkk. Você jogou até uma toalha pela janela achando que era ela. Eu nunca vou esquecer o quanto eu ri e ao mesmo tempo fiquei com dó. Foi um dos primeiros momentos em que eu percebi que você era diferente de qualquer pessoa que eu já tinha conhecido.</p></div>
        <div class="mini-card"><h3>A primeira vez que a gente saiu</h3><p>Aquela ida pra praça, só conversando e rindo enquanto você comentava das roupas das pessoas kkkkkk. Foi simples, mas eu nunca me senti tão confortável com alguém logo de cara. Ali eu comecei a entender o quanto eu gostava de estar perto de você.</p></div>
        <div class="mini-card"><h3>O cinema</h3><p>Meu primeiro cinema na vida… e foi contigo. A gente assistindo Invocação do Mal e você pulando de susto nas cenas kkkkk. Eu fingi que não reparei o quanto você grudou no meu braço. Foi um dos dias mais leves que eu já tive.</p></div>
        <div class="mini-card"><h3>Quando você bateu a cabeça no armário</h3><p>Aquele almoço com tua família, e depois, vocês me levando pro quarto e você batendo a cabeça no armário kkkkkkkkk. Eu tentando segurar a risada, mas foi impossível. Momentos bobos assim foram os que mais me marcaram, porque eram reais, espontâneos… coisa de gente que se gosta de verdade.</p></div>
        <div class="mini-card"><h3>O primeiro abraço e o primeiro beijo</h3><p>O primeiro abraço… os dois nervosos, você rindo da situação e eu achando que ia desmaiar com o coração acelerando. E você percebeu. O primeiro beijo então… os dois tremendo, mas foi perfeito justamente por isso. Eu esperei tanto tempo por aquele momento, e até hoje guardo ele do mesmo jeito que senti lá.</p></div>
        <div class="mini-card"><h3>As madrugadas conversando</h3><p>As conversas que não acabavam nunca, a gente falando de tudo, rindo, contando história, fazendo planos sem nem perceber. Era mágico. Eu nunca tinha vivido algo assim com ninguém.</p></div>
        <div class="mini-card"><h3>Os nossos planos improváveis e perfeitos</h3><p>Cinco filhos kkkkkk. O nome Esther que a gente já tinha certeza. A ideia de morar num sítio na praia com um monte de animais. Coisas que parecem bobas pra qualquer outra pessoa, mas que pra mim eram sonhos que só faziam sentido porque eram contigo.</p></div>
    </div>
</div>

<!-- Fechamento -->
<div class="closing" id="closing">
<p>“Não tô tentando voltar no tempo. Não tô te pedindo nada. Só quis guardar aqui, do jeito mais sincero que eu consegui, um pedaço do que você foi — e ainda é — pra mim.”</p>
<span>Valeu por ler até aqui.</span>
</div>

<script>
// Senha
const PASSWORD = "1407";

document.getElementById('enterBtn').addEventListener('click', () => {
    const input = document.getElementById('passwordInput').value;
    if(input === PASSWORD){
        document.getElementById('home').style.display = 'none';
        document.getElementById('cardsSection').style.display = 'flex';
        showCard(0);
    } else {
        alert("Senha incorreta 😅");
    }
});

// Cards
let currentCard = 0;
const cards = document.querySelectorAll('.card');
const container = document.getElementById('cardsContainer');

function showCard(index){
    if(index < 0) index = 0;
    if(index >= cards.length) index = cards.length-1;
    currentCard = index;
    const cardWidth = cards[0].offsetWidth + 0.1*cards[0].offsetWidth;
    container.style.transform = `translateX(-${currentCard*(cardWidth)}px)`;
    cards.forEach((c,i)=> c.classList.remove('active'));
    cards[currentCard].classList.add('active');

    if(currentCard === cards.length-1){
        setTimeout(()=>{
            document.getElementById('lastWindow').style.display = 'block';
            document.querySelectorAll('.mini-card').forEach((mc,i)=>{
                setTimeout(()=>mc.classList.add('active'), i*200);
            });
            document.getElementById('closing').style.display = 'block';
        },500);
    }
}

// Setas
document.getElementById('prevBtn').addEventListener('click', ()=> showCard(currentCard-1));
document.getElementById('nextBtn').addEventListener('click', ()=> showCard(currentCard+1));
</script>

</body>
</html>
