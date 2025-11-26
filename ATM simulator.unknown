class ATM:
    def __init__(self):
        self.pin = "1234"
        self.balance = 1000
        self.attempts = 0
        self.max_attempts = 3

    def authenticate(self):
        while self.attempts < self.max_attempts:
            pin = input("Enter your PIN: ")
            if pin == self.pin:
                print("Login successful!")
                return True
            else:
                self.attempts += 1
                remaining_attempts = self.max_attempts - self.attempts
                print(f"Invalid PIN. You have {remaining_attempts} attempts left.")
        print("Account locked. Maximum attempts exceeded.")
        return False

    def check_balance(self):
        print(f"Your current balance is: ${self.balance}")

    def withdraw(self):
        try:
            amount = float(input("Enter the amount to withdraw: $"))
            if amount > 0 and amount <= self.balance:
                self.balance -= amount
                print(f"Withdrew ${amount}. Your new balance is: ${self.balance}")
            elif amount > self.balance:
                print("Insufficient funds.")
            else:
                print("Invalid amount. Please enter a positive number.")
        except ValueError:
            print("Error: Invalid input. Please enter a number.")

    def deposit(self):
        try:
            amount = float(input("Enter the amount to deposit: $"))
            if amount > 0:
                self.balance += amount
                print(f"Deposited ${amount}. Your new balance is: ${self.balance}")
            else:
                print("Invalid amount. Please enter a positive number.")
        except ValueError:
            print("Error: Invalid input. Please enter a number.")

    def run(self):
        if self.authenticate():
            while True:
                print("\nATM Menu:")
                print("1. Check Balance")
                print("2. Withdraw Money")
                print("3. Deposit Money")
                print("4. Exit")
                choice = input("Enter your choice: ")
                if choice == "1":
                    self.check_balance()
                elif choice == "2":
                    self.withdraw()
                elif choice == "3":
                    self.deposit()
                elif choice == "4":
                    print("Goodbye!")
                    break
                else:
                    print("Invalid choice. Please try again.")

def main():
    atm = ATM()
    atm.run()

if __name__ == "__main__":
    main()


In this ATM simulator:
