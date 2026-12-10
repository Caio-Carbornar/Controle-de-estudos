# Estudos

Aplicativo web para organizar os estudos: você cria **tópicos** (como "Cálculo I" ou "Inglês"), monta uma **lista de tarefas** dentro de cada um, faz **anotações** e usa um **timer pomodoro** que registra quanto tempo você estudou em cada tópico.

Feito com HTML, CSS e JavaScript puros, sem frameworks, sem dependências e sem etapa de build.

## Funcionalidades

**Tópicos e tarefas**
- Criar, renomear e excluir tópicos
- Tarefas com prazo opcional, edição, reordenação e marcação de concluídas
- Etiquetas de prazo: atrasada (vermelho), vence hoje (azul) e futura (cinza)
- Tarefas concluídas ficam recolhidas em uma seção própria
- Barra de progresso por tópico
- Notas livres por tópico, salvas automaticamente

**Timer pomodoro**
- Modos de foco, pausa curta e pausa longa, com durações ajustáveis
- Pausa longa automática a cada 4 ciclos de foco
- Anel de progresso e tempo restante no título da aba
- Aviso sonoro ao fim de cada ciclo
- O tempo de foco é somado ao tópico selecionado

**Acompanhamento**
- Tempo estudado hoje, nos últimos 7 dias e no total, por tópico
- Resumo semanal com gráfico por dia, melhor dia, dias estudados e ranking de tópicos
- Metas diária e semanal
- Sequência de dias seguidos estudando

**Outros**
- Modo claro e escuro, com a escolha salva
- Layout adaptado para celular
- Backup em arquivo `.json` para exportar e importar os dados

## Como usar

1. Crie um tópico na coluna da esquerda.
2. Adicione tarefas e, se quiser, um prazo.
3. Com o tópico selecionado, clique em **Iniciar** no timer. O tempo de foco é registrado nele.
4. Acompanhe sua semana em **Resumo semanal**.
5. De vez em quando, baixe um arquivo em **Backup**.

## Rodar localmente

Basta abrir o `index.html` no navegador.

Para servir por HTTP, rode este comando dentro da pasta:

```bash
npx serve .
```

## Deploy na Vercel

O projeto é um site estático, então não precisa de configuração:

1. Envie os arquivos para um repositório no GitHub.
2. Na Vercel, clique em **Add New → Project** e importe o repositório.
3. Deixe **Framework Preset** como **Other**, sem comando de build.
4. Clique em **Deploy**.

## Estrutura

```
estudos-app/
├── index.html   # estrutura, estilos (CSS) e lógica (JavaScript)
├── bg.webp      # imagem de fundo
└── README.md
```

## Como funciona por dentro

- **Estado:** todos os dados ficam em um único objeto (`S`) com os tópicos, as tarefas, os ajustes e um registro de segundos estudados por dia (`log`).
- **Persistência:** o estado é salvo no `localStorage` do navegador em formato JSON.
- **Renderização:** funções como `drawTopics()`, `drawTopic()` e `drawSummary()` redesenham a tela a partir do estado. Cada ação segue o ciclo de alterar o estado, salvar e redesenhar.
- **Eventos:** um único ouvinte de cliques trata todos os botões pelos atributos `data-*` (delegação de eventos).
- **Timer:** a cada tique, o timer mede o tempo real que passou com `Date.now()`, em vez de contar segundos. Assim ele continua preciso mesmo quando a aba fica em segundo plano.
- **Tema:** as cores são variáveis CSS, e o atributo `data-theme` no `<html>` alterna entre claro e escuro.

## Dados e privacidade

Os dados ficam **apenas no navegador** de quem usa o app. Não há servidor nem conta. Por isso, cada navegador e cada dispositivo têm seus próprios dados. Para levá-los para outro lugar, use **Backup → Baixar backup** e depois **Importar**.

## Tecnologias

- HTML5, CSS3 e JavaScript (ES6+)
- `localStorage`, Web Audio API e SVG
- Fontes: [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4) e [Inter](https://fonts.google.com/specimen/Inter), do Google Fonts
