# 📌 Product Catalog Service - Operations Runbook

## Service Overview

* **Service Name:** product-catalog-service
* **Owner Team:** Catalog Platform Team
* **Criticality:** High
* **Environments:** prod, stage, dev
* **Primary On-call:** catalog-oncall@ecommerce.com
* **Slack Channel:** #catalog-alerts
* **Repository:** https://github.com/ecommerce/catalog-service
* **Monitoring Dashboard:** https://grafana.ecommerce.com/d/catalog-service

---

## 1. Database Connection Pool Exhausted

**Error Code(s):**
`DB_POOL_EXHAUSTED`, `CONNECTION_TIMEOUT`

**Severity:** Critical

---

### Symptoms

* Spike in 500 errors in application logs
* API requests timing out after 30 seconds
* Database connection pool metrics showing 100% utilization
* Increased p99 latency (>5 seconds)
* Health check endpoint returning unhealthy status

---

### Likely Causes

* Connection leak in recent deployment
* Sudden traffic spike exceeding pool capacity
* Long-running queries holding connections
* Database maintenance causing connection drops
* Connection pool configuration too small for current load

---

### How to Confirm

1. Check Grafana dashboard for connection pool metrics
2. Search logs for `DB_POOL_EXHAUSTED` or `CONNECTION_TIMEOUT`
3. Verify last deployment timestamp in Kubernetes
4. Check database slow query log for queries >1 second
5. Review traffic metrics for unusual spikes

```bash
# Check current connection pool usage
kubectl exec -it deployment/catalog-service -- curl localhost:8080/metrics | grep db_pool

# View recent error logs
kubectl logs -l app=catalog-service --tail=100 | grep ERROR

# Check deployment history
kubectl rollout history deployment/catalog-service
```

---

### Recommended Fix (Safe Actions)

1. **Immediate**: Restart service pods to release stale connections
2. **Short-term**: Temporarily increase connection pool size via ConfigMap
3. **If persists**: Rollback to previous stable deployment
4. **Monitor**: Watch connection pool metrics for 10 minutes post-restart

```bash
# Restart service pods
kubectl rollout restart deployment/catalog-service

# Verify pods are healthy
kubectl get pods -l app=catalog-service

# Watch logs for errors
kubectl logs -f deployment/catalog-service
```

---

### Rollback / Recovery

* Rollback deployment if issue started after recent release
* Revert connection pool size to original value after traffic normalizes
* Clear any stuck database transactions

```bash
# Rollback to previous version
kubectl rollout undo deployment/catalog-service

# Verify rollback success
kubectl rollout status deployment/catalog-service
```

---

### Notes

* Safe to restart during any time - service has multiple replicas
* Connection pool increase is temporary - investigate root cause
* Check for connection leaks in new code before next deployment

---

## 2. Elasticsearch Search Index Out of Sync

**Error Code(s):**
`SEARCH_INDEX_STALE`, `PRODUCT_NOT_FOUND_IN_SEARCH`

**Severity:** Medium

---

### Symptoms

* Recently added products not appearing in search results
* Updated product information showing old data in search
* Search results count doesn't match database count
* Customer complaints about missing products

---

### Likely Causes

* Elasticsearch indexing job failed
* Kafka event stream lag or consumer group issues
* Elasticsearch cluster health degraded
* Index mapping conflicts after schema change
* Manual database updates bypassing event stream

---

### How to Confirm

1. Compare product count in MongoDB vs Elasticsearch
2. Check Kafka consumer lag for catalog-indexer consumer group
3. Verify Elasticsearch cluster health status
4. Review indexing job logs for errors
5. Check specific product exists in database but not in search

```bash
# Check Elasticsearch cluster health
curl -X GET "https://elasticsearch.ecommerce.com/_cluster/health?pretty"

# Check Kafka consumer lag
kafka-consumer-groups --bootstrap-server kafka:9092 --group catalog-indexer --describe

# Count products in database
kubectl exec -it mongodb-0 -- mongo catalog --eval "db.products.count()"

# Count documents in Elasticsearch
curl -X GET "https://elasticsearch.ecommerce.com/products/_count?pretty"
```

---

### Recommended Fix (Safe Actions)

1. **Check consumer lag**: If lag >1000, restart indexer service
2. **Trigger reindex**: Run manual reindex job for affected products
3. **Full reindex**: If widespread, trigger full catalog reindex (off-peak hours)
4. **Monitor**: Verify search results after reindex completes

```bash
# Restart indexer service
kubectl rollout restart deployment/catalog-indexer

# Trigger manual reindex for specific product
kubectl exec -it deployment/catalog-service -- \
  curl -X POST localhost:8080/admin/reindex/prod_7x8y9z

# Trigger full reindex (use with caution)
kubectl create job --from=cronjob/catalog-full-reindex catalog-reindex-manual
```

---

### Rollback / Recovery

* No rollback needed - reindexing is idempotent
* Monitor Elasticsearch cluster resources during full reindex
* Pause reindex if cluster health degrades to yellow/red

---

### Notes

* Full reindex takes approximately 2 hours for 1M products
* Reindex during low-traffic hours (2 AM - 6 AM UTC)
* Search may show stale data during reindex - this is expected
* Verify Kafka consumer group is not stuck before reindexing

---

## 3. Redis Cache Unavailable

**Error Code(s):**
`CACHE_CONNECTION_FAILED`, `REDIS_TIMEOUT`

**Severity:** Medium

---

### Symptoms

* Increased database query load (3-5x normal)
* Slower API response times (500ms → 2s)
* Redis connection errors in logs
* Cache hit rate dropped to 0%
* Database CPU utilization spiked

---

### Likely Causes

* Redis cluster node failure
* Network connectivity issues to Redis
* Redis memory eviction policy causing key deletions
* Redis cluster undergoing maintenance
* Connection pool exhausted to Redis

---

### How to Confirm

1. Check Redis cluster health in monitoring dashboard
2. Verify Redis connectivity from application pods
3. Review Redis logs for errors or evictions
4. Check cache hit rate metrics
5. Test Redis connection manually

```bash
# Check Redis cluster status
kubectl exec -it redis-0 -- redis-cli cluster info

# Test connectivity from app pod
kubectl exec -it deployment/catalog-service -- \
  redis-cli -h redis-cluster -p 6379 ping

# Check Redis memory usage
kubectl exec -it redis-0 -- redis-cli info memory

# View cache metrics
kubectl exec -it deployment/catalog-service -- \
  curl localhost:8080/metrics | grep cache_hit_rate
```

---

### Recommended Fix (Safe Actions)

1. **Verify connectivity**: Test Redis connection from app pods
2. **Check Redis health**: Ensure all Redis nodes are healthy
3. **Restart if needed**: Restart Redis cluster nodes if unhealthy
4. **Graceful degradation**: Service continues without cache (slower)
5. **Monitor**: Watch database load and response times

```bash
# Restart Redis cluster (if necessary)
kubectl rollout restart statefulset/redis

# Clear cache if corrupted
kubectl exec -it redis-0 -- redis-cli FLUSHALL

# Verify Redis is healthy
kubectl get pods -l app=redis
```

---

### Rollback / Recovery

* Service automatically degrades gracefully without cache
* Cache will rebuild automatically as requests come in
* No manual intervention needed for cache repopulation

---

### Notes

* Service is designed to work without cache (degraded performance)
* Cache warmup takes 15-30 minutes for frequently accessed products
* Monitor database load during cache outage
* Consider increasing Redis memory if evictions are frequent

---

## 4. High Memory Usage / OOM Kills

**Error Code(s):**
`OUT_OF_MEMORY`, `CONTAINER_OOM_KILLED`

**Severity:** High

---

### Symptoms

* Pods being killed and restarted frequently
* OOMKilled status in pod events
* Memory usage at 95%+ of limit
* Increased pod restart count
* Service unavailability during restarts

---

### Likely Causes

* Memory leak in application code
* Large product import job consuming excessive memory
* Image processing worker not releasing memory
* Insufficient memory limits for workload
* Memory-intensive query loading too much data

---

### How to Confirm

1. Check pod events for OOMKilled status
2. Review memory usage metrics in Grafana
3. Check heap dump if available
4. Review recent code changes for memory issues
5. Identify memory-intensive operations in logs

```bash
# Check pod events
kubectl describe pod <pod-name> | grep -A 10 Events

# Check memory usage
kubectl top pods -l app=catalog-service

# Get heap dump (if JVM)
kubectl exec -it <pod-name> -- jmap -dump:live,format=b,file=/tmp/heap.hprof 1

# Check pod restart count
kubectl get pods -l app=catalog-service -o jsonpath='{.items[*].status.containerStatuses[*].restartCount}'
```

---

### Recommended Fix (Safe Actions)

1. **Immediate**: Increase memory limits in deployment
2. **Investigate**: Review heap dump or memory profiling
3. **Optimize**: Identify and fix memory-intensive operations
4. **Scale**: Add more replicas to distribute load
5. **Monitor**: Watch memory usage after changes

```bash
# Increase memory limit (temporary)
kubectl set resources deployment/catalog-service --limits=memory=4Gi

# Scale up replicas
kubectl scale deployment/catalog-service --replicas=6

# Restart pods to apply changes
kubectl rollout restart deployment/catalog-service
```

---

### Rollback / Recovery

* Revert memory limit increase after identifying root cause
* Scale down replicas after load normalizes
* Deploy fix for memory leak in next release

---

### Notes

* Memory increase is temporary - find and fix root cause
* Common culprits: image processing, large bulk imports, caching
* Consider implementing memory limits on bulk operations
* Use pagination for large data queries

---

## 5. Product Image Upload Failures

**Error Code(s):**
`IMAGE_UPLOAD_FAILED`, `CDN_UNAVAILABLE`, `S3_ACCESS_DENIED`

**Severity:** Medium

---

### Symptoms

* Product creation/update failing with image upload errors
* 500 errors when uploading product images
* Images not appearing on product pages
* CDN returning 404 for newly uploaded images

---

### Likely Causes

* S3 bucket permissions misconfigured
* CDN cache invalidation failing
* S3 bucket storage quota exceeded
* Network connectivity issues to S3
* Invalid image format or size exceeding limits

---

### How to Confirm

1. Check S3 bucket accessibility and permissions
2. Verify CDN configuration and health
3. Review image upload logs for specific errors
4. Test manual image upload to S3
5. Check S3 bucket storage metrics

```bash
# Test S3 bucket access
aws s3 ls s3://ecommerce-product-images/ --profile prod

# Check S3 bucket size
aws s3 ls s3://ecommerce-product-images/ --recursive --summarize --profile prod

# Test image upload manually
aws s3 cp test-image.jpg s3://ecommerce-product-images/test/ --profile prod

# Check CDN status
curl -I https://cdn.ecommerce.com/products/test-image.jpg
```

---

### Recommended Fix (Safe Actions)

1. **Verify permissions**: Ensure service account has S3 write access
2. **Check quotas**: Verify S3 bucket not at storage limit
3. **Test connectivity**: Confirm network path to S3 is healthy
4. **Invalidate CDN**: Clear CDN cache if serving stale 404s
5. **Retry uploads**: Failed uploads can be retried safely

```bash
# Verify IAM role permissions
aws iam get-role-policy --role-name catalog-service-role --policy-name s3-access --profile prod

# Invalidate CDN cache
aws cloudfront create-invalidation --distribution-id E1234567890 --paths "/products/*" --profile prod

# Check service logs for specific error
kubectl logs -l app=catalog-service | grep IMAGE_UPLOAD_FAILED
```

---

### Rollback / Recovery

* No rollback needed - uploads are idempotent
* Retry failed uploads after fixing underlying issue
* Products without images are still accessible (degraded UX)

---

### Notes

* Image upload is asynchronous - product created even if upload fails
* CDN cache TTL is 24 hours - invalidation may be needed
* Maximum image size is 10MB - larger files will be rejected
* Supported formats: JPG, PNG, WebP

---

## 6. Slow API Response Times

**Error Code(s):**
`SLOW_QUERY`, `TIMEOUT`, `HIGH_LATENCY`

**Severity:** Medium

---

### Symptoms

* API response times >3 seconds (normal <500ms)
* Increased p95 and p99 latency
* Timeout errors from clients
* Slow query warnings in database logs
* Customer complaints about slow page loads

---

### Likely Causes

* Missing database indexes on frequently queried fields
* N+1 query problem in API endpoints
* Large dataset being loaded without pagination
* Database under heavy load from other services
* Network latency to database or external services

---

### How to Confirm

1. Check APM traces for slow endpoints
2. Review database slow query log
3. Analyze query execution plans
4. Check database CPU and I/O metrics
5. Identify specific slow API endpoints

```bash
# Check slow queries in database
kubectl exec -it mongodb-0 -- mongo catalog --eval "db.system.profile.find().sort({millis:-1}).limit(10).pretty()"

# View APM traces
# Access: https://apm.ecommerce.com/traces?service=catalog-service&duration=>3s

# Check database performance
kubectl exec -it mongodb-0 -- mongo catalog --eval "db.serverStatus().metrics"

# Test specific endpoint performance
time curl -X GET "https://api.ecommerce.com/catalog/v1/products/search?q=laptop" \
  -H "Authorization: Bearer $TOKEN"
```

---

### Recommended Fix (Safe Actions)

1. **Identify slow queries**: Use APM to find problematic endpoints
2. **Add indexes**: Create indexes on frequently queried fields
3. **Optimize queries**: Reduce data fetched, add pagination
4. **Enable caching**: Cache frequently accessed data
5. **Scale database**: Add read replicas if needed

```bash
# Add index to MongoDB (example)
kubectl exec -it mongodb-0 -- mongo catalog --eval \
  "db.products.createIndex({categoryId: 1, price: 1})"

# Check existing indexes
kubectl exec -it mongodb-0 -- mongo catalog --eval "db.products.getIndexes()"

# Analyze query performance
kubectl exec -it mongodb-0 -- mongo catalog --eval \
  "db.products.find({categoryId: 101}).explain('executionStats')"
```

---

### Rollback / Recovery

* Indexes can be dropped if causing issues
* Query optimizations are code changes - deploy via normal process
* Monitor performance after changes

---

### Notes

* Index creation on large collections takes time - do during low traffic
* Always test query performance in staging before production
* Consider query result caching for expensive queries
* Use pagination for all list endpoints

---

## 7. Kafka Event Publishing Failures

**Error Code(s):**
`KAFKA_PUBLISH_FAILED`, `EVENT_STREAM_ERROR`

**Severity:** High

---

### Symptoms

* Product changes not reflected in downstream services
* Kafka producer errors in logs
* Event stream lag increasing
* Downstream services showing stale data
* Failed event count metric increasing

---

### Likely Causes

* Kafka broker unavailable or unhealthy
* Network connectivity issues to Kafka cluster
* Kafka topic partition leader election in progress
* Message size exceeding Kafka limits
* Authentication/authorization issues with Kafka

---

### How to Confirm

1. Check Kafka cluster health
2. Verify topic exists and is accessible
3. Review Kafka producer metrics
4. Check network connectivity to Kafka brokers
5. Examine failed event logs

```bash
# Check Kafka cluster status
kafka-broker-api-versions --bootstrap-server kafka:9092

# List topics
kafka-topics --bootstrap-server kafka:9092 --list

# Check topic details
kafka-topics --bootstrap-server kafka:9092 --describe --topic product-events

# Test connectivity
kubectl exec -it deployment/catalog-service -- \
  nc -zv kafka-0.kafka-headless 9092

# View producer metrics
kubectl exec -it deployment/catalog-service -- \
  curl localhost:8080/metrics | grep kafka_producer
```

---

### Recommended Fix (Safe Actions)

1. **Verify Kafka health**: Ensure brokers are healthy
2. **Check connectivity**: Test network path to Kafka
3. **Retry failed events**: Trigger event replay for failed messages
4. **Restart producer**: Restart service to reset Kafka connections
5. **Monitor**: Watch event publishing success rate

```bash
# Restart catalog service
kubectl rollout restart deployment/catalog-service

# Check Kafka broker logs
kubectl logs -l app=kafka --tail=100

# Manually publish test event
kubectl exec -it deployment/catalog-service -- \
  curl -X POST localhost:8080/admin/test-event
```

---

### Rollback / Recovery

* Failed events are stored in dead letter queue
* Replay events from DLQ after fixing issue
* Downstream services will catch up automatically

---

### Notes

* Event publishing is asynchronous - service continues if Kafka down
* Events are stored in DLQ for up to 7 days
* Maximum event size is 1MB - larger events will fail
* Monitor downstream service lag after recovery

---

## 8. Authentication/Authorization Failures

**Error Code(s):**
`INVALID_TOKEN`, `TOKEN_EXPIRED`, `INSUFFICIENT_PERMISSIONS`

**Severity:** Medium

---

### Symptoms

* 401 Unauthorized errors for valid users
* 403 Forbidden errors for admin operations
* JWT validation failures in logs
* Users unable to access protected endpoints

---

### Likely Causes

* JWT secret key mismatch between services
* Token expiration time too short
* Clock skew between services
* Role-based access control misconfigured
* Auth service unavailable

---

### How to Confirm

1. Verify JWT secret is correct in configuration
2. Check token expiration time
3. Compare server clocks for time sync issues
4. Test token validation manually
5. Review RBAC configuration

```bash
# Check JWT secret in config
kubectl get secret catalog-service-jwt -o jsonpath='{.data.secret}' | base64 -d

# Verify server time
kubectl exec -it deployment/catalog-service -- date

# Test token validation
kubectl exec -it deployment/catalog-service -- \
  curl -X GET localhost:8080/admin/validate-token \
  -H "Authorization: Bearer $TOKEN"

# Check RBAC configuration
kubectl get configmap catalog-service-rbac -o yaml
```

---

### Recommended Fix (Safe Actions)

1. **Verify JWT secret**: Ensure secret matches auth service
2. **Sync clocks**: Use NTP to synchronize server times
3. **Update RBAC**: Fix role permissions if misconfigured
4. **Extend expiration**: Increase token TTL if too short
5. **Restart service**: Apply configuration changes

```bash
# Update JWT secret
kubectl create secret generic catalog-service-jwt \
  --from-literal=secret=$NEW_SECRET --dry-run=client -o yaml | kubectl apply -f -

# Restart to apply changes
kubectl rollout restart deployment/catalog-service

# Verify NTP sync
kubectl exec -it deployment/catalog-service -- ntpq -p
```

---

### Rollback / Recovery

* Revert JWT secret if changed incorrectly
* Restore previous RBAC configuration
* Users may need to re-authenticate after changes

---

### Notes

* JWT secret changes require coordinated update across all services
* Token expiration should be at least 1 hour for production
* Clock skew >5 minutes will cause token validation failures
* Test authentication in staging before production changes

---

## 9. Bulk Import Job Failures

**Error Code(s):**
`BULK_IMPORT_FAILED`, `INVALID_CSV_FORMAT`, `IMPORT_TIMEOUT`

**Severity:** Low

---

### Symptoms

* Bulk import job stuck in "processing" state
* Import job timing out after 30 minutes
* Partial product imports with some failures
* CSV validation errors in logs

---

### Likely Causes

* Invalid CSV format or data
* File size exceeding limits (>100MB)
* Database write timeout during bulk insert
* Duplicate SKUs in import file
* Memory exhaustion during large imports

---

### How to Confirm

1. Check import job status and logs
2. Validate CSV file format
3. Review failed product entries
4. Check database write performance
5. Verify file size and row count

```bash
# Check import job status
kubectl exec -it deployment/catalog-service -- \
  curl localhost:8080/admin/import-jobs/$JOB_ID

# View import job logs
kubectl logs -l app=catalog-service | grep "IMPORT_JOB:$JOB_ID"

# Validate CSV format
head -n 10 products-import.csv

# Check job metrics
kubectl exec -it deployment/catalog-service -- \
  curl localhost:8080/metrics | grep bulk_import
```

---

### Recommended Fix (Safe Actions)

1. **Validate CSV**: Ensure file follows correct format
2. **Split large files**: Break imports into smaller batches (<10k products)
3. **Retry failed items**: Re-import only failed products
4. **Increase timeout**: Extend job timeout for large imports
5. **Monitor progress**: Track import job progress

```bash
# Retry failed import
kubectl exec -it deployment/catalog-service -- \
  curl -X POST localhost:8080/admin/import-jobs/$JOB_ID/retry

# Cancel stuck job
kubectl exec -it deployment/catalog-service -- \
  curl -X DELETE localhost:8080/admin/import-jobs/$JOB_ID

# Start new import with smaller batch
kubectl exec -it deployment/catalog-service -- \
  curl -X POST localhost:8080/admin/import \
  -F "file=@products-batch1.csv" \
  -F "batchSize=1000"
```

---

### Rollback / Recovery

* Failed imports can be rolled back via admin API
* Partial imports leave database in consistent state
* Re-import can be attempted after fixing issues

---

### Notes

* Maximum import file size: 100MB or 50,000 products
* Import job timeout: 30 minutes (configurable)
* Failed products are logged with specific error reasons
* Use batch import for files >10,000 products

---

## 10. Category Tree Corruption

**Error Code(s):**
`CIRCULAR_REFERENCE`, `INVALID_CATEGORY_HIERARCHY`

**Severity:** Medium

---

### Symptoms

* Category tree endpoint returning errors
* Infinite loops when traversing categories
* Products showing incorrect category paths
* Category deletion failing with constraint errors

---

### Likely Causes

* Manual database updates creating circular references
* Concurrent category updates causing race conditions
* Category parent-child relationship corrupted
* Orphaned categories with invalid parent IDs

---

### How to Confirm

1. Run category tree validation script
2. Check for circular references in database
3. Identify orphaned categories
4. Review recent category changes
5. Test category tree endpoint

```bash
# Run validation script
kubectl exec -it deployment/catalog-service -- \
  node scripts/validate-category-tree.js

# Check for circular references
kubectl exec -it mongodb-0 -- mongo catalog --eval \
  "db.categories.find({parentId: {$exists: true}})"

# Find orphaned categories
kubectl exec -it deployment/catalog-service -- \
  curl localhost:8080/admin/categories/orphaned

# Test category tree
curl -X GET "https://api.ecommerce.com/catalog/v1/categories/tree" \
  -H "Authorization: Bearer $TOKEN"
```

---

### Recommended Fix (Safe Actions)

1. **Identify corruption**: Run validation to find problematic categories
2. **Fix circular refs**: Break circular references by updating parent IDs
3. **Fix orphans**: Assign orphaned categories to root or delete
4. **Rebuild tree**: Trigger category tree rebuild
5. **Verify**: Test category tree endpoint after fixes

```bash
# Fix circular reference (example)
kubectl exec -it mongodb-0 -- mongo catalog --eval \
  "db.categories.updateOne({_id: 105}, {$set: {parentId: null}})"

# Delete orphaned category
kubectl exec -it deployment/catalog-service -- \
  curl -X DELETE localhost:8080/admin/categories/orphaned/$CATEGORY_ID

# Rebuild category tree cache
kubectl exec -it deployment/catalog-service -- \
  curl -X POST localhost:8080/admin/categories/rebuild-tree
```

---

### Rollback / Recovery

* Category tree changes can be reverted via database restore
* Backup category data before making bulk changes
* Tree rebuild is safe and idempotent

---

### Notes

* Always use API for category changes - avoid direct database updates
* Category tree is cached - rebuild after manual fixes
* Maximum category depth: 5 levels
* Circular references are prevented by API validation

---

## Escalation Path

* **Primary Escalation:** Catalog Platform Team (#catalog-team)
* **Secondary Escalation:** Platform Engineering (#platform-eng)
* **Database Issues:** Database Operations Team (#dba-team)
* **Infrastructure Issues:** DevOps Team (#devops)
* **When to Escalate:** Issue persists >30 minutes or affects >50% of users

---

## Emergency Contacts

* **On-call Engineer:** catalog-oncall@ecommerce.com (PagerDuty)
* **Team Lead:** sarah.chen@ecommerce.com
* **Engineering Manager:** michael.rodriguez@ecommerce.com

---

## Useful Commands

```bash
# Check service health
kubectl get pods -l app=catalog-service
kubectl describe deployment catalog-service

# View logs
kubectl logs -f deployment/catalog-service
kubectl logs -l app=catalog-service --tail=100 --since=1h

# Scale service
kubectl scale deployment/catalog-service --replicas=5

# Restart service
kubectl rollout restart deployment/catalog-service

# Check metrics
kubectl exec -it deployment/catalog-service -- curl localhost:8080/metrics

# Access database
kubectl exec -it mongodb-0 -- mongo catalog

# Check Kafka
kafka-consumer-groups --bootstrap-server kafka:9092 --list
```

---

## Last Updated: 2024-03-15

---
