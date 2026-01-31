We try to keep CourtListener up, but it's not always easy due to the huge spikes in traffic we can sometimes get. Follows is the general process for fixing the site when it's down.

The general idea is to (1), figure out which component of the site is broken and then to (2), fix it.

# Figuring out what's broken

This part is pretty hard at the moment. First steps:

1. Check the Keep it up public Dashboard [here](https://cloudwatch.amazonaws.com/dashboard.html?dashboard=Keepitup&context=eyJSIjoidXMtZWFzdC0xIiwiRCI6ImN3LWRiLTk2ODY0MjQ0MTY0NSIsIlUiOiJ1cy1lYXN0LTFfa0FmRUtwMXRsIiwiQyI6IjQzNjludGRpMDQ2aXJua21iZDAxZnA4MDg1IiwiSSI6InVzLWVhc3QtMTpjZTc4ZTlkMy04YjA3LTQ0ZDQtOGVhOS0yOWI4NTM2OTU2YjMiLCJPIjoiYXJuOmF3czppYW06Ojk2ODY0MjQ0MTY0NTpyb2xlL3NlcnZpY2Utcm9sZS9DV0RCU2hhcmluZy1QdWJsaWNSZWFkT25seUFjY2Vzcy0wOFI2RzdSWSIsIk0iOiJQdWJsaWMifQ==) 

2. Try the [health check endpoint][health]. It's easy and fast and often revealing.

1. Look [at Sentry][s] and see what kinds of errors it's reporting. It'll often give you a good lead about where to begin. 


Usually, the problem is of:

1. **Elasticsearch**

    Elasticsearch runs on its own K8s cluster. If search is failing or other pages that rely on Elasticsearch don't load, it's possible that the ES cluster is being overloaded. To verify this, log into Grafana and go to the Elasticsearch Exporter listed in the Home. Within the Elasticsearch Grafana Dashboard, verify the CPU and Memory usage. If either of them is close to 100% usage, that's a clear signal the cluster is overloaded. You can also check metrics that can give more insights into what's causing the issue, like looking at the `Documents indexed rate` chart where we can verify if there is a sudden increase in indexing rate in the past hours, or the `Total operations rate`. To see more details, we can use [Kibana to explore](#using-kibana-to-explore-metrics) these metrics.


1. **Postgresql**

    Postgresql is run in AWS RDS. If it's failing, it's almost always because somebody is doing a nasty API query of some kind (see section below on sorting that out). You can check its health via its logs (see below) and the RDS monitoring dashboard in the AWS console.

1. **Django**

    Django is run as a horizontally scaled k8s deployment. Usually if it fails it's because:

      - It needs more memory or servers (check this in k9s).
      - A new pod deployment is broken. This will turn up in Sentry or if you look at the cl-python k8s `deployment` in k8s, it'll show lots of crashing pods.

1. **Redis**

    Redis is run via AWS Elasticache. Like RDS, it has a monitoring dashboard and logs in the AWS console. 

1. **AWS SES**

    This is what sends our emails. It has a quota. If the quota runs out, we will get lots of errors from Sentry. To check the status of SES, pull it up in the console, where it will tell you everything you need to know.

[ec2]: https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#InstanceDetails:instanceId=i-00eaa3ca603ad83cb
[sg]: https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#SecurityGroup:securityGroupId=sg-078e861c1ad4908ae
[health]: https://www.courtlistener.com/monitoring/health-check/
[s]: https://freelawproject.sentry.io/issues/?project=5257254

# Checking logs

## Elastic

Elastic is run as a k8s cluster. It uses the fluent-bit to send its logs to AWS CloudWatch. To search the logs there, use Log Insights, with a query like:

```
filter log_processed.log.level != "WARN" 
  and log not like /some-regex/
  | fields @timestamp, @message
```

### Using Kibana to explore metrics. 
If the Elasticsearch cluster is not completely unresponsive, it may be possible to access Kibana to explore metrics and identify the operations causing the high load. Follow these steps:

1. **Log into Kibana**
2. **From the sidebar menu, navigate to** Management > Stack Monitoring.
3. **Go to the Elasticsearch indices page.**
    - Here, you'll be able to see which indices have a high Index and/or Search Rate.
    - To inspect an index in detail, click its name.
4. **From the index details view:**
    - Look for sudden load increases in the Search and Indexing Rate charts.
    - Adjust the time interval using the top-right calendar to review metrics from the past hours for better context on when the load increase started.
5. **If the Indexing Rate chart shows a high load increase:**
    - This may be due to a custom command, such as importing or fixing data.
    - Alternatively, it could be caused by a sudden increase in RECAP data contributions.
6. **If the Search Rate chart shows a high load increase:**
    - This could indicate a spike in frontend search queries for the index you're reviewing or the Search API.
    - To investigate further, review the logs to determine whether the queries are legitimate or related to potential abuse, more details of this can be found the [Fixing it](#elasticsearch) section.

### Checking metrics during high load when Kibana is inaccessible.
```
export ES_USER=elastic
```
```
export ES_PASS=
```
```
export ES_ENDPOINT=localhost:9200
```
Search stats:
```
curl -X GET "https://${ES_ENDPOINT}/_stats/search" -k -u ${ES_USER}:${ES_PASS}
```
Target a single index:
```
curl -X GET "https://${ES_ENDPOINT}/recap_vectors/_stats/search" -k -u ${ES_USER}:${ES_PASS}
```
Indexing stats:
```
curl -X GET "https://${ES_ENDPOINT}/recap_vectors/_stats/indexing" -k -u ${ES_USER}:${ES_PASS}
```
Merge stats:
```
curl -X GET "https://${ES_ENDPOINT}/recap_vectors/_stats/merge" -k -u ${ES_USER}:${ES_PASS}
```
Retrieve all the tasks related to search that are queued:
```
curl -X GET "https://${ES_ENDPOINT}/_tasks?detailed=true&actions=*search" -k -u ${ES_USER}:${ES_PASS}
```

## Web logs

Web traffic *could* be logged at three levels:
 - At the CDN, CloudFront
 - At the Application Load Balancer (ALB)
 - At the docker pods or deployment, in k8s.

What we do is [have CloudFront ship logs to S3](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AccessLogs.html). You can go [into S3](https://s3.console.aws.amazon.com/s3/buckets/logs.courtlistener.com?prefix=cloudfront/&region=us-west-2) and look at the logs directly, but it's horrible: They're split up, zipped, and it's a mega pain. 

The better way to look at our web logs is to [use AWS Athena](https://docs.aws.amazon.com/athena/latest/ug/cloudfront-logs.html), which has some queries saved in it for looking at the logs. Athena is sort of magic. It gives you a SQL API for files stored in S3, so you can literally query S3.

Go here:

https://us-west-2.console.aws.amazon.com/athena/home?region=us-west-2#/query-editor/history/9734dbf0-4ca5-44da-a944-d60f7d740dd0

That will get you a feel for the traffic. If you want to map IP addresses to users, [use the recipe here](https://github.com/freelawproject/courtlistener/issues/2597#issuecomment-1574107807).

## Athena

This section outlines the standard process for analyzing traffic patterns during an outage using our Athena log queries. The goal is to quickly identify anomalies in request volume, traffic sources, and endpoint distribution so our team can understand what changed and where to focus mitigation efforts.

### 1. Identify the Affected Time Window

Before running any log queries, the first step is to find the exact time window where the outage or performance issue happened. This makes sure that all subsequent results are aligned with the actual event.

We usually use the following sources to pinpoint the window:

- **RDS Proxy Metrics**
  
  These provide indicators when the database is in distress, especially when RDS Performance Insights becomes slow or stops reporting during incidents. Useful metrics include: `ClientConnections`, `DatabaseConnectionsCurrentlySessionPinned` and `DatabaseConnections`

- **RDS Performance Insights**

  Performance Insights gives more granular visibility if it’s still responsive. Key things to look for:
  
  -  **Average Active Sessions (AAS):** During outages, AAS typically shows a clear upward trend until the database hits its maximum number of connections.
  - Many queries logged here include a short comment that provides context (e.g., user_id, URL, or Django view name). This can hint at which parts of the application or endpoints are contributing to the outage.

> [!CAUTION]
> We’ve noticed that when the database is under very heavy load, it can stop sending logs to the Performance Insights panel. If the report looks empty but the site is not loading, check other RDS metrics, such as CPU usage and free memory, to confirm database activity.

> [!TIP]
> Always make sure that the time ranges you are reviewing in RDS metrics, Performance Insights, and CloudWatch dashboards are set to UTC.
All Athena queries and comparison tables assume UTC timestamps, so mixing time zones can lead to incorrect analysis or mismatched windows.

> [!TIP]
> After identifying the affected time window, it can be helpful to include a few hours before and after the outage to capture trends leading up to the issue. This suggestion applies to subsequent steps up to Step 4. After Step 4, focus only on the narrowed window, using the information collected through earlier analyses to identify what is causing the outage.

### 2. Compare Website Traffic vs API Traffic

Once the affected time window is identified, the next step is to compare website traffic vs API traffic. This helps pinpoint whether the spike or degradation originated from user-facing pages, automated clients, or API clients.

Reviewing several hours before the outage window is especially useful because it establishes a baseline. With a baseline, we can clearly see when traffic begins to diverge from normal patterns. This also helps narrow down which sections of the application may be responsible for the degradation.

#### Queries: 

Here are the standard Athena queries used to extract hourly request counts for both website and API traffic. These queries can be adjusted depending on the date and time range being investigated:

- Website Requests

For non-API requests, /feeds, /podcasts and  are excluded because they are cached and typically not a source of database load:

```sql
-- Count hourly website requests excluding API, feeds, podcasts, SES endpoint, and blocked status codes
SELECT
    date_trunc(
        'hour',
        parse_datetime(
            concat(cast(date AS varchar), ' ', time),
            'yyyy-MM-dd HH:mm:ss'
        )
    ) AS request_hour,  -- Truncate to hourly buckets
    COUNT(*) AS requests  -- Count of requests per hour
FROM cloudfront_logs
WHERE 
    "date" = DATE '2026-01-07'
    AND "time" BETWEEN '18:00:00' and '23:59:59'  -- Outage window
    AND "method" = 'GET'
    AND "uri" NOT LIKE '%/feed/%'  -- Exclude cached feeds
    AND "uri" NOT LIKE '%/api%'    -- Exclude API calls
    AND "uri" NOT LIKE '%/podcast%' -- Exclude cached podcasts
    AND "uri" NOT LIKE '%/ses/%'   -- Exclude SES webhook endpoint
    AND "status" != 403  -- Exclude blocked requests
    AND "status" != 429  -- Exclude rate-limited requests
GROUP BY 1
ORDER BY request_hour ASC;
```

- API Requests

For API traffic, we exclude the search endpoint because it does not hit the database and typically does not contribute to DB saturation:

```sql
-- Count hourly API requests, excluding search endpoint and blocked status codes
SELECT
    date_trunc(
        'hour',
        parse_datetime(
            concat(cast(date AS varchar), ' ', time),
            'yyyy-MM-dd HH:mm:ss'
        )
    ) AS request_hour,  -- Truncate to hourly buckets
    COUNT(*) AS requests  -- Count of API requests per hour
FROM cloudfront_logs
WHERE
    "date" = DATE '2026-01-07'
    AND "time" BETWEEN '18:00:00' and '23:59:59'  -- Outage window
    AND uri LIKE '%/api/%'  -- Only API requests
    AND uri NOT LIKE '%/search%'  -- Exclude search endpoint
    AND "method" = 'GET'
    AND "status" != 403  -- Exclude blocked requests
    AND "status" != 429  -- Exclude rate-limited requests
GROUP BY 1
ORDER BY request_hour ASC;
```

#### What We Look For

When comparing the results of these two queries, we focus on:
- Hour-by-hour increases or sudden traffic jumps
- Differences between website and API trends
- Whether one traffic source remains stable while the other spikes
- Whether the spike correlates with the time the database begins to struggle

This early comparison enables us to start filtering out areas of the system that are not contributing to the problem, making it easier to focus debugging efforts on the portions of the application seeing the most abnormal growth.

### 3. Break Down Web Traffic: Browser vs Crawler

After comparing website and API traffic, the next step is to break down web traffic into crawler (bot) traffic versus non-crawler (browser/user) traffic. This helps verify whether the outage is driven by legitimate users or by automated crawlers.

> [!Note]
> If the previous step revealed a spike in API traffic, this section can often be skipped, as the primary source of the load has already been identified (API users).

#### Queries: 

- Non-Bot Requests (Presumed Browsers/Users): Query excludes known bots and common cached. endpoints:

```sql
-- Count hourly browser/user traffic excluding known bots and cached endpoints
SELECT
    date_trunc(
        'hour',
        parse_datetime(
            concat(cast(date AS varchar), ' ', time),
            'yyyy-MM-dd HH:mm:ss'
        )
    ) AS request_hour,
    COUNT(*) AS requests
FROM cloudfront_logs
WHERE 
    "date" = DATE '2026-01-07'
    AND "time" BETWEEN '18:00:00' AND '23:59:59'
    AND "method" = 'GET'
    -- Exclude known bots
    AND "user_agent" NOT LIKE '%bingbot%'
    AND "user_agent" NOT LIKE '%Googlebot%'
    AND "user_agent" NOT LIKE '%Applebot%'
    AND "user_agent" NOT LIKE '%openai.com/searchbot%'
    AND "user_agent" NOT LIKE '%openai.com/gptbot%'
    AND "user_agent" NOT LIKE '%https://openai.com/bot%'
    AND "user_agent" NOT LIKE '%msnbot%'
    -- Exclude cached or low-impact endpoints
    AND "uri" NOT LIKE '%/feed/%'
    AND "uri" NOT LIKE '%/api%'
    AND "uri" NOT LIKE '%/podcast%'
    AND "uri" NOT LIKE '%/ses/%'
    AND "status" != 403
    AND "status" != 429
GROUP BY 1
ORDER BY request_hour ASC;
```

- Known crawler requests: Captures requests from common crawlers and bots.

```sql
-- Count hourly requests from known crawlers/bots
SELECT
    date_trunc(
        'hour',
        parse_datetime(
            concat(cast(date AS varchar), ' ', time),
            'yyyy-MM-dd HH:mm:ss'
        )
    ) AS request_hour,
    COUNT(*) AS requests
FROM cloudfront_logs
WHERE
    "date" = DATE '2026-01-07'
    AND "time" BETWEEN '18:00:00' AND '23:59:59'
    AND (
        "user_agent" LIKE '%bingbot%'
        OR "user_agent" LIKE '%Googlebot%'
        OR "user_agent" LIKE '%Applebot%'
        OR "user_agent" LIKE '%openai.com/searchbot%'
        OR "user_agent" LIKE '%openai.com/gptbot%'
        OR "user_agent" LIKE '%https://openai.com/bot%'
        OR "user_agent" LIKE '%msnbot%'
    )
    AND "method" = 'GET'
    -- Exclude cached or low-impact endpoints
    AND "uri" NOT LIKE '%/feed/%'
    AND "uri" NOT LIKE '%/api%'
    AND "uri" NOT LIKE '%/podcast%'
    AND "uri" NOT LIKE '%/ses/%'
    AND "status" != 403
    AND "status" != 429
GROUP BY 1
ORDER BY request_hour ASC;
```

#### What We Look For

- Abnormal bot traffic: Known crawlers usually maintain consistent request rates, even during an outage.
- Spikes in browser traffic: Rapid increases in browser/user requests often indicate that automated clients or real users are triggering the performance issue.

This step helps determine whether the degradation was caused by known automated clients or by actual users of our web interface.

### 4. Identify High-Volume Endpoints

the next step is to identify which endpoints or views are receiving the highest number of requests during the outage. This helps narrow down further the areas of the application that are contributing most to the load.

#### Queries used

The following Athena query aggregates requests by endpoint root, filtering out known bots and low-impact or cached routes:

```sql
-- Count requests per endpoint root, filtering out bots and low-impact routes
SELECT
    date_trunc(
        'hour',
        parse_datetime(
            concat(cast(date AS varchar), ' ', time),
            'yyyy-MM-dd HH:mm:ss'
        )
    ) AS request_hour,  -- Hourly bucket
    '/' || split_part(uri, '/', 2) AS uri_root,  -- Top-level endpoint
    COUNT(*) AS requests  -- Number of requests per endpoint per hour
FROM cloudfront_logs
WHERE 
    "date" = DATE '2026-01-07'
    AND "time" BETWEEN '18:00:00' AND '23:59:59'
    AND "method" = 'GET'
    -- Exclude known bots
    AND "user_agent" NOT LIKE '%bingbot%'
    AND "user_agent" NOT LIKE '%Googlebot%'
    AND "user_agent" NOT LIKE '%Applebot%'
    AND "user_agent" NOT LIKE '%openai.com/searchbot%'
    AND "user_agent" NOT LIKE '%openai.com/gptbot%'
    AND "user_agent" NOT LIKE '%https://openai.com/bot%'
    AND "user_agent" NOT LIKE '%msnbot%'
    AND "uri" NOT LIKE '%/feed/%'
    AND "uri" NOT LIKE '%/api%'
    AND "uri" NOT LIKE '%/podcast%'
    AND "uri" NOT LIKE '%/ses/%'
    AND "status" != 403
    AND "status" != 429
GROUP BY 1, 2
HAVING COUNT(*) > 1000
ORDER BY request_hour ASC, requests DESC;
```

> [!NOTE]
> If API requests were identified as the main contributor to the outage, this query can be tweaked to include /api/ endpoints instead of excluding them. Additionally, the query can be adjusted to review crawler/bot activity by modifying the user_agent filters, which is useful if bot traffic is suspected to be contributing to the outage.

#### What We Look For

- **High-traffic endpoints:** Identify which parts of the application are receiving disproportionate load.
- **Patterns over time:** Observe endpoints that consistently spike in consecutive hours or align with the start of the outage.

> [!TIP]
> If the database is still reporting through RDS Performance Insights, cross-check queries. Endpoints with high request counts should correspond to queries showing high active sessions or long execution times, confirming their impact on database performance.

### 4.1 Cross-Reference Website Spikes With Plausible (Optional)

If the outage appears to be driven by website traffic rather than API load, it can be useful to cross-reference the high-volume endpoints identified in the previous step with pageview data from [Plausible](https://plausible.io/courtlistener.com). This helps confirm whether the spike was caused by a specific page suddenly becoming viral or receiving abnormal attention.

> [!NOTE]
> We're sending sampled traffic to Plausible. To estimate the actual request volume, multiply Plausible’s pageview counts by 10. This adjustment makes Plausible data comparable to traffic volumes observed in CloudFront and Athena logs.


## Django

These logs don't tend to say much, but you can get them in k9s by selecting the `deployment` object type (<kbd>: deployment</kbd>), pressing <kbd>l</kbd> for logs, and then <kbd>0</kbd> to see the latest logs. 


## Celery

Celery logs can be viewed from k9s by selecting the logs for the `celery-prefork` deployment. To do that:
 - Open k9s
 - Go to deployments (`:deployment <enter>`)
 - Use arrows to select "celery"
 - Press <kbd>l</kbd> for the logs.
 

## Redis

Redis logs are available in the Elasticache console.

## Postgresql

Postgresql logs are available in the RDS console.

## AWS SES

This doesn't seem to have logs.


# Fixing it

## Elasticsearch

Possible solutions include:

1. If the issue is related to a running Django command, stop the command to allow the cluster to recover. Then, reduce the rate at which the command indexes documents into Elasticsearch before restarting it.
1. Use claude to analyze current tasks:

        apt update
        apt install jq
        export ES_USER=elastic
        export ES_PASS=xxx
        curl -X GET "${ELASTICSEARCH_DSN_HOST}/_tasks?detailed=true&actions=*search" -k -u ${ES_USER}:${ES_PASS}  | jq

    From here, copy the details locally, and point claude at them with a prompt like:

    > Check out @/tmp/queries.json and look for trends. These are search queries that are being sent to our search engine. Our search engine is down because it's getting hit so hard, and so we're trying to see if we can figure out what the problem is. How many queries total are there in this data dump? Give me an example of some duplicate queries you see (simplified into plain english). Print your analysis to screen, and then use gh to post a private markdown gist with your analysis.

        
1. Identify the queries causing high load:
    - Use the Grafana Loki Explorer to analyze `__aws_s3_lb` logs.
    - Filter the logs based on the search type associated with the load increase.
    - Look for patterns or common search terms in the logs to identify the source of these queries and determine if they are legitimate.

    ![Screenshot 2024-12-27 at 1 46 53 p m](https://github.com/user-attachments/assets/a6b71d29-5aa6-4c7c-9e51-36dd44aa33fa)

1. Block offending [IPs](#blocking-an-ip-address) or [users](#blocking-api-access-for-a-user) if necessary.

1. Check the Elasticsearch cluster health status and individual node metrics via Kibana or K8s to confirm that the issue is not related to a specific node failure.

1. If the increase in load is legitimate and all nodes are functioning properly, it may be necessary to scale the Elasticsearch cluster by adding additional nodes.


## Django

1. Scale the k8s cluster by adding more nodes to the group. This should fix memory or CPU exhaustion.

1. Revert to a known-good deployment by re-running the last good Github deployment.


## Celery

Often, the problem is that Celery has a really long queue that's blowing up Redis. This is a bummer, and you can fix it by deleting the queue (`del celery` or `del etl_tasks`, say), but that indiscriminately blows up everything. A better way is to delete the bad tasks. 

You can do that with the script below, which lets you fiddle with the task name and parameters:

```python
import json
from django.conf import settings
from cl.lib.redis_utils import get_redis_interface

r = get_redis_interface("CELERY")
queue_name = "etl_tasks"
tasks_to_remove = [
    "cl.search.tasks.update_children_docs_by_query",
    "cl.search.tasks.es_save_document",
    'cl.search.tasks.update_es_document',
    'cl.search.tasks.index_related_cites_fields',
]
related_instances = ["OpinionDocument", "OpinionClusterDocument", "ESRECAPDocument"]
total_tasks = r.llen(queue_name)
chunk_size = 500
removed_tasks = 0
checked_tasks = 0

# Calculate number of chunks based in total_tasks and chunk_size
# Add an extra chunk to process remaining tasks.
chunks = (total_tasks // chunk_size) + 1
# Remove tasks from the queue in chunks.
for chunk in range(chunks):
    # Adjust the start index based on removed tasks.
    start_index = (chunk * chunk_size) - removed_tasks
    end_index = start_index + chunk_size - 1

    tasks = r.lrange(queue_name, start_index, end_index)
    for task_data in tasks:
        task_json = json.loads(task_data)
        related_instance = task_json['headers']['argsrepr'][0]
        task_name = task_json['headers']['task']
        if task_name in tasks_to_remove:
            if related_instance in related_instances:
                # Remove the task from the queue.
                r.lrem(queue_name, 1, task_data)
                removed_tasks+=1
        else:
            print(f"Didn't remove: {task_name}")
        checked_tasks += 1
    print(f"Checked {checked_tasks} and removed {removed_tasks} tasks so far.")
```

Celery also keeps a couple other keys in redis for tasks that are scheduled, notably, the `unacked` queue. You can read a lot more about this here: 

 - https://engineering.instawork.com/celery-eta-tasks-demystified-424b836e4e94

This script can be used to remove things from the `unacked` queue. We've used it once before, but by the time we did, the queue was clear, so count this script as untested:

```python
import json
from django.conf import settings
from cl.lib.redis_utils import get_redis_interface

r = get_redis_interface("CELERY")
tasks_to_remove = ["cl.search.tasks.es_save_document"]
removed_tasks = 0
checked_tasks = 0
cursor = 0

while True:
    # Iterate over unacked_index
    cursor, items = r.zscan("unacked_index", cursor=cursor)
    for unack_key, score in items:
        task_value = r.hget("unacked", unack_key)
        task_json = json.loads(task_value)
        if task_json[0]['headers']['task'] in tasks_to_remove:
            # Remove the task from "unacked_index" and the "unacked" queue.
            r.hdel("unacked", unack_key)
            r.zrem("unacked_index", unack_key)
            removed_tasks += 1
        checked_tasks += 1
        print(f"Checked {checked_tasks} and removed {removed_tasks} unacked tasks so far.")

    if cursor == 0:
        break
print(f"Successfully removed {removed_tasks} unacked tasks.")
```

### Sampling to understand the cause of the problem
We can get the actual tasks' metadata from Redis, in order to understand what triggered the problem

```python
import json
from cl.lib.redis_utils import get_redis_interface
import random
from collections import Counter


r = get_redis_interface("CELERY")
queue_name = "etl_tasks"
total_tasks = r.llen(queue_name)

# For 650_000 tasks, a 5_000 step size will make 130 requests
step_size = 5_000

# In each range of `step_size`, take a consecutive sample of `sample_in_step` items
# This is not very "random" due to the sample being consecutive, but the Redis list 
# data structure makes it easy and cheap to do it this way, and we usually will use this
# when we are having memory problems. More randomness will cost more requests
sample_in_step = 100  

steps = (total_tasks // step_size) + 1

sample = []
for step in range(1, steps):
    print(f"step {step}", flush=True)
    start_index = (step - 1) * step_size
    end_index = step * step_size
    point_in_step = random.randrange(start_index, end_index - sample_in_step)
    # proper sample
    tasks = r.lrange(queue_name, point_in_step, point_in_step+sample_in_step)

    for inner_index, task_data in enumerate(tasks):
        task_json = json.loads(task_data)

        # You may choose to keep all the data instead of only the "headers"
        core_data = task_json.get("headers")
        core_data['sample_index'] = point_in_step + inner_index
        sample.append(core_data)
        
with open("/tmp/celery_tasks_sample.json", "w") as f:
    json.dump(sample, f)

####################################

# Very simple analysis
# Should be enough to understand what's going on

# View when the groups of tasks were created, at the hour level
Counter([datetime.fromtimestamp(i['sentry-task-enqueued-time']).strftime("%Y_%m_%d_%H") for i in sample])
# Compara against Redis clock
datetime.fromtimestamp(r.time()[0])

# View if task has high frequency
Counter([i['task'] for i in sample])

# View what pod the tasks came from
# Usually, a custom pod if the tasks were created by a one-off command
Counter([i['origin'] for i in sample])

```


## Redis

Usually, Redis's problem is that it runs out of memory. You can start by reviewing Redis memory usage and then narrow down whether the problem comes from client connections or large datasets.

Run the following command to get a snapshot of Redis memory usage:

`redis-cli -h $REDIS_HOST INFO MEMORY`

When analyzing memory, focus on these key metrics:
- `used_memory`: Total number of bytes allocated by Redis using its allocator
- `used_memory_rss`: Number of bytes that Redis allocated as seen by the OS.
- `used_memory_overhead`: The sum in bytes of all overheads that the server allocated for managing its internal data structures
- `used_memory_dataset`: Memory consumed by the actual dataset.
- `used_memory_dataset_perc`: The percentage of used_memory_dataset out of the net memory usage.
- `mem_clients_normal`:  Memory used by normal clients.

Compare `used_memory_dataset` and `used_memory_overhead` to identify the nature of the memory issue:
- If dataset memory dominates, the issue is likely caused by large keys or queues.
- If overhead dominates, the problem is likely caused by client connections or internal Redis structures.

Additionally, review `used_memory_rss` in relation to `used_memory`:

- Ideally, `used_memory_rss` should be only slightly higher than `used_memory`.
- If `used_memory_rss` >> `used_memory`, this often indicates external memory fragmentation. Investigate further using `allocator_frag_ratio` and `allocator_frag_bytes`. 
- If `used_memory` >> `used_memory_rss`, it suggests that part of Redis memory has been swapped out by the operating system, which can lead to significant latency

### Listing Redis clients

To see raw client details:

```bash
redis-cli -h $REDIS_HOST CLIENT LIST
```

### High-level client status

You can get a quick breakdown of active, idle, and blocked clients with the following command:

```bash
redis-cli -h $REDIS_HOST CLIENT LIST | awk '
BEGIN {idle=0; active=0; blocked=0}
{
 idle_s=0;
 for (i=1;i<=NF;i++) {
  if ($i ~ /^idle=/) {
   split($i,a,"=");
   idle_s=a[2];
  }
  if ($i ~ /^flags=/ && $i ~ /b/) {
   blocked++;
  }
 }
 if (idle_s > 0) idle++;
 else active++;
}
END {
 print "active:", active;
 print "idle:", idle;
 print "blocked:", blocked;
}'

```
This helps quickly answer:

- Are there many idle connections?
- Are clients blocked and potentially backing up commands?

### Top clients by memory usage

To identify which clients are consuming the most memory, use the following script. It prints client details sorted by total memory usage (tot-mem), highest first:

```bash
redis-cli -h $REDIS_HOST CLIENT LIST | \
awk -F'[ =]' '{
 for (i=1;i<=NF;i++) {
  if ($i=="age") age=$(i+1);
  if ($i=="idle") idle=$(i+1);
  if ($i=="qbuf") qbuf=$(i+1);
  if ($i=="tot-mem") totmem=$(i+1);
  if ($i=="tot-cmds") totcmds=$(i+1);
  if ($i=="events") events=$(i+1);
  if ($i=="addr") addr=$(i+1);
  if ($i=="name") name=$(i+1);
  if ($i=="cmd") cmd=$(i+1);
 }
 printf "%8s %6s %6s %8s %8s %-7s %-22s %-15s %s\n",
        age, idle, qbuf, totmem, totcmds, events, addr, name, cmd
}' | sort -k4 -nr | head -20
```

## Dataset / Key Size Issues

This category applies when `used_memory_dataset` dominates memory usage.

### Identify large keys

`redis-cli -h $REDIS_HOST --bigkeys`

This will show you some meaningless progress info followed by a summary. Things to look for:

 - Are there any particularly huge keys in the summary? Once, we accidentally cached the sitemaps to Redis instead of the DB, and it was bad.
 - How big is the `celery` list? It should only have a few items, but sometimes it has a LOT. If it has a lot, Celery has fallen behind and needs more resources either directly (scale it up) or indirectly (the DB can't keep up with it, say).

Sometimes, like in an emergency, you can just delete the large keys with: `DEL iauploads`. That worked in [#1460](https://github.com/freelawproject/courtlistener/issues/1460).

This is a handy way to delete a lot of keys:

`redis-cli -h $REDIS_HOST -n 1 --scan --pattern ':1:mlt-cluster*' | xargs redis-cli -n 1 del`

You can also use Python to get a Markdown table of the top 40 largest keys:

```python

from cl.lib.redis_utils import get_redis_interface

r = get_redis_interface("STATS")

cursor = 0
stats = []

while True:
    cursor, keys = r.scan(cursor=cursor, count=1000)
    for key in keys:
        size = r.memory_usage(key)
        stats.append((key, size))
    if cursor == 0:
        break

sorted_stats = sorted(stats, key=lambda x: x[1] or 0, reverse=True)

print("| key | size (bytes) |")
print("| --- | --- |")
for key, size in sorted_stats[:40]:
    print(f"| {key} | {size} |")
```

> [!NOTE]
> This script applies to a single Redis DB. If you want to explore another DB, update the `get_redis_interface` call to pass the correct DB name.

## Postgresql

1. Figure out the cause of the problem.

1. Scale the disk so it's faster.

1. Scale the instance so it's more powerful.


# Special tricks

## Who owns an IP address?

I'm not good at this, but one place to start is with the `whois` command:

```
whois xxx.xxx.xxx.xxx
```


## Blocking an IP address

Add it to the `blocklist` [IP Set](https://us-east-1.console.aws.amazon.com/wafv2/homev2/ip-set/blocklist/aa6a8b70-441f-4f71-a23d-86f5f8b65d31?region=global) in the Web Application Firewall.

## Getting the username of an API request by IP

The `ip_lookup` Django management command allows you to look up users by IP address for a given period of time. If you want to know the username behind an IP address, this is the tool: 

```
# Pass IPs as arguments
./manage.py ip_lookup 192.168.1.1 10.0.0.2

# Pipe from a file
cat ips.txt | ./manage.py ip_lookup --stdin

# Search more days
./manage.py ip_lookup --days 30 192.168.1.1
```

This will print the username, date, link to their profile in admin, and a link to them in Zoho if applicable.


## Blocking API access for a user

Two approaches:

1. If they're abusing the RECAP APIs, simply yank their permission for those APIs.

2. If they're abusing a different API, you can add or tweak a throttle for them here: 

    https://www.courtlistener.com/admin/api/apithrottle/

    Note that throttles are cached for about five minutes. If you need to bust the cache:

    ```
    from cl.lib.decorators import clear_tiered_cache
    clear_tiered_cache()
    ```

    That will clear the cache on that pod and in redis. If you want the local cache cleared on all the other pods, re-deploy them or wait five minutes.


## Dealing with a viral webpage

We use a CDN but without caching. Put the viral page behind the CDN with a custom behavior just to match it, which has caching. If the viral load is very high, you may also have a halo effect of people loading the homepage. If so, but it behind the CDN in the same way. Use the short cache policy that factors in the `sessionid` cookie value.


## Terminating `SELECT` Queries in PostgreSQL


### Using `pg_terminate_backend()`

The `pg_terminate_backend(pid)` function forcefully terminates the backend process with the specified process ID (PID). This will immediately stop the execution of the query and disconnect the client.

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE state <> 'idle'
  AND lower(query) LIKE '%select%'
  AND pid <> pg_backend_pid();
```

### Using pg_cancel_backend()

The `pg_cancel_backend(pid)` function provides a less disruptive way to stop a running query. Instead of immediately terminating the backend, it sends a cancellation request. The backend process will then attempt to gracefully stop the current operation.

```sql
SELECT pg_cancel_backend(pid)
FROM pg_stat_activity
WHERE state <> 'idle'
  AND lower(query) LIKE '%select%'
  AND pid <> pg_backend_pid();
```


# Standard Checks

1. Check general health of the server with `htop`. Are the CPUs pegged? Is there a lot of IO wait?

2. Check memory with `free -h`. 

3. Check IO usage with `sudo iotop`

4. Check logs.