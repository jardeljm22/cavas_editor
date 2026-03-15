# cavas_editor
🚀 Canvas Editor - Desenho Livre e Geometria  Este é um editor de desenhos interativo construído com HTML5 Canvas e JavaScript Vanilla

Este é um editor de desenhos interativo construído com HTML5 Canvas e JavaScript Vanilla. O projeto permite que o usuário crie desenhos livres, formas geométricas e utilize ferramentas de edição básicas em uma interface moderna e intuitiva.
🎨 Funcionalidades

    Desenho Livre: Pincel com suavização de traço.

    Formas Geométricas: Criação de linhas retas e retângulos com efeito "elástico" (preview em tempo real).

    Borracha: Ferramenta para apagar partes do desenho.

    Customização: Alteração de cores e espessura do pincel em tempo real.

    Limpeza Rápida: Botão para resetar o canvas instantaneamente.

    Interface Moderna: Layout focado em UX com suporte a Dark Mode.

🛠️ Tecnologias Utilizadas

    HTML5 (Estrutura e API Canvas)

    CSS3 (Flexbox, Glassmorphism, Design Responsivo)

    JavaScript (ES6+) (Manipulação de DOM, Eventos de Mouse e Lógica de Renderização)

🧠 Desafios Técnicos Superados

Durante o desenvolvimento, foquei em resolver problemas comuns de manipulação de gráficos no navegador:

    Cálculo de Coordenadas: Uso de getBoundingClientRect() para garantir que o traço saia exatamente onde o mouse está, independente de margens ou scrolls.

    Snapshot do Canvas: Implementação de getImageData e putImageData para permitir que o usuário veja o rastro da forma (linha/retângulo) antes de finalizá-la, sem apagar o desenho anterior.

🚀 Como Executar o Projeto

    Clone este repositório:
    Bash

    git clone https://github.com/seu-usuario/nome-do-repositorio.git

    Abra o arquivo index.html em seu navegador.
