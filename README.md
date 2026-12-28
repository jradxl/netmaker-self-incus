# Netmaker self-hosted incus  
A self-hosted instance of NetMaker with Docker within an Incus VM  


## NGINX
nginx-siteconfig.conf  
- a rather verbose Nginx web config file used to Reverse Proxy the public VPN host to the Incus VM instance  

nginx-streams.conf
- for Reverse Proxying UDP the public VPN host to the Incus VM instance  

## NFTABLES
- nftables.conf  
I prefer neftables with a explicit nftables.conf file, included here.  
Not that NetClient with use iptables if it finds it installed (perhaps it detects the executable)  
If nftables or none is installed, Netclient is happy with nftables  
Note that Tailscale has iptables as a dependancy, so it using both Netclient and Tailscale on same server, keep with iptables  
(As yet, I've not tested both on same server. DNS confusion?)  
Note. It is preferred to have UPPERCASE chain names (INPUT etc) as this is what Netclient is expecting.  

