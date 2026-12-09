./lockvm new web debian
(rocky, alma, ubuntu, or any image URL)

---

./lockvm ls
sudo ./lockvm up web
sudo ./lockvm console web

sudo cat /var/lib/lockvm/vm/web/password
Username: admin
Password: <generated password>

sudo ./lockvm allow web in tcp/22
ssh admin@10.77.1.2

---

lockvm allow web out tcp/443 example.com        # domain  -> hostname checked via SNI
lockvm allow web out tcp/443 203.0.113.0/24     # CIDR    -> plain firewall rule, no proxy
lockvm allow web out tcp/443 203.0.113.7        # single IP

lockvm allow web in  tcp/22                    # host -> guest (10.77.N.2)
lockvm allow web in  tcp/80 8080               # publish host:8080 -> guest:80

lockvm allow web out tcp/443 any                # anywhere

lockvm allow web out icmp any
lockvm allow web in  icmp
