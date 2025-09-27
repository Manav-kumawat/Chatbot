Chatbot with LangGraph 🚀

This project is a chatbot built using the LangGraph library. It combines stateful workflows, streaming responses, and persistent storage with a Streamlit-based UI for easy interaction.

✨ Features

Workflow Persistence: Implemented with SqliteSaver to store and resume conversation states.

Streaming Mode (messages): Responses are generated in streaming mode for smoother interactions.

SQLite3 Integration: Full chat history along with metadata is stored, allowing chats to be resumed anytime.

Streamlit UI: Simple web interface to interact with the chatbot and explore stored histories.

Google Generative AI (ChatGoogleGenerativeAI): Backend LLM used for generating responses.

🛠️ Tech Stack

LangGraph – workflow orchestration & persistence

LangChain – message handling

SQLite3 – chat + metadata storage

Streamlit – web UI for chat history browsing

Google Generative AI – language model

🚀 How It Works

User enters queries via the Streamlit UI.

The chatbot generates responses using ChatGoogleGenerativeAI.

Streaming (message mode) ensures real-time response updates.

Conversation state is persisted with SqliteSaver.

Chat history + metadata is stored in SQLite, enabling users to resume old chats.
