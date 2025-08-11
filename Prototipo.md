# Os 5 Apocalípticos - Protótipo RPG 3D em Mundo Aberto (Web)

## Descrição do Projeto

"Os 5 Apocalípticos" é um RPG em mundo aberto 3D para web, com combate em tempo real, onde o jogador pode escolher entre cinco personagens jogáveis, cada um com estilo de luta e habilidades únicas. O objetivo final é derrotar o boss principal na Fortaleza do Eclipse, explorando diversas regiões apocalípticas, completando missões principais e secundárias, e tomando decisões que impactam o mundo e a narrativa.

O projeto busca um estilo visual realista e imersivo, inspirado em God of War, com ambientes pós-apocalípticos, clima dinâmico e ciclo de dia/noite.

---

## Protótipo em Python com Pygame

Este protótipo é uma implementação inicial em Python utilizando a biblioteca Pygame para simular o gameplay básico, focando em movimentação, combate, habilidades dos personagens e interação com inimigos e obstáculos.

### Estrutura do Código

#### 1. Inicialização
- Configuração da janela do jogo, cores, fontes e variáveis globais.
- Criação da tela principal com tamanho 900x600 pixels.

#### 2. Classes Principais
- **Apocaliptico**: Representa os personagens jogáveis. Contém atributos como posição, velocidade, vida (HP), energia, dano, cooldown de habilidades, métodos para desenhar, mover, usar habilidades e recarregar energia.
- **Enemy**: Representa inimigos básicos que perseguem o jogador. Possui métodos de desenho e movimentação evitando colisões.
- **Projectile**: Projéteis básicos disparados pelo jogador.
- **PoisonProjectile**: Projétil especial da personagem Emy que aplica dano por veneno ao longo do tempo.
- **Grenade**: Granada explosiva da personagem Hana que causa dano em área após um breve percurso.

#### 3. Movimento e Colisão
- Personagens e inimigos movimentam-se pela tela respeitando colisões com paredes e obstáculos definidos.
- Verificação de colisão entre projéteis e inimigos, causando dano e aplicando efeitos especiais.

#### 4. Sistema de Combate e Habilidades
- Ataques básicos disparados com clique do mouse.
- Cada personagem possui uma habilidade especial ativada pela tecla `E`, que consome energia e possui cooldown.
  - Exemplo: Melvin executa um dash rápido, Kelvin teleporta atrás do inimigo mais próximo, Emy lança faca venenosa, Hana joga granada explosiva, Du Rocks executa um golpe giratório que causa dano em área.

#### 5. Interface (HUD)
- Exibe informações do personagem atual: nome, barra de vida, barra de energia e cooldown da habilidade.

#### 6. Troca de Personagens
- Teclas numéricas de 1 a 5 permitem alternar entre os cinco personagens jogáveis, cada um com suas características.

#### 7. Inimigos
- Inimigos são gerados periodicamente em posições aleatórias nas bordas do mapa.
- Perseguem o jogador tentando causar dano.

---

## Como Rodar o Protótipo

### Requisitos
- Python 3.x
- Pygame (`pip install pygame`)

### Executando
1. Salve o código fonte em um arquivo chamado, por exemplo, `apocalipticos.py`.
2. Abra um terminal e navegue até a pasta do arquivo.
3. Execute o comando:
   ```bash
   python apocalipticos.py


Próximos Passos no Desenvolvimento
Implementar IA mais avançada para inimigos.

Criar ambientes e cenários 3D reais na Unity ou outra engine.

Desenvolver missões e sistema de narrativa ramificada.

Adicionar mais efeitos visuais, animações e sons.

Implementar sistema de progressão, inventário e crafting.

Integrar multiplayer e salvamento de progresso.

Contato
Para dúvidas, sugestões ou colaboração:
Gabriel — gabriel2004.miranda@hotmail.com

Licença
Projeto pessoal em desenvolvimento. Uso e distribuição sob acordo prévio.