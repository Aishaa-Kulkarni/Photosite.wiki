YouTube link : https://www.youtube.com/watch?v=SWxN1NlK_bc&ab_channel=AishwaryaKulkarni

The project deployed on AWS URL: http://44.199.113.63:3000/user/index

Login to the aws console and select EC2 from the services. Click on launch instance.
![image](https://user-images.githubusercontent.com/59741294/156292308-d9856d4a-446a-42eb-be3e-19f1bf09e257.png)

![image](https://user-images.githubusercontent.com/59741294/156292476-84639534-f4a7-4a04-8980-531ffcc4b713.png)

![image](https://user-images.githubusercontent.com/59741294/156293123-5be518a0-84f7-4107-85e9-0ac1a57f4c7d.png)

![image](https://user-images.githubusercontent.com/59741294/156293211-c7826546-82f8-409d-8275-3695d838be55.png)

step 2: Choose Ubuntu server as the AMI and select a free tier as the instance type and move ahead. Change the security group to all traffic and click on launch instances.
![image](https://user-images.githubusercontent.com/59741294/156293294-47ba082a-90e5-4120-9a63-cc8dfa5ca7b9.png)

![image](https://user-images.githubusercontent.com/59741294/156293409-f543079a-5380-4d90-a4fe-2815106e51ee.png)

![image](https://user-images.githubusercontent.com/59741294/156293474-80b504ac-cb4c-4536-afad-1e233e042f99.png)

![image](https://user-images.githubusercontent.com/59741294/156293590-be397d2c-e086-4d1a-a014-27815b9855c5.png)

![image](https://user-images.githubusercontent.com/59741294/156293647-18225fc0-1bae-4ab9-919c-062b2b84512e.png)

Step: Now, copy the IPV4 address from instance tab and use that IPV4 address for putty operations.
![image](https://user-images.githubusercontent.com/59741294/156293899-d5cd5201-bfd8-48d4-b521-f34a14729962.png)

![image](https://user-images.githubusercontent.com/59741294/156293962-1c4c300b-20d3-419c-9d4b-649badc06a9f.png)

![image](https://user-images.githubusercontent.com/59741294/156294001-5710085d-df42-4e55-88ba-29a957a8b9f5.png)

![image](https://user-images.githubusercontent.com/59741294/156294072-a5a5cead-6be3-490f-8680-5ba791406b44.png)

![image](https://user-images.githubusercontent.com/59741294/156294175-08016018-88aa-4c6d-92ef-9fd3b3d042b2.png)

Step: Run below commands on putty.

sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo docker run -it -p 3000:3000 akulkarni15/photosite:1.0

![image](https://user-images.githubusercontent.com/59741294/156294400-508f67d0-f081-413a-8bdc-ded0205b39db.png)



