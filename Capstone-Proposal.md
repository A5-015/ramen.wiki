# Design of a IEEE 802.11 Based WiFi Mesh Network for Low Power IoT Devices

## Statement of Project Summary
In this project, we will develop a low cost and highly scalable IEEE 802.11 based WiFi mesh network for low power Internet of Things (IoT) devices. Network simulations will be carried out for testing the preliminary designs and optimizing the mesh network design. Later, the designed mesh network will be implemented as a software library for ESP8266, which is one of the most popular embedded microcontroller units available for building IoT devices. Criteria like speed, ease of use, cost, stability, compatibility with legacy devices, packet loss percentage, and network throughput will be considered while designing the mesh network.

We will use the implemented software library as a proof of concept for our mesh network design. It will be also useful for benchmarking our design to compare with potential competitors and further optimizing our mesh network design. After finishing the capstone, the designed and implemented IEEE 802.11 based WiFi mesh network software library will be publicly available to the open source community at large for further testing and collaboration.

## Background and Review of Literature
Networks are an integral part of describing natural and artificial systems, such as networks of neurons in our brain or computer networks. How elements of a network are connected plays a crucial importance in the network's efficiency, health, and resilience against failures. For example, in the 2003 North American Blackout, a local failure in Ohio caused the entire North American power grid network to go down, leaving millions of people in the dark \cite[]{blackout}. Experts say that this could have prevented if the power grid network was developed with a better structure in mind. Similarly, computer networks are prone to such cascading failures as well but are often prevented due to their distributed structure and built-in redundancies. The spread of a cascading failure in a network is depicted below: 

![](https://github.com/A5-015/capstone-proposal/raw/master/proposal/images/failure.jpg)

As a result, analysis, research, and modeling of new decentralized and mesh network architectures becomes imperative. In addition to these, the number of IoT devices are rapidly increasing due to their increasing popularity. Thus, new network architectures like mesh networking are required to reduce the burden on routers used in traditional networking systems.

Previously, mesh networks have been implemented in several wireless protocols such as LoRa \cite{Ochoa_Guizar_Maman_Duda_2017}\cite{Lee_Ke_2018}, Bluetooth  \cite{Leonardi_Patti_Lo_Bello_2018}, and ZigBee \cite{Rodriguez_Ortiz_Uriarte_Yi_Jia_Yoshii_Ross_Beckman_2011}. Mesh networking has been mainly implemented for PC grade hardware or for running on Linux operating systems \cite{Riggio_Miorandi_Chlamtac_Scalabrino_Gregori_Granelli_Fang_2008}\cite{Riggio_Gomez_Rasheed_Gerola_Miorandi_2009}. All of these solutions require purchasing expensive PC grade hardware or new radio antennas. As of now, there is no software library that enables mesh networking on the mainstream IEEE 802.11 based WiFi radios used on cheap and low power IoT devices.

![](https://github.com/A5-015/capstone-proposal/raw/master/proposal/images/esp.png)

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