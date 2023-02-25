# CosmosDB

## Base Connection
```python
readConfig = {
    "spark.cosmos.accountEndpoint": accountEndpoint,
    "spark.cosmos.accountKey": accountKey,
    "spark.cosmos.database": database,
    "spark.cosmos.container": container,
    "spark.cosmos.read.forceEventualConsistency": False,
    "spark.cosmos.changeFeed.mode": "Incremental",
    "spark.cosmos.read.partitioning.strategy": "Restrictive",
    "spark.cosmos.read.inferSchema.includeSystemProperties": True
}

df = spark.read.format("cosmos.oltp").options(**readConfig).load()
```

## Change data feed
```python
readConfig = {
    "spark.cosmos.accountEndpoint": accountEndpoint,
    "spark.cosmos.accountKey": accountKey,
    "spark.cosmos.database": database,
    "spark.cosmos.container": container,  
    "spark.cosmos.read.forceEventualConsistency": False,
    "spark.cosmos.changeFeed.startFrom": "Beginning",
    "spark.cosmos.changeFeed.mode": "Incremental",
    "spark.cosmos.read.partitioning.strategy": "Restrictive",
    "spark.cosmos.read.inferSchema.includeSystemProperties": True
}
df = spark.read.format("cosmos.oltp").options(**readConfig).load()
```
