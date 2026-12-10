# Reflexão sobre o desenvolvimento

## Objetivo

Criar um site simples para a Axis 3D, minha loja de impressão 3D em Nova Serrana, e publicá-lo com o GitHub Pages, usando um fluxo de trabalho organizado com Git e GitHub.

## O que foi feito

- Planejei o trabalho em **issues**, uma para cada parte do site: página inicial, produtos e contato.
- Para cada issue criei uma **branch** própria (`feat/pagina-inicial`, `feat/produtos`, `feat/contato`).
- Cada branch foi integrada à `main` por um **Pull Request**, que encerrou a issue automaticamente com a palavra-chave `Closes #número`.
- Todos os commits seguem o padrão **Conventional Commits** (`feat`, `fix`, `style`, `docs`, `chore`).
- O site foi publicado com o **GitHub Pages** a partir da branch `main`.

## Aprendizados

- **Conventional Commits** deixam o histórico fácil de ler. Só pelo prefixo já dá para saber se o commit mudou funcionalidade, estilo ou documentação.
- **Branches por funcionalidade** separam o trabalho. Assim a `main` fica sempre com uma versão que funciona.
- **Ligar issues a Pull Requests** conecta o que foi planejado ao que foi entregue, e as issues fecham sozinhas quando o PR entra.
- O **GitHub Pages** facilita colocar um site estático no ar sem pagar hospedagem.

## Dificuldades

- Dividir o site em partes pequenas o bastante para virarem issues e branches separadas.
- Na branch `feat/produtos` o `index.html` acabou ficando com o conteúdo duplicado. Corrigi com um commit `fix:` na própria branch antes de abrir o Pull Request, então o erro nunca chegou na `main`.

## Próximos passos

- Colocar fotos reais das peças no lugar dos ícones
- Criar uma galeria com os trabalhos já feitos
- Adicionar um botão de WhatsApp para orçamento
