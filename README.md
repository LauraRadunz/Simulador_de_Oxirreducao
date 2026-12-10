<h1 align="center">Simulador de Oxirredução</h1>
<p align="center">Monte uma pilha eletroquímica e veja quem oxida, quem reduz e qual é a ddp</p>
<p align="center"><em>Interactive galvanic cell simulator for high school chemistry classes</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk&logoColor=white" alt="Java 17+">
  <img src="https://img.shields.io/badge/interface-Swing-5382A1" alt="Swing">
  <img src="https://img.shields.io/badge/uso-educacional-2E7D32" alt="Uso educacional">
  <img src="https://img.shields.io/badge/licença-MIT-blue" alt="Licença MIT">
</p>

<p align="center">
  <a href="https://github.com/LauraRadunz/Simulador_de_Oxirreducao/releases/latest"><strong>⬇️ Baixar o simulador</strong></a>
</p>

<p align="center">
  <img src="docs/simulacao.png" width="780" alt="Simulação de uma pilha de zinco e cobre: o esquema mostra o cátodo de cobre, o ânodo de zinco, a ponte salina e a lâmpada acesa, com a equação global e a ddp de 1,10 V">
</p>

---

> **English summary:** A desktop app that helps high school students understand galvanic cells. The student picks two species from a table of standard reduction potentials (one metal and one ion). The simulator works out which metal is oxidized and which is reduced, draws the cell with the anode, cathode, salt bridge and the direction of electron flow, and shows the overall equation and the cell voltage. Built in Java with Swing at the request of our chemistry teacher. The interface is in Portuguese.

Este simulador foi um pedido do nosso professor de química, não de uma aula de informática. A ideia era ter uma ferramenta para a turma **ver** uma pilha funcionando, em vez de só decorar a tabela de potenciais.

Na hora de estudar eletroquímica, a parte difícil costuma ser visualizar o que acontece: para onde vão os elétrons, qual eletrodo é o polo positivo, por que um metal se desgasta e o outro recebe metal depositado. O simulador desenha tudo isso a partir da escolha do aluno.

## Sumário

- [Para professores](#para-professores)
- [Como usar](#como-usar)
- [O que o simulador mostra](#o-que-o-simulador-mostra)
- [Sugestões de atividades](#sugestões-de-atividades)
- [Limitações](#limitações)
- [Rodando a partir do código](#rodando-a-partir-do-código)
- [Como o código está organizado](#como-o-código-está-organizado)

## Para professores

Não é preciso saber programar nem instalar nada além do Java.

1. **Instale o Java 17 ou mais recente**, se o computador ainda não tiver. É gratuito: [adoptium.net](https://adoptium.net/) → baixe a versão *LTS* para o seu sistema e instale com as opções padrão.
2. **Baixe o simulador**: na página de [*Releases*](https://github.com/LauraRadunz/Simulador_de_Oxirreducao/releases/latest), clique em `SimuladorOxirreducao.jar`.
3. **Abra com dois cliques** no arquivo baixado.

Se o duplo clique não abrir, use o terminal (no Windows, o *Prompt de Comando*), na pasta onde está o arquivo:

```bash
java -jar SimuladorOxirreducao.jar
```

O simulador funciona sem internet e não salva nada no computador. Num laboratório, basta copiar o `.jar` para cada máquina (ou deixar numa pasta compartilhada). Num projetor, a janela é grande o bastante para a turma acompanhar.

## Como usar

<p align="center">
  <img src="docs/inicio.png" width="600" alt="Tela inicial do simulador, com a tabela de espécies à esquerda e a mensagem pedindo para selecionar a primeira espécie">
</p>

1. Na tabela da esquerda, clique na **primeira espécie** (por exemplo, `Zn(s)`).
2. Clique na **segunda espécie**, que precisa ser do tipo oposto: se a primeira for um metal sólido, a segunda é um íon em solução, e vice-versa (por exemplo, `Cu2+(aq)`).
3. O simulador desenha a pilha e mostra a equação global e a ddp.
4. Clique em **Nova Simulação** para montar outra.

O programa avisa quando a combinação não faz sentido:

| Escolha | Aviso |
|---|---|
| A mesma espécie duas vezes | "Você escolheu a mesma espécie duas vezes!" |
| O mesmo elemento nos dois lados (ex.: `Zn(s)` e `Zn2+(aq)`) | "Mesmo elemento químico" |
| Dois metais sólidos ou dois íons | "Conflito de Tipo! Você precisa de um Metal Sólido e um Íon Aquoso." |

## O que o simulador mostra

- **Cátodo e ânodo**: o metal de maior potencial de redução vira o cátodo (polo positivo, onde ocorre a redução) e o outro vira o ânodo (polo negativo, onde ocorre a oxidação).
- **Fluxo de elétrons**: setas saindo do ânodo, passando pela lâmpada e chegando ao cátodo.
- **Ponte salina** ligando as duas soluções.
- **Equação global** da reação.
- **ddp da pilha**, calculada por `E° (cátodo) − E° (ânodo)`.

As espécies disponíveis e seus potenciais-padrão de redução:

| Metal | Semirreação | E° (V) |
|---|---|---|
| Lítio | Li⁺ + e⁻ → Li | −3,04 |
| Magnésio | Mg²⁺ + 2e⁻ → Mg | −2,37 |
| Alumínio | Al³⁺ + 3e⁻ → Al | −1,66 |
| Zinco | Zn²⁺ + 2e⁻ → Zn | −0,76 |
| Ferro | Fe²⁺ + 2e⁻ → Fe | −0,44 |
| Níquel | Ni²⁺ + 2e⁻ → Ni | −0,25 |
| Chumbo | Pb²⁺ + 2e⁻ → Pb | −0,13 |
| Cobre | Cu²⁺ + 2e⁻ → Cu | +0,34 |
| Prata | Ag⁺ + e⁻ → Ag | +0,80 |
| Ouro | Au³⁺ + 3e⁻ → Au | +1,50 |

## Sugestões de atividades

- **Prever antes de clicar.** Os alunos consultam a tabela acima, dizem qual metal será o ânodo e qual será o cátodo e calculam a ddp. Depois conferem no simulador.
- **Comparar ddps.** Montar várias pilhas (por exemplo, Zn–Cu, Fe–Cu e Mg–Ag) e discutir por que a ddp aumenta quando os metais estão mais distantes na tabela.
- **Discutir os avisos de erro.** Por que não dá para montar uma pilha com dois metais sólidos, ou com zinco dos dois lados?
- **Balancear a equação.** Em pilhas com cargas diferentes (por exemplo, Zn–Ag ou Al–Cu), o simulador mostra a equação sem os coeficientes (veja [Limitações](#limitações)). Os alunos podem balanceá-la como exercício.

## Limitações

- **A equação global não é balanceada** quando os íons têm cargas diferentes. Com zinco e prata, aparece `Zn(s) + Ag+(aq) -> Zn2+(aq) + Ag(s)`, e o correto é `Zn(s) + 2 Ag+(aq) -> Zn2+(aq) + 2 Ag(s)`. A ddp, o ânodo e o cátodo estão corretos em todos os casos.
- O simulador considera **condições-padrão** (1 mol/L, 25 °C); não trata efeitos de concentração (equação de Nernst).
- A pilha é montada com os dois metais da escolha, mesmo quando o aluno clica primeiro no íon. Ou seja, escolher `Zn2+(aq)` e `Cu(s)` monta a mesma pilha de zinco e cobre.

## Rodando a partir do código

Para quem quer estudar ou modificar o programa. É preciso o **Java 17 ou mais recente** (o JDK, que inclui o compilador).

```bash
git clone https://github.com/LauraRadunz/Simulador_de_Oxirreducao.git
cd Simulador_de_Oxirreducao
javac -encoding UTF-8 SimuladorSwing.java
java SimuladorSwing
```

O `-encoding UTF-8` evita que os acentos apareçam quebrados no Windows.

Para gerar o `.jar`:

```bash
javac -encoding UTF-8 --release 17 SimuladorSwing.java
jar cfe SimuladorOxirreducao.jar SimuladorSwing *.class
```

## Como o código está organizado

Tudo fica no arquivo [`SimuladorSwing.java`](SimuladorSwing.java):

| Parte | O que faz | Onde mexer para... |
|---|---|---|
| `record informacoesEspecies` | Guarda cada espécie: fórmula, se está na forma oxidada ou reduzida, a forma oposta e o potencial de redução | — |
| `bancoDeEspecies` (bloco `static`) | A tabela de potenciais, montada no início do programa | ...acrescentar um metal novo: adicione as duas linhas (forma reduzida e oxidada) com o próximo número |
| Construtor `SimuladorSwing()` | Monta a janela: tabela, área de desenho, resultado e créditos | ...mudar cores, fontes ou o tamanho da janela |
| `processarSelecao()` | Recebe os cliques na tabela e valida a combinação escolhida | ...criar uma regra de validação nova |
| `finalizarSimulacao()` | Decide quem é cátodo e quem é ânodo, monta a equação e calcula a ddp | ...balancear a equação |
| `PainelPilha` | Desenha a pilha (béqueres, eletrodos, ponte salina, lâmpada e setas dos elétrons) | ...mudar o desenho |

## Autoras

- Laura Radünz Pedro
- Julia Miranda Lima
- Emanuella Bedim Zaniolo

Estudantes do Técnico em Informática Integrado ao Ensino Médio, IFPR – Campus Cascavel (2025).

## Licença

Copyright © 2025 Laura Radünz Pedro, Julia Miranda Lima e Emanuella Bedim Zaniolo.

Este projeto está sob a licença MIT: qualquer pessoa pode usar, copiar e modificar o código, inclusive em sala de aula, desde que mantenha o aviso de copyright com o nome das autoras. Veja o arquivo [`LICENSE`](LICENSE).

*This project is licensed under the MIT License. See [`LICENSE`](LICENSE).*

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
