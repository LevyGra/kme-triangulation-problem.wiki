# Sequence of Sequence Lengths for column value (*k*)

## General Idea

Given a constant column value (*k*) we can develop a sequence of every possible sequence length for the given k.

For example if we want to generate the sequence of sequence lengths where every sequence has an x dimension of 3, then we would say k = 3. Then begin calculating the length of sequences with dimensions 3x1, 3x2, 3x3, ... 3xn. Thus the resulting sequence would be the sequence of lengths for every dimension layout with three columns up to n rows. 

The goal now is to find a closed form of the sequences generated using this method, based on the k value of the sequence. 

## Information for Finding a Closed-Form

First we looked at the sequences up to *n* = 5 generated for *k* = 1 to *k* = 5.  
 
*k* = 1 generates [1, 2, 3, 4, 5]  
*k* = 2 generates [2, 6, 10, 14, 18]  
*k* = 3 generates [3, 10, 17, 24, 31]  
*k* = 4 generates [4, 14, 24, 34, 44]  
*k* = 5 generates [5, 18, 31, 44, 57]  

Each k value has a unique adder that is added to the n-1 value to get the n value of the sequence. For example to get the 3rd value of the sequence for *k* = 2 we must add its unique adder, 4, to the 2nd value in the sequence. 

The unique adders (*w*) are as follows for each k value:
*k* = 1, *w* = 1, or *k* + 0  
*k* = 2, *w* = 4, or *k* + 2  
*k* = 3, *w* = 7, or *k* + 4  
*k* = 4, *w* = 10, or *k* + 6  
*k* = 5, *w* = 13, or *k* + 8  

To further generalize this relationship between the column value (*k*) and its unique adder (*w*), we can say *w* = *k* + ((*k* - 1) * 2). So for *k* = 4, using the formula we get *w* = 4 + ((4-1)*2) = 7 which is consistent with what we saw as the unique adder for *k* = 4 above. 

Since we recognized *w* as having a relationship with the sequences *k* value we can begin to formulate a closed form for the sequence. 

## Closed-Form Results

Now that we have a way to calculate the unique adder (*w*) we can create a closed-form way of generating these sequence length sequences.

For any column value, *k*, values of the resulting sequence {a} are a<sub>n</sub> = a<sub>n-1</sub> + *w* where *w* = *k* + ((*k* - 1) * 2) for all n.

Then we can simplify this closed-form even further by figuring out what a<sub>n-1</sub> can generalize to. Notice that a<sub>n-1</sub> for any column value, *k*, equals a<sub>1</sub> + (*w* * (n - 2)) because the *w* value is added in each iteration of the sequence. This also means we can simplify even further because if a<sub>n-1</sub> = a<sub>1</sub> + (*w* * (n - 2)) and a<sub>n</sub> = a<sub>n-1</sub> + *w* then we can say a<sub>n</sub> = a<sub>1</sub> + (*w* * (n - 1)) because *w* is added outside of the parenthesis so (*w* * (n - 2)) + *w* is the same as saying (*w* * (n - 1)). 

So our final closed form is as follows, 
for any column value, *k*, values of the resulting sequence {a} are a<sub>n</sub> = a<sub>1</sub> + (*w* * (n - 1)) where *w* = *k* + ((*k* - 1) * 2) for all n.

We can test the closed-form by using it in an example. 
We write code to generate a sequence of sequence lengths where each sequence is generated each time to find a length. So, using this code for *k* = 38 we get the sequence... 

[38, 150, 262, 374, 486, 598, 710, 822, 934, 1046, 1158, 1270, 1382, 1494, 1606, 1718, 1830, 1942, 2054, ...]

This is great but now that we have a closed form for this type of sequence it is much more efficient to use that than something that has to generate a whole sequence just to get a length value. 

So let's test the closed-form using a column value of 38 and let's find the 5th value of the sequence, so where *k* = 38 and *n* = 5. 

a<sub>n</sub> = a<sub>1</sub> + (*w* * (n - 1)) and *w* = *k* + ((*k* - 1) * 2) for all n.   
So,  
*w* = 38 + ((38 - 1) * 2) = 112  
and  
a<sub>1</sub> = 38.  
Therefore, the fifth value in the sequence, a<sub>5</sub> = 38 + (112 * (5 - 1)) = 486. Which, as observed above, is the correct value for the sequence generated using *k* = 38. 





