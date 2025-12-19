# Super Market Billing System with File Handling

A simple console-based supermarket billing system built in C++ that manages inventory and generates bills with file handling capabilities.

## Project Overview

This is a billing management system designed for supermarkets to:
- Add items to the inventory with their rates and quantities
- Generate bills by selecting items and quantities
- Maintain persistent data using file handling
- Calculate the total amount for each transaction

## Features

- **Add Items**: Add new items to the inventory with their rate and quantity
- **Generate Bills**: Create bills by selecting items and purchasing quantities
- **File Persistence**: All data is stored in a file (`Bill.txt`) that persists between sessions
- **Inventory Management**: Automatically deducts sold quantities from inventory
- **Bill Calculation**: Automatically calculates the total amount for the purchase
- **User-Friendly Interface**: Simple menu-driven console interface

## System Architecture

### Class Structure

**Bill Class**:
- `Item`: Name of the product
- `Rate`: Price per unit
- `Quantity`: Number of units available/sold

### Core Functions

1. **addItem(Bill b)**: Allows users to add new items to the inventory
   - Takes item name, rate, and quantity as input
   - Saves data to `Bill.txt` file

2. **printBill()**: Generates bills for customers
   - Searches for items in inventory
   - Deducts sold quantities
   - Calculates the total amount
   - Updates the file with remaining inventory

3. **main()**: Main menu with three options
   - Add Item
   - Print Bill
   - Exit

## How to Use

1. **Compile the Program**:
   ```bash
   g++ "Billing System.cpp" -o BillingSystem.exe
   ```

2. **Run the Program**:
   ```bash
   BillingSystem.exe
   ```

3. **Main Menu Options**:
   - Press `1` to add new items to inventory
   - Press `2` to generate a bill (buy items)
   - Press `3` to exit the program

4. **Adding Items**:
   - Enter the item name
   - Enter the rate (price per unit)
   - Enter the quantity available
   - Choose to add more items or close

5. **Generating Bills**:
   - Enter the item name you want to buy
   - Enter the quantity you want to purchase
   - The system will calculate the amount and deduct from inventory
   - At the end, it displays the total bill amount

## File Handling

- **Bill.txt**: Stores all items with their rates and quantities
- **Bill Temp.txt**: Temporary file used during bill processing
- Data is automatically updated whenever a purchase is made

## Requirements

- C++ Compiler (g++, clang, or MSVC)
- Windows OS (uses `windows.h` for `Sleep()` function)
- File system access to store bills

## Note

- The file path is hardcoded to `D:/Bill.txt`. You may need to modify this path based on your system configuration.
- The program uses Windows-specific functions (`Sleep()`, `system("cls")`), so it's primarily designed for Windows.

## Future Enhancements

- Add password protection for admin functions
- Implement discount and tax calculations
- Add product categories
- Create a graphical user interface (GUI)
- Support for multiple bill files
- Cross-platform compatibility
