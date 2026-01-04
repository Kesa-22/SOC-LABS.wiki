SOC PROJECT – 1
OBJECTIVE:
	To understand the SOC workflow and SIEM structure.
TOOLS USED:
o	Splunk Enterprise 
o	Windows 11 (Host machine)
STEPS:
1)	Splunk Installation and checked whether the Splunk is ingesting the logs properly.
SPL query: | makeresults
2)	Ingested the Windows Security logs in Splunk Enterprise to observe in live.
a)	Configured inputs.conf to send the windows security logs to splunk
<img width="449" height="204" alt="image" src="https://github.com/user-attachments/assets/8bf08f81-f161-498e-95f8-1daebc5933a1" />

b)	In Cmd Prompt, type the command net start splunkd
Note: should stop the splunk before configuring xml file.

3)	Now, logged off the windows host machine and gave wrong passwords to observe the failed logon.
<img width="380" height="247" alt="image" src="https://github.com/user-attachments/assets/1a4093b8-a2d1-417f-ba1c-9d2fdc3407f9" />

4)	In splunk, gave the following queries to observe the intended result
a)	index=main sourcetype=XmlWinEventLog EventCode=4625
<img width="597" height="239" alt="image" src="https://github.com/user-attachments/assets/1ab749cb-3214-41f5-baa9-ba5082abf0fc" />


b)	index=main sourcetype=XmlWinEventLog EventCode = 4625 | stats count by EventCode (To count number of Events occurred with the respective Event Code)
<img width="701" height="222" alt="image" src="https://github.com/user-attachments/assets/1d279530-a252-4d56-bbb3-8ece7d050164" />


c)	index=main sourcetype=XmlWinEventLog EventCode=4625 | stats count by IpAddress

<img width="596" height="145" alt="image" src="https://github.com/user-attachments/assets/6427be62-aa97-419d-bb29-3b8425d5a069" />

d)	index=main sourcetype=XmlWinEventLog EventCode=4625 | table * (to know the name of the fields)
<img width="620" height="296" alt="image" src="https://github.com/user-attachments/assets/63322147-fad3-4905-8e9b-fe894f785020" />


e)	index=mainsourcetype=XmlWinEventLog EventCode=4625 | fieldsummary (To find the fields which are having values)
<img width="620" height="296" alt="image" src="https://github.com/user-attachments/assets/8f8bddce-282a-4d98-8e76-947d9b7d56eb" />

LEARNINGS:
•	Event Code – 4625 (failed logon), 4624 (Successful Logon), 4672 (Admin privilege)
•	Log Ingestion
•	SPL (Search Processing Language) queries
RESULT:
	Observed the failed login attempts of windows user login through Event Viewer and Splunk through Various queries.

