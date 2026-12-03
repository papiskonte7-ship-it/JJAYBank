# JJAYBank – C++ Banking Management System

**A C++ terminal-based banking application and algorithm performance comparison project.**

JJAYBank is a team project developed for John Jay College's CSCI 377 course. It is designed to manage customer bank accounts while comparing the performance of different searching and sorting algorithms with large amounts of data.

The application loads up to one million synthetic customer accounts from a CSV file. Users can log in, check balances, deposit money, withdraw money, transfer funds, and manage accounts.

One of our main goals was to understand how different algorithms perform as the number of customer accounts increases.

## Key Features

- **Customer management:** Load up to one million customer records from a CSV file.
- **CUNY ID generation:** Assign an 8-digit CUNY ID to customer accounts.
- **Secure-style login:** Log in using an SSN, with digits hidden by asterisks while typing.
- **Banking operations:** Check balances, deposit, withdraw, and transfer money.
- **Account management:** Create and delete accounts.
- **Data persistence:** Save account changes to CSV files.
- **Algorithm comparison:** Measure and compare sorting and searching performance using C++ chrono.

## Algorithms Implemented

### Sorting Algorithms

We compare three algorithms that sort customer accounts by balance, from lowest to highest.

| Algorithm | Time Complexity | Description |
|---|---|---|
| Insertion Sort | O(n²) | Simple sorting method, suitable for smaller datasets. |
| Quick Sort | O(n log n) average | Uses a pivot to divide and sort the data. |
| Radix Sort | O(d × n) | Sorts numeric balances one digit at a time. |

We compare their performance using datasets of:
- 10,000 accounts
- 100,000 accounts
- 1,000,000 accounts

### Searching Algorithms

We compare three ways to find customer accounts using their CUNY ID.

| Algorithm | Time Complexity | Description |
|---|---|---|
| Linear Search | O(n) | Checks accounts one by one. |
| Binary Search | O(log n) | Repeatedly divides a sorted list in half. |
| Hash Table | O(1) average | Uses a hash table for fast account lookup. |

Binary search requires data sorted by CUNY ID, while the hash table requires additional memory and setup time.

## Performance Results

Our experiments showed the following general results:

- **Insertion Sort:** Became too slow as the dataset increased.
- **Quick Sort:** Performed well with datasets up to 100,000 accounts.
- **Radix Sort:** Was the fastest sorting method in our one-million-account test.
- **Hash Table:** Provided the fastest average account lookup.
- **Linear Search:** Was the slowest searching method.

These results helped us understand how algorithm complexity affects performance with larger datasets.

## Project Structure

The project is organized into several main parts:

1. **Data Generation:** A separate Python script generates one million synthetic customer records.
2. **Loading Module:** Reads customer information from CSV files and loads accounts into memory.
3. **Sorting Module:** Implements insertion sort, quicksort, and radix sort.
4. **Search Module:** Implements linear search, binary search, and hash table lookup.
5. **Account Management Module:** Handles login, deposits, withdrawals, transfers, account creation, and deletion.
6. **Menu and Timing:** Provides the terminal interface and measures algorithm execution times using the C++ chrono library.

## Technologies Used

- C++
- Python (synthetic data generation)
- CSV file handling
- Data Structures
- Searching and Sorting Algorithms
- Hash Tables
- C++ Chrono Library
- Visual Studio / Visual Studio Code
- Git and GitHub

## What I Learned

Through this project, I gained practical experience working with C++, file handling, data structures, and algorithm performance.

I learned how to implement and compare different searching and sorting algorithms, work with large datasets, and understand why choosing the right algorithm matters.

I also gained experience building banking operations such as deposits, withdrawals, transfers, and account management.

## Project Information

**Course:** CSCI 377 – John Jay College

**Project Type:** Team Project

**Programming Language:** C++

**Repository:** [JJAYBank on GitHub](https://github.com/papiskonte7-ship-it/JJAYBank)

---

*Note: This project uses synthetic customer data for educational and testing purposes.*
