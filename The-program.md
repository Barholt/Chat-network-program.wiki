# Welcome to the Chat-network program wiki
## Made by group mta17330

### About the program:
The program was created by group mta17330 at Aalborg University. It is a client-server based chat program that utilizes Winsock to communicate with.
The program has been and tested using Microsift Visual Studio 2013 on PC's running Windows 7 and Windows 10. In order to run through other programs (Code::Blocks, Eclipse, etc.) libraries may need to be linked or downloaded.

### Before starting the program:
In order for the program to work it needs to know the IP address and port of your computer. It is needed to write this in manually in the code. The following lines therefore needs to be changed in both the client and the server before running the program: 
Line 15 (IP) and line 16 (port). These are the lines in both the server and the client.
You can find your IP address by opening command prompt and typing in 'ipconfig'. Look for 'IPv4-address'.
Port 132, which the program is set to as default, seems to work on most computers. If not, go to command prompt (it needs to be run as administrator) and type in 'netstat -a'. A list of your ports, and whether they are being used will be displayed.

### Running the program:
After changing the port and IP, build both the client and the server in order to create your .exe file.
Afterwards, go to your servers project folder, and find the .exe file in the Debug folder.
Start it and wait for the program to say 'Listening...'. This means that the server is now listening for clients to log on.
Go to the clients project folder and open the .exe file in the Debug folder. 
The client is now searching for the server, and if the port and IP address are correctly written, it should log on fairly quickly. You can now communicate with the server, although you will not get a response.
You can start up, up to 5 clients, that connects to the server.