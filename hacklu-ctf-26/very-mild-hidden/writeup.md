## Premise
VeryMildHidden is a Reverse Engineering challenge part of Hack.lu CTF 2026. 
At its core is a Virtual Machine that executes predefined operations on the input. If the input is correct, the value after the operations will equal 0.

The Virtual Machine code looks like the following:

<<<<<<< HEAD
![alt text](assets/image-3.png)

The executable prompts you for input, and outputs whether it is correct or not:

![Sample input and prompt/ feedback](assets/image.png)

## Initial Pitfalls
I inspected the main(assets/) function with Binary Ninja, and found that the condition to output correct was that the input was of 55 characters long, and data_40404f == 0. 
=======
![alt text](image-3.png)

The executable prompts you for input, and outputs whether it is correct or not:

![Sample input and prompt/ feedback](image.png)

## Initial Pitfalls
I inspected the main() function with Binary Ninja, and found that the condition to output correct was that the input was of 55 characters long, and data_40404f == 0. 
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd
I didn't realize data_40404f was a memory address, and saw that the variable began as 0, so when I didn't see its value get explicitly assigned anywhere, I thought anything 55 characters long would meet the conditions. 

After learning a bit of Assembly, I realized the variables here mean memory registers, so data_40404f could still be written to.

<<<<<<< HEAD
![alt text](assets/image-2.png)

Therefore, I traced through the following state machine, which reads in the Virtual Machine code and writes in the memory bytes, and my instinct was to follow that in reverse to yield the correct input. 

![alt text](assets/image-1.png)
=======
![alt text](image-2.png)

Therefore, I traced through the following state machine, which reads in the Virtual Machine code and writes in the memory bytes, and my instinct was to follow that in reverse to yield the correct input. 

![alt text](image-1.png)
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd

However, the operations involve direct assignment, addition, subtraction, XOR, or, reading input, and jumps, which are not reversible. Therefore, I didn't know how to reverse it, and started looking into a constraint solver like Z3.

Consulting other people made me realize that the Virtual Machine doesn't actually execute all the available operations, and only involves direct assignment, addition, subtraction, and or. These operations are much easier to work with, so Z3 would definitely have been overkill. With that, I set out to replicate the Virtual Machine code in C++.

## Explorations
I started with printing each operation and its destination and argument, as well as the memory before and after, based on some dummy input to get a sense for what the Virtual Machine does. 

<<<<<<< HEAD
![alt text](assets/image-5.png)

![alt text](assets/image-4.png)

I also printed out a list of the operating codes so I could spot which ones were being used. From that, I found that the only operations are addition, subtraction, XOR, or, direct assignment, and reading from input.

![alt text](assets/image-6.png)
Printing them together with their destination and arguments, I got a better sense of what was going on.

![](assets/image-7.png)

The operations involved are all reversible, apart from direct assignment and or, so I inspected those special cases a bit more to see what I could do with them. I realized after a quick "search all" that all the Or operations are done with the memory address that's supposed to evaluate to 0, and occur at the end of each group of operations for an input character. 

![alt text](assets/image-8.png)
=======
![alt text](image-5.png)

![alt text](image-4.png)

I also printed out a list of the operating codes so I could spot which ones were being used. From that, I found that the only operations are addition, subtraction, XOR, or, direct assignment, and reading from input.

![alt text](image-6.png)
Printing them together with their destination and arguments, I got a better sense of what was going on.

![](image-7.png)

The operations involved are all reversible, apart from direct assignment and or, so I inspected those special cases a bit more to see what I could do with them. I realized after a quick "search all" that all the Or operations are done with the memory address that's supposed to evaluate to 0, and occur at the end of each group of operations for an input character. 

![alt text](image-8.png)
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd

Since we'd be trying to reverse engineer the correct input character, under correct circumstances, that would mean we're Or-ing with 0, which would equal the original number itself, so that operation can be ignored.

## Initial Reversal Attempt
Using the above information, I tried to do a reverse of the code by starting from the last virtual machine code byte, and moving backwards, doing an inverse of the operations as follows.

<<<<<<< HEAD
![alt text](assets/image-12.png)
=======
![alt text](image-12.png)
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd
However, it resulted in "f♫ag{ª4·b3_x3!c4☺7║k3☻0n╫W3n┌0uh3r╝h╓≤13√g3$_n╙w?}". Since some of the characters made sense for a typical flag such as the curly braces or the first 4 characters resembling "flag", I knew I was on the right track, but something was missing.

I traced through some of the Virtual Machine codes manually with Python to get a better sense of how to reverse it, and that gave me some inspiration.

<<<<<<< HEAD
![alt text](assets/image-9.png)
=======
![alt text](image-9.png)
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd

## Final Solution
I realized the direct assignment was why certain characters were nonsense, so I came up with a 2-pass solution to reverse engineering. Because the codes follow a load input character --> do operations --> compare to 0 --> load the input character, for each input character, I start with a forward pass detecting if there are any direct assignment operations, and assigning to the memory addresses accordingly.

<<<<<<< HEAD
![alt text](assets/image-13.png)
=======
![alt text](image-13.png)
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd

Inspecting the operations once more, I also found that the direct assignment only happens a maximum of once for each input character, which allowed me to simplify the solution since I won't need to worry about memory addresses being changed in between operations for one input character.

The second step is the standard backward pass, where I start reversing from the last operation once I hit the code instruction that loads the next input character, ignoring the direct assignment and Or operations. 

<<<<<<< HEAD
![alt text](assets/image-14.png)

After doing this for each character starting from the first, I yielded the correct sequence!

![alt text](assets/image-10.png)
=======
![alt text](image-14.png)

After doing this for each character starting from the first, I yielded the correct sequence!

![alt text](image-10.png)
>>>>>>> be388da82217967f3489ee3b40079adb9eafc0fd

## Thoughts
Maybe it's because this was my first CTF challenge solved, but I feel like this was not very mildly hidden (though I get that the initials VM are a play on Virtual Machine). But I did have a lot of fun while contemplating the solution, and was quite excited whenever I got a new lead. The satisfaction when I solved the challenge after hours of bashing my head against the wall was unmatched. 

Additionally, I learned a ton about finding clues in a challenge, especially detecting useful hints and discarding other information that's just distractions. 