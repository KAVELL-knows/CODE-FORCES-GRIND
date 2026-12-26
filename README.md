# CODE-FORCES-GRIND
All the problems I did lol


04/08/2026
To set up a 3 x 3 matrix
with 3 rows and 3 columns
grid = [input(),input(),input()]
that creates something like this
(0,0) (0,1) (0,2)
(1,0) (1,1) (1,2)
(2,0) (2,1) (2,2)

to print one of the keys type print("g[0][1]")

05/08/2026
To repeat tasks in Python 
just do 
for _ in range(x)
It is not specified in this case, so it just goes on x times
          


06/08/2026
1 Learned how to create code to test for a prime number.
It works on the principle that by finding the square root of a number, since multiplication works in pairs, one number must be smaller than the root:

if x < 2: #prime numbers are greater than 1
        return False
    for i in range(2, int(x**0.5)+1):   
        if x % i == 0:   
            return False                
    return True           


2  The start value is inclusive, and the stop value is exclusive 
   When working with a range, for example, if I wanted to check numbers from 2 to 5
   I would do for i in range(2, 6)

3  .append creates an array in which all numbers are just added on, not replaced.

4. To have more than one input in the same line, you can do 
x, y = map(int, input("Enter two numbers: ").split())

NB: to do more than one input for words on the same line
x, y = input("Enter two words: ").split()


07/08/2026
learnt that if I wanted to print l10z
I would have to do l + 10 + z
NB: l*10*z would print llllllllll*z (Python does not multiply string by string)

len(word) would give 4
Nb len[4] is wrong

Let's say we did x = word and want to know what the first and last letters were
first_letter = x[0]
last_letter = x[-1]

08/08/2026
y = area // 2     #it should round down if 9/2    NB // round down  but / give the decimal 

09/08/2026
1.
y = list(map(int, input().split()))
list() is taking the results from map() and putting them into a list,
So it allows me to input 10 8 6 4 2
and saves it as y =[10, 8, 6, 4, 2]

2.
y.sort(reverse=True)
It goes through a list/array named y and sorts it in descending order.

y.sort()
It goes through a list/array named y and sorts it in ascending order.

eg 
y =[10, 8, 6, 4, 2]
y.sort()
print(y)
output would be [2, 4, 6, 8, 10]

to get rid of the [..]
print(*y) would output 2 4 6 8 10

3.
Always remember index notation with an array, so [2, 4, 6, 8, 10]
2 is the 0 position
10 is the 4th position

4. To go through each number within an array
   for num in y:
   print(num)


11/08/26
to get an absolute number/modulus, so abs
so abs(-1) = 1

12/08/2026

if I wanted to separate input by + rather than split, I can use .split('+')

int converts each item entered into an integer so that it can be sorted by .sort
then map(str, s) takes the numbers and converts them back into text [1, 2, 3] ---> ['1', '2', '3']
'+'.join puts a + between each number  printed 
NB: .join() works directly on a map object without needing to convert it into a list
However, usually to print something mapped we need to list it, so print((list(map(str, s))))
print'+'.join(list(map(str, s))) is also correct

13/08/2026

Suppose you want to count the number of A's in the word AAPLE
x = input()
countA = 0 
for char in x:        
    if char == 'A':         
        countA = countA + 1
print("CountA")


15/08/2026
The code for identifying odd numbers in a list

odd = [i for i in x if i % 2 == 1]

alternaitvely odd = [i for i in x if i % 2 != 0]

#important note
# / is for float, so it expects a decimal (ie input was float)
# % is for MOD
# // is for dividing integers ( ie your input was integers)


16/08/2026
    str(y) changes the integer to a string
    len checks how many digits/ characters are in the code
    set() keeps unique values so 
    y = 1998 
    str(y) = "1998"
    len(str(y)) = 4
    set(str(y)) = 1,9,8   # gets rid of repeating value; if it were 999, I would just be 9
    len(set(str(y))) = 3
    we want only to run the code if the 2 lengths remain the same


How to join strings
n = input
x = input()
first_half = list(map(int, x[:n]))
this is going to the first half of th string and counts n times
eg 2421 = 24 
it then uses list to create [2, 4]

all(first_half[i] < second_half[i] for i in range(n))
all checks to make sure EVERY STATEMENT IS TRUE; if one statement is false, the if statement fails. 



#HOW TO SUBSETS
p = set(str(w))
z = {'I', 'O', 'S', 'H', 'Z', 'X', 'N'}
if p.issubset(z)


17/08/2026
How to do capitalization
This code just takes the first letter, makes it capital, and makes all other letters lowercase
word = input().capitalize()
print(word)

#How to  make only the first letter capital and leave everything else the same
word = list(input())
word[0] = word[0].upper()  Saves the uppercase letter
print("".join(word))       Converts the list back to a normal word

19/08/2026
1. Always remember we are doing if statements to look for all scenarios, including if > < and = 

2. How to get the ASII value for some letter

s = input()
for i in range(len(s)):
    letter_value = ord(s[i])

3. If we want to do upper and lower
In Python, .upper() and .lower() are string methods.
This means they are specifically designed to look at a sequence of text characters and change their casing.

If we want to use upper or lower, we need to have a STRING, so input can be a LIST 


20/08/2026
Code to check for a word if the forward spelling is equal to the backward spelling

s = input()
t = input()
if s == t[::-1]:
    print("YES")
else:
    print("NO")

HOW TO READ A WORD BACKWARDS
word = "python"
reversed_word = word[::-1]

    
23/08/2026
list: say you had a list of people = [2, 0,4, 6, 1]

and you wanted to check if 1 was in that list
you can do 
if 1 in people
          xyz          
Notice 1 isn't in ""


24/08/2026
On Python 3, when working with whole numbers, it's  better to use // to divide  

If we wanted to do 1000000, Python might see that as 1000000..000004444, and so when we divide, our answer is wrong. Instead, use // so it's rounded 

2.
In a for loop, if we are going through items and want to compare like
people = []
for i in range(n):
if people[i] == people[i+1]

we can get an out-of-range error. To solve this, we do 
for i in range(n-1):
if people[i] == people[i+1]

3. enumerate -  lets you loop through a list while keeping track of both the item and its index (position) at the same time
friends = ["Alice", "Bob", "Charlie"]

for index, name in enumerate(friends):
    print(index, name)
 Output:
 0 Alice
 1 Bob
 2 Charlie


25/08/2026
How to join lists
say i had
even = [2 4 68 10]
odd = [ 1 3 5 7 9]

To combine them, just add them 
combine = even + odd 


26/08/2026
HOW TO SET UP SETS
p = input()
sub = set(p)
print(p)
letters = {'H', 'Q', '9'}
if sub & letters:
    print("YES")
else:
    print("NO")

BASICALLY, SETS MUST BE IN {}       {} is called set or dictionary 
So input is usually given in a string, but we must convert the string into a {}


To do this, we use the set() feature
so set(input())
We also have a set that we can create ourselves    {'H', 'I,' '9'}
so check if one is a subset of the other, we can use 
intersect 
intersect is & 
if letter intersect p 

27/08/2026
Let's say I had a string like WUBIWUBWUBWUBAMWUBWUBHAPPY
and I wanted to change all the WUB to spaces
use .replace()
x = input().upper().replace("WUB", " ").split()
y = " ".join(x)
print(y)


28/08/2026
import sys
data = sys.stdin.read().split()  #reads everything from the input at once. 
                                     #splits everything wherever there's whitespace.
    
if not data:
        return              #if nothing is input then lead data empty 
        
n = int(data[0])        #the data was read and list as alist so T is just to get the number in the list 
    results = []
    for i in range(1, n + 1):  #looping through the list, starting from the second number
        x = int(data[i])
        count2 = 0
        count3 = 0  
        while x % 2 == 0:
            count2 += 1
            x //= 2           
        while x % 3 == 0: #THIS IS PRIME FACTORIZATION 
            count3 += 1
            x //= 3
        if x > 1 or count2 > count3:
            results.append("-1") 
        else:
            y = (2 * count3) - count2
            results.append(str(y)) 
    print('\n'.join(results))


if __name__ == '__main__':
    solve()

29/08/2026
INTERESTING WAY TO THINK
WE WANT TO GET AS LARGE A NUMBER AS POSSIBLE BY EITHER REMOVING THE SECOND-TO-LAST OR LAST NUMBER 
n = int(input())
if n > 0:
    print(n)
else: 
    n = abs(n)
    p = n // 10 
    q = ((n // 100) *10) + (n % 10)
    if p < q: 
        print(-1 * p)
    else:
        print(-1 * q)

30/08/2026
HOW DO WE SHIFT THE KEYS ON THE EYBAORD BY 1 POSITION DEPENDING ON LEFT OR RIGHT

import sys
if __name__ == '__main__':
    x = []
    n = sys.stdin.readline().strip()
    text = sys.stdin.readline().strip()
    keyboard = "qwertyuiopasdfghjkl;zxcvbnm,./"
    if n == 'R':
        shift = -1 
    else:
        shift = 1
    for char in text:
        current_index = keyboard.index(char)
        x.append(keyboard[current_index + shift])    
    print("".join(x))

.index()

fruits = ["apple", "banana", "cherry", "banana"]
position = fruits.index("banana")
print(position)  # Output: 1



n = int(input())                  #THIS IS CALLED INTEGER 
m = int(input())
adj = []                          #THIS IS A LIST
noun = []
for i in range(n):
    x = input().capitalize()      #This is a string
    adj.append(x)                 #ADDED a STRING TO A LIST 
for i in range(m):
    y = input().lower()
    noun.append(y)
for i in adj:                    # 'i' becomes the current STRING inside the 'adj' list
    for j in noun:
        print(f"{i} as {j}")   {} PRINTS THE ACTUAL WORD


31/08/2026
THINKING LIKE A PROGRAMMER 

we have so many numbers

3 6 9 
and we want to check if they follow AP... therefore, they must have a common difference. If it's not, we can adjust one of the numbers by multiplying by a positive integer. 

To solve this, we must realize

x - y == y - z 
x + z == 2y

so     (x + z) % (2 * y) == 0

2. SINCE M MUST BE POSITIVE, THEN
2y - z = mx

(2 * y - z) > 0 and (2 * y - z) % x == 0:
(2 * y - x) > 0 and (2 * y - x) % z == 0:

03/08/2026
Let's say you had a string
so n = input()
n = 101010110
zero = s.count('0')
ones = s.count('1')

Use count to count the number of 1s and 0s

2.
ALTERNATIVE SOLUTION
THIS IS AN ALTERNATIVE WAY TO ADD NUMBERS TO A LIST RATHER THAN CREATE A LIST AND APPEND + JOIN 
n = int(input())
for i in range(n):
    x = input()
    y = input()
    z = ""
    for i in range(len(x)):
        if a[i] == b[i]:
            z += "0"
        else:
            z += "1"
    print(z)


04/08/2026
Here is an alternative way of inputting a value

import sys
phrase = sys.stdin.readline().strip('\r\n')


CODE WORTH LEARNING WHEN IT COMES TO KEYPADS AND STRINGS


CCC '08 J3 - GPS Text Entry
import sys
list = {
    'X': {
        "A": 0, "B": 1, "C": 2, "D": 3, "E": 4, "F": 5,
        "G": 0, "H": 1, "I": 2, "J": 3, "K": 4, "L": 5,
        "M": 0, "N": 1, "O": 2, "P": 3, "Q": 4, "R": 5,
        "S": 0, "T": 1, "U": 2, "V": 3, "W": 4, "X": 5,
        "Y": 0, "Z": 1, " ": 2, "-": 3, ".": 4, "enter": 5
    },
    'Y': {
        "A": 0, "B": 0, "C": 0, "D": 0, "E": 0, "F": 0,
        "G": 1, "H": 1, "I": 1, "J": 1, "K": 1, "L": 1,
        "M": 2, "N": 2, "O": 2, "P": 2, "Q": 2, "R": 2, 
        "S": 3, "T": 3, "U": 3, "V": 3, "W": 3, "X": 3,
        "Y": 4, "Z": 4, " ": 4, "-": 4, ".": 4, "enter": 4
    }
}
route = 0 
phrase = sys.stdin.readline().strip('\r\n')

prev_x = 0
prev_y = 0

for char in phrase:
    x = list['X'][char]
    y = list['Y'][char]
    route = route +  abs(x - prev_x) + abs(y - prev_y)
    prev_x = x
    prev_y = y

x_enter = list['X']["enter"]
y_enter = list['Y']["enter"]
route = route + abs(x_enter - prev_x) + abs(y_enter - prev_y)
print(route)


07/09/2026
HOW TO COUNT ON A STRING
n = int(input())
s = input()
count0 = s.count('0')
count1 = s.count('1')
if count1 <= count0:
    y = n -(count1 * 2)
else:
    y = n - (count0 * 2)
print(y)




08/09/2026

Here is a method of doing True and False in while statements


possible = True
for i in range(n - 2, -1, -1):
while x[i] >= x[i+1] and x[i] > 0:
          x[i] //= 2
          count += 1
if x[i] >= x[i+1]:
          possible = False
          break
if possible:  # If the switch is still True (YES)
print(count)
else:         # If the switch was flipped to False (NO)
print(-1)


09/09/2026

in the index notation the list itself is saved from 

index 1 and above. 
x = list(input().split())[1:]

11/09/2026
This code print the unqie letters if {a, b , c, a, b, c} is enterred.


s = input().strip("{}")

so you input a string and in this string you take all the letters and inputs except {} so that would be { and } 
if you didnt want it to have ab c it would be .strip(abcd)

if s == "":
    print(0)
else:
    y = s.split(", ")       (s.split(", ")): Splits by the comma and the space together.
    unique = set(y)
    print(len(unique))

SECOND PROBLEM

CHECKS FOR INTEGERS

if (i**0.5).is_integer():
          count += 1
print(count)



16/09/2026
HOW TO DO FACTORIALS IN PYTHON

To do factorial, start by importing math

then the factorial function is just math.factorial(n)

So, if we wanted to find the factorial of the number n 

the answer would be 

import math
math.factorial(n)


Alternatively, to find the factorial manually, we can just do 


#manual code for the factorial 
n = int(input())
result = 1
for i in range(1, n+1):
    result = result * i 
print(result)


18/09/2026
nums = []
new_list [5, 6, 7, 5, 4, 5]
nums[:] = new_list
print(nums)

The output would be [5, 6, 7, 5, 4, 5]

The reason is num[:] = new_list takes all the values from the new list and puts them into nums 


20/09/2026
This is a tutorial on how to code little images in your terminal, for example, the number 4

elif n == 4:
    print("")
    print("*     *")
    print("*     *")
    print("*     *")
    print(" * * *")
    print("      *")
    print("      *")
    print("      *")
    print("")
    
The Rule: Never leave invisible spaces at the end of a line.
Example: print(" * * * ") has a space after the third asterisk. To a grader, " * * * " and " * * *" are completely different strings. Always strip out that last space.

The Rule: If a row is supposed to be completely blank, do not print spaces to maintain a "grid" shape. 
Print an empty string.
Example: Use print(""), never print("       ")


21/09/2026
Python counter class

from collections import Counter
This counts how many times each item appears in the list

Let's assume we had a list called cool_list

count = Counter(cool_list)
Creates a dictionary-like object mapping each number to how many times it appeared 
(e.g., {5: 3, 1: 2} means 5 appeared 3 times).


Let's say you wanted to calculate the most frequent. In that case, you can do 

mostfrequent  = count.most_common()

This converts the counts into a list of tuples sorted from highest frequency to lowest frequency
(e.g., [(5, 3), (1, 2)])
most_frequent [0]  would give the most frequent element 

most_frequent[0][0] gives the most frequent number as well as how many times that number occurred

if most_frequent[0][1] == most_frequent[1][1]:
Checks if there is a tie for the most popular number by comparing the frequency counts of the top two items

FOR TIED ITEMS
[item[0] for item in most_frequent if item[1] == highest_most_frequent]



23/09/2026
How to search a word 

s = input()
word = "hello"
count = 0
for i in s:
    if i == word[count]:
        count += 1
        if count == 5:
            break


04/10/2026
I need to get in the habit of using .count()  rather than using a for loop to count. .count() can count strings list anything normal 

s = input()

happy = s.count(":-)")
sad = s.count(":-(")

if happy == 0 and sad == 0:
    print("none")
elif happy > sad:
    print("happy")
elif sad > happy:
    print("sad")
else:
    print("unsure")


21/10/2026

rev_text = text[::-1] = this reverses text

pos = rev_text.find(pattern)
Use code with caution.
• .find() searches rev_text from left to right for the very first match of pattern.
• It returns the 0-based index (starting count from 0) where the match begins.
• If the word isn't found anywhere, .find() automatically returns -1.

03/12/2026
This code takes names and numbers, puts them in a dictionary 
and outputs the most frequent name occurring.

Pay attention to how it took the most frequent and how I created the dictionary 

n = int(input())
phonebook = {}  

for _ in range(n):
    name, number = input().split()
    phonebook[number] = name  

t = int(input())
numbers = []

for _ in range(t):
    num = input().strip()
    numbers.append(num)

most_frequent = max(set(numbers), key=lambda x: (numbers.count(x), -int(x)))

if most_frequent in phonebook:
    print(phonebook[most_frequent])


06/12/2026


s = input()
pattern = input()
words = s.split()

if len(pattern) != len(words):
    return False

mapping = {}
reverse = {}

for i, j in zip(pattern, words):

    if i in mapping:
        if mapping[i] != j:
            return False
    else:
        mapping[i] = j

        if j in reverse:
            if reverse[j] != i:
            return False
        else:
            reverse[j] = i

return True


zip() allows you to iterate through two (or more) lists/strings simultaneously, pairing elements at the same index.


10/12/2026

What to do when Python is dividing numbers


x = int(input())
y = int(input())

area = x * y
decimals = ["00", "25", "50", "75"]
print(f"{area // 4}.{decimals[area % 4]}")



25/12/2026

#1367A. Short Substrings

s = input()
a = s[0] + s[1::2]

string[start : stop : step]

• 1 (start): Begin slicing at index 1 (the second character of s).
• Empty middle (stop): Because there is no number between the two colons, Python slices all the way to the very end of the string.
• 2 (step): Skip every other character, taking steps of 2 (indices 1, 3, 5, 7, etc.).
