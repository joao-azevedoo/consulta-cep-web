# Consulta CEP

Consulte um CEP brasileiro para encontrar rua, bairro, cidade e estado. A versão em React mantém as cinco consultas mais recentes no navegador e permite copiar o endereço. Para experimentar, pesquise `01001-000` (Praça da Sé, São Paulo) ou `85660-000` (CEP geral de Dois Vizinhos, PR).

**[Abrir a aplicação em React](https://joao-azevedoo.github.io/consulta-cep-web/react/)** · [Comparar com a versão em JavaScript puro](https://joao-azevedoo.github.io/consulta-cep-web/)


## O que mudou com React

| Na primeira versão | Na versão em React |
| --- | --- |
| Um formulário HTML e ouvintes de eventos em `app.js` conduzem a busca. | O formulário recebe o valor e as ações por propriedades. Ao enviar, `useConsulta` valida o CEP e controla o carregamento, o resultado e o erro. |
| O código altera o texto e a visibilidade de cada elemento do endereço. | `Resultado` recebe o endereço e usa o mesmo componente para exibir os quatro campos. O JSX acompanha o estado da consulta. |
| A lista de buscas é reconstruída no DOM. | `Historico` renderiza a lista pelo CEP. O hook `useHistorico` recupera os dados ao abrir a página, persiste mudanças e acompanha outras abas com `useEffect`. |
| A cópia e os avisos ficam no manipulador do botão. | `CopiarEndereco` usa a Clipboard API. Se a permissão faltar, exibe um campo de texto já selecionado para a cópia manual. |

As duas versões usam a mesma chave de armazenamento. Um CEP consultado em uma delas pode ser reaberto na outra, no mesmo navegador. Busca, endereço e histórico compõem uma única tela, por isso a aplicação dispensa um roteador.

## Como a busca funciona

O serviço consulta o ViaCEP e o catálogo de estados do IBGE em paralelo com `fetch` e `Promise.all`. O ViaCEP fornece o endereço. O IBGE completa o nome da UF. Quando o catálogo falha, a tela usa o estado informado pelo ViaCEP. Um CEP geral pode ter cidade e estado mesmo sem rua ou bairro.

A busca distingue um CEP malformado, um CEP inexistente e uma falha de conexão. Ao editar o campo durante a busca ou sair da tela, o React cancela a requisição anterior para evitar que um resultado atrasado ocupe o lugar do novo endereço.

## Código e execução

- [Aplicação e componentes React](versao-react/src/) · [Hooks de consulta e histórico](versao-react/src/hooks/)
- [Serviço compartilhado de endereços](servicos/endereco.js) · [Implementação original](app.js) · [Testes](tests/)

Com Node.js 22.12 ou superior e npm, os comandos abaixo iniciam o ambiente local.

```sh
npm ci
npm run dev
```

Estes comandos verificam o serviço e a interface, geram os arquivos de produção e permitem conferir o resultado localmente.

```sh
npm test
npx playwright install chromium
npm run test:interface
npm run build
npm run preview
```

O Vite gera a pasta `react/` com caminhos relativos. O GitHub Pages publica essa pasta e a primeira versão a partir de `main`.

[Site pessoal de João Azevedo](https://joao-azevedoo.github.io/Meu-site/03-mobile-first/)
