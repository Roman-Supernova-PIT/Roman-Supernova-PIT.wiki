# Tracking Node availability experience.
2026-05-22 MWV

How long does it take to get a node for an interactive salloc.

Plan. I will periodically run the following script

```
# Run each of these tests and time with just simple date commands.

for name in gpu-int gpu-med gpu-big gpu-huge mem-med mem-lg; do
    echo $name
    date
    salloc -p $name date
    date
done
```

### 2026-05-22

On 2026-05-22 I had the following output on `hpc.roman.sciencecloud.nasa.gov`, which is on AWS east-2.  I ran for each of `gpu-int`, `gpu-med`, `gpu-big`, `gpu-huge`, `mem-med`, `mem-lg`


```
wmwoodvasey@ip-10-20-1-79:~$ for name in gpu-int gpu-med gpu-big gpu-huge mem-med mem-lg; do
>     echo $name
>     date
>     salloc -p $name date
>     date
> done
gpu-int
Fri May 22 17:35:59 UTC 2026
salloc: Granted job allocation 3413
salloc: Waiting for resource configuration
salloc: Nodes gpu-int-dy-g6e-xlarge-2 are ready for job
Fri May 22 17:39:21 UTC 2026
salloc: Relinquishing job allocation 3413
Fri May 22 17:39:21 UTC 2026
gpu-med
Fri May 22 17:39:21 UTC 2026
salloc: Granted job allocation 3414
salloc: Waiting for resource configuration
salloc: Nodes gpu-med-dy-g6e-2xlarge-3 are ready for job
Fri May 22 17:42:16 UTC 2026
salloc: Relinquishing job allocation 3414
Fri May 22 17:42:16 UTC 2026
gpu-big
Fri May 22 17:42:16 UTC 2026
salloc: Required node not available (down, drained or reserved)
salloc: Pending job allocation 3415
salloc: job 3415 queued and waiting for resources
salloc: job 3415 has been allocated resources
salloc: Granted job allocation 3415
salloc: Waiting for resource configuration
salloc: error: Node failure on gpu-big-dy-p4d-24xlarge-1
salloc: Job allocation 3415 has been revoked.
salloc: error: Job allocation 3415 has been revoked
Fri May 22 17:46:42 UTC 2026
gpu-huge
Fri May 22 17:46:42 UTC 2026
salloc: Granted job allocation 3416
salloc: Waiting for resource configuration
salloc: Job allocation 3416 has been revoked.
salloc: error: Node failure on gpu-huge-dy-p5-48xlarge-1
salloc: error: Job allocation 3416 has been revoked
Fri May 22 17:47:14 UTC 2026
mem-med
Fri May 22 17:47:14 UTC 2026
salloc: Granted job allocation 3417
salloc: Waiting for resource configuration
salloc: Nodes mem-med-dy-r6i-2xlarge-1 are ready for job
Fri May 22 17:50:23 UTC 2026
salloc: Relinquishing job allocation 3417
salloc: Job allocation 3417 has been revoked.
Fri May 22 17:50:23 UTC 2026
mem-lg
Fri May 22 17:50:23 UTC 2026
salloc: Granted job allocation 3418
salloc: Waiting for resource configuration
salloc: Nodes mem-lg-dy-r6i-4xlarge-1 are ready for job
Fri May 22 17:53:46 UTC 2026
salloc: Relinquishing job allocation 3418
Fri May 22 17:53:46 UTC 2026
```

The sallocs consistently returned "Granted job allocation" within ~one second.  It then took 3-4 minutes to provision the node and make it available, regardless of node type.  The exception was requesting gpu-big (p4d.24xlarge​) and gpu-huge (p5.48xlarge).  Both of these node types failed.  ("salloc: error: Node failure on ...") but these are 8-GPU machines, which we don't really need anyway.  I decided to remove these from future monitoring (and so they don't appear in the script summary above).

Note for future:  I'm a bit confused by the list on the Outerspace page.  It describes "gpu-int" as being any of (g5.xlarge, g6.xlarge, or g6e.xlarge) and "gpu-med" as being any of (g5.2xlarge, g6.2xlarge, g6e.2xlarge).  The (g5.xlarge, g6.xlarge) g5.2xlarge and g6.2xlarge only come with 24 GB of GPU memory, which would not be enough.  The g6e.xlarge and g6e.2xlarge (which is what I got when i ran the above for "gpu-int" and "gpu-med") have 48 GB of memory, which is enough.

The g6e series gives us NVIDIA L40S GPUs.  NERSC has only NVIDIA A100 nodes, so that's what we've been running there.  Will have to check and make sure things work.  The key difference is that the L40S GPUs only support 32-bit float and do not support 64-bit float.

### 2026-05-23

I ran on `hpc.roman.sciencecloud.nasa` and got 3-5 minutes as the typical time to provision a node.

I ran on `hpc-east-1.roman.sciencecloud.nasa` and got 4-6 minutes to provision a node.  Allocations were immediate for all node types (even for gpu-big and gpu-huge), but provisioning took 4-6 minutes.

### 2026-05-26

Took 3-5 minutes to provision a node on `hpc.roman.science.cloud.nasa`.  With the exception that a provisioned gpu-int was already available and idle, so getting a salloc onto that one took < 1 second.  Allocations were <1 second.

On `hpc-east-1.roman.sciencecloud.nasa` it took 5-6 minutes to provision nodes today.  The allocation is <1 second across all node types.

## References

1. For SMDC provision node names and types see

https://outerspace.stsci.edu/pages/viewpage.action?pageId=406093952&spaceKey=IWG&title=HPC%2Bin%2BScience%2BCloud

(requires Outerspace credentials)

2. For AWS Node GPU g6 types see "Product Details- Single GPU VMs" at:

https://aws.amazon.com/es/ec2/instance-types/g6/

https://aws.amazon.com/es/ec2/instance-types/g6e/