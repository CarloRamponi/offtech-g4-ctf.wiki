## For both machines
	a, Secure the SSH connection
		- currently passwordless
		- https://www.redhat.com/sysadmin/eight-ways-secure-ssh
	b, Logging
	c, Firewall
		- only allow traffic from the machines in the network
			- restrict according to IP
			- attention not to lock ourselves out
	d, Ports
		- necessary
			- HTTP (80)
			- SSH (22)
			- HTTPS (443)
				- can be closed in order to prevent SSL related attacks
	e, Vulnerability scanner (https://linuxhint.com/top_vulnerability_scanning_tools/)
		- [Nikto](https://github.com/sullo/nikto)
		- nmap
	f, Rate limiting					
	
	
## Gateway 
	a, firewall				
		- only allow traffic that is aimed at the server
			- any message with the gateway as a target can be dropped
		- only allow TCP and ICMP messages
			-ICMP
				- possibility to to let Echo Requests out from your network, and Echo Replies from the Internet to your network, but not vice versa
				- rate limiting ICMP traffic is the most common and effective mitigation method against flooding
			- no UDP					
	b, NAT
		- hide the server machine			
	c, monitoring
		- if server is getting slow
			- through simple ICMP messages			
	d, IDS / IPS
		- Snort (https://www.snort.org/)
	
					
## Server
	a, firewall				
		- allow ICMP **only** from the gateway
		- drop all UDP			
	b, Apache server
		- https://httpd.apache.org/docs/trunk/misc/security_tips.html
		- hints from forum
			- be sure that the number of MaxServers are not too many for you available memory 
				- otherwise your webserver could go in trashing, not only for a DOS attack, but also for sustained traffic
			- take a look to limitipconn
				- allows web server administrators to limit the number of simultaneous downloads permitted from a single IP address
	c, monitoring
		- as required by the DeterLab description
			- check the content of HTTP requests and who is sending them
			- getting statistics on number of packets and bytes sent
				- in TCP data / TCP SYN / UDP / ICMP and Total categories 
					- so that you can diagnose various DDoS attacks
				- make sure the software monitors the correct interface
			- detecting number of packets and bytes sent by each client IP
				- make sure the software monitors the correct interface			
	d, HTTP
		- allow GET
		- drop all other request types (POST, etc.)							
	e, reduce privileges	
	
	
## Against DoS
	- prepare a response plan
	- aggressively time out half-open connections whenever possible
	- drop malformed and spoofed packages as early as possible
	- rate limit your router to prevent volumetric DDoS attacks
	- set lower thresholds for SYN, ICMP, and UDP flood		
	- tuning your web server to only accept a limited number of connections from a specific IP or subnet
	- routers and firewalls can be configured to disrupt the connections that an intruder maintains with the compromised system by targeting RESET TCP packets at the attacker