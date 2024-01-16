## How to setup Ollama:
Insert Ollama's default url: `http://localhost:11434` into OLLAMA REST API URL

No additional server required.

## How to setup Ollama to stream text

CORS policy: 
> Access to fetch at 'http://localhost:11434/api/tags' from origin 'app://obsidian.md' has been blocked by CORS policy:
> Response to preflight request doesn't pass access control check: No 'Access-Control-Allow-Origin' header is present on the requested
> resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.


To bypass the CORS policy, please copy and paste this in your terminal:

`OLLAMA_ORIGINS=* OLLAMA_HOST=127.0.0.1:11435 ollama serve`

You may change `127.0.0.1:11435` to your desired URL or `11435` to your desired port.

This will allow you to run a separate server that will bypass the CORS policy within Obsidian.

Once the server is running, go to the BMO Chatbot settings and insert `http://127.0.0.1:11435` or `http://localhost:11435` into OLLAMA REST API URL.

Turn stream toggle on.

In the "Model" dropdown, select any model that you downloaded with [Ollama](https://ollama.ai).