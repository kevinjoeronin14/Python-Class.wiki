Welcome to the Python-Class wiki!
Basics on Python By Radhakrishnan Sir

7/12/19

To Print :- print("Welcome") .
variable:naming a storage space .
variable should start witha an alphabet but can end with a number .
special character like(-+,etc...) are not allowed but can use underscore (reg_no) .
a variable can be started with underscore(_regno)
a=10
b=20
my_list=[a,b,3,4,1.5]   :-List contains a set/collection of different data
AND operaton  :- Gives Intersection 

myset1={1,2,3,4,5,6,7}
myset2={3,4,5,6,7,8,9}
myset1 & myset2
o/p:{3,4,5,6,7}
To print :- "values"   :print("\"values\"")   so here we are using Escaping Sequence
         :- \values\   :print("\\values\\")

ord('A') : gives ASCII value of A
o/p:65
chr(65)  : gives Character for ASCII value
o/p:A
For User Input :
x=input("Enter Value for x ")  but by default the input function takes the value as string/character
o/p: Enter value for x 
i/p= 10
x
o/p : '10'
Inorder to Convert to any int /float
x=int(input("Enter Value for x ")) here the values is converted to int 

For Loop
:-  for i in range(4):
          print(i)

o/p: 
0
1
2
3

for i in range (1+2+5):
     print(i,end=" ")
o/p:-  0 1 2 3 4 5 6 7

Multiplication Table

def mul(a):
          for i in range(1,11):        -where te starting number is 1 and the ending number is 10(11-1)
               print(a,"*",i,"=",end=" ")
               print(a*i)

Display ODD number:
for i in range(1,11,2):    -where te starting number is 1 and the ending number is 10(11-1) and 2 represent the skip term)
               print(i,end=" ")
o/p:-  1,3,5,7,9


Agumented Assignment
a=10
a+=2
print(a)
o/p:- 12
Travering the contents of data sequence

list(range(4))
o/p:- [0,1,2,3]


help(list):-to get the help for list 


using list in for loop
for i in [1,2,3,4,5]:
print(i,end=" ")
o/p:- 1 2 3 4 5


Using List and Range with Skip Count
list(range(1,20,2))
o/p:- [1,3,5,7,9,11,13,15,17,19]



Reverse Loop
for i in range(10,0,-1):
print(i,end=" ")
o/p:- 10,9,8,7,6,5,4,3,2,1

Formatting of output
for i in range(4,11):
print(i,10 ** i)
o/p:- 4 10000
      5 100000
      6 1000000  (here the spacing is not format)

so we can assign out own space by:
 "%8s" % "python"
o/p:- '        python'

"%-8a" % "python"
o/p:- 'python        '        (- means spacing on left, without - means spacing on right)
                               (s-string,d-decimal,f-float)

for i in range(4,11):
print("%-4d%14d"  % (i,10 ** i))
o/p:-
4          10000      here everything will be aligned 
5         100000
6        1000000
etc.......


import math
math.pi
o/p:-3.141592.....

formating the pi value by how much value should be displayed after the decimal point
"%.2f" % math.pi
o/p:- '3.14'

data=123.456789
"%.2f" % data
o/p:- 123.45


         

               