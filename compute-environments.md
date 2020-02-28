
Due to personnel limitations at ACIS Lab at UFL, alternatives are considered to do number crunching for the EAGER project.

Requirements:

1. ~ 2TB of data (~1TB of preston archives + 1TB for scratch space)
2. fast-io (NVMe or equivalent)
3. at least 3 node cluster


Academic "clouds"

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

