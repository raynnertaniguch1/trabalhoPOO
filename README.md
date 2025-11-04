🦊🐇 Simulador de Ecossistema — Expansão de Raposas e Coelhos
📘 Descrição do Projeto

Este projeto é uma expansão do simulador de Raposas e Coelhos apresentado no livro Programação Orientada a Objetos com Java, de Barnes e Kolling.
O objetivo é refatorar e aprimorar o código original, aplicando conceitos fundamentais da Programação Orientada a Objetos (POO), como herança, abstração, polimorfismo e composição.
Além da refatoração, o trabalho adiciona novos elementos ecológicos, condições ambientais e uma interface gráfica aprimorada para tornar a simulação mais realista e interativa.

🧩 Funcionalidades Principais
🔹 Estrutura de Classes

Classe Abstrata Ator
Responsável por reunir os comportamentos comuns e servir como base para classes especializadas.
Essa abordagem reduz duplicações e melhora a organização do código.

Subclasses Específicas

Raposa → predador intermediário

Coelho → presa e herbívoro

Lobo → novo predador, mais forte que a raposa

Planta (Grama) → cresce em locais específicos e serve de alimento para os coelhos

🌿 Ecossistema e Interações

Lobo: caça raposas e coelhos.

Raposa: caça coelhos.

Coelho: alimenta-se de plantas.

Planta: cresce conforme as condições climáticas.

Essa cadeia alimentar cria interdependência entre as espécies, simulando de forma mais natural o equilíbrio ecológico.

🗺️ Obstáculos e Mapa Externo

O campo de simulação é carregado a partir de um arquivo externo mapa.txt.
Cada célula do mapa é representada por símbolos:

X → obstáculo (ex: floresta ou montanha)

. → espaço livre

Esses obstáculos afetam o movimento dos atores, tornando o ambiente mais desafiador e realista.

🌦️ Condições Ambientais

As estações do ano e os fenômenos climáticos influenciam diretamente o comportamento das espécies:

Primavera: maior reprodução dos coelhos

Inverno: menor disponibilidade de alimento e maior mortalidade

Chuvas/Secas: alteram a taxa de crescimento das plantas

Esses fatores criam variabilidade dinâmica e ampliam o desafio da simulação.

🖥️ Interface Gráfica

A interface foi aprimorada com:

Botões Iniciar, Pausar e Resetar

Exibição de informações:

População atual de cada espécie

Rodada atual da simulação

Cores distintas para cada tipo de ator e obstáculo
Esses elementos tornam a simulação mais intuitiva, visual e agradável de acompanhar.

⚙️ Estrutura do Projeto
src/
│
├── modelo/
│   ├── Ator.java
│   ├── Raposa.java
│   ├── Coelho.java
│   ├── Lobo.java
│   ├── Planta.java
│
├── ambiente/
│   ├── Campo.java
│   ├── Localizacao.java
│   ├── Mapa.java
│
├── simulador/
│   ├── Simulador.java
│   ├── SimuladorGUI.java
│
├── dados/
│   └── mapa.txt
│
└── Main.java

🚀 Como Executar
🔧 Pré-requisitos

Java 17 ou superior

IDE recomendada: VS Code, IntelliJ IDEA ou BlueJ

▶️ Execução

Clone o repositório:

git clone https://github.com/seu-usuario/simulador-ecossistema.git


Abra o projeto em sua IDE preferida.

Execute a classe Main.java.

Use os botões na interface para controlar a simulação.

📂 Arquivo de Mapa (Exemplo)

Exemplo do conteúdo de mapa.txt:

..................
...XX.............
..XXX.............
..................
.....XX...........
..................

🎓 Conceitos Aplicados

Herança e Polimorfismo

Classes Abstratas e Interfaces

Composição e Coesão

Leitura de Arquivos Externos

Manipulação de Interface Gráfica

Simulação Baseada em Agentes

👥 Autores

Raynner Gabriel Taniguchi Silva

[Outros integrantes do grupo, se houver]

🧠 Referência

Barnes, D. J., & Kolling, M. (2012). Programação Orientada a Objetos com Java. Pearson.

📸 Prévia Visual (opcional)

(Adicione imagens ou GIFs aqui após rodar o simulador)

Exemplo:

![Tela do simulador](docs/simulador.png)
