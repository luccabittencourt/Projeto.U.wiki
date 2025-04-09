# Balance – Documento de Design de Jogo

## Público-alvo

O jogo **Balance** é voltado para jogadores casuais de todas as idades, especialmente entre **12 e 35 anos**, que buscam uma experiência rápida, desafiadora e visualmente limpa. Atraente tanto para iniciantes quanto para jogadores mais experientes que apreciam desafios baseados em **física e reflexo**.

## Tipo de Jogo

Balance é um **jogo casual** com elementos de **ação baseada em física e arcade**.

## Plataformas de Destino

- Inicialmente para **PC** (teclado e mouse)
- Futuramente para **Android/iOS** (com controles de toque)

Essas plataformas atendem ao público que busca **jogabilidade rápida, simples e acessível**.

## Gênero

Jogo **casual de habilidade**, com forte influência de **jogos de física e arcade**. Oferece sessões curtas, com aprendizado rápido e foco no progresso pessoal.

## Número de Jogadores

- **Single Player**

## Data de Lançamento

- Estimativa: **Final de maio de 2025**

## High Concept Statement

Balance é um **jogo minimalista de habilidade baseado em física**, onde o jogador controla uma plataforma suspensa no centro da tela. Objetos caem do topo da tela e o jogador deve **inclinar a barra** para manter o equilíbrio. A dificuldade aumenta com o acúmulo de objetos, exigindo **reflexo e precisão**.

A estética é abstrata e clean, com foco na concentração e controle. O desafio cresce de forma **emergente** com base na física do jogo, criando uma experiência de **tensão leve e foco constante**.

## Conjunto de Recursos

- **Mecânica central de física realista**
  - Inclinação da plataforma com queda de objetos variados
  - *Recurso exclusivo*: desafio emergente apenas com física

- **Controles simples e intuitivos**
  - Mouse, teclado ou toque

- **Visual minimalista e limpo**
  - Interface abstrata com cores suaves
  - *Recurso exclusivo*: estética clean diferenciada

- **Progressão de dificuldade dinâmica**
  - Cresce conforme o acúmulo de objetos

- **Sistema de limite de força e inclinação**
  - Restrições físicas e temporais
  - *Recurso exclusivo*: limitações que exigem estratégia

- **Quedas imprevisíveis com física emergente**
  - *Recurso exclusivo*: aleatoriedade que mantém a rejogabilidade

- **Estatísticas de desempenho**
  - Tempo, número de objetos, melhores tentativas

- **Sessões curtas e replay rápido**

- **Compatibilidade multiplataforma (futuro)**

## Funções da Equipe

### Game Designer / Líder de Projeto  
**Responsável:** Lucca  
- Desenvolver visão criativa e mecânica  
- Documentação (GDD, High Concept)  
- Coordenar equipe e cronograma

### Programador / Desenvolvedor de Gameplay  
**Responsável:** Mauricio  
- Implementar mecânicas principais  
- Integração de sistemas (pontuação, física)  
- Otimização multiplataforma

### Artista Visual / Designer de Interface  
**Responsável:** Mateus  
- Criar identidade visual e assets 2D  
- Desenvolver a UI minimalista

### Tester / Analista de Qualidade  
**Responsável:** João  
- Testes e validação de jogabilidade  
- Recolher feedback e apoiar produção

## A Competição

### Principal Concorrente: *Balance Stuff* (Android/iOS) – Rakshak Kalwani

Semelhanças:
- Física e equilíbrio
- Estilo casual e intuitivo
- Público-alvo parecido

### Diferenças de Balance:
- Física mais realista
- Desafio emergente (sem fases)
- Limites de controle mais técnicos
- Estética mais zen e precisa

## Comparativo Balance vs Balance Stuff

| Elemento               | Balance                                  | Balance Stuff                          |
|------------------------|------------------------------------------|----------------------------------------|
| **Estética**           | Abstrata e clean                         | Minimalista com itens decorativos      |
| **Mecânica**           | Objetos caem e se acumulam               | Objetos estáticos                      |
| **Controles**          | PC e mobile com controles refinados      | Apenas mobile (toque)                  |
| **Desafio**            | Física emergente e limites realistas     | Cresce com número de objetos           |
| **Experiência**        | Zen + intensa, foco e progresso pessoal  | Casual e divertida                     |
| **Diferenciais**       | Sem fases, imprevisibilidade             | Fases ou objetivos por nível           |

## Inovação e Criatividade

### Arte
- **Estética clean e abstrata**: reduz distrações
- **Sem temas figurativos**: identidade única

### Design
- **Desafio emergente**: dificuldade orgânica
- **Limitação como mecânica central**: controle refinado
- **Zen + Intenso**: paradoxo entre calma visual e tensão no gameplay

### Programação
- **Sistema de física personalizado**
- **Gerador procedural de quedas**
- **Detecção dinâmica de estabilidade**

## Gerenciamento de Escopo

### Luz Verde – Essenciais
- Mecânica central com física
- Queda procedural
- Controles simples
- Detecção de falha
- Interface minimalista
- Sistema de pontuação
- Trilha e efeitos sonoros leves

### Luz Amarela – Desejáveis
- Conquistas e desafios
- Animações e efeitos visuais
- Variações visuais (ex: modo noturno)
- Tutorial interativo

### Luz Vermelha – Fora do Escopo
- Multiplayer
- Customização avançada
- Narrativa ou história complexa

## Cronograma

| Semana    | Etapas                             |
|-----------|------------------------------------|
| Semana 1  | Planejamento e Prototipação        |
| Semana 2  | Mecânicas Básicas                  |
| Semana 3  | Pontuação e Condição de Derrota    |
| Semana 4  | Interface e Estética               |
| Semana 5  | Polimento e Testes                 |
| Semana 6  | Finalização                        |
