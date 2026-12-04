<p align="center"><img src="assets/logo.png" width="180" alt="Logo do iTude Agent"></p>

# iTude Agent — vitrine

> **Este repositório é só uma demonstração.** Aqui não há código-fonte, instalador
> nem instruções de uso. O iTude Agent é um projeto pessoal **em desenvolvimento**,
> feito para uso próprio, e o código não está disponível. As capturas usam
> conversas e dados fictícios.

O iTude Agent é um assistente de IA para desktop, **local-first**: por padrão
conversa com modelos que rodam na própria máquina pelo Ollama. Provedores de
nuvem são opcionais e só entram quando escolhidos, e cada envio para fora fica
visível na interface.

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

## Importação de sessões do OpenCode

Lista as sessões da instalação local do [OpenCode](https://opencode.ai) e permite
marcar até dez para trazer de uma vez. Cada sessão vira uma conversa do iTude,
com as **mensagens de texto** na ordem original. A importação não altera a origem,
não usa modelo nenhum e não duplica o que já foi copiado. Anexos, saídas de
ferramentas e sub-sessões ficam de fora.

<p align="center">
  <img src="capturas/importar-conversas-claro.png" alt="Janela de importação de sessões do OpenCode, tema claro">
</p>

## Resumos locais em Markdown

Depois de cada resposta, o iTude atualiza um resumo curto da conversa num arquivo
Markdown na própria máquina, sem fazer outra chamada de IA. O resumo guarda as
interações recentes, não a transcrição inteira, e preserva as anotações pessoais
escritas no arquivo. Os resumos só são consultados por modelos de nuvem se isso
for ativado explicitamente.

## Tela inicial

<p align="center">
  <img src="capturas/tela-inicial-escuro.png" alt="Tela inicial com atalhos de começo e Observatório, tema escuro">
</p>

## Princípios

- **Privacidade primeiro**: o padrão é 100% local, e cada envio para a nuvem é visível.
- **Transparência de custo**: contador de tokens por mensagem, conversa e sessão.

## Sobre o código

O código não está público. Quem tiver interesse no projeto pode falar comigo
pelo e-mail igortude@gmail.com.

---

© 2026 Igor Tude. Logo e capturas: todos os direitos reservados.
