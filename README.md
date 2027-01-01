

# 🎮 Jogo do Número Secreto

## 📌 Sobre o projeto

A aplicação Jogo do Número Secreto foi desenvolvida durante o curso de Lógica de Programação, que faz parte do programa Oracle Next Education (ONE), uma parceria entre a Oracle e a Alura.

O projeto tem como objetivo aplicar os conceitos fundamentais de lógica de programação e JavaScript por meio do desenvolvimento de um jogo interativo.

O jogador precisa descobrir um número aleatório entre 1 e 10. A cada tentativa, o sistema informa se o número secreto é maior ou menor que o valor digitado. Quando o jogador acerta, o jogo apresenta uma mensagem de sucesso e informa a quantidade de tentativas utilizadas.

A aplicação também possui reprodução de mensagens por voz, utilizando a Web Speech API do navegador.

## 🌐 Demonstração

O deploy da aplicação está disponível através do link abaixo:

[Acessar Jogo do Número Secreto](https://jogo-do-numero-secreto-psi-three-10.vercel.app/)

## 🚀 Funcionalidades

- Sorteio aleatório de números entre 1 e 10.
- Verificação dos números digitados pelo jogador.
- Indicação se o número secreto é maior ou menor que o chute.
- Contabilização das tentativas.
- Prevenção de repetição dos números sorteados até que todos tenham sido utilizados.
- Reprodução das mensagens por voz em português brasileiro.
- Reinicialização da partida.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura da aplicação.
- **CSS3:** estilização e apresentação visual.
- **JavaScript:** implementação da lógica e interatividade.
- **DOM:** manipulação dos elementos HTML.
- **Web Speech API:** reprodução de mensagens por voz.

## ⚙️ Funcionamento do código

### 1. Inicialização das variáveis

São declaradas as variáveis responsáveis pelo funcionamento do jogo:

- `listaDeNumerosSorteados`: armazena os números que já foram sorteados.
- `numeroLimite`: define o limite máximo do sorteio.
- `numeroSecreto`: recebe o número aleatório gerado.
- `tentativas`: contabiliza as tentativas realizadas pelo jogador.

### 2. Exibição de mensagens — exibirTextoNaTela()

Função responsável por atualizar os elementos HTML e apresentar mensagens ao jogador.

Recebe dois parâmetros:

- `tag`: identifica o elemento HTML que será atualizado.
- `texto`: define a mensagem que será exibida.

Também utiliza a Web Speech API para converter o texto em áudio, configurando a reprodução em português brasileiro.

### 3. Mensagem inicial — ExibirMensagemInicial()

Inicializa as mensagens apresentadas na interface, exibindo o título do jogo e as instruções para o jogador.

### 4. Verificação da tentativa — verificarChute()

Captura o valor digitado no campo de entrada e compara com o número secreto.

A lógica utiliza estruturas condicionais para identificar três situações:

- **Acerto:** exibe a mensagem de sucesso, informa a quantidade de tentativas e habilita o botão de reinicialização.
- **Número maior:** informa que o número secreto é menor.
- **Número menor:** informa que o número secreto é maior.

Quando ocorre um erro, o contador de tentativas é incrementado e o campo de entrada é limpo.

### 5. Geração de números aleatórios — gerarNumeroAleatorio()

Responsável por gerar o número secreto utilizando `Math.random()` e `parseInt()`.

A função também utiliza um array para armazenar os números sorteados e o método `includes()` para verificar se um número já foi utilizado.

Caso o número gerado esteja na lista, a função chama a si mesma (recursividade) para realizar um novo sorteio.

Quando todos os números possíveis já foram sorteados, a lista é reinicializada, permitindo uma nova sequência.

### 6. Limpeza do campo — limparCampo()

Localiza o campo de entrada através do DOM e redefine seu valor para uma string vazia, permitindo que o jogador realize uma nova tentativa.

### 7. Reinicialização do jogo — reiniciarJogo()

Prepara uma nova partida, executando as seguintes operações:

- Restaura as mensagens iniciais.
- Gera um novo número secreto.
- Limpa o campo de entrada.
- Reinicia o contador de tentativas.
- Desabilita novamente o botão de reinicialização.

## 🎨 Estilização e layout (CSS)

O CSS é responsável pela apresentação visual do Jogo do Número Secreto, definindo cores, tipografia, posicionamento dos elementos, espaçamentos e adaptação da interface a diferentes tamanhos de tela.

### Organização dos estilos

**1. Configurações gerais**

Utiliza o seletor universal (`*`) para padronizar os elementos da página, removendo margens e espaçamentos internos padrão e definindo o modelo de dimensionamento com `box-sizing: border-box`.

**2. Plano de fundo**

O elemento `body` utiliza `linear-gradient()` para criar um fundo com transição entre diferentes tons de azul e preto.

Também são utilizados Flexbox e propriedades de alinhamento para centralizar o conteúdo principal na tela.

**3. Elementos decorativos**

O pseudoelemento `body::before` adiciona uma imagem de código ao plano de fundo, posicionada à direita e com transparência de 40%.

O contêiner principal também utiliza uma imagem de textura (`Ruido.png`) para complementar a composição visual.

**4. Estrutura e posicionamento**

A classe `.container` define o contêiner principal da aplicação, utilizando Flexbox para organizar os elementos internos.

As classes `.container__conteudo` e `.container__informacoes` organizam o conteúdo e a área destinada aos textos e controles do jogo.

**5. Estilização dos componentes**

São definidas propriedades específicas para os elementos da interface:

- `.container__botao`: aparência, dimensões, cores e tipografia dos botões.
- `.container__input`: dimensões, cores e formatação do campo de entrada.
- `.container__texto`: espaçamento dos textos.
- `.container__texto-azul`: destaque de informações utilizando a cor azul.
- `.container__botoes`: organização horizontal dos botões.

**6. Tipografia**

O projeto utiliza as fontes Chakra Petch e Inter, definindo diferentes tamanhos e pesos para títulos, parágrafos e botões.

**7. Estados dos elementos**

A pseudoclasse `button:disabled` altera a cor de fundo dos botões desabilitados para cinza, permitindo diferenciá-los visualmente dos elementos disponíveis para interação.

## 📱 Responsividade

A adaptação da interface é realizada por meio de uma Media Query:

```css
@media screen and (max-width: 1250px)
```

Quando a largura da tela é igual ou inferior a 1250 pixels, são aplicados ajustes como:

- Redução do tamanho dos títulos, parágrafos e botões.
- Ocultação da imagem ilustrativa.
- Alteração do posicionamento dos elementos internos.
- Redução do espaçamento da área de informações.

## 📚 Conceitos de JavaScript aplicados

Durante o desenvolvimento foram utilizados conceitos fundamentais de JavaScript:

- Declaração e manipulação de variáveis (`let`).
- Arrays e métodos de manipulação (`push`, `includes` e `length`).
- Criação e chamada de funções.
- Parâmetros e retorno de valores (`return`).
- Estruturas condicionais (`if` e `else`).
- Operadores relacionais e lógicos.
- Operador ternário.
- Template Strings.
- Manipulação do DOM.
- Recursividade.
- Integração com API do navegador.

## 📚 Conceitos de CSS aplicados

Durante a estilização da aplicação foram utilizados os seguintes conceitos:

- Seletores e classes CSS.
- Box Model (`margin`, `padding` e `border`).
- Flexbox e alinhamento de elementos.
- Posicionamento relativo e absoluto.
- Gradientes e imagens de fundo.
- Tipografia e formatação de textos.
- Pseudoelementos (`::before`).
- Pseudoclasses (`:disabled`).
- Responsividade com Media Queries.

## 🎯 Objetivo do projeto

Praticar os fundamentos da linguagem JavaScript, desenvolver o raciocínio lógico e compreender a interação entre JavaScript e os elementos HTML por meio da manipulação do DOM.

O projeto também proporciona uma introdução à utilização de APIs nativas do navegador, além de aplicar conceitos de CSS para estruturar os componentes, estabelecer uma identidade visual e adaptar a apresentação da aplicação a diferentes dimensões de tela.
