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

