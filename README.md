# Anotações Pessoais

Aplicação web para **cadastrar, listar e excluir anotações pessoais**, desenvolvida como atividade prática da disciplina de **Web I**. Os dados ficam salvos no `localStorage` do navegador e continuam disponíveis depois de atualizar a página ou reabrir o navegador.

## Informações acadêmicas

- **Autor:** Theo Linhares Mariano
- **Curso:** Bacharelado em Sistemas de Informação
- **Instituição:** Instituto Federal de Minas Gerais (IFMG) - Campus São João Evangelista
- **Disciplina:** Desenvolvimento Web I

## Tecnologias utilizadas

- HTML5
- CSS3 (Flexbox, transições e sombras)
- JavaScript (ES6+), sem frameworks ou bibliotecas externas
- Web Storage API (`localStorage`)

## Requisitos da atividade

| Requisito | Como foi implementado |
| --- | --- |
| Cada anotação possui título, descrição e identificador único | Objeto `{ id, titulo, descricao }`, com `id` gerado por `Date.now()` |
| Armazenar um array de anotações no `localStorage` | Array salvo na chave `anotacoes` com `JSON.stringify` |
| Exibir todas as anotações ao abrir a página | `CarregarAnotacoes(anotacoes)` é chamada assim que o script carrega |
| Excluir uma anotação específica | Cada card tem um botão **Excluir** que remove o item pelo `id` com `filter` |
| Manter os dados após atualizar ou reabrir o navegador | O array é lido com `JSON.parse(localStorage.getItem("anotacoes")) \|\| []` |
| Mostrar uma mensagem quando não houver anotações | O elemento `#aviso` exibe: *"Aviso: nenhuma anotação para ser carregada!"* |

## Funcionalidades

- Cadastro de anotações com título e descrição; os campos são limpos após adicionar.
- Validação: campos vazios (ou preenchidos só com espaços) não são salvos, e um aviso temporário é exibido por alguns segundos.
- Listagem das anotações em cards, com o botão **Excluir** sempre alinhado ao final de cada card.
- Exclusão individual, atualizando o `localStorage` e a tela imediatamente.
- Mensagem de aviso quando a lista está vazia.
- Layout com tema escuro, cards que quebram de linha conforme o tamanho da tela e quebra automática de textos longos.
- Os textos digitados são inseridos com `textContent`, o que evita a interpretação de HTML digitado pelo usuário.

## Estrutura dos dados

As anotações são guardadas como um array de objetos na chave `anotacoes`:

```json
[
  {
    "id": 1732800000000,
    "titulo": "Estudar Web I",
    "descricao": "Revisar HTML5 e localStorage"
  }
]
```

## Como funciona

- **`CarregarAnotacoes(lista)`**: limpa a área de cards, exibe o aviso se a lista estiver vazia e, caso contrário, cria um card para cada anotação, com o botão de exclusão.
- **Botão Adicionar**: impede o envio padrão do formulário, valida os campos, cria o objeto da anotação, adiciona ao array, salva no `localStorage` e recarrega a lista.
- **Botão Excluir**: filtra o array removendo o item com o `id` correspondente, salva o novo array e recarrega a lista.
- **`mostrarAviso(texto, segundos)`**: mostra uma mensagem e, com `setTimeout`, a remove depois do tempo definido, voltando ao estado normal da tela.

## Como executar

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` no navegador (duplo clique). Não é necessário servidor nem instalação de dependências.

Opcionalmente, use a extensão **Live Server** do VS Code para atualizar a página automaticamente durante o desenvolvimento.

## Como testar

1. Adicione duas anotações e confira se aparecem na tela.
2. Atualize a página (F5) e feche e reabra o navegador: as anotações devem continuar lá.
3. Exclua uma anotação, adicione outra e confira se a excluída **não** reaparece.
4. Exclua todas as anotações: a mensagem de aviso deve aparecer.
5. Tente adicionar com algum campo vazio: o aviso de preenchimento deve aparecer por alguns segundos.

Para limpar os dados manualmente, abra o DevTools (F12), vá em **Application → Local Storage** e remova a chave `anotacoes`.

## Estrutura do projeto

```
.
├── index.html   # HTML, CSS e JavaScript em um único arquivo
└── README.md
```

## Limitações e melhorias futuras

- Os dados ficam apenas no navegador e no dispositivo em que foram criados, e o `localStorage` tem limite de armazenamento (em torno de 5 MB).
- Ainda não é possível editar uma anotação já cadastrada.
- Ideias para evoluir: edição de anotações, data e hora de criação e campo de busca.
