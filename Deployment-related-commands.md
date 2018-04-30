
Find the EC2/RDS instance's Private DNS name (it is only available to use from an EC2 server inside your VPC, i.e. A bastion server)

```
(Scroll up/down)
aws ec2 describe-instances --profile linz|jq -r -C . |less

(retrieve all EC2 nodes' addresses)
aws ec2 describe-instances --profile linz| jq -r \
'.Reservations[].Instances[]| {PrivateDnsName, SecurityGroups , State} '

(retrieve RDS' addresses)
aws rds describe-db-instances --profile linz |jq -C -r '.DBInstances[].Endpoint.Address'

(retrieve Lambda functions)
aws lambda list-functions |jq -r '.Functions[].Handler'
```