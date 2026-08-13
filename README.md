I built a Retrieval-Augmented Generation (RAG) chatbot using Dify Chatflow.

The chatbot is designed to answer questions in the persona of Lee Kuan Yew and uses a dedicated knowledge base containing material about his speeches, memoirs, leadership principles, governance, education, economics, and geopolitics.

The workflow is:

User Input → Knowledge Retrieval → LLM (GPT-5) → Answer

The Knowledge Retrieval node retrieves relevant passages from the indexed knowledge base before the LLM generates a response. The system prompt instructs the model to remain in character, use first-person responses, prioritize retrieved knowledge, and avoid inventing unsupported opinions or quotations.

I also added a conversation opener and suggested questions covering leadership, corruption, meritocracy, education, geopolitics, and nation building.

During testing, the chatbot successfully answered questions about topics represented in the knowledge base. I also tested an out-of-scope topic such as ChatGPT, and the chatbot acknowledged that the available sources did not contain enough information rather than inventing a historical opinion.

Demo: https://udify.app/chat/aI5B1w48T9SPxH6G,  
