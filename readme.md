
# ASSIGNMENT05
## String Methods

1.	Find String Length
Write a program to find the length of a string using .length.

Ans:- let greeting="Hi Archana"
    let n=greeting.length
    console.log(n)
output - 10

2. 	Convert to Uppercase and Lowercase
Take a string and print it in both uppercase (.toUpperCase()) and lowercase (.toLowerCase()).

Ans:- let str="hello World"
      console.log(str.toUpperCase())

      output - HELLO WORLD

      let str="Hello World"
      console.log(str.toLowerCase())

      Output - hello world
      
3.	Check if a String Contains a Word
Use .includes() to check whether the string "Hello World" contains "World".

Ans:- let str="Hello World"
      console.log(str.includes("World"))

      output- true

4.	Find the Index of a Substring
    Given "JavaScript is fun", find the index of "fun" using .indexOf().

Ans:-let str="JavaScript is fun"
     let indexval=str.indexOf("fun")
    console.log(indexval)

    output - 14

5.	Extract a Part of a String
    From "Programming", extract "gram" using .slice().

Ans:- let str="Programming"
      console.log(str.slice(3,7)) 

      output - gram 

6.	Replace a Word
    Replace "bad" with "good" in the string "This is a bad idea" using .replace().

Ans:- let str="This is bad idea"
      console.log(str.replace("bad","good"))
 
 output - This is a good idea

7.	Split a Sentence into Words
    Convert "I love coding in JS" into an array of words using .split(" ").

Ans:- let str="I love coding in js"
      let arr=str.split(" ")
      console.log(arr)

output - [ 'I', 'love', 'coding', 'in', 'js' ]

8.	Check String Start and End
    Check if the string "JavaScript" starts with "Java" and ends with "Script" using .startsWith() and .endsWith().

Ans:- let str="Javascript"
    console.log(str.startsWith("Java"))
    console.log(str.endsWith("script"))

output - True
         True

9.	Repeat a Word
Print "Ha" 5 times using .repeat().

Ans:- let laugh="Ha"
      console.log(laugh.repeat(5))

output - HaHaHaHaHa

10.	Trim Extra Spaces
    Remove spaces from " Hello World " using .trim().

Ans:- let str="  Hello World  "
     console.log(str.trim())

output - Hello World