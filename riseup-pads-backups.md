# https://pad.riseup.net/p/nyuadcapstone-keep

Background and Problem Definition

Importance of mesh networks on embedded systems:
Today more than tens of billions of devices are estimated to be using IEEE 802.11 based Wi-Fi radios due to its low cost and robustness. By design, the IEEE 802.11 protocol dictates a hub-spoke network topology. While a hub-spoke topology is sufficient for non-critical applications, certain use cases require a topology without a single point of failure, such as mesh networking. Traditional implementations of mesh networks are resource heavy and require specialized hardware. Therefore, it has been a challenge for engineers to implement mesh networking on low-power embedded devices without introducing new hardware.

    Most of the on-going research on IoT assumes that the devices are equipped with low-power IEEE 802.15.4 (Zigbee) transceivers. However, for consumer electronics, such as radio-enabled devices, the wide penetration of IEEE 802.11 (Wi-Fi) dictates the choice of the wireless technology [Enhanced IEEE 802.11 Power Saving for Multi-hop Toy-to-Toy Communication].


Importance of consensus algorithms on mesh networks on embedded devices:
Consensus algorithms are required in scenarios where autonomous devices need to agree upon a decision. 

    Consensus is a fundamental problem in fault-tolerant distributed systems. Consensus involves multiple servers agreeing on values. Once they reach a decision on a value, that decision is final [raft.github.io]. 


Reaching a consensus is even more challenging if the system is dynamic and real-time. 

    Typical consensus algorithms make progress when any majority of their servers is available; for example, a cluster of 5 servers can continue to operate even if 2 servers fail. If more servers fail, they stop making progress (but will never return an incorrect result) [raft.github.io].


Many mission critical and distributed embedded systems have to be fault tolerant and resilient to disruptions. Thus, consensus algorithms ensure that the cluster of embedded devices can complete their mission even if they, for example, lose their leader. However, if a consensus algorithm is built upon a typical hub-spoke network topology, consensus algorithms would be rendered useless if the leader node fails. 

Project Aim
The main objective of this Capstone Project is to design and develop a wireless mesh network architecture coupled with a consensus algorithm for low-power embedded devices in dynamic topologies.


# https://pad.riseup.net/p/5aTF-DXxRlmPUuDvAH4G-keep

== September 10, 2020 ==
Disney paper discussing how to make the IBSS basic network much more efficient in the power-saving mode
https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6682127

Good quote for problem statement: 
In ad hoc networks, communication between devices that are out of each other’s transmission range is established over multi-hop routes. Hence, each device is not only receiving and transmitting its own data, but it also serves as a multi-hop relay for other devices. This increases the energy consumption and decreases the battery lifetime of the devices. Therefore, one of the major challenges for ad hoc networking of battery-powered devices is the energy efficiency of radio communication. Most of the on-going research on IoT assumes that the devices are equipped with low-power IEEE 802.15.4 (Zigbee) transceivers. However, for consumer electronics, such as radio-enabled toys, the wide penetration of IEEE 802.11 (Wi-Fi) dictates the choice of the wireless technology. The energy consumption of 802.11 is high compared to 802.15.4 and other low-power radios.

802.11 Simulator from paper:
https://bitbucket.org/lfield/jemula802/src/master/

One sentence description:
A low power multihop mesh networking solution for IEEE 802.11 based radios

Application Ideas for Disney guys' thing:
- Wildlife tracking
- wifi powered drills

    - Hilti Competition: https://www.hilti.group/content/hilti/CP/XX/en/non-transactional/misc/hilti-it-competition.html

- Drones
- Child tracking
- Chinese Cars - comma.ai
- Toy to toy communication
- Airport luggage tracking
- Shopping cart tracking
- roomba tracking

Criteria for Disney guys' thing:
- It has to be moving
- Many peers
- Low power & resource consumption requirement

German guy Bachelor's Thesis: 
Design and Development of a Consensus Algorithm for Embedded Systems
https://kristianbrunn.com/documents/bsc_thesis.pdf
Implements Raft consensus on ESP chips, but does not use mesh networking.

Criteria for German Guy's thing:
- It has to be moving
- Many peers
- Low power & resource consumption requirement
- Have to share or agree on a consensus (have data to distribute)
- Need to have a transient leader for a set period of time

Application Ideas for German Guy's thing:
- Cars
- Drones
- Traffic & street lights
- roomba logistics
- amusement park rides
- firware distribution in embedded devices
    
    Papers to add to zotero:
    https://www.sciencedirect.com/science/article/pii/S0020025515009202
    https://github.com/iot-chalmers/wireless-paxos
    https://research.chalmers.se/publication/508924/file/508924_Fulltext.pdf
    https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8613958
    
Good links:
- https://en.wikipedia.org/wiki/Hybrid_Wireless_Mesh_Protocol


== September 16, 2020 ==
- History of the mesh networking
- Metrics
- Final aim


== September 18, 2020 == 
 open80211s
    
http://ww1.microchip.com/downloads/en/AppNotes/AN1066%20-%20MiWi%20App%20Note.pdf
https://nes-lab.org/pubs/2018-Herrmann-Mixer.pdf --> good for metrics
    
                                                                             
                        
                                
v1                                                         
The main objective of this Capstone Project is to implement a consensus algoritm (specifically RAFT) built upon a local & wireless mesh network that is resilient, low power consuming, and dynamic.


embedded systems

v2                                                   
The main objective of this Capstone Project is to implement a consensus algorithm built upon a local, wireless mesh network for low-power embedded devices in dynamic topologies.

v3
The main objective of this Capstone Project is to design and develop a wireless mesh network architecture coupled with a consensus algorithm for low-power embedded devices in dynamic topologies.


         
Updated problem statement:
Today more than X number of devices are estimated to be using IEEE 802.11 based Wi-Fi radios due to its low cost and robostness. By design, the IEEE 802.11 protocol dictates a hub-spoke 
    
    
In ad hoc networks, communication between devices that are out of each other’s transmission range is established over multi-hop routes. Hence, each device is not only receiving and transmitting its own data, but it also serves as a multi-hop relay for other devices. This increases the energy consumption and decreases the battery lifetime of the devices. Therefore, one of the major challenges for ad hoc networking of battery-powered devices is the energy efficiency of radio communication. Most of the on-going research on IoT assumes that the devices are equipped with low-power IEEE 802.15.4 (Zigbee) transceivers. However, for consumer electronics, such as radio-enabled toys, the wide penetration of IEEE 802.11 (Wi-Fi) dictates the choice of the wireless technology. The energy consumption of 802.11 is high compared to 802.15.4 and other low-power radios.