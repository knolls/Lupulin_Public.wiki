#How to use

Navigate to the directory with the lupulin.py file, it is always in the \src\lupulin\lupulin directory:

**Linux**

* \home\yourUserName\git\lupulin\lupulin

**Windows**

* C:\Users\ "yourUserName" \src\lupulin\lupulin  (if you installed in an user cmd)
* C:windows\system32\src\lupulin (if you installed in an admin cmd)

**Mac**

* There will be /src/lupulin/lupulin/ folders in the directory you ran the `pip install -e git+https://github.com/cdwlabs/lupulin.git#egg=lupulin` in the terminal.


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

#### Backup

* `backupIos <IpFile> (--ssh | --telnet | --snmp) ( <user> <password> | --encryptedCredentials ) [--communityString=<string> --tftp=<tftpIp>] `

This Module will back up all configs for devices listed in the IpFile(this is a csv)

The IpFile should be a csv that looks like the following:

| [Ip of Device]| 
| ------------- |
| 192.168.1.10  |
| 10.1.3.5      | 
| 10.10.1.2     | 

If you are doing backup via TFTP its a little less self explaintory below is an example of how it would look:

backupIos BackupIPs.csv --snmp ciscoUser ciscoPass --communityString 3xamp13Str1ng -tftp 10.1.1.20

The communityString is 3xamp13Str1ng and the tftp 10.1.1.20 is the IP of the your local TFTP server.

---

#### Network Crawls and Graphing

* `crawl <seed> (--ssh | --telnet | --snmp) [ <user> <password> | --encryptedCredentials ] ( --eigrp | --cdp )`

This module will start a crawl on the given seed IP. Crawl also requires you to
enter a protocol(eigrp or cdp), and username/password.It will return 2 csv's with the crawl info.

* `   lupulin.py crawlGraph 192.0.2.1 --ssh cisco cisco --domainName=.test.com`

This will make a html file with the graph. Links are sized based on interface speed, devices that are the same model are colored the same. The html file is in "\lupulin\logs\networkGraphing\index1.html". Below is an example from my lab.

![Graph Example](http://i.imgur.com/9uHPd0O.png)

---

#### Arp to Mac Mappings

* `arpToMac <ip> <macCommand> (--ssh | --telnet ) ( <user> <password> | --encryptedCredentials )`

This module will take in an IP,the sh mac command, username, and password and create a arpToMac.csv file.

* `arpToMacFiles <arpFile> <macFile>`

	This module will take in a 2 csv's(sh arp, and sh mac address table) that you have parsed by hand
        and will combined them.

   **ARP CSV:**             

|      [IP]       |       [MAC]      |    [Vlan]   |
| :-------------- |:-----------------|:------------| 
| 172.16.1.1      | 426f.a06d.c3f7   | Vlan100     |
| 172.16.1.10     | 3239.6130.6437   | Vlan4       |

  **MAC CSV:**

|      [Vlan]     |       [MAC]      |[Address Type]| [Interface] |
| :-------------- |:-----------------|:-------------|:------------| 
| 172.16.1.1      | 426f.a06d.c3f7   | Dynamic      | Fa0/20      |
| 172.16.1.10     | 3239.6130.6437   | Dynamic      | Fa0/16      | 

---

#### Misc

*  `generalParse <parseFile> <parseWord>`

	Takes in a text file to parse, and the parameter to parse on. generalParse will 
	search through the file and fine any line with the parameter and make 
	a separate file called with.txt, with only the lines containing the parameter, 
	and another filecalled without.txt, with only the lines without the parameter.
	Example: -genP fileToParse.txt whatToParseOn

* `7decrypt <encryptedPassword>`

Will decrypt cisco type 7 passwords! If you want to be confused go look at the code on how this is done.


* `conflicts <networksFile>`

Given a csv file with networks it will return what networks overlap. The files is written into logs and is called conflicts.


| [IP]  |     [Subnet]    |     
| :-------------- |:-----------------| 
| 10.1.1.0          | 24|
| 10.2.1.0 | 255.255.255.0| 
| 10.1.1.128 | 25|   

##Examples

The following will run lupulin to backup IOS devices that are listed in ipList.csv. Lupulin will login using ssh and user1 as the username, password1 as the password:



    python lupulin.py backupIos BackupIPs.csv --ssh ciscoUser ciscoPass



The following will run lupulin to run commands that are listed for each ip in ipAndCommands.csv. Lupulin will login using telnet and user1 as the username, password1 as the password:



    python lupulin.py commands ipAndCommands.csv --telnet ciscoUser ciscoPass --ios




The following will run lupulin to run commands that are listed for each ip in ipAndCommands.csv. And will use
the credentials it finds in mutipleCredentials.csv



    python lupulin.py commands ipAndCommands.csv --ssh --multipleCredentials mutipleCredentials.csv --ios



The following will run lupulin to run commands that are listed for each ip in ipAndCommands.csv. With the -th 50 command it will run the commands on 50 IPs at a single time.



    python lupulin.py ipAndCommands.csv --ssh ciscoUser ciscoPass --ios --threads 50

The following will run lupulin on the seed IP address to start a CDP crawl:



    python lupulin.py crawl 10.1.1.1 --ssh ciscoUser ciscoPass --cdp


The following will run lupulin on the seed IP address to start a eigrp proccess crawl:



    python lupulin.py crawl 10.1.1.1 --ssh ciscoUser ciscoPass --eigrp
    *only works with ssh currently


The following will run lupulin on the a list IP address from the BackupIPs.csv file to start a SNMP Backup:



    python lupulin.py backupIos BackupIPs.csv --snmp ciscoUser ciscoPass --communityString 3xamp13Str1ng -tftp 10.1.1.20


The following will run lupulin on the an IP and sh mac table command(make sure to use quotes) and will map the ARP table to the MAC table:



    python lupulin.py arpToMac 10.0.100.2 "sh mac address-table" --ssh ciscoUser ciscoPass


The following will run lupulin on an ArpFile and a Mac CSVs and combined them:



    python lupulin.py arpToMacFiles arp.csv mac.csv


The follwing can be used to run a general parse on file.txt, parsing on the word "HELLO":



    python lupulin.py generalParse GenPExample.txt HELLO




The follwing can be used to decrypt cisco type 7 passwords:



    python lupulin.py 7decrypt asfdh32rh2kjfnukhfsoias32oihb


The follwing can be used to compare all the networks in a file to see what ones overlap:



    python lupulin.py conflicts networks.csv`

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