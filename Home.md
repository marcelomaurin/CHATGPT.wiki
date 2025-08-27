O TCHATGPT é um componente feito em Lazarus/Free Pascal para conversar com a IA da OpenAI (ChatGPT).

Ele funciona assim:

Você coloca o token da OpenAI (sua chave de acesso).

Escreve uma pergunta.

O componente manda essa pergunta pela internet para a API da OpenAI.

A OpenAI devolve a resposta, que fica disponível no componente.

Além disso:

Você pode escolher qual modelo usar (ex.: GPT-3.5, GPT-4, GPT-5).

Pode configurar um prompt inicial para dizer como a IA deve se comportar (ex.: “você é um professor de matemática”).

Ele cuida de todo o trabalho técnico de enviar e receber os dados em JSON.

Na prática, você só precisa criar o componente, passar o token, mandar a pergunta e ler a resposta.
