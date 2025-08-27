📖 Project TCHATGPT – Lazarus/Free Pascal Component for OpenAI ChatGPT
🔎 Overview

TCHATGPT is a component written in Free Pascal/Lazarus, providing direct integration with the OpenAI Chat Completions API.
It allows you to send questions (Question) and receive answers (Response) from different ChatGPT models, including the latest ones such as GPT-4.1 and GPT-5.

This project was developed to simplify communication between Pascal/Lazarus applications and OpenAI’s AI models, using HTTP + JSON natively.

🚀 Features

Support for multiple model versions (gpt-3.5, gpt-4, gpt-4o, gpt-4.1, gpt-5, etc.).

Direct communication using TFPHttpClient (no external dependencies).

JSON parsing with fpjson/jsonparser.

Automatic handling of messages returned by the API.

Configuration of token, model, and developer/system prompt.

Easy integration into Delphi/Lazarus applications.

📦 Installation

Add the chatgpt.pas file to your Lazarus project.

Make sure you include the required units in the uses clause:

uses
  Classes, SysUtils, fpjson, jsonparser,
  fphttpclient, opensslsockets;


Set the OpenAI API token before sending questions:

Chat := TCHATGPT.Create(nil);
Chat.Token := 'YOUR_OPENAI_KEY';

🛠️ Basic Usage

Minimal example of how to use the component:

var
  Chat: TCHATGPT;
begin
  Chat := TCHATGPT.Create(nil);
  try
    Chat.TOKEN := 'sk-xxxxxx';        // your OpenAI key
    Chat.Dev   := 'You are a helpful assistant.'; // optional system prompt

    if Chat.SendQuestion('What is the capital of France?') then
      Writeln('Answer: ', Chat.Response)
    else
      Writeln('Error sending question.');
  finally
    Chat.Free;
  end;
end;

⚙️ Model Enumeration

The TVersionChat type allows you to select which model to use:

type TVersionChat = (
  VCT_GPT35TURBO,   // gpt-3.5-turbo (legacy)
  VCT_GPT40,        // gpt-4 (legacy)
  VCT_GPT40_TURBO,  // gpt-4-turbo-preview (legacy)
  VCT_GPT4o,        // gpt-4o
  VCT_GPTo3_mini,   // gpt-o3-mini
  VCT_GPT41,        // gpt-4.1
  VCT_GPT41_MINI,   // gpt-4.1-mini
  VCT_GPT5          // gpt-5
);


If no model is set, the default is gpt-4.1-mini.

🔧 Main Methods
SendQuestion(ASK: String): boolean

Sends the question to the selected model and returns True if a response is received.
The answer will be available in Response.

RequestJson(LURL, token, ASK: string): string

Internal method that sends the JSON request to OpenAI’s API and returns the response body.

PegaMensagem(const JSON: string): string

Extracts from the JSON response only the textual content (choices[0].message.content).

TipoModelo: string

Returns the string representation of the selected model ("gpt-4.1", "gpt-5", etc.).

📌 Properties

TOKEN → API token (required).

Question → Last question sent.

Response → Last response received.

TipoChat → Model in use (TVersionChat).

Dev → Initial system/developer prompt for assistant configuration.

📚 Advanced Examples
1. Change model dynamically
Chat.FTipoChat := VCT_GPT5;
Chat.SendQuestion('Explain black holes in simple terms.');

2. Use system prompt
Chat.Dev := 'You are a math teacher. Always explain with examples.';
Chat.SendQuestion('Explain derivatives in simple terms.');

⚠️ Error Handling

If the request fails, the function SendQuestion returns False, and the Response property may contain:

{"error":"error message"}

📌 Requirements

Lazarus / Free Pascal 3.2+

Active internet connection (for online calls)

OpenSSL libraries installed (for HTTPS)

📜 License

This project is distributed under the MIT License.
You may freely use, modify, and distribute it, provided proper credit is given to the author.

💡 Tip: On GitHub Wiki, you can split this into multiple pages:

Home → overview

Installation

Basic Usage

API Reference

Examples