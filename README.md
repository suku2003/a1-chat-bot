The Rule-Based AI Chatbot is a web-based application developed using HTML, CSS, and JavaScript that simulates human-like conversations through predefined rules. Unlike AI-powered chatbots that require APIs or machine learning models, this chatbot works fully offline, making it lightweight, fast, and accessible.

The chatbot follows a keyword-matching approach: when the user enters a message, the system scans it for specific keywords and responds with the appropriate predefined reply. For example, it can handle:

Greetings → (“hi”, “hello” ,"how are you" )

Time queries → displays the current system time

Date queries → shows the current date

Weather queries → responds with a generic weather message (since no API is used)

Farewells → (“bye”)

If the input does not match any existing rule, the chatbot responds with a default message such as “I'm not sure how to respond to that.🤔” This makes the system simple but reliable, and new rules can easily be added by extending the JavaScript logic.
