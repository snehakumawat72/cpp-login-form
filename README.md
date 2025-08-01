# C++ Login System

A simple yet functional console-based authentication system built in C++ that provides user registration, login, and password recovery functionality.

## Features

- **User Registration**: Create new accounts with username, email, and password
- **User Login**: Secure login system with username and password verification
- **Password Recovery**: Retrieve forgotten passwords using username and email verification
- **File-based Storage**: User data is stored in a local text file (`loginData.txt`)
- **Interactive Menu**: Easy-to-use console interface with menu-driven options

## How It Works

1. **Sign Up**: New users can register by providing username, email, and password
2. **Login**: Existing users can log in using their credentials
3. **Forgot Password**: Users can recover their password by providing username and email
4. **Data Storage**: All user information is stored in `loginData.txt` file in a delimited format

## Technologies Used

- C++ Programming Language
- File I/O Operations (fstream)
- Object-Oriented Programming (Classes)

## How to Run

1. Compile the program: `g++ login.cpp -o login`
2. Run the executable: `./login` (Linux/Mac) or `login.exe` (Windows)
3. Follow the on-screen menu options

## Project Structure

- `login.cpp` - Main source code file containing the authentication logic
- `README.md` - Project documentation
- `loginData.txt` - User data storage file (created automatically)

## Menu Options

When you run the program, you'll see:
```
1- Login
2- Sign-Up
3- Forgot Password
4- Exit
```

## Note

This is a basic implementation for educational purposes. For production use, consider implementing proper password encryption and database storage.

## Author

Created by [snehakumawat72](https://github.com/snehakumawat72)
