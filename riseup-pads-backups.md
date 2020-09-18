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