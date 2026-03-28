# networking.md — Networking Reference

---

## Interface & Routing

```bash
ip a                              # show all interfaces and IPs
ip link show                      # interface status
ip route                          # routing table
ip route add 10.0.0.0/8 via 192.168.1.1   # add a static route

# legacy equivalents
ifconfig                          # show interfaces (deprecated)
route -n                          # show routing table (deprecated)
```

---

## Connectivity

```bash
ping -c 4 8.8.8.8                 # send 4 ICMP packets
traceroute google.com             # trace hops to a host
tracepath google.com              # traceroute without root
mtr google.com                    # live traceroute (combine ping + traceroute)
curl -I https://example.com       # get HTTP response headers only
curl -v https://example.com       # verbose — full request/response
wget -q -O - https://example.com  # fetch URL, print to stdout
```

---

## DNS

```bash
nslookup example.com              # basic DNS lookup
dig example.com                   # detailed DNS query
dig example.com MX                # MX records (mail)
dig example.com ANY               # all record types
dig @8.8.8.8 example.com          # query specific DNS server
host example.com                  # simple reverse/forward lookup
cat /etc/resolv.conf              # configured DNS servers
```

---

## Ports & Sockets

```bash
ss -tlnp                          # listening TCP ports + process names
ss -ulnp                          # listening UDP ports
ss -s                             # socket statistics summary
netstat -tlnp                     # same as ss (older systems)
lsof -i :8080                     # what's using port 8080
fuser 8080/tcp                    # PID using port 8080
```

---

## SSH

```bash
ssh user@host                         # basic connection
ssh -p 2222 user@host                 # custom port
ssh -i ~/.ssh/id_rsa user@host        # specify private key
ssh -L 8080:localhost:80 user@host    # local port forwarding
ssh -R 9090:localhost:3000 user@host  # remote port forwarding
ssh -D 1080 user@host                 # SOCKS proxy via SSH
ssh -N -f -L 5432:db:5432 user@host  # background tunnel, no shell
```

**Config shortcut** (`~/.ssh/config`):

```
Host devbox
    HostName 192.168.1.50
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    Port 22
```

```bash
ssh devbox     # now works as a shortcut
```

**Key management:**

```bash
ssh-keygen -t ed25519 -C "your@email.com"        # generate key pair
ssh-copy-id user@host                             # copy public key to server
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys  # manual equivalent
```

---

## File Transfer

```bash
scp file.txt user@host:/tmp/              # copy to remote
scp user@host:/var/log/app.log .          # copy from remote
scp -r dir/ user@host:/opt/              # recursive copy
rsync -avz dir/ user@host:/opt/dir/      # sync directory (efficient)
rsync -avz --delete dir/ user@host:/opt/ # sync and delete extras

# serve files locally
python3 -m http.server 8080

# download from that server
wget http://10.0.0.1:8080/file.txt
curl -O http://10.0.0.1:8080/file.txt
```

---

## Netcat

```bash
nc -lvnp 4444                     # listen on port 4444
nc 10.0.0.1 4444                  # connect to host
nc -zv host 20-100                # port scan range
echo "hello" | nc host 1234       # send data
nc -lvnp 8080 < file.txt          # serve a file once
```

---

## Traffic Inspection

```bash
tcpdump -i eth0                           # capture on interface
tcpdump -i eth0 port 80                   # filter by port
tcpdump -i eth0 host 10.0.0.1            # filter by host
tcpdump -i eth0 -w capture.pcap          # write to file
tcpdump -r capture.pcap                  # read from file
tcpdump -A -i eth0 port 80               # print ASCII output

# analyze with tshark (Wireshark CLI)
tshark -r capture.pcap -Y "http"
```

---

## Firewall (iptables / ufw)

```bash
# ufw (simple frontend)
ufw status
ufw allow 22
ufw allow 8080/tcp
ufw deny from 10.0.0.5
ufw enable

# iptables (raw)
iptables -L -n -v                 # list rules
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -s 10.0.0.5 -j DROP
```
