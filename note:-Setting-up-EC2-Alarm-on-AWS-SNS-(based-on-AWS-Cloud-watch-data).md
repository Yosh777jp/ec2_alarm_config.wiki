note: For setting up EC2 Alarm on AWS Cloud watch
Create Alarm. before that create SNS.
![2Untitled](https://github.com/user-attachments/assets/be501b70-2287-400e-a3e1-50ab6e1b43cc)

![image](https://github.com/user-attachments/assets/21ff5bfd-c7ea-458c-9033-c2c47d7c9d52)

create subscription
![image](https://github.com/user-attachments/assets/6d8565ca-ac1f-4d97-a8b6-00cd3b9dda85)


Create Alarm on EC2 
![1Untitled](https://github.com/user-attachments/assets/1a7483ce-fec7-4899-80f7-e286e04011a4)

You can configure the alarm to take a specific action when it is triggered. The available actions include:

Recover - Recovers the instance onto a new underlying host. **Recover is required for System Health Check failures.** A recovered instance is identical to the original instance, including the instance ID, private IP addresses, Elastic IP addresses, and all instance metadata.
Reboot - Reboot is equivalent to an operating system reboot. The instance is restarted on the same underlying host. Reboot is recommended for Instance Health Check failures.
Stop - The instance is stopped. Data stored in the RAM or the instance store volumes is lost. The instance can be restarted at any time.
Terminate - The instance is permanently deleted. You can't connect to or start the instance after it has been terminated. Data on any instance store volumes that are associated with that instance is deleted. The instance cannot be terminated if termination protection is enabled.

![image](https://github.com/user-attachments/assets/3c4ce5ae-eaa8-4d23-aa4f-fcd263197fb2)

then save
![image](https://github.com/user-attachments/assets/fb820d28-b22a-4202-849a-8b41c800b22a)
