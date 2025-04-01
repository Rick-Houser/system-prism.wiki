# HighCPUUsage Runbook
**Symptoms**: CPU usage > 80% for 5+ minutes.
**Steps**:
1. Check `kubectl top pods` for CPU usage.
2. Scale deployment: `kubectl scale deployment flask-app --replicas=3`.
3. Investigate logs: `kubectl logs -l app=flask-app`.
4. If persists, profile app for bottlenecks.

# HighErrorRate Runbook
**Symptoms**: Error rate > 0.1/sec for 5+ minutes.
**Steps**:
1. Check `kubectl logs -l app=flask-app` for errors.
2. Query `error_count_total` in Prometheus.
3. Verify DB: `kubectl exec -it postgres-<hash> -- psql -U user -d tasks_db`.
4. Roll back if recent deploy caused it: `kubectl rollout undo deployment flask-app`.