<p align="center"><img src="assets/logo.png" width="180" alt="Logo do iTude Agent"></p>

# iTude Agent — vitrine

> **Este repositório é só uma demonstração.** Aqui não há código-fonte, instalador
> nem instruções de uso. O iTude Agent é um projeto pessoal **em desenvolvimento**,
> em sua primeira versão. O código-fonte é privado. As demonstrações abaixo usam
> capturas com conversas e dados fictícios.

O iTude Agent é um assistente de IA para desktop, **local-first**: por padrão
conversa com modelos que rodam na própria máquina pelo Ollama. Provedores de
nuvem são opcionais e só entram quando escolhidos, e cada envio para fora fica
visível na interface.

## Demonstrações rápidas

Os GIFs são sequências de capturas da interface do aplicativo, não gravações ao vivo.

**Pesquisa em um guia de jogo:** seleção de seções, pergunta sobre esquiva, resposta com fonte e painel Observatório.

![Demonstração da pesquisa sobre esquiva em um guia de jogo](demonstracoes/pesquisa-jogo-local.gif)

A pesquisa do aplicativo pode responder com um modelo local do Ollama. **Neste GIF, a interface, a fonte e a resposta são dados de teste simulados; nenhum site foi consultado e nenhum modelo real foi executado.** A demonstração mostra o fluxo visual, não comprova uma execução local real.

**Buscador de vagas:** lista, busca por texto ("dados") e filtro por Belo Horizonte.

![Demonstração da busca e do filtro de vagas](demonstracoes/buscador-vagas.gif)

Os cargos, empresas, notas e links desta demonstração são fictícios. O GIF não executa busca na web nem representa vagas abertas.

**Encaminhar uma tarefa:** da criação do pedido ao cartão na conversa de destino.

![Sequência do encaminhamento de uma tarefa entre conversas](demonstracoes/encaminhar-tarefa.gif)

**Importar uma sessão:** da seleção de conversas do OpenCode à conversa aberta com o Observatório.

![Sequência da importação para uma conversa com o Observatório aberto](demonstracoes/importacao-e-observatorio.gif)

## O que o aplicativo faz

| Recurso | Como funciona |
| --- | --- |
| **Chat local e nuvem opcional** | Usa modelos locais via Ollama. O uso de nuvem depende da escolha do usuário e fica visível na interface. |
| **Anexos** | Extrai texto localmente de PDFs com texto, DOCX, ODT e RTF. |
| **Histórico e memória** | Mantém conversas localmente e atualiza resumos em Markdown sem fazer outra chamada de IA. |
| **Importação e encaminhamento** | Importa sessões de texto do OpenCode e permite encaminhar tarefas entre conversas, com contexto opcional. |
| **Observatório** | Mostra modelo ativo, contexto estimado e consumo de tokens; separa uso local e em nuvem. |
| **Ferramentas sob controle do usuário** | Inclui terminal e controle experimental do navegador, com confirmação a cada ação no navegador. |
| **Revisão de extensões** | Coloca skills de terceiros em quarentena para análise antes da instalação. A análise não é garantia de segurança. |
| **Modo Projeto (em desenvolvimento)** | Trabalha em uma pasta autorizada pelo usuário. Pedidos maiores começam com um plano; aprovar o plano não substitui a confirmação de alterações ou execuções. |
| **Pesquisa em sites públicos** | Organiza páginas por seção, coleta o texto escolhido e responde com fontes usando o Ollama local. O uso de nuvem é opcional e exige autorização explícita por pergunta. |
| **Aba Vagas** | Exibe vagas coletadas, pesquisa por cargo/empresa/cidade e filtra por critérios como BH, remoto, estágio e IA/dados. A busca externa tem controles e progresso próprios; o app não envia candidaturas automaticamente. |
| **Conectores MCP (experimental)** | Oferece prévia de configurações sem ativá-las e uma demonstração separada com dados sintéticos. |

**Tecnologias:** Electron, Node.js, JavaScript, Ollama, Playwright MCP e Markdown.
A suíte automatizada com `node:test` cobre, entre outros fluxos, memória,
anexos, terminal, importação de sessões e controle do navegador.

<p align="center">
  <img src="capturas/observatorio-escuro.png" alt="Conversa importada com o painel Observatório aberto, tema escuro">
</p>

## Observatório

Painel lateral que mostra, em tempo real, o que a conversa está usando:

- **Modelo ativo** e se ele roda localmente ou na nuvem;
- **Contexto estimado** da conversa, em tokens e em percentual da capacidade de referência;
- **Ambiente**: pasta de trabalho, máscara de dados e anexos no rascunho;
- **Consumo do dia**, separado entre uso local e na nuvem. Quando o provedor
  não informa a contagem, o total aparece como estimado.

<p align="center">
  <img src="capturas/observatorio-claro.png" alt="Mesma conversa com o Observatório, tema claro">
</p>

## Tela inicial, nos temas escuro e claro

<p align="center">
  <img src="capturas/tela-inicial-escuro.png" width="49%" alt="Tela inicial, tema escuro">
  <img src="capturas/tela-inicial-claro.png" width="49%" alt="Tela inicial, tema claro">
</p>

## Importação de sessões do OpenCode

Lista as sessões da instalação local do [OpenCode](https://opencode.ai) e permite
marcar até dez para trazer de uma vez. Cada sessão vira uma conversa do iTude,
com as **mensagens de texto** na ordem original. A importação não altera a origem,
não usa modelo nenhum e não duplica o que já foi copiado. Anexos, saídas de
ferramentas e sub-sessões ficam de fora.

<p align="center">
  <img src="capturas/importar-conversas-escuro.png" width="49%" alt="Janela de importação de sessões do OpenCode, tema escuro">
  <img src="capturas/importar-conversas-claro.png" width="49%" alt="Janela de importação de sessões do OpenCode, tema claro">
</p>

## Encaminhar tarefas entre conversas

Uma conversa pode passar uma tarefa para outra: você escolhe o destino, escreve
o pedido e, se quiser, anexa as mensagens recentes como contexto. O envio é
local, e nenhum modelo é acionado até você responder no destino. Lá, a tarefa
aparece como um cartão com as opções de responder, abrir a conversa de origem
ou remover a tarefa.

<p align="center">
  <img src="capturas/encaminhar-tarefa.png" width="49%" alt="Janela para encaminhar uma tarefa a outra conversa">
  <img src="capturas/tarefa-recebida.png" width="49%" alt="Tarefa recebida na conversa de destino">
</p>

## Resumos locais em Markdown

Depois de cada resposta, o iTude atualiza um resumo curto da conversa num arquivo
Markdown na própria máquina, sem fazer outra chamada de IA. O resumo guarda as
interações recentes, não a transcrição inteira, e preserva as anotações pessoais
escritas no arquivo. Os resumos só são consultados por modelos de nuvem se isso
for ativado explicitamente.

## Do começo até aqui

O projeto começou como um desenho de interface e foi virando aplicativo aos poucos.
As telas abaixo ficam como registro dessa evolução. Algumas funções e textos
mudaram desde então.

**1. O primeiro desenho.** Mockup da tela de apresentação, feito antes de existir o aplicativo.

<p align="center">
  <img src="capturas/inicio/01-mockup-apresentacao.png" alt="Mockup da tela de apresentação do iTude Agent">
</p>

**2. A primeira versão do app.** Já com o chat conversando com um modelo local, a
pasta de trabalho no topo e o contador de tokens locais e na nuvem.

<p align="center">
  <img src="capturas/inicio/02-app-v1-inicio.png" width="49%" alt="Tela inicial da primeira versão do aplicativo">
  <img src="capturas/inicio/03-app-v1-protecao-de-dados.png" width="49%" alt="Primeira versão mascarando um e-mail fictício antes de enviar para um modelo de nuvem">
</p>

A proteção de dados veio desde o início: antes de um pedido ir para um modelo de
nuvem, dados pessoais como e-mails são trocados por marcadores e restaurados na
resposta. No exemplo, o endereço é fictício.

**3. Hoje.** Interface refinada, temas claro e escuro, Observatório, importação de
sessões e encaminhamento de tarefas, como nas capturas do começo desta página.

## Princípios

- **Privacidade primeiro**: o padrão é 100% local, e cada envio para a nuvem é visível.
- **Transparência de custo**: contador de tokens por mensagem, conversa e sessão.

## Sobre o código

Esta vitrine não distribui o código-fonte nem o instalador. Se você está
recrutando e quer avaliar o projeto, fale comigo pelo e-mail
[igortude@gmail.com](mailto:igortude@gmail.com) ou pelo
[LinkedIn](https://www.linkedin.com/in/igortude/). O acesso ao código é avaliado
caso a caso e, quando autorizado, concedido de forma privada.

---

© 2026 Igor Tude. Logo e capturas: todos os direitos reservados.
