- Figure-1 AWS Infrastructure Continuum:

![AWS Infrastructure Continuum](https://github.com/mtulio/mtulio.labs/assets/3216894/b4e68d09-bc65-40f4-91aa-1f1cbdea06e6)


- Figure-2: Architectures AWS Local Zones in OpenShift

![aws-local-zones-diagram-blog-hc drawio](https://github.com/mtulio/mtulio.labs/assets/3216894/06d75201-82dd-4c13-963f-9850e8fc7d34)

- Figure-3: Workload example of user ingress traffic workloads using Local Zones

![aws-local-zones-diagram-ocp-lz-413-map drawio](https://github.com/mtulio/mtulio.labs/assets/3216894/2fe7ae42-5b1a-4f7c-9e95-f063489eadc6)

- Figure-4: CloudFormation Stack for VPC

![ocp-aws-localzones-step1-cfn-vpc](https://github.com/mtulio/mtulio.labs/assets/3216894/08c01da3-416b-4a70-a253-a931086ea978)

- Figure-5: CloudFormation Stack for Local Zone subnet in us-east-1-nyc-1a

![ocp-aws-localzones-step2-cfn-subnet-nyc-1a](https://github.com/mtulio/mtulio.labs/assets/3216894/e6e25f4f-b76d-4214-8639-9a9dc176ad5f)

- Figure-6: VPC Subnets

![ocp-aws-localzones-step2-subnets](https://github.com/mtulio/mtulio.labs/assets/3216894/7f1ba097-95c6-4022-92a6-9714c52b5928)

- Figure-7: OpenShift nodes created by the installer in AWS EC2 Console

![ocp-aws-localzones-step4-ocp-nodes-ec2](https://github.com/mtulio/mtulio.labs/assets/3216894/7d6c9c54-dc6e-41eb-84b4-7288533b7890)

- Figure-8: CloudFormation Stack for Local Zone subnet in us-east-1-bue-1a

![ocp-aws-localzones-step5-cfn-subnet-bue-1a](https://github.com/mtulio/mtulio.labs/assets/3216894/486f4361-d8c3-4810-b5bb-0fd7a6c0fc46)

- Figure-9: OpenShift nodes running in AWS Local Zones in EC2 Console

![ocp-aws-localzones-step5-ec2-bue-1a](https://github.com/mtulio/mtulio.labs/assets/3216894/545342e3-8298-41d8-be4a-7542ab4d9e16)

- Figure-10: Load Balancer created for the ingress using NYC Local Zone subnet

![ocp-aws-localzones-step7-alb-nyc](https://github.com/mtulio/mtulio.labs/assets/3216894/7f4f1b0f-5470-403e-b93d-bdefabd6f1c1)

- Figure-11: Target Group added the Local Zone node as a target

![ocp-aws-localzones-step7-alb-tg-nyc](https://github.com/mtulio/mtulio.labs/assets/3216894/1951b6b9-4351-4b90-b467-b02002bb345b)

- Figure-12: Average connect and total time with slower points based on the baseline (fastest)

![ocp-aws-localzones-step8-aggregated-results](https://github.com/mtulio/mtulio.labs/assets/3216894/9250fb62-fd99-4c31-9d77-178c82e38cb7)

- Figure-13: Client in NYC getting better experience accessing the NYC Local Zone, than the app in the region

![ocp-aws-localzones-step8-nyc](https://github.com/mtulio/mtulio.labs/assets/3216894/85c059f3-cfe5-4381-a4b4-fba7cce976d2)

___

## 4.14

- <p><center>Figure-2 OpenShift Cluster installed in us-east-1 extending nodes to Local Zone in New York</center></p>

![aws-local-zones-diagram-blog-hc-414-diagram drawio](https://github.com/mtulio/mtulio.labs/assets/3216894/6377e5ff-2489-46ce-8f1b-0f958f8c259a)

- <p><center>Figure-7: OpenShift nodes created by the installer in AWS EC2 Console</center></p>

![ocp-aws-localzones-step4-ocp-nodes-ec2](https://github.com/mtulio/mtulio.labs/assets/3216894/be37e2f6-f2cb-44e8-a5b5-c0961a603261)


- <p><center>Figure-8: CloudFormation Stack for Local Zone subnet in us-east-1-bue-1a</center></p>

![ocp-aws-localzones-step5-cfn-subnet-bue-1a](https://github.com/mtulio/mtulio.labs/assets/3216894/6804bd3a-1104-4feb-9fa1-ca36a563e335)

- <p><center>Figure-9: OpenShift nodes running in AWS Local Zones in EC2 Console</center></p>

![ocp-aws-localzones-step5-ec2-bue-1a](https://github.com/mtulio/mtulio.labs/assets/3216894/74b19d65-e425-4c0a-8f45-a25e6449da46)


- <p><center>Figure-10: Load Balancer created for the ingress using NYC Local Zone subnet</center></p>

![ocp-aws-localzones-step7-alb-nyc](https://github.com/mtulio/mtulio.labs/assets/3216894/198527bf-773c-42b7-bcdc-30dc7a5a9aa9)

- <p><center>Figure-11: Target Group added the Local Zone node as a target</center></p>

![ocp-aws-localzones-step7-alb-tg-nyc](https://github.com/mtulio/mtulio.labs/assets/3216894/4129eef8-31cb-4373-822b-ec6b542cbce2)

## LZ -> Clients

![Screenshot from 2023-10-06 12-40-47](https://github.com/mtulio/mtulio.labs/assets/3216894/c5f36b1b-ac30-4495-82d6-6c4fb8f3d195)


### New Diagram without BUE

![Screenshot from 2023-10-10 03-28-32](https://github.com/mtulio/mtulio.labs/assets/3216894/8343ae3d-028d-4370-9b3d-e30e2675762e)


