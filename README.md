# OSPF

Mastering OSPF: The Backbone of Enterprise Routing

What is OSPF?

Open Shortest Path First (OSPF) is a Link-State routing protocol used within an Autonomous System (Interior Gateway Protocol). Unlike Distance Vector protocols that "route by rumor," OSPF routers maintain a complete map (Topology Table) of the entire area. It uses the Dijkstra Shortest Path First (SPF) algorithm to calculate the most efficient loop-free path to every destination.

Why OSPF? (OSPF vs. Other IGPs)

While protocols like RIP and EIGRP have their places, OSPF is often the preferred choice for enterprise environments for several reasons:

Open Standard: Unlike EIGRP (which was Cisco-proprietary for a long time), OSPF is an open standard (RFC 2328). It works seamlessly in multi-vendor environments (Cisco, Juniper, HP, etc.).

Fast Convergence: OSPF reacts quickly to topology changes by sending Link-State Advertisements (LSAs) immediately rather than waiting for a periodic timer.

Scalability: Through the use of Areas, OSPF can scale to massive networks by limiting the size of the topology database and reducing processing overhead.

Loop Prevention: Because every router has a complete map of the area, it is mathematically much harder for routing loops to form compared to RIP.

The 7 Stages of OSPF Adjacency

When two OSPF routers "meet," they go through seven distinct states before they are fully synchronized and sharing traffic.

1. Down: No information has been received from the neighbor.

2. Init: The router has received a "Hello" packet from the neighbor, but its own Router ID is not yet seen in the neighbor's Hello packet (one-way communication).

3. Two-Way: Bidirectional communication is established. On multi-access networks (like Ethernet), this is where the DR (Designated Router) and BDR (Backup Designated Router) election occurs.

4. ExStart: Routers prepare to exchange link-state information. They determine who will be the "Master" and "Slave" to sequence the data exchange.

5. Exchange: Routers exchange Database Descriptor (DBD) packets. These are essentially "summaries" of what is in their respective link-state databases.

6. Loading: The routers compare the DBDs. If a router sees it is missing a piece of the map, it sends a Link-State Request (LSR). The neighbor responds with a Link-State Update (LSU).

7. Full: The databases are fully synchronized. The routers are now adjacent and the SPF algorithm can run to calculate the best paths.

Understanding Reference Bandwidth

OSPF uses Cost as its metric. The lower the cost, the better the path. The formula to calculate the cost of an interface is:
<img width="1045" height="163" alt="image" src="https://github.com/user-attachments/assets/86122fa5-a105-4c80-b7c6-281aa25e75c3" />

The Problem with Defaults

By default, the Reference Bandwidth in Cisco IOS is 100 Mbps. This creates a major issue for modern high-speed networks:

FastEthernet (100 Mbps): $100 / 100 = 1$

GigabitEthernet (1000 Mbps): $100 / 1000 = 0.1$ (Rounded up to 1)

10-Gigabit (10,000 Mbps): $100 / 10000 = 0.01$ (Rounded up to 1)

Because OSPF cannot use a cost lower than 1, it sees a 100MB link and a 10GB link as having the same cost.

LAB
<img width="1655" height="1111" alt="Screenshot 2026-04-29 161543" src="https://github.com/user-attachments/assets/32c21f57-970f-44b6-9caa-ab9524d74f02" />

Step-1
R1
<img width="1392" height="951" alt="image" src="https://github.com/user-attachments/assets/67b0ed80-e9de-4fb0-a633-73ad7259d6a6" />
R2
<img width="1383" height="817" alt="image" src="https://github.com/user-attachments/assets/2931836c-a55c-4dbc-94f4-d0e12a349b3b" />
R3
<img width="1388" height="901" alt="image" src="https://github.com/user-attachments/assets/ead49ab7-7de7-4e07-b982-be9277970a6b" />
R4
<img width="1455" height="949" alt="image" src="https://github.com/user-attachments/assets/a9071481-867c-489d-b773-385e4f94e9f9" />

Step-2
configuring the loopback interface on each router
R1
<img width="1302" height="491" alt="image" src="https://github.com/user-attachments/assets/db789b14-557a-4efb-9120-9a089c2faa5f" />
R2
<img width="1309" height="555" alt="image" src="https://github.com/user-attachments/assets/43a9d458-a85f-4b52-81b8-05e1b6635c29" />
R3
<img width="1263" height="417" alt="image" src="https://github.com/user-attachments/assets/ed543f95-2f40-4154-b1cd-f21af1e9249b" />
R4
<img width="1297" height="474" alt="image" src="https://github.com/user-attachments/assets/8dd8b26e-e675-48b5-b79d-5509e6e18f20" />

step-3
R1 ospf configuration
<img width="910" height="429" alt="image" src="https://github.com/user-attachments/assets/90892ac7-0558-48a2-a264-a119ee529ab6" />
<img width="894" height="521" alt="image" src="https://github.com/user-attachments/assets/e012d6ad-6028-414c-a7d9-c719593e7292" />

R2 ospf configuration
<img width="1457" height="772" alt="image" src="https://github.com/user-attachments/assets/c85052d3-9fd4-44d9-b5b6-e83cf7d57862" />
R3 ospf configuration
<img width="1278" height="850" alt="image" src="https://github.com/user-attachments/assets/dd4566e0-fbf0-40ea-a061-6fba1d128520" />

R4 ospf configuration
<img width="1457" height="1182" alt="image" src="https://github.com/user-attachments/assets/b60d0a31-7290-4691-bab8-39a755496b75" />

step -4
<img width="1073" height="95" alt="image" src="https://github.com/user-attachments/assets/0abf3627-4f81-43cd-908d-bce268e69b90" />

<img width="1056" height="128" alt="image" src="https://github.com/user-attachments/assets/b50ae76f-5368-4583-bda6-af52b89e6e9d" />

<img width="1455" height="137" alt="image" src="https://github.com/user-attachments/assets/6950a322-232b-424e-913b-9a86141a466d" />

<img width="1224" height="212" alt="image" src="https://github.com/user-attachments/assets/12847c8c-4383-4933-adb8-0fca6cb202f5" />

step -5
<img width="1240" height="932" alt="image" src="https://github.com/user-attachments/assets/6bdab6e1-87d9-4bd9-bde5-f77cb38bffbb" />
step-6
here we can see that last gateway of resort is configured on ther R4 as R1 is the ASBR

<img width="1298" height="756" alt="image" src="https://github.com/user-attachments/assets/5c3f3671-2cb9-47f2-acec-95c2ac994faf" />
step-7
<img width="1025" height="1261" alt="image" src="https://github.com/user-attachments/assets/62d9a06b-c05a-4cf2-bf8f-0c21b759e525" />
<img width="938" height="1163" alt="image" src="https://github.com/user-attachments/assets/47302675-437f-4d2d-b7f1-15f836281697" />
<img width="1089" height="659" alt="image" src="https://github.com/user-attachments/assets/b70d952e-eeed-4da9-8d33-a62fa7594b0e" />

here we can see they try to send hello message for every 10 secs

As we can see we have achieved all the steps in this lab

