# Storage Types
## [S3](https://github.com/ZXYmania/zxymania.github.io/wiki/S3) (simple storage service)
A virtual disk in the cloud for storing objects(files). Not for software or other active objects.
## Glacier
Used for archiving files from S3
## EFS ( Elastic File Service)
 it is file based storage and useful for sharing with other people. Can be used for active storage that will be shared amongst virtual machines
## EBS (Elastic block store)
Is a virtual disk you assign to a EC2 instance.
## Storage Gateway
This is used for connecting s3 to local data storage centres
# Active vs Static storage
Static storage refers to files that can't be interacted with while stored. (They can be updated just not during usage)
Active Storage refers to files that while stored can be mutated: eg databases and such

# Static Websites
S3 buckets have the ability to statically host a website, this means that they can't host jsreact websites or databases.
The correct formatting for a static website hosting on amazon is http://{bucketname}.s3-website-{region}.com