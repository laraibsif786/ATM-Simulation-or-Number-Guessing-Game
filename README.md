# ATM-Simulation-or-Number-Guessing-Game
Python programming

Task 3: Number Guessing Game

Write a program to have the computer randomly select a number between 1 and
100, and then prompt the player to guess the number. The program should give
hints if the guess is too high or too low. Allow the user to specify the minimum and
maximum values for the number range before the game starts. This gives the player
more control over the difficulty level. Implement a feature that limits the number
of guesses a player can make. If the player runs out of attempts, the game should
end, and the correct number should be revealed. Add a feature that keeps track of
the fewest attempts it took to guess the number correctly. The program should
display this "best score" at the end of each game.
import random

def number_guessing_game():
    print("🎯 Welcome to the Number Guessing Game!")
    best_score = None  # Track the best score
    
    while True:
        # Ask user for range
        try:
            min_val = int(input("\nEnter the minimum number: "))
            max_val = int(input("Enter the maximum number: "))
            
            if min_val >= max_val:
                print("⚠ Minimum must be less than maximum. Try again!")
                continue
        except ValueError:
            print("⚠ Please enter valid numbers!")
            continue

        # Generate random number
        secret_number = random.randint(min_val, max_val)
        attempts_allowed = int((max_val - min_val) * 0.3) + 5  # Dynamic attempts based on range
        attempts_left = attempts_allowed
        
        print(f"\nI have chosen a number between {min_val} and {max_val}.")
        print(f"You have {attempts_allowed} attempts to guess it!")

        attempts_taken = 0
        
        # Game loop
        while attempts_left > 0:
            try:
                guess = int(input(f"\nEnter your guess ({attempts_left} attempts left): "))
            except ValueError:
                print("⚠ Please enter a valid number!")
                continue
            
            attempts_taken += 1
            attempts_left -= 1
            
            if guess == secret_number:
                print(f"🎉 Congratulations! You guessed the number in {attempts_taken} attempts!")
                
                # Update best score
                if best_score is None or attempts_taken < best_score:
                    best_score = attempts_taken
                    print("🏆 New Best Score!")
                else:
                    print(f"🔥 Your best score so far is {best_score} attempts.")
                break
            elif guess < secret_number:
                print("📉 Too low!")
            else:
                print("📈 Too high!")
        
        if attempts_left == 0 and guess != secret_number:
            print(f"\n❌ Out of attempts! The correct number was {secret_number}.")
            if best_score:
                print(f"🔥 Your best score so far is {best_score} attempts.")
        
        # Ask to play again
        play_again = input("\nDo you want to play again? (yes/no): ").strip().lower()
        if play_again != 'yes':
            print("\nThanks for playing! Goodbye!")
            break

# Run the game
number_guessing_game()
Task 4: ATM Simulation The ATM Simulation project is a practical and engaging exercise where you create a simple ATM system. The system allows users to check their balance, deposit money, and withdraw funds. This project introduces basic Object-Oriented Programming (OOP) concepts by encapsulating the ATM's logic within a class and handling user interactions through a controller class. Users can deposit, withdraw and check balance
class ATM:
    def __init__(self, initial_balance=0):
        self.__balance = initial_balance  # Encapsulated balance

    def check_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            return True, f"✅ Deposited {amount}. New Balance: {self.__balance}"
        else:
            return False, "❌ Deposit amount must be positive."

    def withdraw(self, amount):
        if amount <= 0:
            return False, "❌ Withdrawal amount must be positive."
        elif amount > self.__balance:
            return False, "❌ Insufficient funds."
        else:
            self.__balance -= amount
            return True, f"✅ Withdrawn {amount}. New Balance: {self.__balance}"


class ATMController:
    def __init__(self):
        self.atm = ATM(1000)  # Default starting balance

    def run(self):
        print("💳 Welcome to the ATM Simulation!")
        while True:
            print("\n--- MENU ---")
            print("1. Check Balance")
            print("2. Deposit Money")
            print("3. Withdraw Money")
            print("4. Exit")
            
            choice = input("Choose an option (1-4): ").strip()
            
            if choice == '1':
                print(f"💰 Your Balance: {self.atm.check_balance()}")
            
            elif choice == '2':
                try:
                    amount = float(input("Enter amount to deposit: "))
                    success, message = self.atm.deposit(amount)
                    print(message)
                except ValueError:
                    print("⚠ Invalid amount.")
            
            elif choice == '3':
                try:
                    amount = float(input("Enter amount to withdraw: "))
                    success, message = self.atm.withdraw(amount)
                    print(message)
                except ValueError:
                    print("⚠ Invalid amount.")
            
            elif choice == '4':
                print("👋 Thank you for using the ATM. Goodbye!")
                break
            else:
                print("⚠ Invalid choice. Please select from 1 to 4.")


# Run the ATM simulation
if __name__ == "__main__":
    controller = ATMController()
    controller.run()
