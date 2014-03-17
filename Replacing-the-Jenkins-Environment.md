In order to update/replace the Jenkins pipeline for the honolulu application, follow these steps

1. Create a new jenkins environment: ```aws cloudformation create-stack --stack-name Honolulu-Jenkins --template-body "`cat jenkins.template`"  --disable-rollback  --timeout-in-minutes 60```
2. Go to the [EC2 Console](https://console.aws.amazon.com/ec2) and copy the Public IP of the Jenkins Environment you just created in step #1. The Public IP should look something like ```54.185.193.18```
3. Go to the [Route53 Console](https://console.aws.amazon.com/route53)
4. Click on your **Route53 Hosted Zone**. In this case: ```stelligent.com```
5. Click **Go To Record Sets**
6. Click on the desired name. In this case: ```pipelinedemo.stelligent.com.```
7. Change the **Value** to the Public IP you copied in step #2
8. Click **Save Record Set**
