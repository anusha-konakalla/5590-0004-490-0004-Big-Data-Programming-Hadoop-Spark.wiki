ICP 3
Problem statement:

1.Matrix Multiplication in Map Reduce? Bonus points: 1.Breadth First Search and Depth First Search in Graph using Map Reduce?

Features: Code:

Main java file: If input elements are not greater than or equal to 2 then display an error message.Creating configuration object to set dimensions as m,n,p.creating a java object as job to hold inputformat,outformat,mapper class,reducer class....

Mapper java file: In if condition 2 tuples.1 had created by passing i and k i,e is using dimensions m,p of values in it and 2 tuple had. created by parsing name of matrices,j and values.In else statement,tuple had created by parsing name of another matrix,j,k,values in it.

So the generated key value pairs are in the form of

key:(i,k) 

value:(matrix name, j, value)

Reducer java file: In this file,The obtained key value pairs from the map phase are given as input to reduce phase and by using hashmap creating two matrices as A and B as shuffle phase and adds the sum of products that were taken as input from map phase.

Output:


References: http://www.ehadoopinfo.com/2017/10/mr5-matrix-multiplication-using.html
