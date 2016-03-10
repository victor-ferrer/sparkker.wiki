There are several ways to run the program:

**Data acquisition**: 
You can either get the data from Stokker or from a set of sample files within Sparkker. 
* If you want to use Stokker as data source you need to run it along with the Portfolio Manager (which act as discovery server).
* If this is too much a fuzz for you, use this parameter to run offline (using the sample files):
`--data.feed.online=false`

**Drools rules file**:
Also, you will need to specify the path to the Drools Rules file (which you can edit with a text editor and check the results without recompiling)
`-rules.file.path=../rules.dlr`

So, a line command execution will look like this:

`java -jar sparkker-0.0.1-SNAPSHOT.jar --rules.file.path=../rules.dlr --data.feed.online=false`