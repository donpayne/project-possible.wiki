## Tutorials
* [Computer Networking Explained](https://www.youtube.com/watch?v=tSodBEAJz9Y)
* [Network Devices Explained](https://www.youtube.com/watch?v=eMamgWllRFY)
* [Binary Explained IPv4](https://www.youtube.com/watch?v=EDAnsWpOjGM)
* [IP Addresses Explained](https://www.youtube.com/watch?v=LIzTo6e4FgY)
* [Port Numbers Explained](https://www.youtube.com/watch?v=RDotMcs0Erg)
* [IPv6 Addresses Explained](https://www.youtube.com/watch?v=irhS0ASkvy8)
* [MAC Addresses Explained](https://www.youtube.com/watch?v=N7dM_kD28dM)
* [Wireless Networking Explained](https://www.youtube.com/watch?v=Uz-RTurph3c)
* [DHCP Explained](https://www.youtube.com/watch?v=S43CFcpOZSI)

## OSI Model
![image](https://github.com/donpayne/project-possible/assets/8481776/a49a1b2a-2ba3-4a94-99c6-7e1f6cbe55ff)

## [MAC Address](https://www.techtarget.com/searchnetworking/definition/MAC-address)
What is a MAC address (media access control address)?

A MAC address (media access control address) is a 12-digit [hexadecimal](https://www.techtarget.com/whatis/definition/hexadecimal) number assigned to each device connected to the network. Primarily specified as a [unique identifier](https://www.techtarget.com/iotagenda/definition/unique-identifier-UID) during device manufacturing, the MAC address is often found on a device's network interface card ([NIC](https://www.techtarget.com/searchnetworking/definition/network-interface-card)). A MAC address is required when trying to locate a device or when performing diagnostics on a network device.

The MAC address belongs to the [data link layer](https://www.techtarget.com/searchnetworking/definition/Data-Link-layer) of the Open Systems Interconnection ([OSI](https://www.techtarget.com/searchnetworking/definition/OSI)) model, which encapsulates the MAC address of the source and destination in the header of each data frame to ensure node-to-node communication.

Each network interface in a device is assigned a unique MAC address, so it's possible for a device to have more than one MAC address. For example, if a laptop has both an [Ethernet](https://www.techtarget.com/searchnetworking/definition/Ethernet) cable port and built-in [Wi-Fi](https://www.techtarget.com/searchmobilecomputing/definition/Wi-Fi), there will be two MAC addresses shown in the system configuration.

How to find the MAC address

A MAC address is often required when configuring a network router for device filtering or during [network troubleshooting](https://www.techtarget.com/searchnetworking/tip/PowerShell-commands-for-network-troubleshooting).

While logged in to a device, a user can typically find a MAC address in the system settings, general information or network settings and status of the device. Commonly, the MAC address is affixed to the bottom of a device on a printed label. Sometimes, manufacturers identify a MAC address by other names, such as physical address, hardware ID, wireless ID or Wi-Fi address.

The following steps can be performed to find the MAC address on different devices.

Windows

For Windows-based machines, there are two ways to find the MAC address.
MAC address Windows machine
This screenshot shows how to find the MAC address of a Windows-based machine using the command prompt.

![image](https://github.com/donpayne/project-possible/assets/8481776/4ba619c4-8292-4b1e-833a-14e027d6545a)

Method 1: Using the command prompt

>     Type cmd or [command prompt](https://www.techtarget.com/whatis/definition/command-prompt) in the search box of the taskbar. For older versions of Windows, right-click on the Start button, and select command prompt from the menu.
>     Once inside the command prompt, type ipconfig/all, and hit Enter. This displays the network.
>     Scroll down to the network adapter, and look for a value description of the Physical Address field, which is the MAC address of the device.

Method 2: Without using the command prompt

>     Search and click on View network status and tasks in the taskbar, or search and navigate to Control Panel > Network and Internet > Network and Sharing Center.
>     Right-click the network device whose MAC address needs to be viewed, and click on Properties.
>     Look for the MAC address listed there.

Mac

>     Click on the Apple icon in the top-left corner of the screen, and select System Preferences.
>     Select Network.
>     Select from the list the interface that needs to be used, and click on Advanced.
>     Click on the Hardware tab, and find the listed MAC address.

Linux

>     Log in as a [superuser](https://www.techtarget.com/searchcio/definition/power-user) or with appropriate permissions.
>     Open a terminal or console window.
>     Type ifconfig.
>     The MAC address is listed as HWaddr in a format similar to 12:34:56:78:AB.

iPhone

>     Go to the Settings app.
>     Select General, and click on About.
>     The wireless MAC address is listed next to the Wi-Fi Address.

Android

The specific instructions for finding the MAC address of an Android device might vary by manufacturer, but the following are general steps:

>     Open the Settings app.
>     Select About Phone/Tablet > Status.
>     The MAC address appears under Wi-Fi MAC address.

PlayStation

For PlayStation 3

>     Access the PlayStation 3 main menu, and select Settings > System Settings > System Information.
>     The wireless and wired MAC address should be listed on the screen.

For PlayStation 4

>     Go to the PlayStation 4 main menu, and select Settings > System > System Information.
>     The wired address appears next to MAC Address (LAN Cable). The wireless MAC address appears next to MAC Address (Wi-Fi).

For PlayStation 5

>     From the home screen, select the settings or the gear icon in the upper right.
>     Select System.
>     Select Console Information.
>     The MAC address (Wi-Fi) displays at the bottom of the list.

Xbox

For Xbox 360

>     Access the Xbox 360 main menu, and go to My Xbox > System Settings > Network Settings > Configure Network.
>     Select the Additional Settings tab and then Alternate Mac Address.
>     Find the wired and wireless MAC addresses at the bottom of this screen.

For Xbox One

Use the following directions if Xbox One has been previously set up:

>     From the Xbox One home screen, select Settings.
>     Under the Console tab, select Network.
>     Click Advanced Settings to access the wired and wireless MAC addresses.

Types of MAC addresses

There are three types of MAC addresses:

>     Unicast MAC address. A unicast address is attached to a specific NIC on the local network. Therefore, this address is only used when a frame is sent from a single transmitting device to a single destination device.
>     Multicast MAC address. A source device can transmit a data frame to multiple devices by using a [multicast](https://www.techtarget.com/searchnetworking/definition/multicast) A multicast group [IP address](https://www.techtarget.com/whatis/definition/IP-address-Internet-Protocol-Address) is assigned to devices belonging to the multicast group.
>     Broadcast MAC address. This address represents every device on a given network. The purpose of a broadcast domain is to enable a source device to send data to every device on the network by using the broadcast address as the destination's MAC address.

What is the difference between a MAC address vs. IP address?

Both MAC addresses and IP addresses serve the same purpose, which is to identify a device on a network. While the MAC address identifies the physical address of a device on the same local network, the IP address identifies the device globally or through its internet address.

[MAC vs. IP Address: What's the Difference?](https://youtu.be/_SxUlR6L-pk)
![image](https://github.com/donpayne/project-possible/assets/8481776/166726e4-4afe-440f-9759-bed5443bb284)

The following list highlights the key [differences between a MAC address and an IP address](https://www.techtarget.com/searchnetworking/answer/What-is-the-difference-between-an-IP-address-and-a-physical-address).
MAC address

* is a unique hardware identifier that recognizes devices on a local scale
* is hardcoded into the device during manufacturing
* is sometimes called a physical address
* can be used by a device for sending data to all devices on the same network through the broadcast MAC address
* resides at Layer 2 of the OSI or [TCP/IP](https://www.techtarget.com/searchnetworking/definition/TCP-IP) reference model
* is permanent and unchangeable

IP address

* helps identify a network connection
* is assigned by the network administrator or [internet service provider](https://www.techtarget.com/whatis/definition/ISP-Internet-service-provider)
* describes how the devices on the internet communicate on a global scale
* can be used for broadcasting or multicasting
* resides at Layer 3, or the [network layer](https://www.techtarget.com/searchnetworking/definition/Network-layer), of the TCP/IP or OSI model
* can be changed at any time
* is sometimes referred to as the logical address
* is assigned to devices [through software configurations](https://www.techtarget.com/searchitoperations/feature/The-evolution-and-history-of-software-configuration-management)

## [IP address](https://www.techtarget.com/whatis/definition/IP-address-Internet-Protocol-Address)
IP address (Internet Protocol address)

Kinza Yasar
By

    [Kinza Yasar,](https://www.techtarget.com/contributor/Kinza-Yasar) Technical Writer

What is an IP address (Internet Protocol address)?

An Internet Protocol (IP) address is a unique numerical identifier for every device or network that connects to the internet. Typically assigned by an internet service provider ([ISP](https://www.techtarget.com/whatis/definition/ISP-Internet-service-provider)), an IP address is an online device address used for communicating across the internet.

There are two versions of IP addresses that are commonly used on the internet: [IPv4](https://www.techtarget.com/whatis/definition/IPv4-address-class) and [IPv6](https://www.techtarget.com/searchnetworking/definition/IPv6-Internet-Protocol-Version-6). An IPv4 address is expressed as a set of [four dotted decimal numbers](https://www.techtarget.com/whatis/definition/binary-coded-decimal), where each [octet](https://www.techtarget.com/whatis/definition/octet) is separated by a period, such as 192.168.35.4. The three digits in the first octet represent a particular network on the internet while the rest of the digits represent the actual [host](https://www.techtarget.com/searchnetworking/definition/host) address within the local network, such as a workstation or a server. An IPv6 address represents eight groups of four hexadecimal digits separated by colons, such as 2620:cc:8000:1c82:544c:cc2e:f2fa:5a9b. 

Each internet protocol address can send information to other IP addresses through discrete chunks known as packets. Each [network packet](https://www.techtarget.com/searchnetworking/definition/packet) contains the data being transferred along with a header containing the [metadata](https://www.techtarget.com/whatis/definition/metadata) of the packet.
How do IP addresses work?

An IP address is part of the [TCP/IP](https://www.techtarget.com/searchnetworking/definition/TCP-IP) suite of protocols. It works behind the scenes, helping devices and websites connect with each other on the internet.

Every time a request is made to access a website, the requesting computer needs to know where the website resides and how to reach it. This is where the IP address comes into play. The requesting computer connects to the network router, which connects to the [web server](https://www.techtarget.com/whatis/definition/Web-server) where the website lives. The web server then pulls the website information and sends it back to the requesting computer. Each device in this process -- including the computer, router and web server -- carries a uniquely identifiable IP address, without which the transfer of information will not take place.

[What is TCP/IP and How Does It Work?](https://www.youtube.com/watch?v=614QGgw_FA4)

IPv4 vs IPv6: What’s the difference?

Both IPv4 and IPv6 identify connected devices on the network. However, there are slight differences in the way they operate. IPv6 is the newer IP version and was introduced to address the limitations IPv4 posed on the availability of IP addresses.

The following is a list of differences between IPv4 and IPv6:

    IPv4 is 32-bit, whereas IPv6 is 128-bit.
    In IPv4, binary bits are separated by a dot (.); IPv6 separates binary bits by a colon (:).
    IPv4 follows the numeric addressing method and IPv6 is [alphanumeric](https://www.techtarget.com/whatis/definition/alphanumeric-alphameric).
    IPv4 offers 12 header fields and IPv6 offers eight header fields.
    IPv4 has [checksum](https://www.techtarget.com/searchsecurity/definition/checksum) fields but IPv6 doesn't.
    IPv4 supports broadcast address, which is a type of special address that transmits data packets to every node on the network. IPv6 doesn't support broadcast, but instead uses a multicast address, which is a logical identifier for a collection of hosts on a network.
    IPv4 supports [Variable Length Subnet Mask](https://www.techtarget.com/searchnetworking/definition/variable-length-subnet-mask), but IPv6 doesn't.
    When mapping to [media access control addresses](https://www.techtarget.com/searchnetworking/definition/MAC-address), IPv4 uses the [Address Resolution Protocol](https://www.techtarget.com/searchnetworking/definition/Address-Resolution-Protocol-ARP). IPv6 uses the Neighbor Discovery Protocol, which uses stateless auto-configuration and address resolution.

Types of IP addresses

Here is a list of the five most common types of IP addresses:
1. Private IP addresses

Each device connected to a home network or a private network carries a [private IP address](https://www.techtarget.com/whatis/definition/private-IP-address). Private IP addresses are non-internet facing and are only used on an internal network. Devices with private IP addresses might include computers, tablets, smartphones, [Bluetooth](https://www.techtarget.com/searchmobilecomputing/definition/Bluetooth) devices, smart TVs and printers. With the increasing popularity of [internet of things](https://www.techtarget.com/iotagenda/definition/Internet-of-Things-IoT) products, the use of private IP addressing is likely to keep growing.
2. Public IP addresses

An ISP assigns these addresses, which enable a router to communicate with the internet or an outside network. Public IP addresses cover the entire network, meaning multiple devices sharing the same internet connection will also share the same public IP address.
3. Dynamic IP addresses

These IP addresses are constantly changing and a new [dynamic IP address](https://www.techtarget.com/whatis/definition/dynamic-IP-address) is assigned to a device every time it connects to the internet. ISPs buy large pools of IP addresses to assign to their customers automatically. They revolve and reuse these addresses between different customers to generate cost savings and to provide easier network management. A dynamic IP address also offers security benefits, as it's harder for cybercriminals to hack into a network interface if its IP is constantly changing.
4. Static IP addresses

Unlike dynamic IP addresses, [static IP addresses](https://www.techtarget.com/whatis/definition/static-IP-address) never change once they're assigned by the network. While most internet users and businesses don't require static IP addresses, they're a requirement for businesses that wish to host their own web servers. A static IP address ensures that all websites and email addresses associated with a certain web server will always have a consistent IP address so it can be reached on the internet.
5. Website IP addresses

These are IP addresses for website owners who don't host their websites on their own servers but rely on a hosting company to do so. Website IP addresses are composed of the following two types:

* Shared. This IP address is shared among many different websites and is mostly used by small businesses that use a managed hosting service, such as [WordPress](https://www.techtarget.com/searchcontentmanagement/definition/WordPress).
* Dedicated. This is a unique IP address assigned to an individual website. Dedicated IP addresses help website owners avoid [getting blocked or blacklisted](https://www.techtarget.com/searchsecurity/tip/Allowlisting-vs-blocklisting-Benefits-and-challenges), something that owners of shared IP addresses might face when malicious behavior is exhibited by other websites sharing the same IP. Owners of dedicated IP addresses can access their websites while waiting for a domain transfer.

![image](https://github.com/donpayne/project-possible/assets/8481776/d0642faf-784f-4945-a8e6-e272d0f3dfb6)

Looking up an IP address

There are many ways to look up the IP address of a device. However, the simplest way is to type what is my IP address? into an internet browser, such as [Google Chrome](https://www.techtarget.com/searchmobilecomputing/definition/Google-Chrome-browser). The returning address will be the public IP address of the requesting device.
Windows 10 and Windows 11

> Select Start>Settings>Network & internet>Wi-Fi and the [Wi-Fi network](https://www.techtarget.com/searchnetworking/answer/Broadband-vs-Wi-Fi-Whats-the-difference) you're connected to.
> Under Properties, look for your IP address listed next to IPv4 address.

Mac

> Go to System Preferences.
> Select network. This should show the IP address information.

iPhone

> Go to Settings.
> Select Wi-Fi and click on the information icon, which is the blue "I" in a circle to the right of the connected network.
> The IP address should be visible under the Dynamic Host Configuration Protocol (DHCP) tab.

Various websites, such as [whatismyipaddress.com](https://whatismyipaddress.com/), also automatically find the IP address of a device.

IP address security

Cybercriminals can exploit an IP address in several ways. Once an IP address is exposed, it can be used for various malicious purposes. Therefore, it's best to keep it as private as possible. Hiding the IP address and accessing the internet securely through a [virtual private network](https://www.techtarget.com/searchnetworking/definition/virtual-private-network) service is a great option and so is masking the IP address by using a [proxy server](https://www.techtarget.com/whatis/definition/proxy-server) or a browser, such as [Tor](https://www.techtarget.com/whatis/definition/TOR-third-generation-onion-routing), that anonymizes the web traffic.

Here are some ways cybercriminals can exploit a stolen IP address.

* Download illegal content. Cybercriminals often use stolen and unprotected IP addresses to access and download illegal content. This way they avoid being tracked, as the IP addresses are traced back to the IP address owners.
* Location tracking. Most public addresses can be used to narrow down someone's physical location, such as their city of residence. With some digging, criminals can even locate the actual home address of an IP address owner.
* Distributed denial-of-service attacks. By obtaining an IP address, criminals can carry out targeted [DDoS attacks](https://www.techtarget.com/searchsecurity/definition/distributed-denial-of-service-attack) against a network. During these attacks, massive amounts of fake traffic is generally sent to a website to bring it down.
* Send spam. Advertisers can embed tracking programs in online activities and articles that can record IP addresses. The recorded IP addresses are used to generate spam and to target advertising based on a visitor's browsing history.
* Steal identity. [Identity theft](https://www.techtarget.com/searchsecurity/definition/identity-theft) is on the rise and cybercriminals are always on the lookout for personally identifiable information ([PII](https://www.techtarget.com/searchsecurity/definition/personally-identifiable-information-PII)), such as social security numbers or mailing addresses. While an IP address isn't technically PII, it can help a cybercriminal gain access to other information. For example, if a cybercriminal obtains a person's IP address, they can easily track down their ISP and attempt to impersonate them through [vishing](https://www.techtarget.com/searchunifiedcommunications/definition/vishing) attacks that can cause the ISP to divulge personal data.
