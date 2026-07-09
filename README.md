# Splunk
This is a project showcasing how I created splunk using Ubuntu LAMP Server. Here I taeke you through the how splunk connects and get information from other VMs to collect traffic.
The screen shows the home page of splunk.
<img width="1298" height="725" alt="image" src="https://github.com/user-attachments/assets/afc1dc50-f8f0-4a09-afa3-dc7b103fb3d8" />

Below are the IP addesses of Kali Splunk VM, Windows Host Machine and Ubtunu LAMP Server. This show that all they have connectivity and that Kali Splunk VM is collecting data  from the Host, and LAMP Server.

This is just a demonstrations of the Splunk VM.

<img width="803" height="646" alt="image" src="https://github.com/user-attachments/assets/34b1458b-3ff9-4632-807f-ec4f2278d3b7" />

This is the information of the host window machine.

<img width="975" height="676" alt="image" src="https://github.com/user-attachments/assets/2603c1b4-0e0e-4829-a76e-78f4dd222599" />

This is the IP address of the LAMP Server.

<img width="1337" height="387" alt="image" src="https://github.com/user-attachments/assets/ed3f5233-ad4f-4b56-82a0-35270bbc21cb" />

In the Splunk web interface to find the lo informaiton of the connected devices here I used the search query source="WinEventLog:*"index="windowshost_index" to gather the Windwos Host Machine Event logs report.

<img width="1207" height="683" alt="image" src="https://github.com/user-attachments/assets/2d1bbacb-5492-4c68-b533-c0bdfdf9fa3f" />



<img width="1170" height="656" alt="image" src="https://github.com/user-attachments/assets/3af70dc9-2847-45a5-a765-9eca01d2e96f" />






