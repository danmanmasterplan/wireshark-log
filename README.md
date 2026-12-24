# wireshark-log

This project's purpose was too use the application angry IP scanner and observe its activity on my local network via Wireshark. However I believe that it is worth, for the sake of comparison, sharing what normal traffic looks like on the network and some interesting finds among the logs.


One example of this is a single log of normal TCP traffic between my PC and a external device.
<img width="1396" height="819" alt="image" src="https://github.com/user-attachments/assets/1eaf9288-a34e-46ed-9935-975e3717bafa" />

In this log we see my computer communicating with a outside device called eacAUTOMATIO to send its data closer to the target. this name outs it as a german MAC address vendor. we also see that since this is being done on port 443 and the PID 19112 is a chrome executable making it very likely that this packet is a part of a communication with a website accessed with Google chrome using a external device outside the local network to get to its destination/ website. later with the same Steam index number we see that it employs the TCP keep alive method to ensure this connection remains open.
<img width="949" height="85" alt="image" src="https://github.com/user-attachments/assets/95209621-8731-4d80-a51b-600e40d9a8a5" />


