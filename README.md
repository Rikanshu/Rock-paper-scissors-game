import random

# Constants and Game Rules
CHOICES = {
    "r": "rock",
    "rock": "rock",  
    "p": "paper",
    "paper": "paper",
    "s": "scissors",
    "scissors": "scissors",  
}

WIN_RULES = {
    "rock": "scissors",      # Rock beats Scissors
    "paper": "rock",         # Paper beats Rock
    "scissors": "paper",     # Scissors beats Paper
}

EMOJIS = {
    "rock": "🪨",
    "paper": "📄",
    "scissors": "✂️",
}


def get_user_choice() -> str:
    """Ask the user for a valid move and normalize shorthand inputs."""
    while True:
        raw_input = input("\nChoose [R]ock, [P]aper, or [S]cissors: ").strip().lower()
        if raw_input in CHOICES:
            return CHOICES[raw_input]
        print("❌ Invalid choice! Type rock (r), paper (p), or scissors (s).")


def determine_winner(user: str, computer: str) -> str:
    """Return 'tie', 'user', or 'computer' based on game rules."""
    if user == computer:
        return "tie"
    if WIN_RULES[user] == computer:
        return "user"
    return "computer"


def ask_replay() -> bool:
    """Ensure the user enters a valid yes/no response."""
    while True:
        answer = input("\nPlay another round? (y/n): ").strip().lower()
        if answer in ["y", "yes"]:
            return True
        if answer in ["n", "no"]:
            return False
        print("❌ Please enter 'y' for yes or 'n' for no.")


def play_game() -> None:
    """Main game loop with scoreboard tracking."""
    scores = {"user": 0, "computer": 0, "ties": 0}

    print("=" * 42)
    print("🎮  WELCOME TO ROCK, PAPER, SCISSORS  🎮")
    print("=" * 42)

    while True:
        user_choice = get_user_choice()
        computer_choice = random.choice(list(WIN_RULES.keys()))

        print(f"\nYou chose:      {user_choice.capitalize()} {EMOJIS[user_choice]}")
        print(f"Computer chose: {computer_choice.capitalize()} {EMOJIS[computer_choice]}")

        winner = determine_winner(user_choice, computer_choice)

        if winner == "tie":
            print("🤝 It's a tie!")
            scores["ties"] += 1
        elif winner == "user":
            print("🎉 You win this round!")
            scores["user"] += 1
        else:
            print("💻 Computer wins this round!")
            scores["computer"] += 1

        print("-" * 42)
        print(f"📊 Scoreboard -> You: {scores['user']} | Computer: {scores['computer']} | Ties: {scores['ties']}")
        print("-" * 42)

        if not ask_replay():
            print("\n" + "=" * 42)
            print("🏆 FINAL MATCH SUMMARY 🏆")
            print(f"You: {scores['user']} | Computer: {scores['computer']} | Ties: {scores['ties']}")
            print("Thanks for playing! Goodbye 👋")
            print("=" * 42)
            break


if __name__ == "__main__":
    play_game()
