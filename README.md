This program is a Number Guessing Game written in Python. The computer randomly selects a number between 1 and 200, and the player tries to guess it. The game provides hints until the correct number is guessed.

Objective of the Program
Generate a random number.

Ask the user to guess the number.

Give feedback:

"Too low" if the guess is smaller.
"Too high" if the guess is larger.
Continue until the correct number is guessed.

Code Explanation
1. Importing the Random Module
import random
The random module provides functions for generating random values.
Here it is used to generate a random number.
2. Generating a Secret Number
secret_number = random.randint(1, 200)
randint()
Syntax:

random.randint(start, end)
Generates a random integer between start and end.
Both limits are included.
Example:

random.randint(1, 200)
Possible outputs:

15
87
150
200
The generated number is stored in:

secret_number
This is the number the user must guess.

3. Displaying Welcome Messages
print("🎯 Welcome to the Number Guessing Game!")
print("I have chosen a number between 1 and 200.")
These statements display instructions to the player.

Output:

🎯 Welcome to the Number Guessing Game!
I have chosen a number between 1 and 200.
4. Infinite Loop
while True:
Creates an infinite loop.
The game continues asking for guesses until the correct number is entered.
The loop stops only when break is executed.
5. Taking User Input
guess = int(input("Enter your guess: "))
input()
Accepts input from the user.
Input is received as a string.
Example:

Enter your guess: 50
int()
Converts the input string into an integer.
Example:

int("50")
becomes:

50
The value is stored in:

guess
6. Checking if the Guess is Too Low
if guess < secret_number:
    print("Too low! Try again.")
Compares the user's guess with the secret number.
If the guess is smaller:
Output:

Too low! Try again.
Example:

secret_number = 120
guess = 80
Since:

80 < 120
the program prints:

Too low! Try again.
7. Checking if the Guess is Too High
elif guess > secret_number:
    print("Too high! Try again.")
Runs when the guess is greater than the secret number.
Example:

secret_number = 120
guess = 150
Since:

150 > 120
Output:

Too high! Try again.
8. Correct Guess
else:
    print("🎉 Congratulations! You guessed the correct number!")
    break
The else block executes when:

guess == secret_number
Example:

secret_number = 120
guess = 120
Output:

🎉 Congratulations! You guessed the correct number!
break
break
Terminates the while loop.
Ends the game.
