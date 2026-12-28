# Um botão em cinco idiomas

## Objetivo

Descobrir por que um botão que funciona em um idioma pode esconder parte da ação em outro. Ao final, você terá uma versão que cresce com o texto.

## Pré-requisitos

Você precisa de um navegador, um editor e noções de seletores e propriedades CSS. O exemplo funciona sem internet.

## Exemplo prático

Copie o bloco inteiro para um arquivo chamado `botoes.html`. Abra o arquivo no navegador. Os botões simulam a etapa de pagamento e não enviam dados.

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Botões de pagamento</title>
  <style>
    body { font: 100%/1.5 sans-serif; margin: 1rem; }
    button {
      display: block;
      box-sizing: border-box;
      width: 220px;
      max-width: 100%;
      margin-bottom: 1rem;
      padding: 8px 12px;
      font: inherit;
      color: white;
      background: #164536;
      border: 0;
      border-radius: 6px;
      height: 44px;
      white-space: nowrap;
      overflow: hidden;
    }
  </style>
</head>
<body>
  <h1>Ir para o pagamento</h1>
  Inglês
  <button type="button" lang="en">Continue to checkout</button>
  Tâmil
  <button type="button" lang="ta">பணம் செலுத்தத் தொடரவும்</button>
  Alemão
  <button type="button" lang="de">Weiter zur Kasse</button>
  Hindi
  <button type="button" lang="hi">भुगतान के लिए आगे बढ़ें</button>
  Árabe
  <button type="button" lang="ar" dir="rtl">المتابعة إلى الدفع</button>
</body>
</html>
```

## Experimento

1. Compare os cinco botões. Anote se falta o início ou o fim de uma palavra. Observe os sinais acima e abaixo das letras. Se aparecerem quadrados, a fonte pode não ter os caracteres necessários.
2. Troque `100%` por `200%` na regra de `body`, salve e recarregue. Isso aumenta o texto herdado pelos botões sem mudar a largura em pixels. Quais ações ainda estão legíveis?
3. Mude apenas `white-space` para `normal`. O texto pode ocupar duas linhas, mas o que acontece com a segunda linha dentro de 44 pixels?
4. Substitua as três últimas declarações de `button` por estas regras. Teste novamente nos dois tamanhos e estreite a janela.

```css
min-height: 44px;
height: auto;
white-space: normal;
overflow-wrap: anywhere;
```

## O que observar

A altura mínima deixa o botão crescer. A quebra de linha aproveita os espaços entre palavras e, em último caso, permite dividir uma palavra longa. A largura continua limitada pelo espaço disponível. No botão em árabe, preserve a leitura da direita para a esquerda com `dir="rtl"`. O atributo `lang` identifica o idioma de cada texto.

Registre uma linha por idioma com o resultado a 100%, a 200% e depois da correção. Confira também se a tecla Tab mostra o foco nos cinco botões. Os resultados podem variar conforme a fonte. Evite reduzir o texto ou esconder a parte que não cabe.

## Referência

Consulte a [página inicial do projeto](../../../../README.md) para explorar a trilha.
