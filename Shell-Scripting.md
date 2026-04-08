# Shell Scripting – Cheat Sheet  

---

# What is Shell Scripting  

Shell scripting is used to **automate tasks in Linux** using commands written in a script file.  

---

# Basic Syntax  

#!/bin/bash  

echo "Hello World"  

---

# Variables  

name="Abhishek"  
echo $name  

---

# User Input  

read name  
echo "Hello $name"  

---

# If-Else  

if [ $a -gt $b ]  
then  
  echo "A is greater"  
else  
  echo "B is greater"  
fi  

---

# Loops  

# for loop  
for i in 1 2 3  
do  
  echo $i  
done  

# while loop  
while [ $i -le 5 ]  
do  
  echo $i  
done  

---

# Functions  

function greet() {  
  echo "Hello"  
}  

greet  

---

# Arguments  

echo $1  
echo $2  

---

# Exit Status  

echo $?  

---

# File Check  

if [ -f file.txt ]  
then  
  echo "File exists"  
fi  

---

# Operators  

-eq → equal  
-ne → not equal  
-gt → greater than  
-lt → less than  

---

# String Operations  

if [ "$a" = "$b" ]  
then  
  echo "Equal"  
fi  

---

# Redirection  

> → overwrite  
>> → append  

---

# Shebang  

#!/bin/bash → defines interpreter  

---

# Key Points to Remember  

Shell script automates tasks  
Use variables and loops  
Scripts save time  
Widely used in DevOps  