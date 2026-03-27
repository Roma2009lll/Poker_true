Poker Hand Evaluator & Simulator
A C++ console-based application that simulates a poker game logic. It handles deck creation, card shuffling, and uses a sophisticated algorithm to evaluate and compare poker hands between a player and a computer opponent.

🚀 Features
Standard Deck Management: Generates a full 52-card deck using Suit and Rank enumerations.

True Randomization: Utilizes std::mt19937 (Mersenne Twister) and random_device for high-quality deck shuffling.

Complex Hand Evaluation: Automatically identifies 10 different hand tiers, from High Card to Royal Flush.

Tie-Breaking Logic: Implements deep comparison rules, including checking for higher pairs, triplets, or high-card "kickers" when both players have the same hand rank.

Memory Management: Demonstrates manual memory handling with dynamic object allocation and cleanup to prevent leaks.

🛠 Tech Stack
Language: C++11 (or higher)

Concepts: Object-Oriented Programming (OOP), Operator Overloading, STL Containers (vector, map), and Lambda expressions for custom sorting.

🎴 Hand Rankings Supported
The system evaluates hands in the following order of priority:

Royal Flush

Straight Flush

Four of a Kind

Full House

Flush

Straight

Three of a Kind

Two Pair

Pair

High Card

📖 How to Run
Compile the code:
Use any C++ compiler (like G++):

Bash
g++ -o poker_game main.cpp
Run the executable:

Bash
./poker_game
Gameplay: Follow the on-screen prompts. Type any character to start a round or stop to exit the game.

📝 Future Improvements
Implement "Ace-low" straights (A, 2, 3, 4, 5).

Transition from raw pointers to std::unique_ptr for safer memory management.

Expand the logic to support a full Texas Hold'em betting cycle.
