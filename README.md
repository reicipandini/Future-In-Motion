# 🌌 Sistema Interativo de Partículas 3D com Reconhecimento de Gestos

> Projeto desenvolvido para apresentação escolar por **Reici Pandini** e **Julio Krug**, demonstrando a integração entre desenvolvimento web moderno, inteligência artificial em tempo real (Visão Computacional) e computação gráfica 3D.

---

## 🚀 Sobre o Projeto

Este projeto é uma aplicação web interativa onde o usuário consegue controlar **60.000 partículas tridimensionais** usando apenas os movimentos das mãos em frente à webcam. 

Quando você aproxima a mão, as partículas se alinham para formar palavras flutuantes dinâmicas (como tecnologias, nomes e termos de programação). Ao fechar o punho, ocorre uma explosão de partículas simulando física espacial, que logo se reorganizam no próximo texto.

---

## 🛠️ Tecnologias e Linguagens Utilizadas

A aplicação roda inteiramente no navegador web (Client-Side), utilizando uma stack moderna de front-end:

* **HTML5 & CSS3:** Estruturação da página web, layout responsivo e estilização do cabeçalho e posicionamento das câmeras.
* **JavaScript (ES6+):** Linguagem de programação principal que conecta todos os módulos, gerencia os ciclos de texto e controla a lógica de animação.
* **Three.js:** Biblioteca gráfica baseada em WebGL para renderizar as **60.000 partículas** em um ambiente 3D acelerado por hardware de vídeo (GPU).
* **Google MediaPipe Hands:** Framework de Inteligência Artificial de ponta focado em Visão Computacional para detecção de mãos e rastreamento de esqueletos articulares.

---

## 👁️ Como as Câmeras e o Sistema Capturam os Movimentos?

O processo de interação e captura acontece em tempo real através de um pipeline inteligente dividido em quatro etapas principais:

1. **Captura de Vídeo (`<video>`):**
   A webcam do computador captura imagens contínuas do ambiente (60 quadros por segundo) exibindo-as discretamente no navegador.
2. **Processamento por Inteligência Artificial (MediaPipe):**
   Cada frame capturado da câmera é enviado instantaneamente para o modelo de machine learning do **MediaPipe Hands**. A IA analisa a imagem pixel por pixel para localizar a mão humana.
3. **Mapeamento de Coordenadas (Landmarks):**
   O algoritmo localiza **21 pontos articulares** fundamentais na mão humana (como pontas dos dedos, articulações e o pulso). 
4. **Detecção de Gestos:**
   Através de funções matemáticas em JavaScript, o sistema compara a posição vertical das pontas dos dedos em relação às suas articulações base (`pips`). 
   * **Mão Aberta / Detectada:** As partículas mantêm-se atraídas pelas coordenadas dos pixels que formam o texto atual.
   * **Punho Fechado:** Quando 3 ou mais dedos se dobram para baixo, o sistema aciona a função `explode()`, disparando velocidades vetoriais aleatórias para cada partícula.

---

## 📂 Estrutura de Arquivos

├── index.html         # Código principal contendo HTML, CSS e a lógica JavaScript
└── assets/
    └── avatar.jpg     # Foto dos desenvolvedores para o cabeçalho

---

## 🏃‍♂️ Como Executar o Projeto

Como o projeto roda inteiramente no navegador via tecnologias web padrão:
1. Baixe ou clone o arquivo `index.html`.
2. Certifique-se de estar conectado à internet (as bibliotecas do Three.js e MediaPipe são carregadas via CDN).
3. Abra o arquivo `index.html` em qualquer navegador web moderno (**Google Chrome** ou **Microsoft Edge** recomendados).
4. Permita o acesso à webcam quando solicitado pelo navegador e divirta-se!
