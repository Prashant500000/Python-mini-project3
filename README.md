 Few  operations (features + steps).

 1. User Name Input
The program asks for the user’s name:

name = input("swagat h, enter your name : ")
This is used later for greeting the user personally.

 2. Time-Based Greeting System
The program checks current system time:

presentHour = datetime.datetime.now().hour
Based on hour, it prints a greeting:
5–11 → Good morning
11–17 → Good afternoon
17–20 → Good evening
Others → Good night
 This makes the chatbot feel dynamic and time-aware.

 3. Welcome Message
Displays chatbot introduction:

print("Namaste! Welcome to your chatBot")
Tells user how to interact and exit.

4. Predefined Knowledge Base (Dictionary)
A dictionary stores chatbot answers:

responses = { ... }
It supports:
hello
how are you
who are you
motivate me
happy
function kya hote hai
 This is the chatbot’s “memory”.

 5. Response Function (Core Logic)
Function: getResponseBot(userQuestion)

Converts input to lowercase:

userQuestion = userQuestion.lower()
How it works:
It checks if any keyword exists in user input
If match found → returns response

If no match → returns default message:

I am not able to tell that yet...

This is rule-based matching system.

 6. Continuous Chat Loop

Infinite loop keeps chatbot running:

while True:
Inside loop:
Takes user question
Generates reply
Prints response

 7. Exit Condition

If user types "bye", chatbot stops:

if "bye" in userInput.lower():
    break

✔ This is the termination condition.
