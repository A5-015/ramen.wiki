# Warning: This is an old document and not relevant anymore. It is here for archival purposes.

# Design of an IEEE 802.11 Based WiFi Mesh Network for Low Power IoT Devices

## Statement of Project Summary
In this project, we will develop a low cost and highly scalable IEEE 802.11 based WiFi mesh network for low power Internet of Things (IoT) devices. Network simulations will be carried out for testing the preliminary designs and optimizing the mesh network design. Later, the designed mesh network will be implemented as a software library for ESP8266, which is one of the most popular embedded microcontroller units available for building IoT devices. Criteria like speed, ease of use, cost, stability, compatibility with legacy devices, packet loss percentage, and network throughput will be considered while designing the mesh network.

We will use the implemented software library as a proof of concept for our mesh network design. It will be also useful for benchmarking our design to compare with potential competitors and further optimizing our mesh network design. After finishing the capstone, the designed and implemented IEEE 802.11 based WiFi mesh network software library will be publicly available to the open source community at large for further testing and collaboration.

## Background and Review of Literature
Networks are an integral part of describing natural and artificial systems, such as networks of neurons in our brain or computer networks. How elements of a network are connected plays a crucial importance in the network's efficiency, health, and resilience against failures. For example, in the 2003 North American Blackout, a local failure in Ohio caused the entire North American power grid network to go down, leaving millions of people in the dark [1]. Experts say that this could have prevented if the power grid network was developed with a better structure in mind. Similarly, computer networks are prone to such cascading failures as well but are often prevented due to their distributed structure and built-in redundancies. The spread of a cascading failure in a network is depicted below [2]: 

<p align="center">
<img src="https://github.com/A5-015/capstone-proposal/raw/master/proposal/images/failure.jpg" height="400px" />
</p>

As a result, analysis, research, and modeling of new decentralized and mesh network architectures becomes imperative. In addition to these, the number of IoT devices are rapidly increasing due to their increasing popularity. Thus, new network architectures like mesh networking are required to reduce the burden on routers used in traditional networking systems.

Previously, mesh networks have been implemented in several wireless protocols such as LoRa [3][4], Bluetooth [5], and ZigBee [6]. Mesh networking has been mainly implemented for PC grade hardware or for running on Linux operating systems [7][8]. All of these solutions require purchasing expensive PC grade hardware or new radio antennas. As of now, there is no software library that enables mesh networking on the mainstream IEEE 802.11 based WiFi radios used on cheap and low power IoT devices shown below [9].

<p align="center">
<img src="https://github.com/A5-015/capstone-proposal/raw/master/proposal/images/esp.png" height="300px" />
</p>

Therefore, we have noticed a potential gap between available mesh networking solutions for IoT devices and practical needs. We realize that in order to take full advantage of mesh networking capabilities, engineers have to introduce new hardware into their systems. We propose a solution that creates an efficient mesh networking architecture for currently deployed devices without any major hardware upgrades to deployed systems.

## Suggested readings for further information
- Karimi, Kaivan, and Gary Atkinson. What the Internet of Things (IoT) Needs to Become a Reality. p. 16.
- Biswas, Sanjit, and Robert Morris. ExOR: Opportunistic Multi-Hop Routing for Wireless Networks. p. 11.
- Aguayo, Daniel, et al. Link-Level Measurements from an 802.11b Mesh Network. p. 11.
- [Better Approach To Mobile Adhoc Networking (B.A.T.M.A.N.)](https://www.open-mesh.org/projects/batman-adv/wiki/Quick-start-guide)
- [Thread Network Protocol](https://openthread.io/guides/thread-primer)
- Texas Instruments, Reiter, Gil. A Primer to Wi-Fi Provisioning for IoT Applications. 2019, p. 7.
- Texas Instruments, Wireless Connectivity for the Internet of Things, One Size Does Not Fit All. 2014, p. 13.
- Raniwala, A., and Tzi-cker Chiueh. “Architecture and Algorithms for an IEEE 802.11-Based Multi-Channel Wireless Mesh Network.” Proceedings IEEE 24th Annual Joint Conference of the IEEE Computer and Communications Societies., vol. 3, 2005, pp. 2223–34 vol. 3. IEEE Xplore, doi:10/bw2t5q.
- Bansal, Divya, and Sanjeev Sofat. “Deployment and Evaluation of IEEE 802.11 Based Wireless Mesh Networks in Campus Environment.” Proceedings of the 4th ACM Workshop on Networked Systems for Developing Regions, ACM, 2010, pp. 15:1–15:2. ACM Digital Library, doi:10.1145/1836001.1836016.
    \itme Ferrari, Federico, et al. “Efficient Network Flooding and Time Synchronization with Glossy.” Proceedings of the 10th ACM/IEEE International Conference on Information Processing in Sensor Networks, 2011, pp. 73–84.
    \item Song, Heecheol, et al. “IEEE 802.11-Based Wireless Mesh Network Testbed.” 2007 16th IST Mobile and Wireless Communications Summit, 2007, pp. 1–5. IEEE Xplore, doi:10/cvqwj2.
    \item Gupta, P., and P. R. Kumar. “The Capacity of Wireless Networks.” IEEE Transactions on Information Theory, vol. 46, no. 2, Mar. 2000, pp. 388–404. DOI.org (Crossref), doi:10/bqf9fp.
    \item Cilfone, Antonio, et al. “Wireless Mesh Networking: An IoT-Oriented Perspective Survey on Relevant Technologies.” Future Internet, vol. 11, no. 4, Apr. 2019, p. 99. DOI.org (Crossref), doi:10/ggdrkv.

## References
- [1] C. A. ·. P. Jun 21 and 2. 1. A. E. |. L. U. August 14, When the power went out 16 years ago today | cbc archives, 00000, Jun. 2018. [Online]. Available: https://www.cbc.ca/archives/the-great-north-america-blackout-of-2003-1.4683696.
- [2] R. Parshani, S. V. Buldyrev, and S. Havlin, “Critical effect of dependency groups on the function of networks,” Proceedings of the National Academy of Sciences, vol. 108, no. 3, pp. 1007–1010, Jan. 2011, 00234, ISSN: 0027-8424, 1091-6490. DOI: 10/bj2vkk.
- [3] M. N. Ochoa, A. Guizar, M. Maman, and A. Duda, “Evaluating lora energy efficiency for adaptive networks: From star to mesh topologies,” in 2017 IEEE 13th International Conference on Wireless and Mobile Computing, Networking and Communications (WiMob), Oct. 2017, pp. 1–8. DOI: 10/gf4ck2.
- [4] H.-C. Lee and K.-H. Ke, “Monitoring of large-area iot sensors using a lora wireless mesh network system: Design and evaluation,” IEEE Transactions on Instrumentation and Measurement, vol. 67, no. 9, pp. 2177–2187, Sep. 2018, ISSN: 1557-9662. DOI: 10/gf4ckz.
- [5] L. Leonardi, G. Patti, and L. Lo Bello, “Multi-hop real-time communications over bluetooth low energy industrial wireless mesh networks,” IEEE Access, vol. 6, pp. 26505–26519, 2018, ISSN: 2169-3536. DOI: 10/ggdtzg.
- [6] M. G. Rodriguez, L. E. Ortiz Uriarte, Y. Jia, K. Yoshii, R. Ross, and P. H. Beckman, “Wireless sensor network for data- center environmental monitoring,” in 2011 Fifth International Conference on Sensing Technology, Nov. 2011, pp. 533–537. DOI: 10/fxh8k2.
- [7] R. Riggio, D. Miorandi, I. Chlamtac, N. Scalabrino, E. Gregori, F. Granelli, and Y. Fang, “Hardware and software solutions for wireless mesh network testbeds,” IEEE Communications Magazine, vol. 46, no. 6, pp. 156–162, Jun. 2008, ISSN: 1558-1896. DOI: 10/fgjwxp.
- [8] R. Riggio, K. Gomez, T. Rasheed, M. Gerola, and D. Miorandi, “Mesh your senses: Multimedia applications over wifi- based wireless mesh networks,” in 2009 6th IEEE Annual Communications Society Conference on Sensor, Mesh and Ad Hoc Communications and Networks Workshops, Jun. 2009, pp. 1–3. DOI: 10/fcfnwr.
- [9] “Hackaday,” [Online]. Available: https://hackaday.com/wp-content/uploads/2019/09/attack_logo.png.