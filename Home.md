#How to use

First you must activate the virtual environment for python:

`source venv/bin/activate`

To Run python lupulin.py in the command prompt/terminal with the desired arguments. Below is good examples to start from. Below the examples give you explanations of the arguments you can use.

Make Sure to type  **python lupulin.py**  or lupulin WILL NOT RUN


## Modules

##### How to read the CLI

We are using a module called [docopt](https://github.com/docopt/docopt) to parse the command line, below you will find explanations of what all the `<[(` stuff means. If you are still confused go to the docopt github there is VERY detailed explanations and examples!

`<Stuff>` is an argument these are required 

`(<Stuff1> <Stuff2>) ` things inside parentheses are also required

`(<Stuff1> | <Stuff2>) ` things inside parentheses are also required but the "|" is an "OR" so i have to pick either Stuff1 or Stuff2

`[<Stuff1> <Stuff2>] ` things inside brackets are optional, this can be used with "|" just like parenthesis

`--Stuff=StuffArg` this with -- are called options and I use them mainly to get something from you like an IP, or to cause the program to turn something special on. These are not required.

The best example is belows in the commands module, it uses most of the stuff explained above. Please if you dont understand this go to the docopt page, it does a great job at making it simple and easy to understand.

#### Commands

* `commands  <IpCommandsFile> (--ssh | --telnet ) ( <user> <password> | --encryptedCredentials | --multipleCredentials=<mcFile> ) (--ios | --wlc) [--threads=<numberOfThreads>] [--quick]`

Module will run all the commands paired to an ip in the IpCommandsFile.

The IpCommandsFile should be a csv that follows the below example(the words in brackets should not be in the csv):


| [Ip of Device]  |     [Command 1]    |     [Command 2]    |        [Command x]    |
| :-------------- |:-----------------| :----------------|:------------------------- |
| 192.168.1.10    | sh run           | sh cdp neighbors |                           |
| 10.1.3.5        | conf t           | int f0/1         | switchport access vlan 10 |
| 10.10.1.2       | sh ip int brief  |                  |                           |

Using --mutipleCredentials will allow you to use multiple user/passwords against the devices. To give the command modules these mutiple credentials, we store them in a csv and pass it as an argument. In the above command it is called mcFile. When using mutiple credentials be sure to put the most likely password/user at the top of the csv so commands will try it first. Below is an example of how the mcFile csv should look.


| [Username]  |     [Password]    |     
| :-------------- |:-----------------| 
| cisco           | cisco2           |
| user1           | secretPasswor    | 
| nextusername    | nextpassword     |   

Using --quick (only works with ssh). It stops ssh from failing over to telnet to allow for faster run time. I recommend using this if you know there is no telnet on the devices you are connecting to.   

Using --threads=<numberOfthreads> will cause commands to run multiple instances of commands in parallel. What ever number you specify in <numberOfthreads> will be the amount of the instances of commands running at the same time. DONT NOT GO OVER 100, it is recommended you stay around 50 or lower!. Using a high thread count will crash lupulin.

---

#### Network Crawls and Graphing

* `crawl <seed> (--ssh | --telnet | --snmp) [ <user> <password> | --encryptedCredentials ] ( --eigrp | --cdp )`

This module will start a crawl on the given seed IP. Crawl also requires you to
enter a protocol(eigrp or cdp), and username/password.It will return 2 csv's with the crawl info.

* `   lupulin.py crawlGraph 192.0.2.1 --ssh cisco cisco --domainName=.test.com`

This will make a html file with the graph. Links are sized based on interface speed, devices that are the same model are colored the same. The html file is in "\lupulin\logs\networkGraphing\index1.html". Below is an example from my lab.

![Graph Example](http://i.imgur.com/9uHPd0O.png)


##Examples

The following will run lupulin to run commands that are listed for each ip in ipAndCommands.csv. Lupulin will login using telnet and user1 as the username, password1 as the password:



    python lupulin.py commands ipAndCommands.csv --telnet ciscoUser ciscoPass --ios




The following will run lupulin to run commands that are listed for each ip in ipAndCommands.csv. And will use
the credentials it finds in mutipleCredentials.csv



    python lupulin.py commands ipAndCommands.csv --ssh --multipleCredentials mutipleCredentials.csv --ios



The following will run lupulin to run commands that are listed for each ip in ipAndCommands.csv. With the -th 50 command it will run the commands on 50 IPs at a single time.



    python lupulin.py ipAndCommands.csv --ssh ciscoUser ciscoPass --ios --threads 50

The following will run lupulin on the seed IP address to start a CDP crawl:



    python lupulin.py crawl 10.1.1.1 --ssh ciscoUser ciscoPass --cdp


---


#Output
Output will go into the file in /logs called Log.txt, this stores information from running the commands.

All backups are placed in /logs/backups.

There is a folder for individual configuration changes from basicCommands,
these files are placed in /logs/ConfigurationLogs

#Errors

Errors that are encountered will be stored in the file errorLog.txt in your lupulin directory. Each execution of lupulin will be written to the same error file, so be sure to clear out old errors.

#CLI Decsion Tree - Oct 9 2015

[CLI Decision Tree](http://i.imgur.com/vQpnqwL.png)