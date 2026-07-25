print("Numbers from 1 to 10:")
i = 1
while i <= 10:
    print(i)
    i += 1

# 2. Ask user for a positive integer and print numbers from 1 to that number
try:
    n = int(input("\nEnter a positive integer: "))

    if n > 0:
        print(f"Numbers from 1 to {n}:")
        i = 1
        while i <= n:
            print(i)
            i += 1
    else:
        print("Error: Please enter a positive integer greater than 0.")

except ValueError:
    print("Error: Invalid input. Please enter a valid integer.")
