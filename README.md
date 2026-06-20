#  Basic Chatbot 

##  Project Description
This project is a simple rule-based chatbot created using Python.  
The chatbot interacts with the user through text input and responds with predefined answers based on the user’s message.

It is designed as a beginner-level project to understand how basic chatbot systems work using simple programming logic.



##  Objective
The main objective of this project is to:
- Build a simple interactive chatbot
- Understand how user input is processed
- Learn the use of conditional statements in real applications



##  How It Works
1. The program starts and displays a message that the chatbot is active.
2. It takes input from the user continuously.
3. The input is converted into lowercase to avoid case sensitivity issues.
4. The chatbot checks the input and responds accordingly:
   - "hello" → responds with a greeting
   - "how are you" → responds with a friendly message
   - "bye" → ends the conversation
   - any other input → shows default response
5. The loop continues until the user types "bye"



##  Concepts Used
- if-elif-else conditions
- functions in Python
- while loop
- input() and print() functions
- string handling (lower(), strip())


##  How to Run the Project

### Step 1:
Make sure Python is installed in your system.

### Step 2:
Open terminal or command prompt in the project folder.

### Step 3:
Run the following command:
 - python chatbot.py


##  Sample Output

You: hello  
Bot: Hi! How can I help you?

You: how are you  
Bot: I'm fine, thanks! What about you?

You: random text  
Bot: Sorry, I didn't understand that.

You: bye  
Bot: Goodbye! Have a nice day .

##  Project Structure

CodeAlpha_Chatbot
│── chatbot.py
│── README.md
│── screenshots
    ├── exit.png
    ├── hello.png
    ├── how_are_you.png
    ├── start.png



##  Note
This is a basic chatbot project made for learning purposes.