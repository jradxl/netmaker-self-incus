# Netmaker self-hosted incus  
A self-hosted instance of NetMaker with Docker within an Incus VM.  


## NGINX
nginx-siteconfig.conf  
- a rather verbose Nginx web config file used to Reverse Proxy the public VPN host to the Incus VM instance.  
I've been using HostWorld UK [https://hostworld.uk], VPS-3 (100GB Storage, 4x vCPU, 4GB RAM) at £99.99+VAT as quite resonable.  

nginx-streams.conf
- for Reverse Proxying UDP the public VPN host to the Incus VM instance.  
I've not found an Incus proxy to work for either tcp or udp in this context.  

## NFTABLES
- nftables.conf  
I prefer neftables with a explicit nftables.conf file, included here.  
Note. NetClient will use iptables if it finds it installed (perhaps it detects the executable).  
If nftables or none is installed, Netclient is happy with nftables.  
Note.Tailscale has iptables as a dependancy, so it using both Netclient and Tailscale on same server, keep with iptables.  
(As yet, I've not tested both on same server. DNS confusion?).  
Note. It is preferred to have UPPERCASE chain names (INPUT etc) as this is what Netclient is expecting.  

## ACME.SH
I used acme.sh for years and been happy with it. [https://zerossl.com/p/acme-sh].  
Since Netmaker suggests domains like, https://dashboard.netmaker.example.com  
Be sure to issue certificates additionally including the wildcard for the dual labelled subdomain [eg. -d '*.netmaker.example.com'].  

