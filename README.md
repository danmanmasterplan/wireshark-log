# wireshark-log

This project's purpose was too use the application angry IP scanner and observe its activity on my local network via Wireshark. However I believe that it is worth, for the sake of comparison, sharing what normal traffic looks like on the network and some interesting finds among the logs.


One example of this is a single log of normal TCP traffic between my PC and a external device.
<img width="1396" height="819" alt="log1" src="https://github.com/user-attachments/assets/6bdfff16-52a9-46ae-b5c9-8af221a4e51e" />


In this log we see my computer communicating with a outside device called eacAUTOMATIO to send its data closer to the target. this name outs it as  a german MAC address vendor. we also see that since this is being done on port 443 and the PID 19112 is a chrome executable making it very likely that this packet is a part of a communication with a website accessed with Google chrome using a external device outside the local network to get to its destination/ website. later with the same Steam index number we see that it employs the TCP keep alive method to ensure this connection remains open.
<img width="949" height="85" alt="logscroll" src="https://github.com/user-attachments/assets/db3e2b0c-d38b-47ee-9929-d79c80759ec1" />


In this next log we see a ARP broadcast from a TuyaSmart device, asking for the location/ MAC address for 192.168.5.X and is asking to send the response to 192.168. 5.XX which is the smart device itself. Tuya smart also known as tuyainc  is a company responsible for making the software for many IOT devices like smart switches, bulbs and alexa. So this means that 192.168.5.X is some sort of smart device likely a switch or smart Amazon device. 


<img width="771" height="394" alt="image" src="https://github.com/user-attachments/assets/c6bea723-6939-4cf3-89ef-b53cb1fcab6b" />

Now if we filter the logs to capture only the ones for the current stream index( stream index 5). that same source IP address continues to send UDP to a broadcast address until it gives up at packet number 502. So, from this I can make a conclusion. since the device never received the response it was looking for,and by the fact that the smart device never got a answer to its broadcast even after further searching via the devices MAC address. It seems to me that the device gave up after its last attempt.
<img width="852" height="334" alt="image" src="https://github.com/user-attachments/assets/6b74bf3e-90e8-4aa4-b1aa-e0e1fc65947c" />

Next we will take a look at another log were one host device repeatedly tries to make a connection to a external network device but fails.
<img width="935" height="570" alt="image" src="https://github.com/user-attachments/assets/ef02a2d7-5fa4-439b-bb27-95efe9219357" />



