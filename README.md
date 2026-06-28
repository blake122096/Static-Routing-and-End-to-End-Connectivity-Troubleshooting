<p align="center">
<img src="https://i.imgur.com/KefTfx6.png" height="80%" width="80%"/>
</p>

<h1>Static Routing and End-to-End Connectivity Troubleshooting</h1> 
<h2>Project Overview</h2>
<p> This project demonstrates the configuration and troubleshooting of IPv4 connectivity between two separate LANs connected through Cisco ISR routers.
</p>
<p> End-to-end communication was initially unavailable because Router1’s transit interface did not have an IPv4 address and neither router contained a route to the remote LAN.
</p>
<p>The issue was resolved by reviewing the existing addressing scheme, configuring the missing router interface, assigning valid IPv4 settings to both endpoints, implementing bidirectional static routes, and validating connectivity through ICMP testing.
</p>
<p> The completed configuration allowed PC0 on the 192.168.0.0/24 network to communicate successfully with PC1 on the 192.168.100.0/24 network.
</p>

<br>


<h2> Static Routing and End-to-End Connectivity Troubleshooting Lab </h2>

<p>
<img src="https://i.imgur.com/4WDvtnv.png" height="80%" width="80%"/>
</p>

<p>
<img src="https://i.imgur.com/MjrmZut.png" height="80%" width="80%"/>
</p>

 

<h2> Troubleshooting Process </h2>
<h3> 1.Verified the Existing Interface Configuration </h3>
<p> The router configurations were reviewed to confirm the addressing already assigned to the local network interfaces.
  <p> Router0: </p>

<p>
<img src="https://i.imgur.com/Q6jR8IX.png"height="80%" width="80%" "/> </p>

<br>
<p>
Router1:
</p>
<p>
  <img src="https://i.imgur.com/MDA6Olb.png" height="80%" width="80%"/>
</p>
<br>
<p>These interfaces served as the default gateways for their respective LANs.</p>
<br>
<h3> 2.Configured the End Devices</h3>

<p>PC0 was configured with the following IPv4 settings:</p>
<p>
<img src="https://i.imgur.com/QkMrlF6.png"height="80%" width="80%" "/>
</p>
<br>


<p> PC1 was configured with the following IPv4 settings:

</p>

<p>
 <img src="https://i.imgur.com/qHUYr6s.png" height="80%" width="80%"/> </p>

 <br>


<p>
Local connectivity was validated by successfully pinging each endpoint’s default gateway.

</p>

<p>
PC0 sucessfully pinging Router0:

</p>

<p>
<img src="https://i.imgur.com/YHbki98.png" height="80%" width="80%"/>
</p>
<br>

<p>
PC1 sucessfully pinging Router1:

</p>

<p>
<img src="https://i.imgur.com/XK20jjw.png" height="80%" width="80%"/>
</p>
<br>

<h3>3. Diagnosed the Router-to-Router Transit Link</h3>

<p>Router0’s GigabitEthernet0/0/1 interface was already configured with 10.10.10.1/30.
</p>
<p>
<img src="https://i.imgur.com/30741xA.png" height="80%" width="80%"/> </p>
<br>
<p>Configuration review revealed that Router1’s corresponding GigabitEthernet0/0/1 interface did not have an IPv4 address.</p>
<p>
<img src="https://i.imgur.com/k3L55JC.png" height="80%" width="80%"/>
</p>
<br>
<p> The interface was configured with the second usable address in the 10.10.10.0/30 transit network: </p>



<p>
<img src="https://i.imgur.com/6wYY6FU.png"height="80%" width="80%" "/>
</p>
<br>
<p> Layer 3 connectivity across the transit link was then verified by successfully pinging 10.10.10.1 from Router1. </p>
<p>
<img src="https://i.imgur.com/3EpESV2.png"height="80%" width="80%" "/>
</p>
<br>
<h3> 4.Implemented Bidirectional Static Routing</h3>
<p> Router0 required a route to the remote 192.168.100.0/24 network:
<p>
<img src="https://i.imgur.com/gJHEBjB.png"height="80%" width="80%" "/> </p>
<br>

<p> Router1 required a return route to the 192.168.0.0/24 network: </p>


  <p><img src="https://i.imgur.com/PUi3xxF.png" height="80%" width="80%"/>
</p>
<br>

<p>The reciprocal static routes provided valid forwarding and return paths between both LANs. </p>


 
<br>
<h3> Root-Cause Analysis </h3>

<p> The loss of end-to-end connectivity was caused by an incomplete Layer 3 configuration.</p>
<p>
Router1’s transit-facing interface lacked an IPv4 address, preventing communication across the 10.10.10.0/30 point-to-point network. Both routers also lacked routes to the remote LAN. </p>

<p>
Configuring the missing transit interface address established inter-router connectivity, while reciprocal static routes enabled communication between the two remote networks.
</p>
<br>

<h3>Verification and Results</h3>

<p>End-to-end connectivity was tested from PC0 to PC1 using ping:</p>

 <p><img src="https://i.imgur.com/MWXZjSD.png" height="80%" width="80%"/>
</p>
<p> The ping was sucessful</p>
<br>

<h2>Skills Demonstrated </h2>
<p>Cisco IOS CLI configuration
 </p>
<p>IPv4 addressing and subnetting</p>
<p>Default-gateway configuration</p>
<p>Static route implementation</p>
<p>Interface-level troubleshooting</p>
<p>Hop-by-hop fault isolation</p>
<p>ICMP connectivity testing</p>
<p>End-to-end network validation</p>



