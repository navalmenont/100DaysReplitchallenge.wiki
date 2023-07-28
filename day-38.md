Day 38

string = input("Type in the string required to print: ") #takes input from user

for letter in string: #created a variable letter to iterate through string
  if letter.lower() == "a":
    print('\033[33m')
  print(letter)
  print('\033[0m')

Out of above will print letters with additional space for print as end is not specified here.
This can be changed to end='' and output of code will be printed without any additional spaces


string = input("Type in the string required to print: ")

for letter in string:
  if letter.lower() == "a":
    print('\033[33m',end='')
  print(letter)
  print('\033[0m',end='')


Here refer to print(letter,end=''), we are looking for chars in vowels to

vowels = ["a","e","i","o","u"]
string = input("Type in the string required to print: ")

for letter in string:
  if letter.lower() in vowels:
    print('\033[33m',end='')
  print(letter,end='')
  print('\033[0m',end='')

