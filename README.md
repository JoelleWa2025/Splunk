# Splunk
This project showcases my setup of Splunk on an Ubuntu LAMP server, including configuring data inputs and connecting additional VMs to forward logs and traffic. The image below displays the Splunk home dashboard.

<img width="1298" height="725" alt="image" src="https://github.com/user-attachments/assets/afc1dc50-f8f0-4a09-afa3-dc7b103fb3d8" />

The IP addresses for the Kali Splunk VM, Windows host, and Ubuntu LAMP server verify full connectivity and confirm that Splunk is collecting data from both machines.

This screenshot represents a basic demonstration of the Splunk environment.

<img width="803" height="646" alt="image" src="https://github.com/user-attachments/assets/34b1458b-3ff9-4632-807f-ec4f2278d3b7" />

This shows the system details for the Windows host machine used in the Splunk demonstration.

<img width="975" height="676" alt="image" src="https://github.com/user-attachments/assets/2603c1b4-0e0e-4829-a76e-78f4dd222599" />


This is the IP address of the LAMP Server.

<img width="1337" height="387" alt="image" src="https://github.com/user-attachments/assets/ed3f5233-ad4f-4b56-82a0-35270bbc21cb" />

Using the Splunk web interface, I ran the query source="WinEventLog:*" index="windowshost_index" to pull Windows Event Log data from the host machine. This demonstrates Splunk’s ability to collect and analyze logs from connected endpoints.

<img width="1207" height="683" alt="image" src="https://github.com/user-attachments/assets/2d1bbacb-5492-4c68-b533-c0bdfdf9fa3f" />

This screenshot displays the information retrieved from the Ubuntu LAMP server by running the Splunk query index="main".

<img width="1170" height="656" alt="image" src="https://github.com/user-attachments/assets/3af70dc9-2847-45a5-a765-9eca01d2e96f" />






