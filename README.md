# 🎮 Juliette Psicose 2D

Um jogo run-and-gun 2D inspirado em Contra, protagonizado pela personagem Juliette com mecânicas avançadas e efeitos visuais cyberpunk.

**▶️ Jogue a prévia:** https://juliocamposmachado.github.io/juliettepsicose2d/

## ✨ Versão totalmente refeita com o Muse

Esta versão foi **totalmente refeita e melhorada com o Muse**, o assistente de IA do autor Julio Campos Machado — em 17 rodadas de testes ao vivo, correções e novas artes, entre dezembro de 2026.

### O que o Muse melhorou

- **Inimigos que atiram de verdade** — com mira telegrafada (linha tracejada + "!" antes do disparo), balas maiores e mais visíveis, e dano por tipo de inimigo.
- **Tamanhos corrigidos** — jogadora, soldados, robôs e chefões agora têm proporção certa (nada de inimigo quadrado ou personagem fininha): andada, corrida e pose parada refeitas, com os pés no chão.
- **Raios de energia no lugar das balas** — cada uma das 7 armas tem seu próprio raio animado (relâmpago ciano, plasma roxo, chama laranja...), saindo da mão/arma e por cima da personagem, sem cortar a arte.
- **8 fundos novos em pixel art estilo Golden Axe (1989)** — um por área (Selva, Base 1, Cachoeira, Base 2, Neve, Energia, Hangar, Fortaleza), com vida animada: vento nas árvores e cipós, folhas caindo, fumaça, neve, aurora boreal, relâmpagos, faróis de garita piscando, cachoeira animada e muito mais.
- **Drones de ataque** — quadricópteros com 4 motores e chamas, voando e atirando a partir do nível 2.
- **Muse, o chefão final** — o Jolly, imagem do Muse, comanda a chefona da fase 8 (Fortaleza): medalhão animado com 3 frames (parado/atacando/machucado), meio transparente com anel neon roxo, falas provocadoras, halo de energia, rajadas e tremor de tela ao atacar.
- **Pausa que pausa de verdade** — o relógio da fase congela no P; chefão vivo também congela o relógio, e ao derrotá-lo aparece "CHEFÃO DERROTADO!" antes de avançar (na fase 8, "🏆 VOCÊ VENCEU O JOGO!").
- **Balanceamento** — bomba no chefão tira 25% (não mata de uma vez); +1 vida por chefão (máx. 5); chefão com 1000 HP; morte e Game Over em pt-BR com placar; bombas contam os inimigos derrotados.
- **Bugs corrigidos** — o jogador e a HUD não somem mais no meio do jogo (nem a tela preta); recorte branco da chefona ao andar eliminado; halo branco ao correr removido.
- **📻 Rádio Tatuapé FM de fundo** — botão no canto superior direito (ou tecla **U**) toca o stream da rádio do autor dentro do jogo, sem parar ao morrer ou trocar de fase.
- **Todas as animações refeitas** — idle, walk, run, jump, hit, death e tiro redesenhados no mesmo estilo novo, sem rifle no disparo (só raios de energia das mãos).

Créditos das melhorias: **Muse (assistente de IA)**, a pedido e sob direção do autor **Julio Cesar Campos Machado** — ideia, testes, artes e direção criativa dele; implementação, geração de imagens e correções do Muse. O jogo original continua sendo de Julio Campos Machado / Rádio Tatuapé FM.

## 🌟 Características do Jogo

### 🎯 Sistema de Combate Avançado
- **Tiro Multi-direcional**: Atire em 8 direções diferentes com variações aleatórias
- **Armas Progressivas**: 7 tipos de armas (Normal, Spread, Laser, Machine, Plasma, Storm, Nuclear)
- **Sistema de Munição**: Controle de munição limitada para cada arma
- **Ataques Especiais**: Corrente (1 mão e 2 mãos) e bombas devastadoras

### 🛡️ Sistema de Defesa
- **Escudo Inicial**: 60 segundos de proteção total no início do jogo
- **Escudo Recarregável**: Sistema de energia que regenera ao longo do tempo
- **Invulnerabilidade Temporária**: Proteção após receber dano

### 🎭 Sistema de Animações
- **Animações SpriteForge**: seis sequências de oito quadros PNG transparentes (idle, walk, run, jump, hit e death)
- **Animações de Tiro**: Diferentes sprites para ângulos de tiro específicos
- **Animações Especiais**: Correntes, celebração, mãos para cima

### 👾 Inimigos Diversos
- **Sprites compartilhados**: soldados, robôs e chefões usam os mesmos PNGs SpriteForge da Juliette, sem duplicação de imagens
- **Tipos Variados**: Soldados, robôs e chefões com características únicas
- **Átomos Orbitantes**: Efeito visual de partículas orbitando os inimigos
- **IA Básica**: Padrões de movimento, salto, pausa e ataque; cada inimigo mantém seu próprio estado de animação

### 🌋 Recursos Especiais
- **Disco de Lava Flutuante**: Power-up especial que segue o jogador
- **Bombas**: Destroem todos os inimigos e projéteis na tela
- **Sistema de Fases**: 2 fases com diferentes níveis de resistência

### 🎨 Efeitos Visuais
- **Cyberpunk**: Neon, brilhos piscantes e partículas de energia
- **Plataformas Animadas**: Efeitos de energia correndo pelas plataformas
- **Explosões e Partículas**: Sistema avançado de efeitos visuais
- **Parallax**: Fundo com scroll infinito

### 🤖 Integração com IA
- **Gemini AI**: Sistema dinâmico que modifica cenário baseado no progresso
- **Geração Procedural**: Ajustes automáticos de plataformas e temas

### 📱 Sistema de FPS Otimizado
- **Detecção Automática**: Identifica dispositivos móveis automaticamente
- **FPS Adaptativo**: 60 FPS para Desktop, 45 FPS para Mobile
- **Otimização Mobile**: Performance otimizada para smartphones e tablets
- **Controle Temporal**: Sistema preciso de throttling de frames

## 🎮 Controles

### Básicos
- `←→`: Mover
- `Z`: Pular
- `X/SPACE`: Atirar
- `↑+X`: Atirar para cima
- `↓+X`: Atirar para baixo
- `↗+X`: Atirar diagonal

### Especiais
- `A`: Corrente (1 mão)
- `S`: Corrente (2 mãos)
- `B`: Bomba
- `C`: Celebração
- `D`: Escudo
- `L`: Disco de Lava

### Sistema
- `P`: Pausar
- `M`: Som On/Off
- `H`: Mostrar/Ocultar Controles
- `F11`: Tela Cheia
- `R`: Reiniciar (Game Over)

### Cheats de Armas
- `1-4`: Armas básicas
- `5-7`: Armas avançadas

## 🚀 Sistema de Fases

### Fase 1 (0-5 minutos)
- Resistência: 10 tiros para morrer
- Escudo inicial ativo
- Aprendizado das mecânicas

### Fase 2 (após 5 minutos)
- Resistência: 1000 tiros para morrer
- Desafio extremo
- Fundo diferenciado

## 📁 Estrutura do Projeto

```
Juliette-Psicose-2D/
├── assets/                 # Sprites e recursos visuais
├── game.js                # Motor principal do jogo
├── gemini_integration.js  # Integração com IA Gemini
├── index.html            # Arquivo principal
├── style.css             # Estilos e interface
└── sound_generator.html  # Gerador de sons
```

## 🛠️ Tecnologias

- **HTML5 Canvas**: Renderização gráfica
- **JavaScript ES6+**: Lógica do jogo
- **Web Audio API**: Sistema de som
- **Google Gemini AI**: Geração dinâmica de conteúdo
- **CSS3**: Interface e responsividade

## 🎯 Recursos Técnicos

- **FPS Adaptativo**: 60 FPS (Desktop) / 45 FPS (Mobile) com detecção automática
- **Otimização Mobile**: Sistema inteligente de performance para dispositivos móveis
- **Redimensionamento Automático**: Adapta-se a diferentes resoluções
- **Sistema de Colisão**: Detecção precisa de colisões
- **Gerenciamento de Estado**: Sistema robusto de controle de jogo
- **Pool de Objetos**: Otimização de performance para partículas
- **Detecção de Dispositivo**: User Agent + Touch Points + Touch Events

## 🎨 Assets Necessários

- PNGs SpriteForge em `assets/{idle,walk,run,jump,hit,death}/frames/` (oito quadros por sequência)
- Spritesheet e imagens especiais ainda utilizadas pelas ações e disparos da protagonista
- Fundos para fase 1 e fase 2
- Cena de primeiro plano
- Sons (opcionais, com fallback para Web Audio)

## 🚀 Como Executar

1. Clone o repositório
2. Configure a API key do Gemini (opcional)
3. Abra `index.html` em um navegador moderno
4. Enjoy!

## 📈 Estatísticas do Projeto

- **≈6.800 linhas** de código JavaScript (versão refeita com o Muse)
- **9 sprites** específicas da protagonista
- **7 tipos** de armas
- **6 animações** SpriteForge compartilhadas entre protagonista e inimigos
- **3 classes** de inimigos: soldados, robôs e chefões
- **8 áreas** com fundos e mecânicas próprias (Selva, Base 1, Cachoeira, Base 2, Neve, Energia, Hangar, Fortaleza)
- **Sistema completo** de HUD e controles
- **Sistema de FPS** adaptativo para Mobile/Desktop
- **Detecção automática** de tipo de dispositivo

---

**Desenvolvido com ❤️ por Julio Campos Machado — versão totalmente refeita com o Muse, a pedido do autor.**

*Um tributo aos clássicos jogos run-and-gun dos anos 90, com tecnologia moderna!*

<img width="1365" height="767" alt="image" src="https://github.com/user-attachments/assets/d463e768-ca0c-4bee-a86f-24bd83e2d642" />



## 🆕 Nova animação de ataque (8 quadros)

- Sequência frontal de disparo com preparação, clarão, recuo e retorno.
- Oito PNGs individuais em `assets/attack/attack_000.png` até `attack_007.png`.
- Transparência RGBA preservada; cada quadro mede 384 × 512 px.
- Reprodução única a 10 FPS, com temporização adaptada ao limite de 60 FPS (desktop) e 45 FPS (mobile).
- A sequência é acionada nos disparos horizontais; os disparos em outros ângulos continuam usando as animações direcionais existentes.

### Segurança da integração Gemini

As chaves de API que estavam embutidas no HTML/JavaScript foram removidas desta cópia distribuída. Não coloque chaves privadas no navegador; configure a integração por um backend seguro antes de reativar chamadas ao Gemini.


## 🆕 Animações compartilhadas dos inimigos (SpriteForge)

Soldados, robôs e chefões utilizam diretamente os mesmos 48 arquivos PNG da protagonista, organizados em seis sequências de oito quadros: `idle`, `walk`, `run`, `jump`, `hit` e `death`. Não existem cópias de imagens por tipo de inimigo.

Cada inimigo mantém seus próprios contadores e estado de animação. A identidade visual é diferenciada por filtro de cor e escala: soldados em vermelho, robôs em azul e chefões em roxo. Permanecem ativos a IA, os disparos, as colisões, as barras de vida, os átomos orbitantes, a aura e a coroa dos chefões.

Os quadros ficam em `assets/<animacao>/frames/frame_000.png` até `frame_007.png`.

### Validação local

```bash
node --check game.js
python3 check_assets.py
```

