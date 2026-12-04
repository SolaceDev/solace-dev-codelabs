author: Solace Developer Relations
summary: Stream events between Solace and Databricks using the Solace Spark connector, with checkpointing to Unity Catalog and credentials in secret scopes
id: spark-streaming
categories: databricks,spark,analytics,integration
environments: Web
status: Draft
feedback link: https://github.com/SolaceDev/solace-dev-codelabs/issues

# Streaming between Solace and Databricks

## What you'll build

Duration: 0:03:00


Use the [Solace Spark connector](https://github.com/SolaceProducts/pubsubplus-connector-spark) to move events between a Solace event broker and Spark Structured Streaming on Databricks.

![Architecture: Solace and Databricks Structured Streaming](img/architecture.svg)

Once installed, the connector (`format("solace")`) lets you read or write events with a single Structured Streaming call:

* **Read path:** connector instances on the **Databricks worker nodes** consume a Solace queue into a DataFrame you can transform and write to a Delta table.
* **Write path:** `writeStream.format("solace")` publishes DataFrame rows to a topic.

The worker nodes detail matters. It's why you'll set up a Last Value Queue in Step 3 and why checkpointing gets its own step.

Self-managed Spark works too. Differences are called out in **Self-managed Spark** boxes and summarized in Appendix A.

All code samples are also in the [`spark-streaming/code`](https://github.com/SolaceDev/solace-dev-codelabs/tree/master/markdown/spark-streaming/code) folder: a Databricks notebook, a self-managed `spark-submit` project, a sample publisher, and a `docker-compose.yml`.

### Prerequisites

* A Solace event broker service (Solace Cloud, software broker, or appliance)
* A Databricks workspace (paid or trial, not Free Edition) where you can create a cluster and install Maven libraries. Free Edition and serverless-only workspaces don't support this.
* Basic familiarity with Spark Structured Streaming

### What you'll learn

* ✅ How to provision the Solace broker objects the connector needs, including the Last Value Queue
* ✅ How to install the connector on a Databricks cluster and read Solace events into a DataFrame
* ✅ How to checkpoint your stream and survive a restart without losing or duplicating data
* ✅ How to publish DataFrame rows back to Solace as events
* ✅ How to move credentials into Databricks secrets
* ✅ How to tune the connector for throughput, parallelism, and high availability

> aside negative
> This codelab uses connector `4.0.0` (Spark 4.0, Scala 2.13, Java 17, DBR 17.3 LTS). On Spark 3.5.x with Scala 2.12? Use the 3.x connector. See the Recap for a link.

## Get a Solace event broker

Duration: 0:04:00

You need a Solace event broker. Already have one? Skip to the connection details table at the bottom of this step.

> aside positive
> The fastest way to get one is a free Solace Cloud service.

[Sign up for a free Solace Cloud account](https://console.solace.cloud/login/new-account) and create an event broker service. It takes a couple of minutes.

### Alternative: software broker or appliance

* **Software broker:** run the free Solace Standard edition in Docker. See the [Solace downloads page](https://solace.com/downloads/) and the [software broker quick start](https://docs.solace.com/Software-Broker/Software-Broker-Set-Up/Configuring-Broker-Docker-Container.htm).
* **Appliance:** ask your broker administrator for a message VPN and client username.

### Find your connection details

In the Solace Cloud console, open your service and go to the **Connect** tab. Use the **SMF host**, not the JMS URI. The connector uses native Solace Message Format (SMF).
![alt text](img/smf_connect_cloud.png)
> aside negative
> **Common mistake:** don't use the JMS URI. The SMF host looks like `tcps://<host>:55443` (TLS) or `tcp://<host>:55555` (plaintext).

Record these values. You'll use all of them later.

| Value | Yours |
|---|---|
| SMF host (e.g. `tcps://mr-xxxx.messaging.solace.cloud:55443`) | |
| Message VPN | |
| Client username | |
| Client password | |

## Provision your broker objects

Duration: 0:08:00

Create a source queue and a **Last Value Queue (LVQ)** on the broker. This is the same on every platform.

### Create the source queue

1. In Solace Cloud (or Broker Manager), go to **Queues** and create a queue, for example `spark_orders_source`.
![alt text](img/spark_queue.png)
2. Open the queue's **Settings** and set **Access type** to **Non-Exclusive**. An exclusive queue delivers to one consumer only, so it blocks the parallel reads in Step 9.
3. Add a topic subscription, for example `solace/spark/stream/orders`.
![alt text](img/spark_queue_add_sub.png)



### Create the Last Value Queue

The connector reads from Solace on the Spark **worker nodes**, not the driver. That scales better, but the workers need somewhere to record progress. That's the LVQ. When the stream restarts, the connector reads it to find the last event it fully processed.

Create the LVQ like the source queue, with these special properties.

1. Go to **Queues** and create a new queue titled `spark_orders_LVQ`.
2. Open the queue and go to its **Settings**.
3. Enable editing (or set the properties when creating the queue)
4. Set the properties in the table below.


| **Property** | **Value** |
|---|---|
| Access type | Exclusive |
| Spool quota | 0 |
| Owner | solace-cloud-client|
| Non-Owner Permission | No Access | 

5. Add a topic subscription for the LVQ topic `solace/spark/stream/lvq/orders`

Or let the connector create it: enable **Allow Client to Create Endpoints** on your client username's profile and grant Publish and Subscribe ACL on the LVQ topic.
![Config tab with Access Type set to Exclusive, Spool Quota set to 0, Owner set to your connector's client username, and Permission set to No Access all visible in one frame](img/spark_queue_lvq_spool.png)

> aside negative
> Don't delete or modify the LVQ between runs. That's like losing your Spark checkpoint.

> aside negative
> Solace partitioned queues aren't supported in connector 4.0.0.

## Create your cluster and install the connector

Duration: 0:07:00

### Create the cluster

Create a Databricks cluster on the certified runtime:
> aside negative
> 4.0.0 was the latest connector release at the time of writing. See all versions on [Maven Central](https://mvnrepository.com/artifact/com.solacecoe.connectors/pubsubplus-connector-spark). Pick a cluster runtime that matches your version.

* **DBR 17.3 LTS** (Spark 4.0.0, Scala 2.13)


![In the Databricks workspace, go to Compute > Create compute, and screenshot the configuration panel with the Databricks Runtime Version dropdown showing 17.3 LTS selected](img/dbx_create_cluster.png)


### Install the connector

1. On the cluster's **Libraries** tab, choose **Install new** → **Maven**.
2. Enter the coordinates: `com.solacecoe.connectors:pubsubplus-connector-spark:4.0.0`.

![On the cluster's Libraries tab, click Install new, select Maven, and screenshot the install dialog with the Coordinates field showing com.solacecoe.connectors:pubsubplus-connector-spark:4.0.0 typed in and legible](img/dbx_add_library.png)


> aside positive
> On Shared compute clusters you need permission to install from Maven Central. If the install fails, check this with your workspace admin. See the [Databricks library permissions documentation](https://docs.databricks.com/en/libraries/index.html).

### Create a notebook

Create a Python notebook and attach it to the cluster. You'll work here from Step 5 on.
![alt text](img/dbx_create_notebook.png)
> aside positive
> The connector is certified on Azure Databricks. The runtime is the same on AWS and Google Cloud, so these steps apply there too.

> aside negative
> **Self-managed Spark:** install with `spark-submit --packages com.solacecoe.connectors:pubsubplus-connector-spark:4.0.0` (or `--jars` if air-gapped) and set `sparkRuntimePlatform` to `OTHER` on every stream. See Appendix A.

## Read from Solace into a DataFrame

Duration: 0:10:00

In your notebook, create a new cell, paste this code, replace the placeholders with your Step 2 values, and run it:

```python
df = (spark.readStream
      .format("solace")
      .option("host", "tcps://<host>:55443")
      .option("vpn", "<vpn>")
      .option("username", "<user>")
      .option("password", "<password>")
      .option("queue", "spark_orders_source")
      .option("lvq.name", "spark_orders_LVQ")
      .option("lvq.topic", "solace/spark/stream/lvq/orders")
      .option("connectRetries", 2)
      .option("reconnectRetries", 2)
      .option("batchSize", 100)
      .option("partitions", 1)
      .option("includeHeaders", True)
      .load())

display(df)
```

Publish a few test events to your source topic and watch them appear in the results. Use Broker Manager's **Try Me!** panel, or the [Solace Try-Me CLI (`stm`)](https://github.com/SolaceLabs/solace-tryme-cli) with this sample order:

```json
{
  "orderId": "a3f1c2d4-7b8e-4f60-9c1d-2e5a6b7c8d90",
  "customerId": "cust-4821",
  "item": "widget",
  "amount": 129.99
}
```

To publish it three times, run this in a terminal. Use the **Web Messaging** URL from the **Connect** tab, not the SMF host:

```bash
stm send \
  --url wss://<host>:443 --vpn <vpn> -u <user> -p <password> \
  -t solace/spark/stream/orders \
  -m '{"orderId": "a3f1c2d4-7b8e-4f60-9c1d-2e5a6b7c8d90", "customerId": "cust-4821", "item": "widget", "amount": 129.99}' \
  --delivery-mode PERSISTENT \
  --count 3 --interval 1000
```



![In your Databricks notebook, run the readStream cell from this step, publish a few test events from Broker Manager's Try Me panel, then screenshot the display(df) output once rows appear in the results table](img/dbx_notebook_readstream.png)

**Once events arrive, click Interrupt on this cell** (where the play button was) before moving on. A queue gives each event to one reader, so a running `display(df)` stream would take events from the Delta write in the next step. `df` stays defined, so you don't need to re-run this cell.



### Source schema

Every DataFrame the connector produces has this shape:

| Column | Type | Meaning |
|---|---|---|
| `Id` | String | Replication group message ID of the incoming event |
| `Payload` | Binary | Event payload |
| `PartitionKey` | String | Partition key, if present in the event |
| `Topic` | String | Topic the event was published to |
| `TimeStamp` | Timestamp | Sender timestamp if present, otherwise receipt time at the connector |
| `Headers` | Map\<String, Binary\> | Present only when `includeHeaders` is `true` |

> aside positive
> The next step defines the order schema by hand. If your schemas live in the Solace Schema Registry, fetch them through the registry's API and build the Spark schema from that. The connector doesn't do this for you.

### Transform and write to Delta

Interrupt any running cells (the `display(df)` cell from the previous step) before starting the new cell.

`Payload` arrives as raw bytes. Create a new cell, paste this code, and run it. It defines a schema for the sample order, parses the payload with `from_json`, and writes the results to a Delta table:

```python
from pyspark.sql.functions import col, from_json
from pyspark.sql.types import StructType, StructField, StringType, DoubleType

order_schema = StructType([
    StructField("orderId", StringType()),
    StructField("customerId", StringType()),
    StructField("item", StringType()),
    StructField("amount", DoubleType()),
])

parsed = df.select(
    col("Id"),
    col("Topic"),
    col("TimeStamp"),
    from_json(col("Payload").cast("string"), order_schema).alias("order"))

bronze_query = (parsed.writeStream
      .format("delta")
      .option("checkpointLocation", "dbfs:/tmp/solace-codelab/orders_bronze")
      .toTable("orders_bronze"))
```

`checkpointLocation` is where Spark saves progress so a restarted stream can resume. Step 6 covers this in more detail.

This cell starts a streaming query, so you'll see a live progress dashboard instead of a table. It runs until you interrupt it.

### Check the results

Publish a few more events with the same `stm send` command. Then, in a new cell, display the table:

```python
display(spark.table("orders_bronze"))
```

You should see one row per event:

| Column | Example |
|---|---|
| `Id` | A replication group message ID |
| `Topic` | `solace/spark/stream/orders` |
| `TimeStamp` | When the event was sent or received |
| `order` | A struct: `{orderId: a3f1c2d4-..., customerId: cust-4821, item: widget, amount: 129.99}` |

Expand `order` to see its fields, or flatten it with `display(spark.table("orders_bronze").select("order.*"))`.


## Checkpoints and restarts

Duration: 0:08:00

A few general Spark items first:

* The connector acknowledges events and records processed event IDs in the Spark checkpoint after Spark commits a batch.
* The LVQ from Step 3 holds offset state so workers and the driver agree where to resume after a restart.
* Checkpoint writes can fail, for example in a crash. The connector handles most duplicates, but keep downstream systems idempotent.

### Choose your checkpoint location

You set a checkpoint in Step 5: `dbfs:/tmp/solace-codelab/orders_bronze`. **On most workspaces that's all you need. Finish the restart test below, then skip the optional Unity Catalog section.** The `databricks*` options don't apply to this path.

Self-managed Spark? Set `sparkRuntimePlatform` to `OTHER` and point `checkpointLocation` at shared storage such as S3 or HDFS. A local path on a multi-node cluster won't work.

If your workspace blocks DBFS and the stream fails with a permissions error, use the optional Unity Catalog section instead.

### Pickup after a restart

Test it:

1. With the write stream running, publish a few events with `stm send`, then run `display(spark.table("orders_bronze"))` in a new cell to confirm they landed.
2. Click **Interrupt** on the "Transform and write to Delta" cell.
3. Publish a few more events while it's stopped. They wait in the queue.
4. Run that cell again. It reuses the same checkpoint, queue, and LVQ, so it resumes where it left off.
5. Display the table again. The events published while stopped should appear, with no gaps or duplicates.

**The required part of this step ends here.** Using DBFS? Click **Next** for Step 7. Everything below is optional.

### Optional: use a Unity Catalog Volume

Skip this unless your workspace requires Unity Catalog Volumes. Already have a Volume and service principal? Jump to step 4.

For a checkpoint path on a **Unity Catalog Volume** (`/Volumes/...`), the connector signs in as a **workspace-level service principal** (a non-human Databricks identity) and uses the Databricks API, because worker nodes can't reach Volumes directly.

You store the service principal's credentials in a Databricks **secret scope**, and the connector looks them up by name.

#### 1. Create a Volume for the checkpoint

1. In your workspace, open **Catalog** and pick a catalog and schema you can write to.
2. Click **Create** > **Create volume**, name it `checkpoints`, and keep the default managed type.
3. Note the path: `/Volumes/<catalog>/<schema>/checkpoints`.


#### 2. Create a service principal

1. Go to **Settings** > **Identity and access** > **Service principals** and click **Add service principal**.
2. Open it, go to the **Secrets** tab, and click **Generate secret**.
3. Copy the **Application (client) ID** and the generated **secret**. The secret is shown only once.

#### 3. Give the service principal access to the Volume

On the Volume's **Permissions** tab, grant the service principal `READ VOLUME` and `WRITE VOLUME`. It also needs `USE CATALOG` on the catalog and `USE SCHEMA` on the schema.

#### 4. Store the three values in a secret scope

The connector looks up the host, client ID, and client secret in a secret scope. The Databricks web UI can't add secret values, so create the scope from a notebook.

Create a new code cell, paste this, replace the placeholders, and run it. **Then delete the cell** so the values don't stay in your notebook.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.workspace import AclPermission

w = WorkspaceClient()
scope = "solace-dev-credentials"

w.secrets.create_scope(scope=scope)
w.secrets.put_secret(scope=scope, key="databricks-host", string_value="https://<your-workspace-url>")
w.secrets.put_secret(scope=scope, key="databricks-client-id", string_value="<application-client-id>")
w.secrets.put_secret(scope=scope, key="databricks-client-secret", string_value="<client-secret>")

# Let the service principal read the scope
w.secrets.put_acl(scope=scope, principal="<application-client-id>", permission=AclPermission.READ)
```

The service principal needs access to both the Volume and the scope. If either is missing, the error won't say which.

#### 5. Add the options to your stream

Interrupt the "Transform and write to Delta" cell. Then edit the read stream cell from Step 5, add these `databricks*` options, and run it again. The `databricksHost`, `databricksClientId`, and `databricksClientSecret` values are secret **names**, not the secrets themselves.

```python
df = (spark.readStream
      .format("solace")
      # ... your existing host, vpn, queue, and lvq options ...
      .option("sparkRuntimePlatform", "DATABRICKS")
      .option("databricksSecretScope", "solace-dev-credentials")
      .option("databricksHost", "databricks-host")
      .option("databricksClientId", "databricks-client-id")
      .option("databricksClientSecret", "databricks-client-secret")
      .option("databricksClientSecretRefreshInterval", 1440)
      .load())
```

Then edit the "Transform and write to Delta" cell to use your Volume path, and run it:

```python
bronze_query = (parsed.writeStream
      .format("delta")
      .option("checkpointLocation", "/Volumes/<catalog>/<schema>/checkpoints/orders_bronze")
      .toTable("orders_bronze"))
```

`databricksClientSecretRefreshInterval` (minutes, default 1440) sets how often the connector re-reads the client secret. If you rotate the secret, update it in the scope before the old one expires. No restart needed.

## Publish back to Solace

Duration: 0:08:00

Now go the other direction: publish DataFrame rows to Solace as events.

Interrupt any running cells (the "Transform and write to Delta" cell) before starting the new cell. A running stream would take events from the new one.

To see the output, subscribe to the result topic in a terminal:

```bash
stm receive --url wss://<host>:443 --vpn <vpn> -u <user> -p <password> -t solace/spark/stream/processing/result
```

Create a new cell, paste this code, replace the placeholders, and run it. It builds a DataFrame in the connector's write format and publishes each row to the result topic:

```python
from pyspark.sql.functions import col, to_json

result_df = parsed.select(
    col("Id"),
    to_json(col("order")).cast("binary").alias("Payload"))

query = (result_df.writeStream
         .format("solace")
         .option("host", "tcps://<host>:55443")
         .option("vpn", "<vpn>")
         .option("username", "<user>")
         .option("password", "<password>")
         .option("topic", "solace/spark/stream/processing/result")
         .option("batchSize", 100)
         .option("publishAckTimeout", 5000)
         .option("publishAckTimeoutFailOnError", True)
         .outputMode("append")
         .option("checkpointLocation", "dbfs:/tmp/solace-codelab/orders_published")
         .start())
```

Publish a few orders with the `stm send` command from Step 5. Each should appear in your `stm receive` terminal. When done, click Interrupt on that cell.
![alt text](img/dbx_notebook_publish.png)
### Sink schema

| Column | Required | Notes |
|---|---|---|
| `Id` | **Yes** | The connector throws without it; used to track published-event state. Overridden by the deprecated `id` option. |
| `Payload` | **Yes** | Binary. The connector throws without it. |
| `Topic` | Conditional | Required unless the `topic` option is set. The option overrides the column when both are present. |
| `PartitionKey` | No | Matters when a partitioned queue subscribes downstream |
| `TimeStamp` | No | Maps to Sender Timestamp on the outgoing Solace event |
| `Headers` | No | Applied only when `includeHeaders` is `true` |

> aside negative
> The `id` option is deprecated, so carry an `Id` column on your DataFrame instead of using it.

> aside positive
> `publishAckTimeout` defaults to 5000 ms and `publishAckTimeoutFailOnError` to `true`, so a slow broker fails the batch instead of silently losing events. Tune the timeout to your network latency and batch size, and keep the fail setting on. Failed publishes log the event ID with the exception.

### Two publish patterns

Optional. If each micro-batch also needs to go somewhere else, like a second Delta table or an external API, use `forEachBatch`. To try it, interrupt the cell above, then create a new cell, paste this code, replace the placeholders, and run it:

```python
def send_batch(batch_df, batch_id):
    (batch_df.write
        .format("solace")
        .option("host", "tcps://<host>:55443")
        .option("vpn", "<vpn>")
        .option("username", "<user>")
        .option("password", "<password>")
        .option("topic", "solace/spark/stream/processing/result")
        .save())
    batch_df.write.format("delta").mode("append").saveAsTable("orders_published")

(result_df.writeStream
    .foreachBatch(send_batch)
    .option("checkpointLocation", "dbfs:/tmp/solace-codelab/orders_foreachbatch")
    .start())
```

## Move your credentials into Databricks secrets

Duration: 0:06:00

Your Solace credentials are currently plain text in notebook cells. Move them into a Databricks secret scope.

#### 1. Create the secret scope

The Databricks web UI can't add secret values, so use a notebook. Create a new code cell, paste this, replace the placeholders, and run it. **Then delete the cell.** Remove the `create_scope` line if you already created this scope in Step 6.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
scope = "solace-dev-credentials"

w.secrets.create_scope(scope=scope)
w.secrets.put_secret(scope=scope, key="host", string_value="tcps://<host>:55443")
w.secrets.put_secret(scope=scope, key="vpn", string_value="<message-vpn>")
w.secrets.put_secret(scope=scope, key="username", string_value="<user>")
w.secrets.put_secret(scope=scope, key="password", string_value="<password>")
```

#### 2. Update your read stream

Interrupt any running cells. Then edit your Step 5 read stream cell, replace the `host`, `vpn`, `username`, and `password` lines with these, and run it again:

```python
      .option("host", dbutils.secrets.get(scope="solace-dev-credentials", key="host"))
      .option("vpn", dbutils.secrets.get(scope="solace-dev-credentials", key="vpn"))
      .option("username", dbutils.secrets.get(scope="solace-dev-credentials", key="username"))
      .option("password", dbutils.secrets.get(scope="solace-dev-credentials", key="password"))
```

Use the same `dbutils.secrets.get` lines for `host`, `vpn`, `username`, and `password` in your Step 7 publish cells. It's more secure, and you change credentials in one place.

To confirm the keys exist, run `dbutils.secrets.list("solace-dev-credentials")` in a cell. Values are never displayed.

![Run dbutils.secrets.list("solace-dev-credentials") in a notebook cell and screenshot the output showing the secret keys (host, vpn, username, password) without values](img/dbx_notebook_secrets.png)

#### Optional: use OAuth instead of a password

If your broker uses OAuth, remove the `username` and `password` options from the read stream cell and add these lines. First add the three OAuth secrets to the scope with `w.secrets.put_secret`, as above.

```python
      .option("solace.apiProperties.AUTHENTICATION_SCHEME", "AUTHENTICATION_SCHEME_OAUTH2")
      .option("solace.oauth.client.client-id", dbutils.secrets.get(scope="solace-dev-credentials", key="oauth-client-id"))
      .option("solace.oauth.client.credentials.client-secret", dbutils.secrets.get(scope="solace-dev-credentials", key="oauth-client-secret"))
      .option("solace.oauth.client.auth-server.truststore.password", dbutils.secrets.get(scope="solace-dev-credentials", key="truststore-password"))
```

> aside positive
> You can also keep certificates in cloud object storage and limit access through Unity Catalog to the clusters that need them. See the [Databricks data governance documentation](https://docs.databricks.com/en/data-governance/unity-catalog/index.html) for how.

> aside negative
> **Self-managed Spark:** `dbutils` doesn't exist outside Databricks. Use OAuth2 client credentials, a rotating token file, or a client certificate. See Appendix A.

## Scale and operate

Duration: 0:07:00

This step is a reference. Each option below is one more `.option(...)` line on your Step 5 read stream cell. To try one, interrupt running cells, add the line, and run the cell again. For example, to use one consumer per worker node and a larger batch size, add:

```python
      .option("partitions", 0)
      .option("batchSize", 500)
```

### Parallelism

`partitions` sets how many consumers read from the queue at once, spread across worker nodes. Default: `1`.

The source queue must be **Non-Exclusive** (Step 3). On an exclusive queue, only one consumer receives events and the rest sit idle. To change it: interrupt running cells, open the queue's **Settings** in Broker Manager, set **Access type** to **Non-Exclusive**, and save. Leave the LVQ **Exclusive**.

> aside positive
> `partitions=0` gives one consumer per worker node and scales as you add nodes, which suits autoscaling Databricks clusters. On a fixed-size cluster, pick a fixed number to keep broker connection counts predictable.

### Throughput

`batchSize` defaults to **1**, which is slow. Set Maximum Delivered Unacknowledged Messages on the source queue (Step 3) to at least twice your `batchSize`. `queue.receiveWaitTimeout` (default 10000 ms) is how long the connector waits before submitting a partial micro-batch.

### Idle connections

Set both `connectIdleTimeoutInMillis` and `connectIdleTimeoutCheckInMillis` to close idle connections. Both are off by default. Useful on long-running clusters where Spark sessions don't shut down cleanly. Pending unacknowledged events are redelivered when a connection closes, so keep downstream idempotent. The connection returns on restart or when new events arrive.

### Replay

Set `replayStrategy` to `BEGINNING`, `TIMEBASED`, or `REPLICATION-GROUP-MESSAGE-ID`, plus the option the strategy needs: `replayStartTime` (format `yyyy-MM-dd'T'HH:mm:ss`), `replayStartTimeTimezone` (default UTC), or `replayReplicationGroupMessageId`. Use this to rebuild a Delta table without republishing. The broker needs its replay log enabled.

### Recovery edge cases

* `ackLastProcessedMessages` acknowledges the previous run's events on restart. Use it only if downstream finished processing them. It does nothing with a replay strategy.
* `ignoreCheckpointMessageIdComparisonError` handles events from a different replication group. At the default (`false`), the connector throws `SolaceReplicationGroupMessageIdNotComparableException` and stops. Set to `true`, it logs a warning and treats the event as new, with no deduplication.

### High availability and disaster recovery

`connectRetries`, `reconnectRetries` (default 3), `connectRetriesPerHost`, and `reconnectRetryWaitInMillis` (default 3000) control reconnects. Give it a comma-separated host list for active and standby sites. Set a retry count to `-1` to retry forever.

### Cluster policy gotcha

A cluster policy change can remove the permission to install the connector library (see Step 4). The first sign is a job that fails with no code change.

### Escape hatch

`solace.apiProperties.<Property>` passes any other setting to the Solace Java API, for example `solace.apiProperties.reapply_subscriptions=false` or `solace.apiProperties.pub_ack_window_size=50`. The [JCSMPProperties documentation](https://docs.solace.com/API-Developer-Online-Ref-Documentation/java/com/solacesystems/jcsmp/JCSMPProperties.html) has the full list.

> aside negative
> **Self-managed Spark:** `partitions=0` matches your current worker count and doesn't scale, so pick a value on purpose. Everything else applies as-is.

## Recap and next steps

Duration: 0:02:00

You now know how to:

* ✅ Read Solace events into a Spark DataFrame, on worker nodes, with a Last Value Queue backing recovery
* ✅ Write DataFrame rows back to Solace as events
* ✅ Checkpoint your stream and survive a restart without losing or duplicating data

### Keep going

* [Runnable code assets for this codelab](https://github.com/SolaceDev/solace-dev-codelabs/tree/master/markdown/spark-streaming/code): the Databricks notebook, the self-managed project, the sample publisher, and docker-compose
* [Solace connector for Spark on the Databricks Hub](https://solace.com/connectors/)
* [Apache Spark Hub entry](https://solace.com/connectors/?fwp_connectors_search=spark)
* [SolaceProducts/pubsubplus-connector-spark on GitHub](https://github.com/SolaceProducts/pubsubplus-connector-spark)
* [Solace Spark connector user guide](https://github.com/SolaceProducts/pubsubplus-connector-spark/blob/master/README.md)
* [Solace Community](https://solace.community/)

> aside positive
> Still on Spark 3.5.x with Scala 2.12 (DBR 15.4 or 16.4 LTS)? Use the 3.x line of the connector, for example `3.1.7`. Connector 4.x can't load on those runtimes. See the [pubsubplus-connector-spark releases page](https://github.com/SolaceProducts/pubsubplus-connector-spark/releases) for details.

Comparing stream processors? Try the [Solace and Apache Flink codelab](https://codelabs.solace.dev/codelabs/flink-streaming-2-10/index.html) next.

Thanks for completing this codelab! Let us know what you thought in the [Solace Community Forum](https://solace.community/). If you found any issues along the way, use the **Report a mistake** button at the bottom left of this page.

## Appendix A: Running on self-managed Spark

Duration: 0:05:00

Not on Databricks? This lists every difference from the steps above, plus the self-managed authentication options.

| Step | On Databricks | On self-managed Spark |
|---|---|---|
| Install (Step 4) | Cluster Libraries → Maven | `spark-submit --packages com.solacecoe.connectors:pubsubplus-connector-spark:4.0.0`, or `--jars` offline |
| Platform option (Step 4) | `sparkRuntimePlatform` defaults to `DATABRICKS`, nothing to set | Set `sparkRuntimePlatform` to `OTHER` |
| Runtime (Step 4) | DBR 17.3 LTS | Spark 4.0.0, Scala 2.13, JDK 17 |
| Checkpoint (Step 6) | DBFS path, or optionally a Unity Catalog Volume plus workspace service principal | S3, HDFS, or another shared filesystem. No `databricks*` options |
| Credentials (Step 8) | `dbutils.secrets.get` | OAuth2 client credentials, rotating token file, or client certificate |
| Parallelism (Step 9) | `partitions=0` tracks the autoscaling cluster | `partitions=0` tracks a fixed worker count, so choose deliberately |

### Self-managed authentication options

**1. OAuth2 client credentials**

```python
      .option("solace.apiProperties.AUTHENTICATION_SCHEME", "AUTHENTICATION_SCHEME_OAUTH2")
      .option("solace.oauth.client.auth-server-url", "<auth-server-url>")
      .option("solace.oauth.client.client-id", "<client-id>")
      .option("solace.oauth.client.credentials.client-secret", "<client-secret>")
      .option("solace.oauth.client.auth-server.truststore.file", "<truststore-path>")
      .option("solace.oauth.client.token.refresh.interval", 60)
```

Keep the refresh interval (default 60 seconds) shorter than your token's expiry.

**2. Rotating token read from file**

```python
      .option("solace.oauth.client.access-token", "/absolute/path/to/token")
      .option("solace.oauth.client.token.refresh.interval", 60)
```

A token loses some of its lifetime between being written and being read, so keep that gap small. If the file stops updating, the connector retries according to `reconnectRetries`, then gives up.

**3. Client certificate**

```python
      .option("solace.apiProperties.AUTHENTICATION_SCHEME", "AUTHENTICATION_SCHEME_CLIENT_CERTIFICATE")
      .option("solace.apiProperties.SSL_TRUST_STORE", "<truststore-path>")
      .option("solace.apiProperties.SSL_KEY_STORE", "<keystore-path>")
```

Set the matching truststore/keystore format and password properties alongside these.

### Dependency and spark-submit reference

Maven:

```xml
<dependency>
    <groupId>com.solacecoe.connectors</groupId>
    <artifactId>pubsubplus-connector-spark</artifactId>
    <version>4.0.0</version>
</dependency>
```

sbt:

```scala
libraryDependencies += "com.solacecoe.connectors" % "pubsubplus-connector-spark" % "4.0.0"
```

A complete `spark-submit` command for a self-managed cluster:

```bash
spark-submit \
  --packages com.solacecoe.connectors:pubsubplus-connector-spark:4.0.0 \
  --conf spark.executor.instances=3 \
  --class com.example.SolaceSparkJob \
  ./solace-spark-selfmanaged.jar \
  --sparkRuntimePlatform OTHER
```
