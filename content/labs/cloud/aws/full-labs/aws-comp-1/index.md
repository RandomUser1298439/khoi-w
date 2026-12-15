---
title: "AWS Comp 1"
date: 2026-12-14
weight: 1
aliases:
  - /labs/cloud/aws/initial-access/aws-comp-1/
summary: "Leaked access keys to an admin user, persistence through a new AWS_Support user, an EC2 launch, and the CloudTrail investigation that follows it."
---

In this scenario, we will start the compromise off with the assumption of exposed keys from a public facing environment variable. I will not actually expose the environment variable file for my environment because I prefer to have my AWS bill manageable.

## Red Team

As we are just beginning our compromise, we will utilize a set of keys we had identified on the internet.

![Creating the Dev_Admin user in the console](images/console-create-dev-admin.webp)

![Attaching AdministratorAccess to Dev_Admin](images/console-attach-administratoraccess.webp)

![Retrieve access keys for Dev_Admin](images/retrieve-access-keys.webp)

(keys have been deleted prior to you seeing this :) )

![aws configure with the exposed keys](images/aws-configure.webp)

Enumerate logged in identity

![aws sts get-caller-identity](images/get-caller-identity.webp)

```
aws iam list-attached-user-policies --user-name Dev_Admin
```

![Dev_Admin has AdministratorAccess](images/dev-admin-attached-policies.webp)

![Console home signed in as AWS_Support](images/console-home-aws-support.webp)

```
aws iam list-attached-user-policies --user-name AWS_Support
```

![AWS_Support has AdministratorAccess](images/aws-support-attached-policies.webp)

```
aws iam create-access-key --user-name AWS_Support
```

![New access key for AWS_Support](images/create-access-key-aws-support.webp)

```
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22 --cidr 0.0.0.0/0
```

![SSH opened to 0.0.0.0/0](images/authorize-security-group-ingress.webp)

```
ID=$(aws ec2 run-instances --image-id $AMI --instance-type t4g.nano --key-name lab-key --security-group-ids $SG --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=lab-nano}]' --query "Instances[0].InstanceId" --output text)
echo $ID
```

![run-instances returns the instance ID](images/run-instances.webp)

![lab-nano running in EC2](images/ec2-instance-running.webp)

## Blue Team

![Alerts from the earlier IAM detections](images/alerts-overview.webp)

Utilizing our past detections, this can give us a start to some of the activity observed from the commands above. Lets start with the user account creation.

![CreateUser event in CloudTrail](images/kibana-createuser.webp)

Based on this information we can see the threat actor was likely utilizing a source IP of 159.26.100.229 and is using an authentication key of AKIAWWBB3WK2235KQOQL. In various cases I have worked on / read from write ups, threat actors will opt for an IP rotating service. Meaning the use of a source IP can be a tad tedious and open for other pivots. Reviewing what we know, we can use the following to start our investigation

- 159.26.100.229
- AKIAWWBB3WK2235KQOQL
- AWS_Support

As the AWS identity acces key starts with AKIA, we can assume this to be the safest pivot point as it is a long term access key generated from AWS.

![All activity for the access key](images/kibana-access-key-pivot.webp)

We will use this as an initial pivot, and then adapt to the information we find.

Reviewing our initial logs, we can see when the TA run a GetCallerIdentity to identify the user, and AWS account they were in. This was followed by additional enumeration in ListPolicies and group enumeration. The activity was initiated by Dev_Admin, which is likely the root of the compromise in terms of exposed keys

![Event detail: aws-cli user agent and Dev_Admin](images/event-detail-user-agent.webp)

![Event detail: source IP and ASN](images/event-detail-source-ip.webp)

![GetCallerIdentity and ListPolicies](images/kibana-getcalleridentity-listpolicies.webp)

![ListAttachedUserPolicies, ListUserPolicies and ListGroupsForUser](images/kibana-user-enumeration.webp)

After a brief amount of enumeration of permissions, the threat actor proceeds to work towards persistence as we can see in the screenshot below:

![CreateUser, CreateLoginProfile, AttachUserPolicy and CreateAccessKey](images/kibana-persistence.webp)

This is where we first see the AWS_Support account created, and additional keys and policies attached to it.

![Event detail: source geolocation](images/event-detail-geo.webp)

![Event detail: related entities](images/event-detail-related-entity.webp)

Lastly we see the creation of security groups, ssh keys, and an EC2 instance.

![CreateSecurityGroup, AuthorizeSecurityGroupIngress and RunInstances](images/kibana-ec2-activity.webp)

Although we did not have detections for all of this activity, this shows how a single smaller detection could lead into a much larger investigation. Lastly, we want to double check if the AWS_Support account had performed any actions within the AWS account.

![ConsoleLogin as AWS_Support](images/kibana-consolelogin.webp)

TA logged into the AWS console after creating a login profile.

Once the user was inside of the portal, API calls are created when the user is looking around the portal generating around 200+ enumeration type API calls as this information needs to load into the portal

![Console enumeration API calls](images/kibana-console-enumeration.webp)

Upon logging in, the threat actor is provisioned temporary access keys (ASIA) and these will change frequently during the user's session. We can see in this screenshot that the IP of the TA as mentioned before stays the same, and the access key value begins to differentiate.

![Rotating ASIA keys from the same IP](images/kibana-asia-keys.webp)

At this point it would be easier to identify activity based on the user name as opposed to key / IP. This concludes this introduction to AWS investigations
