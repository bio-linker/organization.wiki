
We are considering alternative to do number crunching for the EAGER project.

Requirements:

1. ~ 2TB of data (~1TB of preston archives + 1TB for scratch space)
2. fast-io (NVMe or equivalent)
3. at least 3 node cluster

Specs of current cluster are available at https://github.com/bio-guoda/guoda-services/wiki/Overview#hardware - in short 14 nodes with 8 cores, 24 GB memory and 2x500GB spinning disk for each node. Space estimate for this project was made by Icaro in Feb/Mar 2019, see https://github.com/bio-linker/change_tracker/blob/master/SpaceRequirements.pdf . Please also see [Apache Spark Hardware Provisioning Page](https://spark.apache.org/docs/latest/hardware-provisioning.html) .

Below is an overview of academic and corporate "cloud" offerings and a discussion / conclusion on how to move forward with the eager computer environment.

# Academic alternatives

1. Jetstream
 * [jetstream](https://jetstream-cloud.org/)
 * indiana university
 * mission: Jetstream is an NSF-funded (NSF-1445604), user-friendly cloud environment designed to give researchers access to interactive computing and data analysis resources on demand, whenever and wherever they want to analyze their data. It is not a traditional High Performance Computing (HPC) or High Tech Computer (HTC) environment.
 * openstack
 * Jetstream is meant primarily for interactive research, small scale processing on demand, or as the backend to science gateways to send research jobs to other HPC or HTC resources.
 * Jetstream may be used for prototyping, for creating tailored workflows to either use at smaller scale with a handful of CPUs or to port to larger environments after doing your proof of concept work at a smaller level.
 * no storage servers, but provides a service (Globus) to transfer data from A to B.  
 * needs PI application to get approved for A startup allocation is typically 50,000 SUs for Jetstream. See https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/49184781/Jetstream+Allocations . 
 * note that SU (service units) are per core/hour (see https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/17465371/Virtual+Machine+Sizes+and+Configurations )
 * VM have limited storage space (8-480 GB) 
 * Users who have been approved for Volumes are limited to 10 volumes with an aggregate capacity of 500 GB across all. (https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/32899113/Volumes) .

2. Cameleon Cloud

 * [Cameleon Cloud](https://www.chameleoncloud.org/)
 * mission: A configurable experimental environment for large-scale cloud research
 * 20,000 service units for 6 months (from [Are there any limitations of Chameleon usage?](https://www.chameleoncloud.org/about/frequently-asked-questions/#toc-are-there-any-limitations-of-chameleon-usage-)
 * note that SU are per hour on standard 24 core VM (not typical, because core/hour is typically used). 
 * total of over 550 nodes and 5 PB / OpenStack
 * mentions Jupyter notebooks
 * per project allocations, have to be PI
 * Compute servers are allocated in Service Units (SUs), which equates to one hour of wall clock time on a single server (for virtual machines, an SU is 24 cores with up to 128GB of RAM). Note this unit differs from traditional HPC or cloud service units that are charged in core-hours; a Chameleon SU is a full server, as the type of experiments and performance measurements users may wish to do may be contaminated by sharing nodes.
 * Storage, GPU and FPGA nodes are also charged in SUs, at 2x the rate of compute servers (i.e., 1 hour allocation of 1 storage server == 2 SUs). SCU racks are charged at the rate of 50 SUs per wall clock hour (42 compute servers, 4 storage nodes, plus one OpenFlow switch).
 * For example, a user wishing to provision a 10 node cluster +1 storage server for a 1 week experiment should budget [(10 + 2) SUs per hour] * [7 days * 24 hours/day] = 2,016 SUs for that experiment. 

3. Cloudlab
 * University of Utah + consortium members
 * mission is kind-a meta - research on building cloud applications
 * [CloudLab](https://cloudlab.us) 
 * CloudLab is a testbed designed to allow researchers to experiment with cloud architectures and the new applications that they enable.
 * supports openstack
 * nsf award https://www.nsf.gov/awardsearch/showAward?AWD_ID=1419199
 * requires registration by "project leader"
 * mentions per-node and centralized storage system.
 * not sure what the typical quota are


# Corporate alternatives

1. Amazon Web Services
 * https://aws.amazon.com/s3/pricing ~ storage: $0.023 / GB / month. ~ transfer out: ~0.08 per GB (!!) ~ transfer in: $0.00 per GB. Remeniscent of the hotel california model - you can checkout any time you'd like, but can never leave.
 * via https://calculator.s3.amazonaws.com/index.html - compute: 12 x h1.2xlarge (8 core, 32 GB mem, 2T HDD) ~ 12 * $0.4680/hr ~ $ 4110.96 /month (on-demand, excluding storage).

2. Azure cloud (Microsoft)
 * https://azure.microsoft.com/en-us/pricing/details/storage/blobs/ - Azure Blob Store ~ storage: ~$0.0184 / GB / month ~ note there's a difference between the premium/hot storage and cold / archival storage: the former is most expensive to keep, cheaper to access, the latter is cheaper to keep, but more expensive to access. 
 * https://azure.microsoft.com/en-us/pricing/details/bandwidth/ - transfer out ~ $0.087 / GB  ~ transfer in ~ free. Hotel California model.
 * from https://azure.microsoft.com/en-us/pricing/calculator - 12 D4 (8 vCPU(s), 28 GB RAM) x 730 Hours; Linux – Ubuntu; Pay as you go; 0 managed OS disks – S4, 100 transaction units $5,396.21 / month or ~ $7.30 /hr

3. Google Cloud 
 * https://cloud.google.com/storage/pricing - cloud storage - $0.026 / GB / month ~ transfer out ~ $0.12 per GB . Hotel California model. 
 * 12 x (8 core / 24GB / 2x500GB) ~ (n1-standard-8 + 2x375 SSD) ~ $0.348 / hour ~ $3k a month.

4. Hetzner 
 * cloud servers via https://www.hetzner.com/cloud - 8 vCPU / 32 GB RAM / 240 GB diskspace / 20TB traffic ~ EUR 35.58 ~ 12 x 35.58 = 426.96
 * 0.05 € / GB per month for block storage up to 10 TB with + 20 TB of included traffic
 * dedicated servers "bare metal") - EX62-NVMe - dedicated server 8 CPU / 64 GB RAM / 2x 1TB NMVe ~ 76.16 € / month ~ 12 x 76.16 ~ 913.92 € / month  ~ unlimited traffic 
 * storage boxes https://www.hetzner.com/storage/storage-box  ~  2TB from 11.78 € /mo ~ traffic 10TB / prepackaged with various transfer protocols.

5. Linode
 * virtual machines ~ 32 GB RAM / 8 Cores / 640 GB SSD  / 16 TB traffic / 40 Gbps in 7000 Mbps out / $160 / mo ($.24 / hr) ~ 12 * (1200 + 720) ~ $1920 /mo
 * dedicated ~ 32 GB / 16 Cores / 640 GB SSD /7 TB / 40 Gbps 	7000 Mbps /$240 / mo ($.36 / hr) ~ 12 * 240 ~ 2400 + 480 ~ $2880 /mo
 * storage ~ blob storage ~ 1TB $20/mo + 1TB outbound transfer / mo . 0.01 /GB for additional outbound. 
 * storage ~ block storage ~ 1280 GiB ~ $128/mo ($0.10/GiB per month) 

## Academic vs. Corporate Clouds usage 

At first glance, academic cloud storage explicitly outscope the data storage. Instead, the focus is on compute power combined with limited (local) storage on compute nodes. So, the assumption for large datasets is that they are kept elsewhere. The compute quota are set and can be accessed by traditional research institutions after going through some paperwork. Access for PIs and their lab members only. 

The "big three" commercial clouds (e.g., AWS, Azure, Google Cloud) capitalize on data by making it easy to upload data (~ free) and hard to take it out (transfer out), while keeping the costs of keeping the data around somewhat manageable. A notable exception is Hetzner (unlimited bandwidth for dedicated servers) and Linode (generous free tier ~1TB). The compute infrastructure for the "big three" are expensive to run continuously compared to providers like Hetzner and Linode.

In case of academic projects with limited resources and large datasets to process, the optimal use of cloud infrastructures is to keep the datasets outside of the cloud infrastructures in individual data publications (e.g., zenodo, internet archive, locally hosted academic storage servers) and use clouds only for analysis in which the volume in the output is either small or only retrieved once and stored offline or in some other data publication framework. 

## Conclusion
The major design constraints for a compute infrastructure with ~1TB data volumes on the cheap are: data locality and network bandwidth. Given that hard disks are cheap, local transfer speeds a relatively fast, datasets can be copied reliably, and the postal service is cheap and relatively reliable, perhaps the best solution to distribute large datasets for project on a budget is to mail a $60 1TB hard disk pre-loaded with the dataset. Alternatively, a cloud service should be chosen that does not impose the "hotel california" model and offers reasonable bandwidth and has reasonable compute costs.

## Appendix A: Back of the napkin storage cost calculation: 

To keep 1TB of data, you'd have to pay 1024* 0.02 ~ $20.48 / month - without any usage. A one-time transfer of the 1TB datasets out of a cloud infrastructure costs about ~ 1024 GB * 0.1 ~ $100 (!) . So, this data model is affordable only if you keep the data without a specific cloud and only retrieve low volume, summarized results (e.g., aggregates, link tables). In short, cloud infrastructures are not suited for low budget, high volume (note that 1TB is not considered high volume for imaging) academic projects. 

Even leaving out the CPU cycles needed to do computation. So, one needs to store and archive large datasets outside of commercial cloud infrastructures to avoid having to pay a significant amount of money to retrieve the data from a cloud infrastructure. So, the business model centers around data locality.

