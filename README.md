# AI-Mentor
AI Mentor — Personal Assistant for Teens

AI Mentor is a smart AI assistant designed to help teenagers overcome laziness and procrastination, improve their studies, and develop social skills. It’s not just a chatbot but a real mentor and coach that motivates action, sets daily goals, and supports users on their path to success.

Key Features

Helps break down big tasks into small, manageable steps

Provides concrete advice and micro-tasks to fight procrastination

Explains study topics in simple language

Supports social situations with communication tips and confidence-building

Daily check-ins and progress tracking

Technologies

Python and FastAPI for building the API

Integration with OpenAI GPT-4 for generating responses

Secure storage of API keys using .env files

How to Run

Create a .env file with your OpenAI key:
OPENAI_API_KEY=your_key_here

Install dependencies:
pip install -r requirements.txt

Run the server:
uvicorn main:app --reload

Send requests to the /ask endpoint with your questions

Why It Matters

Many teenagers face challenges with motivation, studying, and socializing. AI Mentor helps not only to gain knowledge but also to change habits, build confidence, and become more effective. This project shows how technology can provide real-life value.
