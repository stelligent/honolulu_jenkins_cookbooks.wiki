#Deprecated:
Please follow the one-button setup here:
[honolulu-jenkins-cookbooks](https://github.com/stelligent/honolulu_jenkins_cookbooks)


#### Prerequisites
* You have the [AWS CLI tool installed and configured](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html). See the **Prereqs** subsection of https://github.com/stelligent/honolulu_answers

In order to update/replace the Jenkins pipeline for the Honolulu Answers application, follow these steps:

1. Checkout the Jenkins Cookbooks Repo: ```git clone https://github.com/stelligent/honolulu_jenkins_cookbooks.git```
1. Navigate into the Jenkins cookbooks repository that you just cloned in step #1: ```cd honolulu_jenkins_cookbooks```
1. Create a new jenkins environment: ```aws cloudformation create-stack --stack-name Honolulu-Jenkins --template-body "`cat jenkins.template`"  --disable-rollback  --timeout-in-minutes 60``` *NOTE: To prevent OpsWorks errors, we've defaulted the instance size to ```c3.large```. You can find the CloudFormation code at [jenkins.template](https://github.com/stelligent/honolulu_jenkins_cookbooks/blob/master/jenkins.template)*.
1. After about 20 minutes, log into the [OpsWorks](http://console.aws.amazon.com/opsworks) console
1. You should see an OpsWorks stack listed named **Honolulu-Jenkins** (or whatever you entered on the command line in Step #3) -- click on it. If you see more than one listed (because you kicked it off a few times), they are listed in alphabetical-then-chronological order. So the last *Honolulu-Jenkins* stack listed will be the most recent one.
1. Click on **Instances** within the OpsWorks stack you selected.
1. Once the Instance turns green and shows its status as *Online*, you can click the IP address link and the Jenkins dashboard will load. **NOTE: The Jenkins jobs may launch multiple CloudFormation stacks until the Jenkins configuration is set. You'll need to delete these extra stacks in the [CloudFormation](https://console.aws.amazon.com/cloudformation/) console**.
1. Copy the Public IP from the OpsWorks instance. The Public IP should look something like ```54.185.193.19```
1. Go to the [Route53 Console](https://console.aws.amazon.com/route53)
1. Click on the checkbox next to the *Domain Name* column in your Route 53 Hosted Zone. At Stelligent, we used : ```stelligent.com```. You'll need to use something different and for which you have access to the domain.
1. Click the **Go To Record Sets** button.
1. Click on the desired name or click the **Create Record Set** button to create your own. At Stelligent, we used : ```pipelinedemo.stelligent.com.```. You'll need to use something different and for which you have access to the domain.
1. Enter your subdomain name.
1. Choose the **A - IPv4 Address** from the dropdown
1. Change the **Value** to the Public IP you copied in step #8
1. If it's an existing record set, click the **Save Record Set** button. If it's a new record set, click the **Create** button.

#### Screencast
[![Jenkins CI Server](https://s3.amazonaws.com/stelligent_website/casestudies/jenkins_honolulu.jpg)](http://youtu.be/N8dRPW_NoHo)