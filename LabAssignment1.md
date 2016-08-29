Following are the tasks for lab assignment 1:
1) Spark Programming: Write a program (Java or Scala) using IntelliJ for
counting sentence and displaying it in a sorted order.

2) Create Wiki page. Create a wiki page for your lab assignment through GitHub.

3) Create GitHub Account. Create a repository in remote GitHub. Clone it to local
machine.
Create 2 (Source and Documentation) directories in local Github.
Add code to Source directory in the local windows Github and sync it to remote
Github.

Input for the Spark Sentence counting program is:
https://www.dropbox.com/s/c6sike3690bjix0/Lab1_1.PNG?dl=0

Here it is assumed that sentences are seperated by ". " and nothing else has same pattern. Main part of code to achieve required task:

val input=sc.textFile("input")

val sentences=input.flatMap(line=>{line.replaceAll("\\. ",". ;;").split(";;")})

val output=sentences.sortBy(f=>f,ascending = true,numPartitions = 1)

output.saveAsTextFile("output")

println("Total number of sentences: ")

println(output.count())

output.foreach(f=>println(f)) 


Output Screen Shot:
https://www.dropbox.com/s/hx1neqqqbdygv6d/Lab1_output.PNG?dl=0