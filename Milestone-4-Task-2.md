Documentation of my Process:

1. Implementing NACLs to my subnets to add an extra layer of security.
![image](https://github.com/user-attachments/assets/4fe67132-7cad-4560-a9a8-f176022f69f8)
I created inbound rules that allowed certain traffic

2. Creating AWS WAF with these rules: 
![image](https://github.com/user-attachments/assets/608a76f3-6e16-4f7e-8554-53b46640f7bb)
- Started running into problems with my WAF: 
![image](https://github.com/user-attachments/assets/1f1a3f30-2e95-4341-9950-8eb8b92316a4)

3. After I attempted to create and configure AWS WAF with specific rules to block SQL injection attempts and unauthorized access to the /admin directory, at this point I realized that something was wrong with the way I set up my WAF, so I tried to fix it with this website, focusing on the rule groups: https://docs.aws.amazon.com/waf/latest/developerguide/getting-started.html

4. I decided to set this aside and work on VPC flow logs which would hopefully allow me to capture information about the IP traffic going to and from network interfaces in my VPC:
![image](https://github.com/user-attachments/assets/87264030-45d6-4b5c-920c-00da6780531e)

5. Starting to play around with cloudwatch and creating an alarm me based on specific log data, such as an unusual number of rejected connections or traffic from a specific IP range:
![image](https://github.com/user-attachments/assets/b76696ff-3465-4953-9f15-4afc97e598c9)
![image](https://github.com/user-attachments/assets/e6357d93-6a2e-41e6-8b6b-42e5e1b70daa)
![image](https://github.com/user-attachments/assets/0e804b9c-0c89-4622-bb74-cbf74101272a)

