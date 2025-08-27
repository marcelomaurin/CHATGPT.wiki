📖 Projeto TCHATGPT – Componente Lazarus/Free Pascal para OpenAI ChatGPT
🔎 Visão Geral

O TCHATGPT é um componente escrito em Free Pascal/Lazarus, que fornece integração direta com a API OpenAI Chat Completions.
Ele permite enviar perguntas (Question) e receber respostas (Response) de diferentes modelos do ChatGPT, incluindo versões mais recentes como GPT-4.1 e GPT-5.

Este projeto foi desenvolvido para simplificar a comunicação entre aplicações Pascal/Lazarus e os modelos de IA da OpenAI, utilizando HTTP + JSON de forma nativa.

🚀 Funcionalidades

Suporte a múltiplas versões de modelos (gpt-3.5, gpt-4, gpt-4o, gpt-4.1, gpt-5, etc.).

Comunicação direta via TFPHttpClient (sem dependência externa).

Parser JSON com fpjson/jsonparser.

Tratamento automático de mensagens retornadas pela API.

Configuração de token, modelo e prompt de desenvolvedor.

Fácil integração em aplicações Delphi/Lazarus.

📦 Instalação

Adicione o arquivo chatgpt.pas ao seu projeto Lazarus.

Certifique-se de incluir as units necessárias no uses:

uses
  Classes, SysUtils, fpjson, jsonparser,
  fphttpclient, opensslsockets;


Configure o token da OpenAI antes de enviar perguntas:

Chat := TCHATGPT.Create(nil);
Chat.Token := 'SUA_CHAVE_OPENAI';

🛠️ Uso Básico

Exemplo mínimo de como utilizar o componente:

var
  Chat: TCHATGPT;
begin
  Chat := TCHATGPT.Create(nil);
  try
    Chat.TOKEN := 'sk-xxxxxx';        // sua chave da OpenAI
    Chat.Dev   := 'Você é um assistente útil.'; // system prompt opcional

    if Chat.SendQuestion('Qual a capital da França?') then
      Writeln('Resposta: ', Chat.Response)
    else
      Writeln('Erro ao enviar pergunta.');
  finally
    Chat.Free;
  end;
end;

⚙️ Enumeração de Modelos

O tipo TVersionChat permite escolher qual modelo será usado:

type TVersionChat = (
  VCT_GPT35TURBO,   // gpt-3.5-turbo (legado)
  VCT_GPT40,        // gpt-4 (legado)
  VCT_GPT40_TURBO,  // gpt-4-turbo-preview (legado)
  VCT_GPT4o,        // gpt-4o
  VCT_GPTo3_mini,   // gpt-o3-mini
  VCT_GPT41,        // gpt-4.1
  VCT_GPT41_MINI,   // gpt-4.1-mini
  VCT_GPT5          // gpt-5
);


Caso nenhum seja configurado, o padrão será gpt-4.1-mini.

🔧 Métodos Principais
SendQuestion(ASK: String): boolean

Envia a pergunta para o modelo definido e retorna True se obteve resposta.
A resposta estará disponível em Response.

RequestJson(LURL, token, ASK: string): string

Método interno que envia a requisição JSON para a API da OpenAI e devolve o corpo da resposta.

PegaMensagem(const JSON: string): string

Extrai do JSON retornado apenas o conteúdo textual da resposta (choices[0].message.content).

TipoModelo: string

Retorna a string do modelo selecionado ("gpt-4.1", "gpt-5", etc.).

📌 Propriedades

TOKEN → Token da API (obrigatório).

Question → Última pergunta enviada.

Response → Última resposta recebida.

TipoChat → Modelo em uso (TVersionChat).

Dev → Prompt inicial para configurar o comportamento do assistente.

📚 Exemplos Avançados
1. Alterar modelo dinamicamente
Chat.FTipoChat := VCT_GPT5;
Chat.SendQuestion('Explique buracos negros em termos simples.');

2. Usar prompt de desenvolvedor
Chat.Dev := 'Você é um professor de matemática. Explique sempre com exemplos.';
Chat.SendQuestion('Explique derivada de forma simples.');

⚠️ Tratamento de Erros

Caso a requisição falhe, a função SendQuestion retorna False e a propriedade Response pode conter:

{"error":"mensagem de erro"}

📌 Requisitos

Lazarus / Free Pascal 3.2+

Internet ativa (para chamadas online)

Biblioteca OpenSSL instalada (para HTTPS)

📜 Licença

Este projeto é distribuído sob a licença MIT.
Você pode usar, modificar e distribuir livremente, desde que mantenha os créditos do autor.

💡 Dica: No GitHub Wiki, você pode dividir este conteúdo em páginas separadas:

Home → visão geral

Instalação

Uso Básico

Referência da API

Exemplos