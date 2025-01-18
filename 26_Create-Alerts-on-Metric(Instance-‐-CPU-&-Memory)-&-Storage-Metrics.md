# 26_1: Overview

Oracle Cloud Infrastructure (OCI) provides the ability to monitor various resource metrics, such as CPU usage, memory, disk I/O, and network traffic, using the Monitoring service. You can create alarms to notify you when these metrics exceed predefined thresholds, helping you proactively manage resource performance. In this document, we focus on creating an alarm for CPU utilization that triggers when it exceeds 75% on a compute instance. Similarly, you can set up alarms for other metrics to monitor and optimize your OCI resources effectively.

# 26_2: Alarm to check if CPU utilization exceeds 75%

* Checking the instance and its metrics.

![image](https://github.com/user-attachments/assets/26e71f9c-328d-4779-a08f-4f8eaf55960e)
![image](https://github.com/user-attachments/assets/97d0b14c-179b-473a-afe1-c99ccb289238)
![image](https://github.com/user-attachments/assets/1a1d64d1-2594-4cd3-a668-2c68c8548f1e)

* Creating an alarm

![image](https://github.com/user-attachments/assets/ba482ccc-ee94-49a9-9b2b-1d23a720feee)

 Put alarm name and choose CPUUtilization as metric name and interval can vary.

![image](https://github.com/user-attachments/assets/4a5c9eb7-a603-4e21-8908-d77dbc6745c7)

* Trigger rules

![image](https://github.com/user-attachments/assets/3081b912-2f0b-4b75-93ec-7bb599d1edc1)

![image](https://github.com/user-attachments/assets/2d4fa3bc-e8df-428f-85d2-7c463fdd5474)

* Define Alarm Notifications

 Choose root comapartment as our topic is created in root only.

![image](https://github.com/user-attachments/assets/a4c5d292-3e52-4aa0-a4c7-b20b3eb7c64a)

![image](https://github.com/user-attachments/assets/c13ad038-7f12-4919-b656-cb36f2df4f6d)

 Enable and save this alarm.

![image](https://github.com/user-attachments/assets/1fca9f31-5cb4-48d8-a650-e0e4a2d48e84)

 Alarm is created.

![image](https://github.com/user-attachments/assets/9c487f7b-a48a-4f33-907f-701e8eb75e98)


* Alarm Visibiilty

Navigate Observability & Management-->Monitoring-->Choose Compartment

![image](https://github.com/user-attachments/assets/f7a1353a-4320-4282-831b-c4ffe3edd07e)


We follow the same procedure for the storage as well.




