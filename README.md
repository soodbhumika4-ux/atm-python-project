# atm-python-project
balance = 1000
pin = "1234"

entered_pin = input("Enter your PIN: ")

if entered_pin == pin:
    while True:
        print("\n1. Check Balance")
        print("2. Deposit")
        print("3. Withdraw")
        print("4. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            print("Balance:", balance)

        elif choice == "2":
            amount = int(input("Enter amount: "))
            balance += amount
            print("Deposited Successfully")

        elif choice == "3":
            amount = int(input("Enter amount: "))
            if amount <= balance:
                balance -= amount
                print("Withdraw Successful")
            else:
                print("Insufficient Balance")

        elif choice == "4":
            print("Thank you!")
            break

        else:
            print("Invalid choice")

else:
    print("Wrong PIN")
