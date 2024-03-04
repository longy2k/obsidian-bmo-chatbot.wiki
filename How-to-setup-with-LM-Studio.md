1. Go to https://lmstudio.ai/ and download the application based on your operating system.
2. Find some models to download.
3. Go to 'Local Inference Server'.

   <img width="511" alt="Screenshot 2024-01-15 at 6 31 09 PM" src="https://github.com/longy2k/obsidian-bmo-chatbot/assets/40724177/06b54f7b-3429-41a7-aace-f9b2cf10f91b">

   Make sure CORS is on for streaming. Adjust 'Server Port' if needed.

4. Go to Obsidian > BMO Chatbot > OpenAI REST API URL Connection > OPENAI REST API URL and insert the server url (e.g. `http://localhost:1234/v1`). 

NOTICE: System role prompt and max tokens is set to empty by default. You may need to add a system role prompt and a max tokens limit for some LM Studio models to work.