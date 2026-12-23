# Bingo do Guto

Quadro de bingo simples, rápido e responsivo feito em um único arquivo HTML, sem dependências externas.

**Demo online:** https://bingo-do-guto.web.app

## Funcionalidades

- **Dois modos de jogo:** clássico **1–75 (B-I-N-G-O)** e **1–90**, com progresso salvo separadamente para cada modo.
- **Clique ou digite para marcar:**
  - Clique em qualquer número do quadro para marcar/desmarcar.
  - Digite um número (ex.: `12`), vários de uma vez (ex.: `5, 18, 42`) ou com prefixo da letra (ex.: `B12`, `G 54`) e pressione `Enter`.
  - Números já marcados não são desmarcados por engano ao serem digitados novamente — apenas ficam destacados no quadro.
  - Digitar um número em qualquer lugar da página foca automaticamente o campo de entrada.
- **Salvamento automático:** utiliza `localStorage` do navegador para manter os números marcados, a ordem do sorteio e o modo selecionado mesmo após atualizar a página.
- **Acompanhamento em tempo real:** exibe o último número sorteado (também destacado com anel dourado no quadro), contador de progresso, lista dos 10 últimos sorteados (clicáveis para localizar no quadro) e botão **Desfazer último**.
- **Limpar tabuleiro:** botão com confirmação em modal para evitar apagar o jogo por acidente.
- **Layout responsivo:** adaptado para desktop, tablet e celular.

## Como usar localmente

Não precisa instalar nada nem rodar servidor. Basta abrir o arquivo `index.html` diretamente no navegador.

## Deploy no Firebase Hosting

O projeto está configurado com Firebase Hosting (`firebase.json` e `.firebaserc`) apontando para o projeto `bingo-do-guto`.

```bash
firebase deploy --only hosting
```

## Estrutura do projeto

- `index.html` — aplicativo completo (HTML, CSS e JavaScript)
- `firebase.json` — configuração do Firebase Hosting
- `.firebaserc` — vínculo com o projeto Firebase (`bingo-do-guto`)
- `.gitignore` — ignora cache local do Firebase e arquivos temporários
