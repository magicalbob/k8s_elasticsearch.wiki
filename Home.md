# elasticsearch

## Disable Shard Allocation

	curl -X PUT "http://dev.ellisbs.co.uk:9200/_cluster/settings" -H "Content-Type: application/json" -d '{
	  "transient": {
	    "cluster.routing.allocation.enable": "primaries"
	  }
	}'

## Delete Replicas

	curl http://dev.ellisbs.co.uk:9200/_cat/indices | awk '{print $3}' | while read index_name; do
	  curl -X PUT "http://dev.ellisbs.co.uk:9200/$index_name/_settings" \
	       -H "Content-Type: application/json" \
	       -d '{
	    "settings": {
	      "number_of_replicas": 0
	    }
	  }'
	done

## Enable Shard Allocation

	curl -X PUT "http://dev.ellisbs.co.uk:9200/_cluster/settings" -H "Content-Type: application/json" -d '{
	  "transient": {
	    "cluster.routing.allocation.enable": "all"
	  }
	}'

## Get cluster health

To get health use route `/_cluster/health`:

    curl -L 'http://elasticsearch.ellisbs.co.uk/_cluster/health?pretty'

Returns JSON like this:

```
{
  "cluster_name": "docker-cluster",
  "status": "green",
  "timed_out": false,
  "number_of_nodes": 1,
  "number_of_data_nodes": 1,
  "active_primary_shards": 0,
  "active_shards": 0,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 0,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 100.0
}
```

**Note**: `pretty` removes need to use `jq` for formatting.
