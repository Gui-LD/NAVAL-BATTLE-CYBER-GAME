# Batalha Naval // CYBER WARS //

Uma releitura moderna e com estética *cyberpunk* do clássico jogo de estratégia **Batalha Naval**, desenvolvida em um único arquivo HTML autossuficiente (HTML5, CSS3 e JavaScript puro), sem necessidade de dependências externas ou arquivos de mídia adicionais[cite: 1].

---

## 🎯 Sobre o Jogo

Em **Batalha Naval // CYBER WARS //**, você assume o papel de um operador de rede tentando derrubar a infraestrutura digital de uma Inteligência Artificial antes que ela comprometa o seu *datacenter*[cite: 1].

### A Frota (Infraestrutura)
Cada jogador possui 5 equipamentos de rede distribuídos em um tabuleiro $10 \times 10$ (linhas `A` a `J`, colunas `1` a `10`):

| Equipamento | Tamanho (casas) | Descrição visual |
| :--- | :---: | :--- |
| **Mainframe** | 5 | Servidor central de grande porte |
| **Servidor** | 4 | Rack de processamento |
| **Firewall** | 3 | Barreira de proteção |
| **Roteador** | 3 | Ponto de distribuição de rede |
| **Pendrive** | 2 | Dispositivo portátil de armazenamento[cite: 1] |

---

## ✨ Funcionalidades

* **100% Autônomo (Zero Dependências):** Todo o jogo — lógica, gráficos vetoriais (SVG) e trilha sonora — está contido no arquivo `index.html`, funcionando perfeitamente offline[cite: 1].
* **Áudio Sintetizado via Web Audio API:**
  * **Trilha sonora *Synthwave* original:** Gerada procedimentalmente em tempo real com 4 acordes (Lá menor, Fá, Dó e Sol), incluindo bumbo, chimbal, baixo e arpejos[cite: 1].
  * **Efeitos sonoros dinâmicos:** Sons sintetizados para instalação de equipamentos, erros de posicionamento, disparos na água, acertos, equipamentos derrubados, vitória e derrota[cite: 1].
  * Preferências de áudio salvas automaticamente no `localStorage` do navegador[cite: 1].
* **Inteligência Artificial Tática:** A IA dispara aleatoriamente até encontrar um alvo; ao acertar, passa a investigar as casas adjacentes (norte, sul, leste, oeste) até derrubar completamente o equipamento[cite: 1].
* **Acessibilidade e Responsividade:**
  * Layout adaptável a diferentes tamanhos de tela usando CSS Grid e `clamp()`[cite: 1].
  * Suporte a leitores de tela com atributos `aria-live`, `aria-label` e `aria-pressed`[cite: 1].
  * Respeito à preferência do sistema `prefers-reduced-motion` (desativa animações de radar e impacto quando ativado)[cite: 1].

---

## 🕹️ Como Jogar

### 1. Fase de Posicionamento
1. Posicione os 5 equipamentos no tabuleiro **[ SEU DATACENTER ]** clicando nas casas desejadas[cite: 1].
2. **Girar equipamento:** Pressione a tecla **`R`**, clique com o **botão direito do mouse** sobre o tabuleiro ou utilize o botão **"Orientação"**[cite: 1].
3. Caso prefira agilizar, clique em **"Posicionar aleatoriamente"** para iniciar a partida imediatamente, ou **"Limpar"** para recomeçar a alocação[cite: 1].

### 2. Fase de Combate
1. Clique em uma casa do tabuleiro **[ REDE INIMIGA ]** para disparar um *ping*[cite: 1].
2. O sistema informará se houve **sem resposta** (água), **invasão bem-sucedida** (acerto) ou **equipamento derrubado** (afundado)[cite: 1].
3. Em seguida, a IA realiza seu ataque no seu *datacenter*[cite: 1].
4. Vence quem derrubar toda a infraestrutura adversária primeiro[cite: 1].

---

## 🚀 Como Executar

Não é necessário instalar nada nem configurar servidores:

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari)[cite: 1].

---

## 🛠️ Tecnologias Utilizadas

* **HTML5** (Estrutura semântica e recursos de acessibilidade ARIA)[cite: 1]
* **CSS3** (Variáveis CSS, Grid Layout, animações `@keyframes` para efeito de radar e impacto)[cite: 1]
* **JavaScript (ES6+)** (Lógica do jogo, algoritmos da IA e manipulação do DOM)[cite: 1]
* **SVG Inline** (Ícones personalizados da frota embutidos no código)[cite: 1]
* **Web Audio API** (Síntese de música e efeitos sonoros em tempo real)[cite: 1]

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.
