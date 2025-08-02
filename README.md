
# 🧠 Deployable AI Chatbot Demo

This chatbot uses FastAPI and OpenAI GPT to respond to user input in a simple web interface.

## 🚀 How to Deploy

### 🔹 Run Locally
1. Install dependencies:
   pip install -r requirements.txt

2. Set your OpenAI API Key:
   export OPENAI_API_KEY=your_key_here

3. Start the server:
   uvicorn app:app --reload

4. Open index.html in your browser.

### 🔹 Deploy on Replit or Hugging Face Spaces
- Use the provided `.replit` and `Procfile`
- Set environment variable `OPENAI_API_KEY`
