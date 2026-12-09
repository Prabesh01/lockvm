### start vm

#### create::

./lockvm new web debian

(rocky, alma, ubuntu, or any image URL)

#### view list::
./lockvm ls

#### start/stop::
./lockvm up web

sudo ./lockvm down web 

---

### connect

#### connect via console::

sudo ./lockvm console web

sudo ./lockvm console web

sudo cat /var/lib/lockvm/vm/web/password

Username: admin

Password: < generated password >

#### connect via ssh::

sudo ./lockvm allow web in tcp/22

ssh admin@10.77.1.2

---

### view logs::

./lockvm log web

### allow/deny::

lockvm allow web out tcp/443 example.com        # domain  -> hostname checked via SNI

lockvm allow web out tcp/443 203.0.113.0/24     # CIDR    -> plain firewall rule, no proxy

lockvm allow web out tcp/443 203.0.113.7        # single IP

lockvm allow web in  tcp/22                    # host -> guest (10.77.N.2)

lockvm allow web in  tcp/80 8080               # publish host:8080 -> guest:80

lockvm allow web out tcp/443 any                # guest -> anywhere

lockvm allow web out icmp any                   # guest -> anywhere

lockvm allow web in icmp                   # host -> guest (10.77.N.2)

### tips

- run command arguments directly like ls, log web::

`while printf '$ '; IFS= read -r cmd; do [ "$cmd" = "exit" ] && break; eval "./lockvm $cmd"; done`

- use lockvm command instead of using ./lockvm binary::

`mkdir -p ~/.local/bin && ln -sf "$PWD/lockvm" ~/.local/bin/lockvm && export PATH="$HOME/.local/bin:$PATH"` 

