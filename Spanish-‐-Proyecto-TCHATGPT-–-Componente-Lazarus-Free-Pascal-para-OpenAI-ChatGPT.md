📖 Proyecto TCHATGPT – Componente Lazarus/Free Pascal para OpenAI ChatGPT
🔎 Visión General

TCHATGPT es un componente escrito en Free Pascal/Lazarus, que proporciona integración directa con la API de Chat Completions de OpenAI.
Permite enviar preguntas (Question) y recibir respuestas (Response) de distintos modelos de ChatGPT, incluyendo los más recientes como GPT-4.1 y GPT-5.

Este proyecto fue desarrollado para simplificar la comunicación entre aplicaciones Pascal/Lazarus y los modelos de IA de OpenAI, utilizando de forma nativa HTTP + JSON.

🚀 Características

Soporte para múltiples versiones de modelos (gpt-3.5, gpt-4, gpt-4o, gpt-4.1, gpt-5, etc.).

Comunicación directa mediante TFPHttpClient (sin dependencias externas).

Análisis JSON con fpjson/jsonparser.

Manejo automático de mensajes devueltos por la API.

Configuración de token, modelo y prompt del desarrollador/sistema.

Fácil integración en aplicaciones Delphi/Lazarus.

📦 Instalación

Agrega el archivo chatgpt.pas a tu proyecto Lazarus.

Asegúrate de incluir las units necesarias en el uses:

uses
  Classes, SysUtils, fpjson, jsonparser,
  fphttpclient, opensslsockets;


Configura el token de OpenAI antes de enviar preguntas:

Chat := TCHATGPT.Create(nil);
Chat.Token := 'TU_API_KEY_OPENAI';

🛠️ Uso Básico

Ejemplo mínimo de cómo utilizar el componente:

var
  Chat: TCHATGPT;
begin
  Chat := TCHATGPT.Create(nil);
  try
    Chat.TOKEN := 'sk-xxxxxx';        // tu clave de OpenAI
    Chat.Dev   := 'Eres un asistente útil.'; // prompt opcional del sistema

    if Chat.SendQuestion('¿Cuál es la capital de Francia?') then
      Writeln('Respuesta: ', Chat.Response)
    else
      Writeln('Error al enviar la pregunta.');
  finally
    Chat.Free;
  end;
end;

⚙️ Enumeración de Modelos

El tipo TVersionChat permite elegir qué modelo usar:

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


Si no se configura ningún modelo, el valor por defecto será gpt-4.1-mini.

🔧 Métodos Principales
SendQuestion(ASK: String): boolean

Envía la pregunta al modelo seleccionado y devuelve True si se recibe respuesta.
La respuesta estará disponible en Response.

RequestJson(LURL, token, ASK: string): string

Método interno que envía la petición JSON a la API de OpenAI y devuelve el cuerpo de la respuesta.

PegaMensagem(const JSON: string): string

Extrae del JSON de respuesta únicamente el contenido de texto (choices[0].message.content).

TipoModelo: string

Devuelve la representación en cadena del modelo seleccionado ("gpt-4.1", "gpt-5", etc.).

📌 Propiedades

TOKEN → Token de la API (obligatorio).

Question → Última pregunta enviada.

Response → Última respuesta recibida.

TipoChat → Modelo en uso (TVersionChat).

Dev → Prompt inicial para configurar el comportamiento del asistente.

📚 Ejemplos Avanzados
1. Cambiar el modelo dinámicamente
Chat.FTipoChat := VCT_GPT5;
Chat.SendQuestion('Explica los agujeros negros en términos simples.');

2. Usar prompt del sistema
Chat.Dev := 'Eres un profesor de matemáticas. Explica siempre con ejemplos.';
Chat.SendQuestion('Explica la derivada de forma sencilla.');

⚠️ Manejo de Errores

Si la petición falla, la función SendQuestion devuelve False, y la propiedad Response puede contener:

{"error":"mensaje de error"}

📌 Requisitos

Lazarus / Free Pascal 3.2+

Conexión a internet activa (para llamadas en línea)

Librerías OpenSSL instaladas (para HTTPS)

📜 Licencia

Este proyecto se distribuye bajo la licencia MIT.
Puedes usarlo, modificarlo y distribuirlo libremente, siempre que mantengas los créditos del autor.

💡 Consejo: En el Wiki de GitHub, puedes dividir este contenido en varias páginas:

Home → visión general

Instalación

Uso Básico

Referencia de la API

Ejemplos