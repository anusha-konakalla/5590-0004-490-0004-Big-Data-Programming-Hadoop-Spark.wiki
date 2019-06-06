# # # ### **ICP2:**

TASK1: Counting the frequency of words in the given input with MapReduce algorithm

TASK2: Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm

TASK3.Bonus points: Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm?

Features: Tools: cloudera, eclipse

we've to create a jar file from the java program and store it in a particular directory, then from the terminal to check the files in local system use the command
ls( lists the files in local system)
then create an input file and enter the values from the terminal by using the command:
hdfs dfs -cat >/home/cloudera/inputfile.txt  
then create a directory in hdfs by using command:
hdfs dfs -mkdir /input
now, load the inputfile.txt from local system to hadoop by commanmd:
hdfs dfs -put/home/cloudera/inputfile.txt /input
now run the map reduce from terminal by using command
hadoop jar /home/cloudera/WordCount.jar WordCount /input /inputfile.txt /output
To dispaly the output use command
hdfs dfs -ls /output
hdfs dfs -cat /output/part-r-00000

Source Code Screenshots:
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/SCREENSHOTS/Wordcountsc.png)
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/SCREENSHOTS/EvenOddsc.png)

Inputs: 
input1:inputs for the word count program
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/SCREENSHOTS/Wordcountip.png) 
input2:inputs for the even and odd frequency program
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/SCREENSHOTS/EvenOddip.png)

Outputs: 
output1: word count output
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/SCREENSHOTS/Wordcountop.png)
output2: even and odd frequencies output
![](https://github.com/konakallaANUSHA/5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark/blob/master/ICP2/SCREENSHOTS/EvenOddop.png)


Configurations: For wordcount program,i had used same source code given in sheet.but,I have changed java code in mapper phase ,for evenodd count program.
 int w = Integer.parseInt(itr.nextToken().toString());
 if (w % 2 == 0) 
word.set("even"); 
else
 word.set("odd");


References: https://www.youtube.com/watch?v=kF-63_2e1Kk https://www.rajcevic.org/hadoop/java/mapreduce/2014/07/31/sum-of-even-and-odd-numbers-in-hadoop.html