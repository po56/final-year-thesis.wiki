## Timed Trace Structure Parameters

### icmp-persec
calculates the number of icmp packets that are received each second. This parameter is usually very high in the case of an **ICMP flood**, **POD** and **Smurf** attack. This is derived from dividing the number of packets received in a trace window by the number of seconds in each window. With the default value being 5, it would be normal for this value to be anywhere between 2 and 10. Anything above this becomes highly suspicious on our network.

### unique sources
uses a linked list structure to store source addresses for the given trace. If the current source address cannot be found in the linked list, we add it to the list and increment the counter for the number of sources. **Since most DDoS attacks use spoofed addresses**, we can expect this value to be unusually high when an attack is taking place (volume and protocol attacks can use **randomly changing source addresses** to make the attack more effective at overwhelming the server, since it is easier to exhaust connections with large number of sources)

###TCP percentages


