Ensure that the Grafana `ServiceAccount` has the correct role privs

```
oc adm policy add-cluster-role-to-user cluster-monitoring-view \
    -z grafana-serviceaccount \
    -n <namespace>
```

Create a secret that references the service account token.

Deploy the `GrafanaDatasource` (Operator CRD).  The selector should match the labels on the `Grafana` CR.

Key Troubleshooting Commands
Check Connection from Pod:

```
oc rsh <pod> curl -k -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" https://openshift-monitoring.svc
```

Check Operator Sync:

```
oc get grafanadatasource <namespace> -o yaml (Look for status.reason: ApplySuccessful).
```

Check ServiceAccount Name:

```
oc get serviceaccount -n <namespace> (Ensure it matches your oc adm policy command).
```

Deploy custom dashbaords:

```
helm install cilium-ee-dashboards isovalent/cilium-ee-dashboards -n openshift-operators
```

Deploy a `GrafanaDashboard` CR referencing the configmap.

If you want the serviceMonitors to work, ensure the namespace has an label like:

```
openshift.io/cluster-monitoring: "true"
```