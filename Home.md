Welcome to the BIC_TCP_NS3 wiki!

Date: **5th March 2020** to **7th March 2020**:

* Assigned to the Project Named: Validate the ns-3 Implementation of BIC TCP using ns-3 DCE
* Installed NS-3 DCE Image
* Generated Sample Graph for TcpNewReno

Date: **8th March 2020** to **31st March 2020**:

* Downloaded BIC Paper
* Started Reading the Paper
* COVID-19 Lockdown Affected the Progress.

Date: **1st April 2020** to **30th April 2020**:

* Generated Graph for TCP BIC stating performance of ns3 vs Linux
* Learned Code of TCP-BIC in Linux
* Faced Difficulty in updating ns-3-dev
* Got to know that PRR Recovery implementation in NS3 is wrong

Date: **1st May 2020** to **6th May 2020**:

* Learned how to build ns-3-dev.

Date: **7th May 2020** to **10th May 2020**:

* Updated ns-3-dev to solve Prr Recovery problem from the link: https://gitlab.com/apoorvabhargava/ns-3-dev.git
* Found first Bug: Smoothing Factor in Linux=20 but in NS3 it is 5. Updated the ns-3-dev again after this change.
* Used TcpLinuxPrrRecovery as recovery in ns-3-dce.
* Generated Graph(Cwnd_WithoutPrrRecovery.png, Cwnd_With_PrrRecovery.png,Cwnd_With_TcpLinuxPrrRecovery.png)

Date: **11th May 2020** to **19th May 2020**:

* Found second Bug: in GetSsThrash Function value of m_beta is hard coded to 0.8 in ns3 implementation. Updated that value to Linux's implementation. Which is in one location to 0.899 and in one location to 0.799. 
* Updated ns-3-dev.
* Generated Graph (CwndA_improvment_1.png)
* Changed --delAckCount Parameter in the command to 2 from 1.
* Generated Graph (Cwnd_delAckCount=2)

Date: **20th May 2020** to **31st May 2020**:

* After consulting faculty came to know that there is timeout problem
* Tried to solve timeout problem by updating tcp-socket-base.cc file line no 1912
* updated gnuplot file to generate graph for 30 time units. Generated Graphs for stopTime=30. Result can be seen in file CwndA_stopTime=30.png


 

