# Pop Shell Notes
When you switch roles doing ncat in Pop Shell, don’t forget to change your network adapters accordingly. 

In Pop Shell, we learn how attackers can bypass firewalls when there is no direct communication from the attacker's computer to the victim's computer 

# Understanding How Pop Shell Works 
This evades most firewalls because most firewalls are configured to allow any outbound traffic.  Since Eve controls the computer on her end, she can allow Alice to connect to any port on her computer.  Even if Alice is behind a restrictive firewall that allows port 80 outbound, Eve can allow her to connect to her computer on Port 80 using the same commands above, except 8080 will become 80.

This is similar to how Malware works.  It executes a command and connects back to the attacker's computer system.  Just as in the command above, the malware can push the victim's shell back to the attacker.

