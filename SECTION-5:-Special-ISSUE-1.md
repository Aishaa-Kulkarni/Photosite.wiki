<b>Solution for Issue 1: “what happens when an instance stops running?" </b>

When an instance stops, there is a loss of data where we have to create instances again. 
To prevent re-setup, We can create an image that can be viewed under AMI. 

We can use the AWS Command Line Interface (AWS CLI) to run a VM Import/Export job. Then, a copy of the server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. You can launch the AMI as an EC2 instance. Before importing a VM, we need to prepare your AWS environment by creating a service account with appropriate permissions and must prepare our locally hosted VM so that it will be accessible once it is imported into AWS. Install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user. Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. Then upload the image to the S3 bucket. Now run the AWS CLI command import-image. In the end, the image will be imported as an AMI, then we should launch the instance from an AMI by choosing instance type and configuring it.

![image](https://user-images.githubusercontent.com/59741294/156297092-25920dfe-0ab8-4ff7-be55-4cd188692c31.png)

![image](https://user-images.githubusercontent.com/59741294/156297139-e28f7c5e-c1da-4866-8f56-69fa368548f9.png)

![image](https://user-images.githubusercontent.com/59741294/156297191-e6cb1c29-8393-42c8-9bd7-417d234c6e72.png)

![image](https://user-images.githubusercontent.com/59741294/156297503-c4c0db7d-544c-4989-b5af-54285bbdc478.png)

![image](https://user-images.githubusercontent.com/59741294/156297541-225e0d49-4acc-4b1d-ad21-da514560299e.png)

![image](https://user-images.githubusercontent.com/59741294/156297574-32594f81-870e-4ff3-841a-2516d33c1616.png)





