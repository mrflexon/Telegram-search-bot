# Telegram-search-bot
import os
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes
import openai
import requests

# Get API keys from environment
TELEGRAM_TOKEN = os.getenv("8761208418:AAGRJtCQVgzDKbRycveNa63ekeaQIWJhnWw")
OPENAI_API_KEY = os.getenv("AIzaSyD5PYkThqWzyq2uhPjeTKDNce27f2c25V0")

openai.api_key = OPENAI_API_KEY

# Start command
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "👋 Hi! I'm your AI Search Bot.\n"
        "Send me any question and I'll search & respond!\n\n"
        "Commands:\n"
        "/start - Start\n"
        "/help - Help\n"
        "/search [query] - Search the web"
    )

# Help command
async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Just send any message and I'll respond with AI!\n\n"
        "Try:\n"
        "- Ask me anything\n"
        "- /search [topic]\n"
        "- Get instant answers"
    )

# Search function
async def search_web(query):
    try:
        url = f"https://api.duckduckgo.com/?q={query}&format=json"
        response = requests.get(url)
        data = response.json()
        return data.get('AbstractText', 'No results found')
    except:
        return "Search failed"

# Handle all messages
async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_message = update.message.text
    
    # Show typing indicator
    await update.message.chat.send_action("typing")
    
    try:
        # Get AI response
        response = openai.ChatCompletion.create(
            model="gpt-3.5-turbo",
            messages=[{"role": "user", "content": user_message}],
            max_tokens=500
        )
        
        ai_response = response['choices'] ['message'] ['content']
        await update.message.reply_text(ai_response)
    
    except Exception as e:
        await update.message.reply_text(f"❌ Error: {str(e)}")

# Search command
async def search_command(update: Update, context
