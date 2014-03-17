Prerequisites:
* You have the [AWS CLI tool installed and configured](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html). See the **Prereqs** subsection of https://github.com/stelligent/honolulu_answers

In order to update/replace the Jenkins pipeline for the honolulu application, follow these steps:

1. Checkout the Jenkins Cookbooks Repo: ```git clone https://github.com/stelligent/honolulu_jenkins_cookbooks.git```
1. Navigate into the Jenkins cookbooks repository that you just cloned in step #1: ```cd honolulu_jenkins_cookbooks```
1. Create a new jenkins environment: ```aws cloudformation create-stack --stack-name Honolulu-Jenkins --template-body "`cat jenkins.template`"  --disable-rollback  --timeout-in-minutes 60```
1. Go to the [EC2 Console](https://console.aws.amazon.com/ec2) and copy the Public IP of the Jenkins Environment you just created in step #3. The Public IP should look something like ```54.185.193.19```
1. Go to the [Route53 Console](https://console.aws.amazon.com/route53)
1. Click on your **Route53 Hosted Zone**. At Stelligent, we used : ```stelligent.com```. You'll need to use something different and for which you have access to the domain.
1. Click **Go To Record Sets**
1. Click on the desired name. At Stelligent, we used : ```pipelinedemo.stelligent.com.```. You'll need to use something different and for which you have access to the domain.
1. Change the **Value** to the Public IP you copied in step #4
1. Click **Save Record Set**