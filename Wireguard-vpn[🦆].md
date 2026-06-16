
## Wireguard VPN [🦆]
At its core, all WireGuard does is create an interface from one computer to another. It doesn’t really let you access other computers on either end of the network, or forward all your traffic through the VPN server, or anything like that. It just connects two computers, directly, quickly and securely.

Basically, for each computer (peer) we have to configure an interface, with an IP address, a private key and a listening port. Then we have to list the public keys of all the peers we wants to connect.

The configuration will be written in a `.conf` file. For details about this configuration file, see this [tutorial](https://www.stavros.io/posts/how-to-configure-wireguard/). 

In our setup, we have a server peer (the pi) to which all client peers (the other devices) connect.  

We will follow the official Pi-hole guide for setup Wireguard. All the necessary steps are briefly summarized below, however for a more detailed description, you can follow the [guide](https://docs.pi-hole.net/guides/vpn/wireguard/server/) as well.

### Install Wireguard
1. Install Wireguard

    ```bash
    $ sudo apt update
    $ sudo apt install wireguard wireguard-tools
    ```

2. Use a sudo shell to generate the server public and private keys in the `/etc/wiregurard/` folder

    ```bash
    $ sudo -i
    $ cd /etc/wireguard/
    $ umask 077  # This makes sure credentials don't leak in a race condition
    $ wg genkey | tee server.key | wg pubkey > server.pub
    ```

    💡 This will generate two files, the private key `server.key` file and public key `server.pub` file. The public key is for telling the world, the privatekey file is secret and should stay on the computer it was generated on. You'll need to paste the contents of these files in the config file, since WireGuard doesn’t support referencing them by path yet.

3. Create the `/etc/wireguard/wg0.conf` file and paste the following content

    ```ini
    [Interface]
    Address = 10.100.0.1/24, fd08:4711::1/64
    ListenPort = 47111
    ```  

    💡 In the `[Interface]` section of the config file we configure the peer's wireguard network interface. We assign a static IP address to the interface, so `10.100.0.1` will be our server IP address (where `10.100.0` is the network part). To the other peers we will assign different IPs.

    ⚠️ Don't forget to open the `47111/udp` port on your router

4. Add the server's private key (written in the `server.key` file) to the config file, then exit the sudo session

    ```bash
    $ echo "PrivateKey = $(cat /etc/wireguard/server.key)" >> /etc/wireguard/wg0.conf
    $ exit
    ```

5. Start the interface

    ```bash
    $ sudo systemctl start wg-quick@wg0.service
    ```
To check everything is running, you can run

```bash
$ sudo wg
```

the output should be something like 

```bash
interface: wg0
  public key: XYZ123456ABC=   ⬅ Your public key will be different
  private key: (hidden)
  listening port: 47111
```

Also, running `ifconfig`, you should see a `wg0` interface listed.

### Add clients
Wireguard creates peer-to-peer connections (called VPN tunnels) between devices. Each peer must have a `.conf` file containing its Wireguard interface configuration (the `[Interface]` section) and list of `[Peer]` sections, one for each peer it will be connected to.

So, to create a connection between our server and client we have make two configuration steps:

1. Create a `.conf` file for the client (also known as `VPN Profile`): this file will contain the client's interface configuration and a `[Peer]` section containing the parameters for the connection with the server
2. Create, in the server's `.conf` file, a `[Peer]` section containing the parameters for the connection with the client

> 💡 For the sake of simplicity, we will create the client's `.conf` file on the server itself. This, however, means that you need to store this config file securely, as it contains the private key of your client. An alternative way of doing this is to generate the `.conf` file locally on your client and add the necessary lines to your server's configuration.


#### Setup the configuration environment
1. Enter in a sudo session an set variables

    ```bash
    $ sudo -i
    $ cd /etc/wireguard/
    $ umask 077
    $ name="client-name"
    ```

    ⚠️ Change the `name` variable value with the name you want give to the new client, for example `vincenzo-laptop`

2. Generate the client's private and public keys

    ```bash
    $ wg genkey | tee "/etc/wireguard/clients/${name}.key" | wg pubkey > "/etc/wireguard/clients/${name}.pub"
    ```

    ⚠️ Create the `/etc/wireguard/clients/` folder if doesn't exists

3. Generate a pre-shared key (PSK) 

    We furthermore generate a pre-shared key (PSK) in addition to the keys above. This adds an additional layer of symmetric-key cryptography to be mixed into the already existing public-key cryptography and is mainly for post-quantum resistance.

    ```bash
    $ wg genpsk > "/etc/wireguard/clients/${name}.psk"
    ```

#### Create the client's `.conf` file
4. Create the client's `.conf` file
   
    ```bash
    $ echo "[Interface]" > "/etc/wireguard/clients/${name}.conf"
    ```

5. Add the IP address to the client's `.conf` file

    The `Address` setting of the `[Interface]` section sets the peer's static IP, so make sure to increment it for each client you add to Wireguard. 

    ```bash
    $ echo "Address = 10.100.0.[X]/32, fd08:4711::[X]/128" >> "/etc/wireguard/clients/${name}.conf"
    ```
    ⚠️ Don't forget to edit the `[X]` part of the address. Increment it for each client you add

6. Add the DNS setting and client's private key to the client's `.conf` file

    ```bash
    $ echo "DNS = 10.100.0.1" >> "/etc/wireguard/clients/${name}.conf"
    $ echo "PrivateKey = $(cat "/etc/wireguard/clients/${name}.key")" >> "/etc/wireguard/clients/${name}.conf"
    ```

    💡 We set the server's IP `10.100.0.1` as `DNS` setting since we will install Pi-hole on the server

7. Add the server's connection parameters as `[Peer]` section of the client's `.conf` file

    Edit the `/etc/wireguard/clients/${name}.conf` file and paste the following content at the end

    ```ini
    [Peer]
    AllowedIPs = 10.100.0.1/32, fd08:4711::1/128  # ⬅ Allows only comunication with the server
    # OR AllowedIPs = 10.100.0.0/24, fd08:4711::1/64 ⬅ Allows comunication between all peers in the wireguard's network
    Endpoint = [your public IP or domain]:47111
    PersistentKeepalive = 25
    ```

    💡 About these parameters:
    - `AllowedIPs`: see the the section [Split Tunnel vs Full Tunnel](#split-tunnel-vs-full-tunnel)
    - `Endpoint`: set your server public IP or domain. Tipically, your duckdns domain
    - `PersistentKeepalive`: see the note on the [pihole](https://docs.pi-hole.net/guides/vpn/wireguard/client/#create-client-configuration) documentation. Briefly, we send a keepalive packet every 25 second to the server to prevent the (router/server's) NAT deletes the client's mapping rule

8. Add the server's public key and the pre-shared key to the client's `.conf` file

    ```bash
    $ echo "PublicKey = $(cat /etc/wireguard/server.pub)" >> "/etc/wireguard/clients/${name}.conf"
    $ echo "PresharedKey = $(cat "/etc/wireguard/clients/${name}.psk")" >> "/etc/wireguard/clients/${name}.conf"
    ```

Now, your client's `.conf` file (i.e. `/etc/wireguard/clients/${name}.conf`) should look like this

```ini
[Interface]
Address = 10.100.0.[X]/32, fd08:4711::[X]/128
DNS = 10.100.0.1
PrivateKey = XYZ123456ABC=

[Peer]
AllowedIPs = 10.100.0.1/32, fd08:4711::1/128
Endpoint = [your public IP or domain]:47111
PersistentKeepalive = 25
PublicKey = XYZ123456ABC=
PresharedKey = XYZ123456ABC=
```

#### Add the new client to the server's `.conf` file
9. Now we have to add a new `[Peer]` section in the server's `.conf` file with the client's connection parameters

    ```bash
    $ echo "# ${name}" >> /etc/wireguard/wg0.conf
    $ echo "[Peer]" >> /etc/wireguard/wg0.conf
    $ echo "PublicKey = $(cat "/etc/wireguard/clients/${name}.pub")" >> /etc/wireguard/wg0.conf
    $ echo "PresharedKey = $(cat "/etc/wireguard/clients/${name}.psk")" >> /etc/wireguard/wg0.conf
    $ echo "AllowedIPs = 10.100.0.[X]/32, fd08:4711::[X]/128" >> /etc/wireguard/wg0.conf
    $ echo "" >> /etc/wireguard/wg0.conf
    ```

    ⚠️ Don't forget to replace the `[X]` part of the `AllowedIPs` setting with the client's IP address set in step 5

The server's `.conf` file (i.e. `/etc/wireguard/wg0.conf`) should look like this

```ini
[Interface]
Address = 10.100.0.1/24, fd08:4711::1/64
ListenPort = 47111
PrivateKey = XYZ123456ABC=

# ... other [Peer] sections

# client-name
[Peer]
PublicKey = XYZ123456ABC=
PresharedKey = XYZ123456ABC=
AllowedIPs = 10.100.0.[X]/32, fd08:4711::[X]/128
```

10. Reload your server config to add the new client, then exit the sudo session

    ```bash
    $ wg syncconf wg0 <(wg-quick strip wg0)
    $ exit
    ```

#### Connect your client and test the connection
You can now copy the client's `.conf` file to your client. If the client is a mobile device such as a phone, `qrencode` can be used to generate a scanable QR code:

```bash
$ sudo -i
$ sudo qrencode -t ansiutf8 < "/etc/wireguard/clients/${name}.conf"
$ exit
```

>💡 You can directly scan this QR code with the official WireGuard app after clicking on the blue plus symbol in the lower right corner


After creating/copying the `.conf` file to your client, you may use the client you prefer to connect to your sever.

You can check if your client successfully connected by running

```bash
$ sudo wg
```

on the server. If everything works, it should show some traffic for your client:

```bash
interface: wg0
  public key: XYZ123456ABC=          ⬅ Your server's public key will be different
  private key: (hidden)
  listening port: 47111

peer: XYZ123456ABC=   ⬅ Your peer's public key will be different
  preshared key: (hidden)
  allowed ips: 10.100.0.2/32
  latest handshake: 32 seconds ago
  transfer: 3.43 KiB received, 188 B sent
```

### (Optional) Route all internet traffic through the VPN Tunnel
>💡 This section is optional: if you want to route only the DNS queries through the VPN, you can skip this part

#### Split Tunnel vs Full Tunnel
In the steps above we have configured a *split tunnel*. In this configuration, only DNS packets are routed through the tunnel, while the internet trafic still remains free. Instead, in a *full tunnel* all the internet traffic is routed through the tunnel.

That's mainly configured by the `AllowedIPs` setting, on the client `.conf` file. 

The `AllowedIPs` setting acts as [a routing table when sending packets, and an ACL when receiving packets](https://www.wireguard.com/#cryptokey-routing). When a peer tries to send a packet to an IP, it will check `AllowedIPs`, and if that IP appears in the list, the packet will be routed through the WireGuard interface. When the peer receives a packet over the wiregurad interface, it will check `AllowedIPs` again, and if the source address is not in the list, it will be dropped.

We need to change some roules on the server's firewall to allow the packets forwarding, but basically to route the packets trough the tunnel we need simply to edit the client's `AllowedIPs` setting.

#### Enable IP forwarding on the server
1. Edit the file `/etc/sysctl.d/99-sysctl.conf` and uncomment the lines

    ```ini
    net.ipv4.ip_forward = 1
    net.ipv6.conf.all.forwarding = 1
    ```

2. Save the file and apply the new options

    ```bash
    $ sudo sysctl -p
    ```

    If you see the options repeated like
    
    ```bash
    net.ipv4.ip_forward = 1
    net.ipv6.conf.all.forwarding = 1
    ```

    they were enabled successfully.

Now your Wireguard server is able to forward the packets coming from the wireguard interfce `wg0` to other interfaces (like the `eth0`).

#### Enable NAT on the server
Now we have to edit the Wireguard server’s firewall to add rules that will ensure traffic to and from the server and clients is routed correctly.

We will use the Wireguard `PostUp` and `PreDown` configuration settings. The `PostUp` lines will run when the Wireguard server starts, the `PreDown` lines run when the Wireguard Server stops the VPN inteface. In this way we can add the NAT rules when the wireguard interface is up and delete them when the wireguard interface is taken down.

1. Stop the `wg0` interface

    ```bash
    $ sudo systemctl stop wg-quick@wg0.service
    ```

2. Edit the `/etc/wireguard/wg0.conf` file and add these lines under the `[Interface]` section

    ```bash
    PostUp = nft add table ip wireguard; nft add chain ip wireguard wireguard_chain {type nat hook postrouting priority srcnat\; policy accept\;}; nft add rule ip wireguard wireguard_chain counter packets 0 bytes 0 masquerade
    PostUp = nft add table ip6 wireguard; nft add chain ip6 wireguard wireguard_chain {type nat hook postrouting priority srcnat\; policy accept\;}; nft add rule ip6 wireguard wireguard_chain counter packets 0 bytes 0 masquerade
    PreDown = nft delete table ip wireguard
    PreDown = nft delete table ip6 wireguard
    ```

    ⚠️ You may need to change the `eth0` interface with the one you use to connect to the LAN and to internet (for example, if you use wifi instead of ethernet). You can find the correct interface with the command `ip route list default`

3. Restart the `wg0` interface

    ```bash
    $ sudo systemctl start wg-quick@wg0.service
    ```

>💡 Some details about the lines we have added to the configuration file:
> - `nft add table ip wireguard; ...`: this rule configures *masquerading*, i.e. rewrites IPv4 traffic that comes in on the wireguard `wg0` interface to make it appear like it originates directly from the Wireguard server’s public IPv4 address
> - `nft add table ip6 wireguard; ...`: same as the previous one, but for IPv6


#### Accessing your home LAN
>⚠️ The following assumes you have already prepared your server for [IP forwarding](#enable-ip-forwarding-on-the-server) and [enabled NAT](#enable-nat-on-the-server).

Simply edit the client's `.conf` file (**NOT the server's one**) and add your home network IP (generally, `192.168.1.0/24`) to the `AllowedIPs` setting in the `[Peer]` section.

Example of a client's `.conf` file configured with LAN access. Note the `AllowedIPs` setting:
```ini
[Interface]
Address = 10.100.0.[X]/32, fd08:4711::[X]/128
DNS = 10.100.0.1
PrivateKey = XYZ123456ABC=

[Peer]
AllowedIPs = 10.100.0.1/32, fd08:4711::1/128, 192.168.1.0/24
Endpoint = [your public IP or domain]:47111
PersistentKeepalive = 25
PublicKey = XYZ123456ABC=
PresharedKey = XYZ123456ABC=
```

With this configuration, when your client (outside the LAN) tries to send a packet to an IP address into your LAN (i.e. its destination address is in the `192.168.1.0` range), that packet will be intercepted by the wireguard interface and routed through the tunnel to the server. Then, the server will forward it to the right LAN client.

>💡 You can also add this only to some client's `.conf` files. In this way, you'll enable the LAN access feature for only some clients, leaving the other ones isolated from your LAN.

Use this command to quickly edit the `AllowedIPs` setting of a client's `.conf`file:

```bash
$ sudo sed -i '/^AllowedIPs =/ s/$/, 192.168.1.0\/24/' /etc/wireguard/clients/CLIENT-CONF.conf
```

Or, use this command to quickly enable the LAN access feature for all the client's `.conf` files in your `/etc/wireguard/clients/` folder

```bash
$ sudo find /etc/wireguard/clients/ -type f -name "*.conf" -exec sed -i '/^AllowedIPs =/ s/$/, 192.168.1.0\/24/' {} \;
```

>⚠️ Don't forget to share the edited `.conf` file with your client

#### Route the entire Internet traffic through the WireGuard tunnel
>⚠️ The following assumes you have already prepared your server for [IP forwarding](#enable-ip-forwarding-on-the-server) and [enabled NAT](#enable-nat-on-the-server).

Simply edit the client's `.conf` file (**NOT the server's one**) and add the default route (`0.0.0.0/0` for IPv4 and `::/0` for IPv6) to the `AllowedIPs` in the [Peer] section.

```ini
# you can remove all other IPs, since the default route already include them
AllowedIPs = 0.0.0.0/0, ::/0
```

With this configuration, all packets sent by the client will be intercepted by the wireguard interface and routed through the tunnel.

>💡 Instead of editing your existing client's configuration, you can create a copy with the modified `AllowedIPs` line as above. This will give you two VPN profiles and you can decide - at any time from mobile - which variant you want. 

Use this command to quickly create a copy of a client's `.conf` file, with the `AllowedIPs` setting edited to route all packets through the tunnel:

```bash
$ sudo sed '/AllowedIPs =/c\AllowedIPs = 0.0.0.0/0, ::/0' /etc/wireguard/clients/CLIENT-CONF.conf > /etc/wireguard/clients/CLIENT-CONF-full.conf
```

For example, if you have a `vincenzo-laptop.conf`:

```bash
sudo sed '/AllowedIPs =/c\AllowedIPs = 0.0.0.0/0, ::/0' /etc/wireguard/clients/vincenzo-laptop.conf > /etc/wireguard/clients/vincenzo-laptop-full.conf
```

>⚠️ Don't forget to share the edited `.conf` file with your client

### Bonus: Add new clients with a single command
Use this script to add new clients with a single command

<details>
<summary>✨ Click to see the code</summary>

```bash
#! /usr/bin/env bash
# Usage: ./wg-add.sh [-h] [-f] peer_id peer_name server_domain
# Add new peers to the wireguard network
#
#   -h                               Show this help and exits
#   -f               OPTIONAL        Force overwrite of (eventually) existing configuration files for the same peer_name
#
#   peer_id          REQUIRED        Peer ID. Must be an integer. Will be used for the peer's IP address
#   peer_name        REQUIRED        String to identify the peer
#   server_domain    REQUIRED        Public IP or DOMAIN of the server
#
# Examples:
#          ./wg-add.sh 2 "peters-laptop" "domain.example.com"
#          ./wg-add.sh -f 3 "annas-android" "domain.example.com"
#
# Note: This script must be run in a sudo -i session

# Global parameters
FORCE='false'
SUBNET_IPV4="10.100.0."
SUBNET_IPV6="fd08:4711::"
LOCAL_LAN="192.168.1.0\/24"

display_usage() {
	echo -e "Usage: $0 [-h] [-f] peer_id peer_name server_domain"
        echo -e "Add new peers to the wireguard network"
        echo -e "  "
        echo -e "  -h \t \t \t \t Show this help and exits"
        echo -e "  -f \t \t OPTIONAL \t Force overwrite of (eventually) existing configuration files for the same peer_name. Keys will NEVER be overwritten!"
        echo -e "  "
        echo -e "  peer_id \t REQUIRED \t Peer ID. Must be an integer. Will be used for the peer's IP address"
        echo -e "  peer_name \t REQUIRED \t String to identify the peer"
        echo -e "  server_domain  REQUIRED \t Public IP or DOMAIN of the server"
        echo -e "  "
        echo -e "Examples:"
        echo -e "         $0 2 \"peters-laptop\" \"domain.example.com\""
        echo -e "         $0 -f 3 \"annas-android\" \"domain.example.com\""
        echo -e "  "
        echo -e "Note: This script must be run in a sudo -i session"
}

# Parse command line options
while getopts ':fh' OPTION
do
  case "${OPTION}" in
    f)
      FORCE='true'
      ;;
    h)
      display_usage
      exit 0
      ;;
   \?) echo "$0: Error: Invalid option: -${OPTARG}" >&2; exit 1;;
    :) echo "$0: Error: option -${OPTARG} requires an argument" >&2; exit 1;;
  esac
done

shift $((OPTIND - 1))

# if less than three arguments supplied, display usage
if [ $# -le 2 ]
then
        echo -e "Wrong number of arguments!\n">&2
        display_usage
        exit 1
fi

# FROM NOW THE SCRIPT MUST BE RUNNED AS ROOT USER
# display usage if the script is not run as root user
if [[ "$EUID" -ne 0 ]]; then
        echo "This script must be run in a sudo -i session!">&2
        exit 1
fi

echo "** Wireguard peers configuration script **"

peer_id="$1"
ipv4="${SUBNET_IPV4}${peer_id}"
ipv6="${SUBNET_IPV6}${peer_id}"
server4="${SUBNET_IPV4}1"
server6="${SUBNET_IPV6}1"
target="${3}:47111"
name="$2"

serverpubkey="/etc/wireguard/server.pub"
privkey="/etc/wireguard/clients/${name}.key"
pubkey="/etc/wireguard/clients/${name}.pub"
pskey="/etc/wireguard/clients/${name}.psk"

serverconf="/etc/wireguard/wg0.conf"
clientconf="/etc/wireguard/clients/${name}.conf"
clientfullconf="/etc/wireguard/clients/${name}-full.conf"

echo -e "Generating configuration files for ${peer_id}/${name} [server: ${target}]"
echo -e "  "

umask 077

if ${FORCE}; then
    echo -e "Force Mode:"
    if [[ -f ${clientconf} ]]; then
      echo -e "  Existing configuration file '${name}.conf' will be overwritten"
      rm ${clientconf}
    fi
    if [[ -f ${clientfullconf} ]]; then
      echo -e "  Existing configuration file '${name}-full.conf' will be overwritten"
      rm ${clientfullconf}
    fi
    echo -e "  "
fi

if [[ ! -f ${clientconf} && ! -f ${clientfullconf} ]]; then
    # Generate client's keys
    echo "Generating client's keys:"

    if [[ ! -f ${privkey} && ! -f ${pubkey} ]]; then
      wg genkey | tee ${privkey} | wg pubkey > ${pubkey}
      echo "  Private Key and Public Key files generated successfully"
    else
      echo "  Private Key and Public Key files already exists"
    fi

    if [[ ! -f ${pskey} ]]; then
      wg genpsk > ${pskey}
      echo "  PreShared Key file generated successfully"
    else
      echo "  PreShared Key file already exists"
    fi
    echo -e "  "

    # Create client's config files
    echo "Generating client's configuration files:"

    # Split tunnel
    echo "[Interface]" > ${clientconf}
    echo "Address = ${ipv4}/32, ${ipv6}/128" >> ${clientconf}
    echo "DNS = ${server4}, ${server6}" >>  ${clientconf} #Specifying DNS Server
    echo "PrivateKey = $(cat ${privkey})" >> ${clientconf}
    echo "" >> ${clientconf}
    echo "[Peer]" >> ${clientconf}
    echo "PublicKey = $(cat ${serverpubkey})" >> ${clientconf}
    echo "PresharedKey = $(cat ${pskey})" >> ${clientconf}
    echo "Endpoint = ${target}" >> ${clientconf}
    echo "AllowedIPs = ${server4}/32, ${server6}/128" >> ${clientconf} # clients isolated from one another
    # echo "AllowedIPs = ${subnet_ipv4}0/24, ${subnet_ipv6}/64" >> ${clientconf} # clients can see each other
    echo "PersistentKeepalive = 25" >> ${clientconf}

    echo "  Split tunnel configuration file generated successfully"

    # Full tunnel
    sed '/AllowedIPs =/c\AllowedIPs = 0.0.0.0/0, ::/0' ${clientconf} > ${clientfullconf}

    echo "  Full tunnel configuration file generated successfully"
    echo -e "  "

    read -p "Enable LAN access? [y/n]? " -n 1 -r CONT
    echo
    if [[ $CONT =~ ^[Yy]$ ]]
    then
      sed -i "/^AllowedIPs =/ s/$/, ${LOCAL_LAN} /" ${clientconf}
      echo -e "Local LAN access enabled"
      echo -e "  "
    fi

    # Add to the server's configuration
    echo "Adding the client to the server's peers list"
    echo "# $name" >> "${serverconf}"
    echo "[Peer]" >> "${serverconf}"
    echo "PublicKey = $(cat ${pubkey})" >> "${serverconf}"
    echo "PresharedKey = $(cat ${pskey})" >> "${serverconf}"
    echo "AllowedIPs = ${ipv4}/32, ${ipv6}/128" >> "${serverconf}"
    echo "" >> "${serverconf}"

    echo -e "  "

    echo -e "Securing files"
    chown -R root:root ${privkey} ${pubkey} ${pskey} ${clientconf} ${clientfullconf}
    chmod -R og-rwx ${privkey} ${pubkey} ${pskey} ${clientconf} ${clientfullconf}

    echo -e " "

    echo "Reloading server configuration"
    wg syncconf wg0 <(wg-quick strip wg0)
else
    echo -e "Configuration files already exists"
fi

echo -e "  "

echo -e "New Wireguard client added successfully!"
echo -e "  Client IP Addresses: ${ipv4}, ${ipv6}"
echo -e "  Split Tunnel configuration file: ${clientconf}"
echo -e "  Full Tunnel configuration file: ${clientfullconf}"
echo -e "  "

# Print QR code scannable by the Wireguard mobile app on screen
read -p "Print scannable QR codes [y/n]? " -n 1 -r CONT
echo
if [[ $CONT =~ ^[Yy]$ ]]
then
  echo -e "Printing shareable QR codes"
  echo -e "  "

  echo -e "QR code for: ${clientconf}"
  qrencode -t ansiutf8 < ${clientconf}

  echo -e "  "
  echo -e "QR code for: ${clientfullconf}"
  qrencode -t ansiutf8 < ${clientfullconf}

  echo -e "  "
  echo -e "Scan them with the Wireguard mobile app"
fi
```

</details>

To install, paste the content of the script above in a `wg-add.sh` file elsewhere, then, copy it to the `/usr/local/bin`:

```bash
$ sudo chmod +x wg-add.sh
$ sudo cp wg-add.sh /usr/local/bin/wg-add
$ sudo chown root:root /usr/local/bin/wg-add
$ sudo chmod 755 /usr/local/bin/wg-add
```

Then, use it in a `sudo -i` session

```bash
$ sudo -i
$ wg-add id "name" "domain"
```
