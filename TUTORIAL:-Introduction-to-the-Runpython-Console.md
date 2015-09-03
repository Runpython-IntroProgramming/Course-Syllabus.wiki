The Python console gives you direct, interactive access to the Python language. The console is a great place to test out short snippets of Python code, or investigate the behavior of built-in Python behavior without actually creating full programs. We will use the console to introduce some basic Python concepts. 

To open the console, visit the [Runpython Console](http://runpython.com/brythonconsole).

There will be a (relatively) short pause while the Python system loads, then:

```python
Brython 3.2.0 on Netscape 5.0 (X11; CrOS x86_64 7262.52.0) AppleWebKit/537.36 
(KHTML, like Gecko) Chrome/45.0.2454.86 Safari/537.36
>>> 
```

Click to the right of the bottom set of ">>>" brackets. This is where you will do your typing today.

##By the numbers

Start by typing some numbers. Press return or enter when you are done with each number. Try typing numbers with and without decimal points. You can even enter complex numbers! Each time you type a number, Python creates an object in the computer's memory that represents the number, then it shows you the value. Once Python has shown you the value, it throws the number away and forgets all about it!

Your window might look something like this:

```python
>>> 3
3
>>> 3.0
3.0
>>> 55532235
55532235
>>> 234234.23423525
234234.23423525
>>> 32j
32j
```

That seems pretty tame. So this Python terminal looks like a web site where if you type something,
it just gives it back to you. Notice where you typed ```32j```? Try typing some other combinations.

```python
>>> 32d
Traceback (most recent call last):
  module exec_46 line 1
    32d
    ^
SyntaxError: invalid syntax
>>> 32a
Traceback (most recent call last):
  module exec_46 line 1
    32a
    ^
SyntaxError: invalid syntax
```

OK, so it turns out that ```j``` is special. Does it matter where you put it?

```python
>>> j32
Traceback (most recent call last):
NameError: j32
>>> 3j2
Traceback (most recent call last):
  module exec_46 line 1
    3j2
    ^
SyntaxError: invalid syntax
```

Apparently, it does.

So it turns out that ```j``` has a special meaning, but only when it appears at the end of a number.
In Python, the ```j``` signifies the square root of ```-1```, or what math type people refer
to as ```i```. 

## Saving Numbers

Typing numbers and getting them back isn't all that interesting!

If you want to keep your numbers around, you can assign them to names using the assignment 
operator: ```=``` . 

```python
>>> a = 1
>>> b = 23.5
>>> c = 0.1
>>> d = 0.2
>>> pi = 3.14159
>>> num77 = 77
```

A couple of things to notice about this example

1. Python isn't just giving the numbers back to you.
2. The ```=``` isn't *exactly* like the equals sign that you may be familiar with from 
algebra. In algebra the equals sign means that whatever is on the left is exactly the same
as whatever is on the right. In Python, the equal sign means that whatever is on the right 
(a number in our examples) can be referred to, or recalled, by using the *name* given on 
the left. In programming, a *name* is usually referred to as a *variable*. 

Again, the meaning of *variable* in Python is very different from the meaning in algebra.
In Algebra, the variable symbolizes a number that is unknown and the equal sign is used
to create an *equation*. In Python, the variable is just a name that we can use to refer
to a number, or some other piece of data in the computer.

Variable names must begin with a letter (upper or lower case) and can be as long as you like, and may contain underscore characters or numerals (but not as the first character). 

Again, in Python, the ```=``` character means that you are creating a name that will be 
used to refer to an object in computer memory (like a number). The name always appears 
on the left hand side of the ```=``` sign and the object is on the right. Always.

## Math (yay!)

First of all, notice that you can recover a number that you have saved in a variable
by simply typing the variable name (and pressing ```enter```):

```python
>>> a
1
>>> b
23.5
```

As you might expect, Python can actually do useful things with those numbers.

```python
>>> a
1
>>> b
23.5
>>> a*b # multiplication
23.5
>>> b/a # division
23.5
>>> b//a # integer division
23.0
>>> (3+5)*pi/43.6 # parentheses are good too
0.5764385321100917
>>> c+d
0.30000000000000004
```

As you can see in the last example (go back and refer to the values assigned to c and d), 
simple arithmetic with floating point (decimal) numbers can lead to some interesting 
surprises. This is because many decimal fractions (numbers with a decimal part) can 
not be perfectly represented in binary. And since binary is the only way computers 
can really do math (under the hood), they sometimes will show you values that are 
very, very close to correct, but not exactly.

## Strings

Python isn't just an arithmetic calculator. You can also create objects that represent
written text. For example.

```python
>>> "Python is named after Monty Python"
'Python is named after Monty Python'
>>> 'This is a string with single quotes'
'This is a string with single quotes'
>>> '''This is a string with triple quotes'''
'This is a string with triple quotes'
```

This is the text equivalent to typing numbers and getting them back again. Notice that
simply typing naked text does not do the same thing:

```python
>>> Python is named after Monty Python
Traceback (most recent call last):
  module exec_46 line 1
    Python is named after Monty Python
                  ^
SyntaxError: invalid syntax
```

In order to create a text object in Python, you have to *enclose* the text in 
quotation marks. It doesn't matter what kind of quotation marks you use, but you 
are required to use the same style at the beginning and end of each text object.

### Errors

By the way, you should get used to seeing errors like this. Errors like this just 
mean that the Python system can't make any sense of what you have typed. Don't give
up when you get an error. Read the error carefully and try to figure out what the
problem is.

In Python, and *most* programming languages, text objects like this are called *strings*.

Pro tip: if you want to create a string object that contains a ```"``` character, use the
single quotes at the start and end of the string. If you use ```"``` characters to define
the string, then any ```"``` characters *inside* the string will confuse Python, because
it will assume they mark the *end* of the string.

Strings can be assigned to variables just like numbers can:

```python
>>> myname = "Mr. Dennison"
>>> myname
'Mr. Dennison'
```

You can even do some limited "math" operations on them:

```python
>>> verb = "likes"
>>> verb = " likes"
>>> object = " programming!"
>>> myname + verb + object
'Mr. Dennison likes programming!'
```


Collections

One of Python's strengths is that it very good at handling lots of objects at once. One way Python lets you do this is by putting objects (like numbers or strings) into lists:

>>> someevens = [2,4,6,8,10,12,14,16,18,20]
>>> somenames = ['Tom', 'Dick', 'Harry']
>>> somelastnames = ['Wilson', 'Smith', 'Jones']
Once you have a list of things you can refer to individual items from the list, or sections of the list:

>>> someevens[0]
Out[27]: 2
>>> someevens[5]  # This retrieves the sixth item (because the first one is the "zeroth")
Out[28]: 12
>>> someevens[0]  # This retrieves the zeroth (or first) item
Out[29]: 2
>>> someevens[5]  # The sixth item (zeroth is first)
Out[30]: 12
>>> someevens[5:7]  # Sixth up to but not including seventh
Out[31]: [12, 14]
>>> someevens[5:]
Out[32]: [12, 14, 16, 18, 20]
>>> someevens[:7]  # Can you figure out what this does?
Out[33]: [2, 4, 6, 8, 10, 12, 14]
>>> someevens[7:5:-1]  # how about in reverse?
Out[34]: [16, 14]
Notice that these examples include some comments in the code. The # character tells Python to ignore everything that follows it on the line. This is how programmers leave comments on the code they write. Python will ignore the comments.

You can change parts of a list too. Remember somelastnames?:

>>> somelastnames
Out[35]: ['Wilson', 'Smith', 'Jones']
>>> somelastnames[1] = 'Ramalamadingdong'  # Change the middle of the list!
>>> somelastnames
Out[37]: ['Wilson', 'Ramalamadingdong', 'Jones']
You can even assign variables to other variables, but it does not make a new copy of the object. Try this:

>>> morelastnames = somelastnames   # morelastnames refers to the same object as somelastnames
>>> print(morelastnames)
['Wilson', 'Ramalamadingdong', 'Jones']
>>> print(somelastnames)
['Wilson', 'Ramalamadingdong', 'Jones']
>>> somelastnames[1] = 'Boring'
>>> print(somelastnames)
['Wilson', 'Boring', 'Jones']
>>> print(morelastnames)
['Wilson', 'Boring', 'Jones']   # morelastnames still is the same object as somelastnames
I made a change to the list object somelastnames, and it changed not only somelastnames, it also changed morelastnames! This is because both variables were pointing to the same object. So variables are not exactly like a post office box model for computer memory. Different names (variables) can quite easily refer to the same object in memory. Objects in memory can have multiple names, just the way people do.

You may have noticed that I'm not just typing the variable name to see what its value is, I am using a function for printing the value of these variables or expressions to the screen. When you start writing programs that produce text on the screen, you will have to use the print function too.