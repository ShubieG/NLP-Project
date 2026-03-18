# Unit 6 - Natural Language Processing Project

## Introduction

Natural language processing (NLP) is used in many apps and devices to interact with users and make meaning of text to determine how to respond, find information, or to create new text. Your goal is to use natural language processing techniques to identify structure, patterns, and meaning in a text to have conversations with a user, execute commands, perform manipulations on the text, or generate new text.

## Requirements

Use your knowledge of object-oriented programming, ArrayLists, the String class, and algorithms to create a program that uses natural language processing techniques:

- **Create at least two ArrayLists** – Create at least two ArrayLists to store the data used in your program, such as data from text files or entered by the user.
- **Implement one or more algorithms** – Implement one or more algorithms that use loops and conditionals to find or manipulate elements in an ArrayList or String object.
- **Use methods in the String class** - Use one or more methods in the String class in your program, such as to divide text into sentences or phrases.
- **Use at least one natural language processing technique** – Use a natural language processing technique to process, analyze, and/or generate text.
- **Document your code** – Use comments to explain the purpose of the methods and code segments and note any preconditions and postconditions.

## UML Diagram

Put an image of your UML Diagram here. Upload the image of your UML Diagram to your repository, then use the Markdown syntax to insert your image here. Make sure your image file name is one word, otherwise it might not properly get displayed on this README.

![UML Diagram for my project](NLPUMLDiagram.png)

## Video

Record a short video of your project to display here on your README. You can do this by:

- Screen record your project running on Code.org.
- Upload that recording to YouTube.
- Take a thumbnail for your image.
- Upload the thumbnail image to your repo.
- Use the following markdown code:

[![Thumbnail for my projet](nameOfThumbnail.png)](youtube-URL-here)

## Project Description

This program is a spell checker that analyzes a sentence entered by the user to find misspelled words. It uses a text file containing thousands of correctly spelled words as a dictionary to compare against the user’s input. The program processes the sentence by breaking it into individual words and checking each one. The user interacts with the program by typing a sentence, and the program outputs any words that are not found in the dictionary.

## NLP Techniques

his project uses a basic natural language processing technique called spell checking. The checkSpelling() method processes the sentence by analyzing each character and building words, while the checkWord() method compares each word to the dictionary. Basically these methods work together to find which word exists in the list of correctly spelled words. This technique is necessary because it allows the program to get the text inputed by the user and identify which words are spelled incorrectly.
