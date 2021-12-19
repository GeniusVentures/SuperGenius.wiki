# Processing use cases
## Job placement
DApp creates a Job:
1. DApp places a shader code to selected data storage (IPFS/SFTP/WS/HTTPS).
2. DApp places Job data to selected data storage (IPFS/SFTP/WS/HTTPS).
3. DApp fills a JobInfo structure, including Job slicing parameters and a seed for random number generator and places it into CRDT.
4. DApp waits for the Job completion. **Question: what kind of notification should get DApp when Job processing finished?**

## Job processing
### Processing node initialization
1. Once a Job processor is started it is linked to CRDT.
2. Job processor subscribes to Jobs PubSub channel.

### Job grabbing
1. Job processor checks if there are available Jobs in CRDT.
2. Job processor locks the JobInfo structure by placing the JobInfo into CRDT with lock_<TaskKey> key.
3. Once the Job it locked by the processor, it splits the Job into Macrojobs.
4. Job processor creates a list of Microjobs for each Macrojob. Each Microjob should include a list of blocks that need to be processed.
5. Job processor creates a validation Microjob by randomly selecting of 1 block from each data processing Microjob. A Job seed has to be used to initialize a random number generator?
7. Job processor creates Microjob processing queue for each Macrojob and publish them into Macrojob processing channel when corresponsing request is received.


