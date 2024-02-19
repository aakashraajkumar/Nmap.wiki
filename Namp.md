### What is subnet?
Subnet is network within network. It just makes the network more efficient by avoiding unnecessary traversal of packets through every router and so on.
through subnetting the routing process of router can eased.

Scanning version running in the entire subnet.

![nmap1](https://github.com/aakashraajkumar/Nmap/assets/73184652/be6bc2ab-6422-4c9b-a4d6-5f600fa114ca)

Here only two Ips are active in the entire subnet and their services are listed down.

### What is firewall and its types?
Firewall is a security system that allows or block the incoming and outgoing traffics to pass through the network based on given set of rules. The Firewall sits between the trusted network and untrusted network in the **internet**(mostly).
Types of Firewalls:
* Proxy-based firewall
* stateful firewall
* New generation firewall
* web-application firewall.

![nmap2](https://github.com/aakashraajkumar/Nmap/assets/73184652/85660261-64c3-4117-945c-55755db58e81)

Here report shows that all the ports of this Ip is closed. This is due to firewall blocked the packets and the host is protected by firewall.

### Use the NMAP command to scan a network and determine which devices are running?

![nmp3](https://github.com/aakashraajkumar/Nmap/assets/73184652/066010f5-ed4e-4e9a-a839-597d055f61ed)

Here the -sn command is nothing but a ping request.

### What is horizontal scanning?

![hnmap](https://github.com/aakashraajkumar/Nmap/assets/73184652/48ebc1b2-c08c-4c0e-9414-1b3e8fe7a796)

Nmap scans multiple ports on each target before moving on to the next target. This means that Nmap will iterate through all the specified ports for one target before moving to the next target in the list. Horizontal scanning is useful when you want to thoroughly analyze a single target's available services before moving on to the next target.

### What is vertical scanning?

Nmap scans a single port across multiple targets before moving on to the next port. This means that Nmap will iterate through all the specified targets for one port before moving to the next port in the list. 

![vnmap](https://github.com/aakashraajkumar/Nmap/assets/73184652/da1a3a08-1a97-40b1-b310-9e4acbb219f4)

### Using nmap for scanning multiple host

store the target IPs in a file and use it in nmap for scanning.

![targetlist](https://github.com/aakashraajkumar/Nmap/assets/73184652/711d7c4c-33db-4cab-95ba-6dc00585b3ad)

### Export report of namp in XML format.

flag -oX denoted the format to be stored as XML.

![xml report](https://github.com/aakashraajkumar/Nmap/assets/73184652/d3729731-7046-4ac1-92a8-ad01bbbfc9fd)

### Scan for OS information of host.

![nmapos](https://github.com/aakashraajkumar/Nmap/assets/73184652/c575c9d8-e157-432a-9c52-08761155d4c1)

### what is ping sweeping.

Ping sweeping, also known as a ping scan or ping sweep, is a technique used to discover live hosts on a network by sending ICMP echo request packets (ping) to a range of IP addresses and analyzing the responses. 

![nmapps](https://github.com/aakashraajkumar/Nmap/assets/73184652/3956e246-c789-43a9-8a9c-cad8ad04eb93)


### What is WAF?

The firewall helps protect web applications by filtering and monitoring. traffic between a web application and the Internet. It typically protects web applications from attacks such as file inclusion and SQL injection.

![nmapwaf](https://github.com/aakashraajkumar/Nmap/assets/73184652/a03346d6-af26-42d3-a425-cc63943faa9b)
