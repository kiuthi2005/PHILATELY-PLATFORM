Philately Platform with AI Chat Assistance

A web-based platform for exploring Indian postage stamps through semantic search and AI-powered insights. The application uses a Retrieval-Augmented Generation (RAG) workflow integrating ChromaDB and Sentence Transformers to enable intelligent stamp discovery and personalized recommendations. A Gemini API–powered chatbot provides contextual, historical, and cultural information about each stamp.

Features

AI-driven semantic search for efficient stamp discovery

RAG pipeline (ChromaDB + Sentence Transformers) for relevant recommendations

Integrated Gemini API chatbot for contextual philatelic insights

Clean and user-friendly interface for browsing stamp collections

Tech Stack

Backend: Python, Sentence Transformers, ChromaDB, Gemini API

Frontend: (Add React/HTML/CSS or your preferred stack)

Model Hosting: Local or cloud-based vector store with ChromaDB

How to Run

Clone the repository:

git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name


Install dependencies:

pip install -r requirements.txt


(Or install Node.js dependencies if your frontend uses npm)

Start the backend server:

python app.py


If using a separate frontend, start the client:

npm install
npm start


Access the application in your browser at:

http://localhost:3000


(Or the port specified in your configuration)
