Welcome to the pulsar wiki!
* **Status**: Under Discussion
* **Author**: Prashant Kumar, Surinder Singh
* **Pull Request**: (Link to the main pull request to resolve this PIP)
* **Mailing List discussion**: (Link to the mailing list discussion)
* **Release**:

### Motivation
Many Times when live pulsar clusters with thousands for producers and consumers connected deployment can be an issue, particularly in Kubernetes based pulsar clusters. 
Kubernetes itself could need an upgrade too. Nodes could need security upgrades etc. 
In these kinds of scenarios in-place upgrade of Pulsar cluster can result in unstable pulsar cluster or in some cases cluster can become completely unavailable.

For all these sorts of use cases, taking a Blue/Green deployment approach could be a safer way to do deployment. 
Here the existing cluster is called Blue cluster, 
new cluster is brought up with the same configuration as Blue cluster, called Green cluster. Producer as well as consumer/reader traffic can be seamlessly cutover to the Green cluster.

### Public Interfaces

_Briefly list any new interfaces that will be introduced as part of this proposal or any existing interfaces that will be removed or changed. The purpose of this section is to concisely call out the public contract that will come along with this feature._

- API and wire format change
```
managed-ledger/src/main/proto/MLDataFormats.proto
message ManagedLedgerInfo {
+    message TerminationInfo {
+        enum Type {
+            TOPIC_REDIRECT = 0;
+            SPLIT = 1;
+        }
+        required Type type = 1;
+        optional string url = 2;
+    }
     repeated LedgerInfo ledgerInfo = 1;

     // If present, it signals the managed ledger has been
     @@ -58,6 +65,10 @@ message ManagedLedgerInfo {
     optional NestedPositionInfo terminatedPosition = 2;

     repeated KeyValue properties = 3;
+    optional TerminationInfo terminationInfo = 4;
     }
   ```
```
pulsar-common/src/main/proto/PulsarApi.proto b/pulsar-common/src/main/proto/PulsarApi.proto
message MessageIdData {
     optional int32 batch_index = 4 [default = -1];
     repeated int64 ack_set = 5;
     optional int32 batch_size = 6;
+    optional int32 generation_id = 7;
 }

+message CommandSeekRedirect {
+    required uint64 consumer_id = 1;
+    required uint64 request_id  = 2;
+    required MessageIdData message_id = 3;
+    optional string url = 4;
+}

+message TerminationInfo {
+    enum Type {
+        TOPIC_REDIRECT = 0;
+        SPLIT = 1;
+        OTHERS = 2;
+    }
+    required Type type = 1;
+    optional string url = 2;
+}

message CommandReachedEndOfTopic {
     required uint64 consumer_id = 1;
+    optional TerminationInfo termination_info = 2;
}

+message CommandTerminateProducer {
+    required uint64 request_id = 1;
+    required ServerError error = 2;
+    optional TerminationInfo termination_info = 3;
+    optional uint64 producer_id = 4;
}

message BaseCommand {
         END_TXN_ON_SUBSCRIPTION = 60;
         END_TXN_ON_SUBSCRIPTION_RESPONSE = 61;
+        TERMINATE_PRODUCER = 62;
+        SEEK_REDIRECT = 63;

+    optional CommandTerminateProducer terminateProducer = 62;
+    optional CommandSeekRedirect seekRedirect = 63;
} 
```

- Command-line tools and arguments
    - New command: ```pulsar-admin clusters set-generation --generation <number>```
    - Additional option: ```pulsar-admin topics terminate <topic> -r <green-pulsar-url>```
    - New command: ```pulsar-admin topics terminate --undo``` To undo the operation.
### Proposed Changes

####Terminology
- Blue Cluster = Old Cluster
- Green Cluster = New Cluster
- Cutover = Cutting over traffic from Blue to Green
- Actor = Any tool, an automatic job, a live operator who triggers cutover.

####End State 
Migration from Blue to Green will be deemed successful If Ingest traffic at Blue cluster falls to zero.

####Requirements
- Live migration: There must be no planned disruption of service.
- No data loss:  There must be no data loss in the context of cutover.
- No operational impact: Cutover must be transparent to the client Application. Clients must not have to change code or configuration for each instance of cutover.
- No out of order delivery: Message ordering  must be preserved while cutting over.
- Durability: Client must be able to go back and read any message within the expiry window
- Go back: There has to be a way to go back to the blue cluster from the green cluster in case of any catastrophic failures at the green cluster.

####High Level Strategy
Blue to Green cutover heavily relies on a Pulsar feature called Topic Termination. 
Unfortunately this is not a very well documented Pulsar feature.
But essentially Pulsar topic termination works as follows.
- When a Topic/Partition is terminated. All the connected producers on the topic will be kicked out immediately by the Pulsar broker.
- All the connected consumers will stay connected and actively consuming until they reach ‘end of topic’ and there is no more to consume. 
  After that consumers also will be kicked out by the Pulsar broker.
  
Additionally Pulsar topic termination feature will be enhanced to do the following

- Accept Green cluster Service URL when topic termination is triggered.
- The Broker should return Green cluster Service URL while kicking out producers and consumers.

####Overall flow.
- Actor starts cutover operation on a partition using cutover tool
    - Tool makes a rest call to the broker service URL to terminate a partition.
- Broker receives a HTTP call to terminate the partition.
    - Broker marks partition terminated in topic partition metadata (Managed Ledger)
    - Broker records green cluster service URL in topic partition metadata(Managed Ledger)
    - Broker kicks out all the producers and also returns green cluster service URL to the client.
- Producer Migration
    - Client library  handles the error returned from the broker and creates producer on green cluster
    - Production resumes but on the green cluster. At this point producer migration is complete.
- Consumer Migration
    - Consumer keeps reading messages from the blue cluster until there is no message left to be read.
    - Broker kicks out consumer at any further consume, and returns green cluster service URL
    - Client library handles the error, connects to green cluster and starts consuming from green cluster
- Shutdown Blue cluster
    - Keep the blue cluster till data expiration time interval.
    - Change CNAME entry in the DNS from blue cluster service URI to green cluster URI. This operation most likely has to be performed by PayPal production engineering.
    - Shut down blue cluster deployment.
    
####Tools
- A command line admin tool which performs following operations.
- Starts cutover per partition.
- Starts cutover for all partitions in a topic.
- Stops the cutover in the middle and returns to the previous state per partition.
    - By un-ternianting the partition on the blue cluster
    
####Client library support
- C++
- Java
    
### Compatibility, Deprecation, and Migration Plan
No impact and no Compatibility issues. 

### Test Plan
BP will be tested with various functional tests. 
Which will bring two Pulsar broker on two different ports.
Then run various scenario of Publishing and Consuming data, while topic is being 
terminated at various points. 