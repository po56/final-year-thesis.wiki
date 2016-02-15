## Timed Trace Structure Parameters

### icmp-persec
calculates the number of icmp packets that are received each second. This parameter is usually very high in the case of an **ICMP flood**, **POD** and **Smurf** attack. This is derived from dividing the number of packets received in a trace window by the number of seconds in each window. With the default value being 5, it would be normal for this value to be anywhere between 2 and 10. Anything above this becomes highly suspicious on our network.

### unique sources
uses a linked list structure to store source addresses for the given trace. If the current source address cannot be found in the linked list, we add it to the list and increment the counter for the number of sources. **Since most DDoS attacks use spoofed addresses**, we can expect this value to be unusually high when an attack is taking place (volume and protocol attacks can use **randomly changing source addresses** to make the attack more effective at overwhelming the server, since it is easier to exhaust connections with large number of sources)

###TCP percentages

####TCP SYN Percentage
The percentage of TCP packets with the SYN flag set. This is calculated by dividing the number of packets where the SYN flag was set (and the protocol was TCP) by the total number of packets where the protocol value was TCP. During normal interactions, this value would be expected to be low due to the nature of TCP. The initial setup process can be seen below:

![](http://labs.apnic.net/blabs/wp-content/uploads/2012/05/fig1-296x300.jpg)

After this, during normal traffic it would be expected for most of the TCP packets to have the ACK flag set, acknowledging receipt of data form client to server and visa versa

During a **SYN Flood attack** on the other hand, we expect this value to be extremely high, since the attacker either doesn't ever send and acknowledgement of the server's SYN-ACK, or uses a spoofed address meaning that the server's response simply disappears into a black hole of communicating. All of the incoming SYN requests quickly exhaust the server's available connections and the server uses up processing power with a combination of retransmitting the SYN-ACK waiting for a reply or calculating timeout for each of these sent. The diagram below shows how this takes place:

![](https://ealnet2010a.files.wordpress.com/2011/05/syn_flood.gif)

####TCP ACK Percentage
calculates the percentage of TCP packets with the ACK flag set, using a similar process to the above. During normal usage, we would expect this value to be fairly high (anywhere between 50 and 80 percent), since part of TCP being a reliable protocol means that each receiver has to positively acknowledge each packet sent by the sender. During an attack, especially SYN Flood, we expect this value to be low. 

####TCP FIN Percentage (currently not in use)

###Number of port errors
Holds a count for the number of packets sent with a destination port that is not available on the server. This works by scanning all available ports on first time usage of the app and storing a list of these. If the destination port of a packet is not one listed as available on the server, we increment the value. During a **UDP Flood** attack, we expect this value to be very high, since the way this attack works is by targeting random ports on the user's system, with the goal of overwhelming the target by making it sent numerous ICMP port unreachable messages


