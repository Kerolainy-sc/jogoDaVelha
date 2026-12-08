<div align="center">

  <!-- Faixa de digitação em tons de azul -->
  <a href="https://github.com/Kerolainy-sc">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=23&duration=2800&pause=900&color=4FC3F7&center=true&vCenter=true&multiline=true&repeat=true&width=720&height=85&lines=Terminal+C+Challenge+%F0%9F%92%99;GOJO+WINS!+EHHEHEHEH+%E2%9C%A8" alt="Typing SVG" />
  </a>

  <br>

  <p>
    <img src="https://img.shields.io/badge/C-Language-0288D1?style=for-the-badge&logo=c&logoColor=white" alt="C" />
    <img src="https://img.shields.io/badge/GCC-Compiler-1976D2?style=for-the-badge&logo=gnu&logoColor=white" alt="GCC" />
    <img src="https://img.shields.io/badge/2D-Array-00ACC1?style=for-the-badge" alt="2D Array" />
    <img src="https://img.shields.io/badge/Multiplayer-Local-5C6BC0?style=for-the-badge" alt="Multiplayer Local" />
  </p>

  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Divisória animada">

</div>

## 💙 Visão Geral

Este programa foi desenvolvido em **linguagem C** para ser executado diretamente no terminal, com foco no aprendizado prático de **matrizes bidimensionais** (`char [3][3]`), **estruturas de repetição** (`while`), **estruturas condicionais** (`if / else`) e **entrada e saída formatada** com `printf` e `scanf`.

A proposta permite que dois jogadores (`X` e `O`) disputem uma partida alternando seus turnos por até **9 rodadas**. A cada rodada, os jogadores informam a linha e a coluna desejadas para registrar seu símbolo. Ao final das jogadas, o programa exibe o estado consolidado de todas as posições e encerra com a mensagem especial: *"Fim de jogo! GOJO WINS! EHHEHEHEH"*.

---

## 🔍 Explicação Detalhada do Código

### 1. Declaração de Variáveis e Controle de Estado
No início da função `main()`, o programa define as estruturas necessárias para acompanhar toda a execução:
- **`char tabuleiro[3][3]`**: matriz de caracteres com 3 linhas e 3 colunas (índices de `0` a `2` em ambas as dimensões), representando cada espaço disponível para marcação.
- **`int linha` e `int coluna`**: armazenam as coordenadas digitadas pelo jogador na rodada atual.
- **`int jogadas = 0`**: contador que começa em `0` e avança a cada jogada realizada, controlando o limite máximo de 9 turnos.
- **`char jogadorAtual = 'X'`**: define qual símbolo está ativo na vez atual, começando obrigatoriamente com `'X'`.

### 2. Limpeza / Inicialização do Tabuleiro
Antes de o laço principal começar, cada posição da matriz `tabuleiro[0][0]` até `tabuleiro[2][2]` recebe explicitamente um espaço em branco (`' '`). Fazer isso garante que não fiquem caracteres residuais ou lixo de memória antes da primeira jogada.

### 3. Laço Principal de Rodadas (`while (jogadas < 9)`)
Enquanto `jogadas` for menor que `9`, o programa repete o ciclo de uma rodada:
1. **Exibição das coordenadas e posições atuais:** imprime os índices das colunas (`0`, `1`, `2`) no topo e cada linha numerada (`0`, `1`, `2`) ao lado dos respectivos valores armazenados na matriz.
2. **Leitura da jogada:** solicita ao `jogadorAtual` que informe a linha e a coluna com `scanf("%d %d", &linha, &coluna)`.
3. **Atualização da matriz:** atribui o caractere do `jogadorAtual` (`'X'` ou `'O'`) na posição `tabuleiro[linha][coluna]`.
4. **Incremento do contador:** soma `1` em `jogadas` (`jogadas++`) para registrar que mais um turno foi concluído.
5. **Alternância de jogadores:** verifica se `jogadorAtual == 'X'`; se for, muda para `'O'`, caso contrário, volta para `'X'`.

### 4. Exibição Final e Encerramento
Quando `jogadas` atinge `9`, o laço `while` é encerrado. O programa então imprime
