# Password-strength-
def find_password():
    """Function to get and validate password from user"""
    x = int(input("Enter a password: "))
    my_tuple = (1, 2, 3, 4, 6)
    return x

# Validate that password is positive 
for i in range(1, 10):
    # range generates all positive integers from 1 to 9
    pass  # You can add validation logic here if needed

# Get password from user
password = find_password()
print("The given password:", password)

# Get even password
for i in range(1, 10):
    even_password = int(input("Enter an even password: "))
    
    # Check if the password is even
    if even_password % 2 == 0:
        print("The password works! It's even.")
        break
    else:
        print("Error: Password must be even. Try again.")

# Optional: Database of common passwords to check against
common_passwords = [123456, 1234, 12345678, 111111, 123123, 1234567]

def check_password_strength(pwd):
    """Check if password is too common"""
    if pwd in common_passwords:
        print("Warning: This is a commonly used password!")
        return False
    else:
        print("Password is not in common passwords list.")
        return True 
