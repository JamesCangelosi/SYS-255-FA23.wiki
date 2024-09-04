Setting up the environments for our class is the necessary first step for our class.

I've never configured a full network of systems from the POV of a system administrator. I was pretty nervous to break anything so I made sure to take snapshots whenever I ran a command I wasn't 100% confident in.

I started on the pfSense firewall, setting up the WAN on 10.0.17.101, and the LAN on 10.0.5.2. 

Once I transitioned to the workstation, I created a new local admin account so I wasn't tied to the default Champuser.

I set up the wks to the LAN and ran an ipconfig to confirm my IP was correctly set.

Typing 10.0.5.2 (The pfSense LAN) into the search bar brought me to the newly created pfSense webconfigurator.

It was here that I set the DNS to 8.8.8.8 (google DNS) and the secondary to 1.1.1.1 (cloudflare DNS).

