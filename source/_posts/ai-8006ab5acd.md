---
title: "AWS Introduces Usage-Based EBS Storage and Multi-AZ Volumes"
date: 2026-12-27 09:06:43
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "AWS has introduced two new features for Amazon EBS: Adaptive Volumes(https://aws.amazon.com/about-aw"
source_url: "https://www.infoq.com/news/2026/12/aws-ebs-adaptive-volumes/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-26T05:09:00.000Z　|　采集：2026-12-27 09:06:43

## 正文

AWS has introduced two new features for Amazon EBS: [Adaptive Volumes](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes/) (gp3a and io2a), which charge based on the actual data stored rather than provisioned capacity, reducing storage costs for underutilized volumes while retaining the performance characteristics of their respective gp3 and io2 counterparts. [Multi-AZ volumes synchronously replicate data across two Availability Zones](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes/), providing zero data loss in the event of a failover.

Both new features support existing EBS APIs but are incompatible with each other, as Multi-AZ is currently available only for gp3 and io2 volumes. AWS claims storage savings of up to 50% for gp3a volumes larger than 250 GB compared with gp3, and up to 25% for io2a compared with io2. Actual consumption can be monitored through the new CloudWatch metric, `VolumeConsumedBytes`. TRIM is enabled by default on new volumes, but existing volumes require a one-time detach and reattach for it to take effect. Space reclamation also depends on OS-level TRIM/discard support and configuration, such as periodic `fstrim` execution on Linux.

In a [follow-up article on All Things Distributed](https://www.allthingsdistributed.com/2026/12/continuous-reinvention-volumes-that-fit.html), [Marc Olson](https://www.linkedin.com/in/msolson), senior principal engineer at AWS, describes the engineering behind Adaptive Volumes and how a decade of EBS infrastructure improvements, including storage partitioning, Block Express, and TRIM support, made usage-based storage billing possible. He also explains how filesystem deallocation allows EBS to reclaim space when applications delete data:

> Cross-server ordering and snapshot tombstones are details that nobody sees, but they're what make deallocation trustworthy all the way from your filesystem down to S3. We made TRIM available for all volumes, not just Adaptive Volumes, so that every volume can benefit from the snapshot savings.

Both announcements have received a cautiously positive early reaction, with most discussion focusing on Adaptive Volumes, particularly its usage-based pricing model, potential cost savings, and trade-offs in baseline performance compared with standard gp3 volumes. In his article, "[EBS Multi-AZ Volumes: Synchronous Cross-AZ Replication for gp3 and io2](https://dev.to/damogallagher/ebs-multi-az-volumes-synchronous-cross-az-replication-for-gp3-and-io2-24f5)," Damien Gallagher, principal forward deployed engineer at Brightbeam, writes:

> If you run stateful servers on EC2 where an AZ outage is your worst day, this matters. Think licensed databases, legacy apps and anything that needs a zero RPO without a clustered database.

On a [Reddit thread](https://www.reddit.com/r/aws/comments/1y9ts3o/amazon_ebs_announces_adaptive_volumes_that_charge/), user *globalnamespace* comments:

> They mention 250G and it very much is the initial break even point vs gp3 for empty drives, but it doesn't start to be really competitive until 500G and above when the 28% discount kicks in (with same IOPS).

*![EBS Multi-AZ volumes.](https://www.infoq.com/news/2026/12/aws-ebs-adaptive-volumes/news/2026/12/aws-ebs-adaptive-volumes/en/resources/2maz-architecture-1797174982959.jpg)*

*EBS Multi-AZ volumes. Source: AWS documentation.*

Suky Singh, FinOps & AI cost strategy executive at HSBC, [comments](https://lnkd.in/p/d6kzQviD):

> Paying for the data you store rather than the volume you provisioned removes one of the oldest sources of cloud waste: oversized disks bought just in case. The FinOps question now shifts to growth.

In his "A re:Invent Wrapup" article, Corey Quinn, chief cloud economist at The Duckbill Group, [adds](https://www.lastweekinaws.com/blog/a-reinvent-wrapup/):

> EBS volumes are now multi-AZ and have an adaptive version that they're doing a remarkably poor job of articulating the costs for.

EBS was not the only storage service to receive updates during re:Invent. On the object storage side, [S3 Tables added direct streaming ingestion](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/) through a new PutRows API, while [S3 Files expanded support to agents](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/) running in Bedrock AgentCore Runtime and AWS Lambda MicroVMs, without requiring VPC configuration.

## About the Author

#### **Renato Losio**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/aws-ebs-adaptive-volumes/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。