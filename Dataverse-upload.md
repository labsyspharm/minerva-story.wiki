# Setting up

Here are the steps needed to prepare to upload to the Dataverse with `AWS`.

- Uploading `SOURCE-ZIP-FILE` to the `minerva-dataverse-uploads` bucket on AWS S3
- Creating an AWS EC2 instance (a cloud server) with an associated security group
- Creating/Locating your user-specific private key file

# Connecting to AWS EC2

Open a terminal. Giving the path to `YOUR-PRIVATE-KEY.pem`, which you have just downloaded, connect to `YOUR-EC2-PREFIX.compute-1.amazonaws.com` with ssh:

```
ssh -i YOUR-PRIVATE-KEY.pem ec2-user@YOUR-EC2-PREFIX.compute-1.amazonaws.com
```

### Now, you're connected to your EC2 instance

# Uploading from AWS EC2 to Dataverse

While connected to EC2, install java and download the uploader on the EC2 instance:

```
sudo yum install java
wget https://github.com/GlobalDataverseCommunityConsortium/dataverse-uploader/releases/download/v1.1.0/DVUploader-v1.1.0.jar
```

Run `aws configure`, giving with your `AWS ACCESS KEY` and `AWS SECRET KEY` when asked. Then, copy `SOURCE-ZIP-FILE` from AWS S3. This assumes that the source zip file is already available on AWS within the `minerva-data-uploads` S3 bucket.

```
aws s3 cp s3://minerva-dataverse-uploads/SOURCE-ZIP-FILE SOURCE-ZIP-FILE
```

Upload, substituting `YOUR-DATAVERSE-API-KEY`, `doi:TARGET-DOI` and `SOURCE-ZIP-FILE`

```
java -jar DVUploader-v1.1.0.jar -directupload -key=YOUR-DATAVERSE-API-KEY -did=doi:TARGET-DOI -server=https://dataverse.harvard.edu SOURCE-ZIP-FILE
```

### Once upload completes, please follow the remaining steps to clean up your AWS resources

#### This is needed to avoid accruing costs for unused resources

# Terminating the EC2 instance

## Open EC2 controls from AWS management

### Visit [this link to start](https://us-east-1.console.aws.amazon.com/console/services?region=us-east-1), then open the page to manage all active EC2 services.

<img width="1244" alt="AWS services" src="https://github.com/labsyspharm/minerva-story/assets/9781588/594bb6e9-e8e8-47ae-aa4d-5b4bd17bdb9f">

## Find your EC2 instance

<img width="1200" alt="EC2 controls" src="https://github.com/labsyspharm/minerva-story/assets/9781588/a95e7bc3-086a-4130-b7e1-31a8c91fc7ff">

## Open your EC2 instance's security group in a new tab

<img width="934" alt="Find security group" src="https://github.com/labsyspharm/minerva-story/assets/9781588/cf5a43ed-e3f0-487d-a518-ef8cc3c21309">

## In the previous tab, terminate your EC2 instance
<img width="766" alt="Terminate instance" src="https://github.com/labsyspharm/minerva-story/assets/9781588/2caead32-6316-4741-8dc1-d749c16c101f">

### Now, return to the tab for your Security Group.

# Deleting the Security Group

## Delete any Inbound Rules

<img width="1155" alt="Delete Inbound Rules" src="https://github.com/labsyspharm/minerva-story/assets/9781588/3e5f0c2e-8a26-4d03-8cad-2c6963ddf564">

## Delete any Outbound Rules

<img width="1148" alt="Delete Outbound Rules" src="https://github.com/labsyspharm/minerva-story/assets/9781588/96eba772-f501-4fea-ade8-f99b5bd88472">

## Delete the security group

<img width="1368" alt="Delete security group" src="https://github.com/labsyspharm/minerva-story/assets/9781588/9dff2865-b94b-4ed0-844a-76dbf48ba6c5">

## If you see this, the EC2 instance hasn't terminated yet

<img width="1008" alt="Warning against deletion" src="https://github.com/labsyspharm/minerva-story/assets/9781588/b6a114ab-c30d-471f-ad7c-60b50f82bae1">

## Delete the security group

<img width="1368" alt="Delete security group" src="https://github.com/labsyspharm/minerva-story/assets/9781588/9dff2865-b94b-4ed0-844a-76dbf48ba6c5">

## Security group deleted

<img width="1006" alt="Deleted" src="https://github.com/labsyspharm/minerva-story/assets/9781588/5ddd837b-b3a2-4909-a8ab-f9be2425ba3f">

### Now, the EC2 is terminated and the Security group is deleted