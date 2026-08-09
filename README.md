README - Phone Directory

1. Project Overview

This project implements a phone directory using hash tables. The
directory is divided into 9 tables based on the first digit of the phone
number. Each table contains 20 slots.

2. Data Structures and Design

-   A record structure stores the status, name, phone number and
    address.
-   Nine arrays of records are used as the hash tables.
-   An array of pointers is used to access all nine tables through DB.
-   Linear probing is used to handle collisions.
-   Status bits are used for empty, deleted and occupied slots:
    -   0 - Empty
    -   1 - Deleted
    -   2 - Occupied
-   Deleted records are kept as tombstones so that probing and searching
    are not interrupted.

3. Hashing

The first digit of the phone number determines the table. The remaining
six digits are converted to a number and the hash index is calculated
using:

x % 20

If the calculated position is occupied, linear probing is used to find
another position.

4. Supported Operations

The program supports:

-   Insert
-   Delete
-   Modify
-   Print

Insert: Adds a new record if the phone number does not already exist and
a slot is available.

Delete: Marks the record as deleted using the status bit instead of
physically removing it.

Modify: Supports changing the address and changing the phone number. If
the first digit changes, the record is moved to the corresponding table.
If the first digit remains the same but the hash position changes, the
record is reinserted according to the new hash.

Print: Displays the current contents of all tables. Deleted slots are
shown separately from empty slots.

5. Input Format

Insert Insert <Name> <PhoneNumber> <Address>

Delete Delete <PhoneNumber>

Modify address Modify <OldPhoneNumber> <NewAddress>

Modify phone number
Modify <OldPhoneNumber> <NewPhoneNumber> <NewAddress>

Addresses can contain spaces.

6. Phone Number Validation

The program checks that:

-   The phone number contains exactly 7 digits.
-   All characters are numeric.
-   The first digit is not zero.

7. Files

phoneDirectory.cpp
Source code of the phone directory implementation.

WriteUp for PhoneDirectory.docx
Short write-up describing the design choices and data structures used.

8. Compilation and Execution

Compile the source code using a C++ compiler.

Example:

g++ phoneDirectory.cpp -o phoneDirectory

The program reads commands from input.txt and writes the generated
output to output.txt when these files are present in the same working
directory.

9. Notes

The implementation uses fixed-size hash tables of 20 slots each. Linear
probing and tombstone-based deletion are used to maintain correct
probing sequences after deletion.
