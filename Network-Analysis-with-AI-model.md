NETWORK ANALYSIS WITH AI
OBJECTIVE:
	To analyze the network traffic with Machine Learning model to detect the unusual behavior over the network
TOOLS:
o	Wireshark
o	Python (Script by connecting with ML model)
o	Google collab (to run python scripts)
STEPS:
1)	Capture the local traffic with Wireshark and export it as a .csv file 
        <img width="914" height="224" alt="image" src="https://github.com/user-attachments/assets/864bfeac-779a-40fa-aa14-2140451018ae" />

2)	Write python Script by importing the libraries such as matplotlib, panda, k-means to cluster the network traffic 
a.	K means clustering algorithm to cluster the traffic and figure out the outlier

        <img width="372" height="542" alt="image" src="https://github.com/user-attachments/assets/6112d6b3-1c72-40dd-8ad0-5d77d4c429cf" />

b.	Elbow method to plot the number of clusters
        <img width="363" height="520" alt="image" src="https://github.com/user-attachments/assets/e35125a4-fc63-4607-bb27-217bb71e1111" />

3)	In google collab, upload the captured csv file in the /content and upload the python scripts
         <img width="628" height="287" alt="image" src="https://github.com/user-attachments/assets/0bfd51a8-f9b9-49a2-be77-2ae49662a100" />

4)	Run the scripts and observe the result
a.	K-means cluster
         <img width="302" height="378" alt="image" src="https://github.com/user-attachments/assets/a79215fd-b9d1-40bc-bd5d-6beac3d2e85a" />![alt](url)
          <img width="443" height="297" alt="image" src="https://github.com/user-attachments/assets/50b0c69d-87c1-47eb-8d71-a03fb6c7b577" />


b.	Elbow method
<img width="376" height="193" alt="image" src="https://github.com/user-attachments/assets/06af676d-da5e-4093-9a42-25d3ae8c9a12" />
<img width="464" height="289" alt="image" src="https://github.com/user-attachments/assets/52c40591-297d-4ed0-80ab-7ea40b5a1e52" />


5)	refine the clustering by adjusting the k values and compare the refined clusters to separate normal traffic from unusual outliers.
<img width="498" height="185" alt="image" src="https://github.com/user-attachments/assets/c4abdf00-3e52-4062-b494-ba03e7db51bc" />
<img width="405" height="385" alt="image" src="https://github.com/user-attachments/assets/208f5603-0a36-453e-827e-930944bcac3c" />

LEARNING:
1)	Fine tuning the K-Means clustering for network analysis
2)	Application of Elbow method
RESULT:
Integration of AI and ML model to narrow down the network traffic instead of applying filters in traditional way and through this an analyst can identify the outlier and can proceed with the further investigation to find out whether the outlier is a legitimate traffic or anomalous traffic.
Note: As I have used my own system and network traffic, it didn’t show any outlier, if there will be any different pattern in the network, there will be a cluster which stands away from the other cluster centroids.



NOTES TO REMEMBER
Wireshark – A tool to capture packets and analyze network traffic
K-means clustering – An algorithm to cluster similar things into a group
Outlier – A cluster which stands away from the other clusters
	Note: All the outlier no need be malicious, it may or may not be malicious.
