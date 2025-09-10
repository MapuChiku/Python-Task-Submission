## 📘 Python Coding Interview Kit -- Task Submission

### 🔹 Basic Coding & Logic

1. Write a Python program to check if a number is even or odd.  

num = int(input("Enter a number: "))
if num % 2 == 0:
    print(f"{num} is Even")
else:
    print(f"{num} is Odd")


2. Write a function to reverse a string.  

def reverse_string(s):
    return s[::-1]

print(reverse_string("hello"))

3. How do you find the largest number in a list?  

numbers = [3, 7, 2, 9, 5]
print("Largest number:", max(numbers))

4. Write a program to calculate the factorial of a number.  

fact = 1
n = 5
for i in range(1, n+1): fact *= i
print(fact)

5. Write a function to check if a string is a palindrome.  

s = "madam"
print(s == s[::-1])

6. Write a program to generate Fibonacci series up to n terms.  

n = int(input("Enter number of terms: "))
a, b = 0, 1
for _ in range(n):
    print(a, end=" ")
    a, b = b, a + b

7. How do you swap two variables without using a third variable?  

a, b = 5, 10
a, b = b, a
print("a =", a, "b =", b)

8. Write a program to count vowels in a string.  

def count_vowels(s):
    vowels = "aeiouAEIOU"
    count = sum(1 for char in s if char in vowels)
    return count

print(count_vowels("Hello World"))

9. Write a function to check if a number is prime.  

def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

print(is_prime(7))  # True
print(is_prime(10)) # False

10. Write a program to print the multiplication table of a number.  

num = int(input("Enter a number: "))
for i in range(1, 11):
    print(f"{num} x {i} = {num * i}")

---------------------------------------------------------------------------------------------------------------

### 🔹 Lists, Tuples, and Dictionaries

11. Write a program to remove duplicates from a list. 

my_list = [1, 2, 2, 3, 4, 4, 5]
unique_list = list(set(my_list))
print(unique_list)

12. How do you sort a list without using the built-in `sort()` function?  

my_list = [5, 2, 9, 1, 7]

for i in range(len(my_list)):
    for j in range(i + 1, len(my_list)):
        if my_list[i] > my_list[j]:
            my_list[i], my_list[j] = my_list[j], my_list[i]

print(my_list)

13. Write a function to merge two dictionaries.  

dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

merged = {**dict1, **dict2}
print(merged)

14. How do you find the frequency of elements in a list?  

my_list = [1, 2, 2, 3, 3, 3, 4]

freq = {}
for item in my_list:
    freq[item] = freq.get(item, 0) + 1

print(freq)

15. Write a program to convert a list of tuples into a dictionary.  

list_of_tuples = [('a', 1), ('b', 2), ('c', 3)]
my_dict = dict(list_of_tuples)
print(my_dict)

16. Write a function to flatten a nested list.  

nested = [[1, 2], [3, 4], [5]]

flat = [item for sublist in nested for item in sublist]
print(flat)

17. How do you reverse a list using slicing?  

my_list = [1, 2, 3, 4, 5]
print(my_list[::-1])

18. Write a program to find the common elements between two lists.  

list1 = [1, 2, 3, 4]
list2 = [3, 4, 5, 6]

common = list(set(list1) & set(list2))
print(common)

19. How do you check if a key exists in a dictionary?  

my_dict = {'a': 1, 'b': 2}

if 'a' in my_dict:
    print("Key exists")
else:
    print("Key not found")

20. Write a program to sum all values in a dictionary.

my_dict = {'a': 10, 'b': 20, 'c': 30}
print(sum(my_dict.values()))

----------------------------------------------------------------------------------------------------------------------

### 🔹 Strings & Manipulation

21. Write a program to count the number of words in a string.  

def count_words(s):
    return len(s.split())

print(count_words("Hello world this is Python"))

22. How do you remove punctuation from a string?  

import string

def remove_punctuation(s):
    return s.translate(str.maketrans("", "", string.punctuation))

print(remove_punctuation("Hello!!!, how are you???"))

23. Write a function to capitalize the first letter of each word.  

def capitalize_words(s):
    return s.title()

print(capitalize_words("hello world python programming"))

24. How do you find the longest word in a sentence?  

def longest_word(sentence):
    words = sentence.split()
    return max(words, key=len)

print(longest_word("Python programming is interesting"))

25. Write a program to check if two strings are anagrams.  

def are_anagrams(s1, s2):
    return sorted(s1.lower()) == sorted(s2.lower())

print(are_anagrams("listen", "silent"))
print(are_anagrams("hello", "world"))

26. Write a function to compress a string using run-length encoding.  

def run_length_encoding(s):
    result = ""
    i = 0
    while i < len(s):
        count = 1
        while i + 1 < len(s) and s[i] == s[i + 1]:
            count += 1
            i += 1
        result += s[i] + str(count)
        i += 1
    return result

print(run_length_encoding("aaabbccccd"))


27. How do you remove spaces from a string?  

def remove_spaces(s):
    return s.replace(" ", "")

print(remove_spaces("Hello World Python"))

28. Write a program to find duplicate characters in a string.  

def find_duplicates(s):
    duplicates = {}
    for char in s:
        if s.count(char) > 1:
            duplicates[char] = s.count(char)
    return duplicates

print(find_duplicates("programming"))

29. How do you replace all vowels in a string with a specific character?  

def replace_vowels(s, ch):
    vowels = "aeiouAEIOU"
    for v in vowels:
        s = s.replace(v, ch)
    return s

print(replace_vowels("Hello World", "*"))

30. Write a function to count uppercase and lowercase letters.

def count_case(s):
    upper = sum(1 for c in s if c.isupper())
    lower = sum(1 for c in s if c.islower())
    return upper, lower

print(count_case("Hello World PYTHON"))

--------------------------------------------------------------------------------------------------------------------------------

### 🔹 Loops, Conditions & Recursion

31. Write a program to print numbers from 1 to 100 using a loop.  

for i in range(1, 101):
    print(i)

32. Write a recursive function to calculate the sum of digits of a number.  

def sum_digits(n):
    if n == 0:
        return 0
    return n % 10 + sum_digits(n // 10)

print(sum_digits(1234))  # 10

33. How do you use `break` and `continue` in loops?  

for i in range(1, 10):
    if i == 5:
        break   # stops loop when i = 5
    if i == 3:
        continue  # skips 3
    print(i)

34. Write a program to print a pyramid pattern using `*`.  

n = 5
for i in range(1, n+1):
    print(" "*(n-i) + "*"* (2*i-1))

35. Write a function to calculate the GCD of two numbers.  

def gcd(a, b):
    while b != 0:
        a, b = b, a % b
    return a

print(gcd(12, 18))  # 6

36. Write a program to check if a number is an Armstrong number.  

n = 153
s = sum(int(d)**3 for d in str(n))
if s == n:
    print("Armstrong")
else:
    print("Not Armstrong")

37. How do you find the second largest number in a list?  

nums = [10, 20, 4, 45, 99]
nums.sort()
print(nums[-2])   # 45

38. Write a program to count the number of digits in an integer.  

n = 12345
print(len(str(n)))  # 5

39. Write a function to convert decimal to binary.  

def dec_to_bin(n):
    return bin(n)[2:]

print(dec_to_bin(10))  # 1010

40. Write a program to find the sum of all even numbers in a list.  

nums = [1, 2, 3, 4, 5, 6]
print(sum(i for i in nums if i % 2 == 0))  # 12

--------------------------------------------------------------------------------------------------------------------------------

### 🔹 File Handling & Miscellaneous

41. Write a program to read a file and count the number of lines.  

with open("file.txt", "r") as f:
    lines = f.readlines()
    print("Number of lines:", len(lines))

42. How do you write a list of strings to a file?  

lines = ["Hello\n", "World\n", "Python\n"]
with open("file.txt", "w") as f:
    f.writelines(lines)

43. Write a program to find the most frequent word in a text file.  

from collections import Counter

with open("file.txt", "r") as f:
    words = f.read().split()
    freq = Counter(words)
    print("Most frequent word:", freq.most_common(1)[0])

44. How do you append data to an existing file?  

with open("file.txt", "a") as f:
    f.write("This is new data\n")

45. Write a program to copy contents from one file to another.  

with open("file1.txt", "r") as f1, open("file2.txt", "w") as f2:
    f2.write(f1.read())

46. How do you handle exceptions while reading a file?  

try:
    with open("file.txt", "r") as f:
        print(f.read())
except FileNotFoundError:
    print("File not found!")

47. Write a function to check if a file exists.  

import os
print(os.path.exists("file.txt"))

48. How do you remove blank lines from a file?  

with open("file.txt", "r") as f:
    lines = f.readlines()

with open("file.txt", "w") as f:
    for line in lines:
        if line.strip():
            f.write(line)

49. Write a program to merge multiple text files into one.  

files = ["f1.txt", "f2.txt", "f3.txt"]
with open("merged.txt", "w") as outfile:
    for name in files:
        with open(name, "r") as infile:
            outfile.write(infile.read() + "\n")

50. How do you read a CSV file and print its contents?

import csv

with open("data.csv", "r") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)


-------------------------------------------------------------------------------------------------------------------------------
