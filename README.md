# Rule-Based Chatbot Example

def chatbot_response(user_input):
    # Convert input to lowercase for easy matching
    user_input = user_input.lower()

    # Rule-based responses
    if "hello" in user_input or "hi" in user_input:
        return "Hello! How can I help you today?"

    elif "how are you" in user_input:
        return "I'm just a bot, but I'm doing great! Thanks for asking."

    elif "your name" in user_input:
        return "I'm a simple rule-based chatbot."

    elif "bye" in user_input:
        return "Goodbye! Have a great day!"

    elif "help" in user_input:
        return "I can respond to greetings, tell you my name, or say goodbye."

    else:
        return "I'm sorry, I don't understand that. Can you try rephrasing?"

# Main loop
print("Chatbot is ready! Type 'bye' to exit.\n")
while True:
    user_input = input("You: ")
    response = chatbot_response(user_input)
    print("Bot:", response)
    
    if "bye" in user_input.lower():
        break
