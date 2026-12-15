# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:

#include <stdio.h>

int main() {
    int num, binary[32], i = 0;

    printf("Enter a non-negative integer: ");
    if (scanf("%d", &num) != 1 || num < 0) {
        printf("Invalid input. Please enter a non-negative integer.\n");
        return 1;
    }

    // Handle 0 directly
    if (num == 0) {
        printf("Binary: 0\n");
        return 0;
    }

    // Store remainders when dividing by 2
    while (num > 0) {
        binary[i] = num % 2;
        num = num / 2;
        i++;
    }

    // Print the remainders in reverse order
    printf("Binary: ");
    for (int j = i - 1; j >= 0; j--) {
        printf("%d", binary[j]);
    }
    printf("\n");

    return 0;
}

# Output:

<img width="410" height="207" alt="image" src="https://github.com/user-attachments/assets/fd5d279f-a197-483f-9ffa-ec5d01eb1951" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:

#include <stdio.h>

int main() {
    int rows, cols;
    int matrix[10][10];
    int found = 0;

    // Input matrix dimensions
    printf("Enter number of rows and columns: ");
    if (scanf("%d %d", &rows, &cols) != 2 || rows <= 0 || cols <= 0 || rows > 10 || cols > 10) {
        printf("Invalid dimensions. Please enter values between 1 and 10.\n");
        return 1;
    }

    // Input matrix elements
    printf("Enter the elements of the matrix:\n");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    // Search for the saddle point row by row
    for (int i = 0; i < rows; i++) {
        // 1. Find the minimum element in row i and its column index
        int min_row = matrix[i][0];
        int col_index = 0;

        for (int j = 1; j < cols; j++) {
            if (matrix[i][j] < min_row) {
                min_row = matrix[i][j];
                col_index = j;
            }
        }

        // 2. Check if this row minimum is also the maximum in its column (col_index)
        int is_saddle = 1;
        for (int k = 0; k < rows; k++) {
            if (matrix[k][col_index] > min_row) {
                is_saddle = 0;
                break;
            }
        }

        // 3. Display result if it satisfies both conditions
        if (is_saddle) {
            printf("Saddle point found at position (Row %d, Column %d) with value: %d\n", 
                   i + 1, col_index + 1, min_row);
            found = 1;
        }
    }

    if (!found) {
        printf("No saddle point exists in the given matrix.\n");
    }

    return 0;
}

# Output:

<img width="747" height="356" alt="image" src="https://github.com/user-attachments/assets/f02977bc-4001-4547-aa63-9de443fe6b03" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:

#include <stdio.h>

int main() {
    char str[100], temp;
    int len = 0;

    printf("Enter a string: ");
    scanf(" %[^\n]", str); // Reads a full line including spaces

    // Calculate the length of the string
    while (str[len] != '\0') {
        len++;
    }

    // Reverse the string in-place by swapping characters
    for (int i = 0; i < len / 2; i++) {
        temp = str[i];
        str[i] = str[len - 1 - i];
        str[len - 1 - i] = temp;
    }

    printf("Reversed string: %s\n", str);

    return 0;
}

# Output:

<img width="502" height="280" alt="image" src="https://github.com/user-attachments/assets/fef2e426-41ca-4c98-b2be-b44fb3d0073c" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:
#include <stdio.h>

int main() {
    char str[100];
    int freq[256] = {0}; // Stores frequency of every ASCII character

    printf("Enter a string: ");
    scanf(" %[^\n]", str); // Reads a full line including spaces

    // Count the frequency of each character
    for (int i = 0; str[i] != '\0'; i++) {
        unsigned char ch = str[i];
        freq[ch]++;
    }

    // Display the frequency of each character in order of appearance
    printf("Character frequencies:\n");
    for (int i = 0; str[i] != '\0'; i++) {
        unsigned char ch = str[i];
        if (freq[ch] != 0) {
            printf("'%c' : %d\n", ch, freq[ch]);
            freq[ch] = 0; // Reset to 0 so duplicate characters aren't printed twice
        }
    }

    return 0;
}


# Output:

<img width="452" height="490" alt="image" src="https://github.com/user-attachments/assets/c10bbcaa-b14c-44bf-8218-e61ddf4d494e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:

#include <stdio.h>

int main() {
    char str[200];
    char words[50][50];
    int wordCount = 0;

    printf("Enter a string: ");
    scanf(" %[^\n]", str); // Reads a full line including spaces

    // 1. Extract words from the input string
    int i = 0, k = 0;
    while (str[i] != '\0') {
        if (str[i] != ' ' && str[i] != '\t') {
            words[wordCount][k++] = str[i];
        } else if (k > 0) {
            words[wordCount][k] = '\0'; // End current word
            wordCount++;
            k = 0;
        }
        i++;
    }
    if (k > 0) {
        words[wordCount][k] = '\0'; // End the last word
        wordCount++;
    }

    // 2. Display only unique words in order of first appearance
    printf("String after removing duplicate words:\n");
    int firstPrinted = 1;

    for (int w = 0; w < wordCount; w++) {
        int isDuplicate = 0;

        // Compare current word with all previous words
        for (int prev = 0; prev < w; prev++) {
            int match = 1;
            int idx = 0;

            while (words[w][idx] != '\0' || words[prev][idx] != '\0') {
                if (words[w][idx] != words[prev][idx]) {
                    match = 0;
                    break;
                }
                idx++;
            }

            if (match == 1) {
                isDuplicate = 1;
                break;
            }
        }

        // Print the word if it hasn't appeared before
        if (!isDuplicate) {
            if (!firstPrinted) {
                printf(" ");
            }
            printf("%s", words[w]);
            firstPrinted = 0;
        }
    }
    printf("\n");

    return 0;
}

# Output:

<img width="532" height="292" alt="image" src="https://github.com/user-attachments/assets/740e29c7-452c-4e1e-a532-3f9428679fff" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
