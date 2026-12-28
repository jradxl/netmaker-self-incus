# Netmaker self-hosted incus  
A self-hosted instance of NetMaker with Docker within an Incus VM.  


## NGINX
nginx-siteconfig.conf  
- a rather verbose Nginx web config file used to Reverse Proxy the public VPN host to the Incus VM instance.  
I've been using HostWorld UK [https://hostworld.uk], VPS-3 (100GB Storage, 4x vCPU, 4GB RAM) at £99.99+VAT as quite resonable.  

nginx-streams.conf
- for Reverse Proxying UDP the public VPN host to the Incus VM instance.  
I've not found an Incus proxy to work for either tcp or udp in this context.  
Needs [apt install libnginx-mod-stream], and the stream config entered into [/etc/nginx/nginx.conf].  

## NFTABLES
- nftables.conf  
I prefer nftables with a explicit nftables.conf file, included here.  
Note. NetClient will use iptables if it finds it installed (perhaps it detects the executable).  
If nftables or none is installed, Netclient is happy with nftables.  
Note.Tailscale has iptables as a dependancy, so it using both Netclient and Tailscale on same server, keep with iptables.  
(As yet, I've not tested both on same server. DNS confusion?).  
Note. It is preferred to have UPPERCASE chain names (INPUT etc) as this is what Netclient is expecting.  
WARNING: if you run [systemctl restart nftables] this will flush the Incus and Netclient rules too.  
It is important to restart these as well, or reboot.  

## ACME.SH
I have used acme.sh for years and been happy with it. [https://zerossl.com/p/acme-sh].  
Since Netmaker suggests domains like, [https://dashboard.netmaker.example.com].  
Be sure to issue certificates additionally including the wildcard for the dual labelled subdomain [eg. -d '*.netmaker.example.com'].  

## NetMaker install
Create an Incus VM with required features, (I've not tried a Container).  
[incus launch images:ubuntu/24.04 nmaker1 --vm -d eth0,ipv4.address=10.76.239.30 -c limits.memory=2GiB -c limits.cpu=2 -d root,size=20GiB -c boot.autostart=true ].  
Ensure the VM has wget installed.  
As this was my first installation of NetMaker I used their install script.  
See: [https://docs.netmaker.io/docs/server-installation/quick-install].  
Installer: [wget -qO /root/nm-quick.sh https://raw.githubusercontent.com/gravitl/netmaker/develop/scripts/nm-quick.sh && sudo chmod +x /root/nm-quick.sh && sudo /root/nm-quick.sh].  
(Above works, whereas link in their Docs doesn't].  
I used this script to completion and it worked! But this will start Caddy and get new certs for the subdomain you entered.  
In my case, as I use the base domain for other things, I didn't like the idea of different certs.  
So this write up is how I use Netmaker, with Nginx acting as the front to my single multi-domain cert.  
Perhaps the script could be aborted at about line 796, and the user proceding manually guided byt the remainer of the script.

## Netmaker UI
Sadly this is not fully open-source. The github repository has not been updated in 3 years.  
So one is forced to use the Docker image, which means one might as well use Docker for everything.  

## Caddyfile
- /root/netmaker/Caddyfile inside the VM.  
Eventually I decided on modifying the Caddyfile to downrgrade all domains to http, stopping Caddy from requesting any, and using custom ports to export to Incus host.  
I chose a unique port for each subdomain so I could play with thing being on/off.  
I downgraded MQ to 1883 as this is the default non-encrypted port.  
I've yet to understand [default-gateway.{$NM_DOMAIN}]. ToDo!  
Remember to expose the ports you configure in docker-compose.yml to the Ports section of Caddy.  

## Docker Compose
- /root/netmaker/docker-compose.yml inside the VM.  
I changed to [restart: unless-stopped].  
See other changes from https to http.  

## Netclient
The NetMaker installer will install the client too, so the Incus VM will appear in your Network.  

## Incus iptables
iptables is installed by default in the Incus VM. Both Incus and Netclient rules will be added.  
I have made no modifications.  
For reference, [incus-iptables-defaults.txt] has been added.  


Dec 26

