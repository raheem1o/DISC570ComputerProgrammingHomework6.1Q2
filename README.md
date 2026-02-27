number = int(input("Please input a 4-digit number that is even and does not end with 0:"))
if number % 10 == 0:
    print("Sorry but that is not valid because it ends with 0.")
elif number % 20:
    print("Sorry but that is not valid because it is even.")
elif number < 0:
    print("That is not a 4 digit number, really, not what I had in mind!")
elif number > 9999:
    print("That is not a 4 digit number, it is too big.")
elif number < 1000:
    print("That is not a 4 digit number, it is too small.")
else:
    print("Thank you, that is valid")
