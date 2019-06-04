Welcome to the 5590-0004-490-0004-Big-Data-Programming-Hadoop-Spark wiki!

ICP1

Goal:To move the file to hadoop and to append the second file to the first and to display it using hue visualization

Approach:
create a directory where final file has to be stored in hadoop and

Move the first file to hadoop by using command 

hadoop fs -copyFromLocal file_path

then appended the second file to the first file which is moved to hadoop earlier by command

hadoop fs appendToFile second_file_path first_filename

then to display the content we use cat command as

hadoop fs -cat filename

then move the final file to directory created by using command

hdfs dfs -mv file newdir

Then by using Hue(HadoopUser Experience) which is an open-source Web interface  that supportsApache Hadoop and its ecosystem visualization is done for the obtained final file