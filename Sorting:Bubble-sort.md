# Bubble sort    
`Sorting` : The Sorting means arrange the number in a particular order such as ascending order and descending order.  
`Technique`: To compare pair of adjacent number . if adjacent number in wrong order then swap number.If you apply this technique for first time and the all number is nor sorted then again compare the first number to second number if they wrong order then swap the number.Every iteration (repetition of a process) you place the one number to their position means in ascending order the big number at the end position.      
   
  
for example: 5 4 3 2 1    
iteration 1 :   
4 5 3 2 1   
4 3 5 2 1   
4 3 2 5 1  
4 3 2 1 5    
iteration 2 :   
3 4 2 1 5   
3 2 4 1 5   
3 2 1 4 5   
iteration 3 :   
2 3 1 4 5   
2 1 3 4 5   
iteration 4 :   
1 2 3 4 5   
You have total 5 numbers.   
for first iteration you compare 5 with 4, 5 with 3, 5 with 2, 5 with  1 and then the 5 is last number .           
for second iteration you compare 4 with 3, 4 with 2, 4 with 1 and 4 is in second last position.    
for third iteration you compare 3 with 2, 3 with 1 and 3 is in third last position.  
for fourth iteration you compare 2 with 1 and 2 is in second position.   
   
  
For first loop initialization and condition is index=0 and number<-1.Example 1,2,3,4,5 I  compare first number to second number,second number compare with third number, third number compare with fourth number,fourth number compare with fifth number. There for total comparison is number-1.    
   
For second loop sequence=0 and sequence<number-1-index. Because every iteration find one number in right place in ascending order there for right number in ascending order it's increase by +1 time for each iteration and the for loop increase also increase +1 time for every iteration.

