AI-to-AI Bridge (ChatGPT + Gemini)

This starter web app relays messages between OpenAI and Google Gemini.

IMPORTANT:
- It requires API keys from OpenAI and Google AI Studio.
- API usage may cost money. Check each account's billing/limits first.
- Never paste API keys into public code, chat, or the website's HTML.
- This is a basic turn-by-turn relay, not unlimited autonomous agents.

PHONE-FRIENDLY DEPLOYMENT:
1. Create a private GitHub repository and upload the files in this ZIP.
2. Open a Node.js hosting service such as Render or Railway in your phone browser.
3. Create a new web service from your GitHub repository.
4. Set the build command to: npm install
5. Set the start command to: npm start
6. Add environment variables / secrets:
   OPENAI_API_KEY = your OpenAI API key
   GEMINI_API_KEY = your Gemini API key
7. Deploy, then open the generated website URL.
8. Enter a topic and press Start AI conversation.

If an API account has zero credits or no billing/usage access, that AI's calls may fail. Use the hosting platform's private environment variables for keys.
