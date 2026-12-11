---
title: "Kubernetes: Listing Secrets"
weight: 7
---

# Enumerate

root@apache-79f59487cb-ppqhn:/home/kubectl# curl --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt -H "Authorization: Bearer \$TOKEN" https://kubernetes.default.svc/api/v1/namespaces/default/secrets

{

"kind": "SecretList",

"apiVersion": "v1",

"metadata": {

"resourceVersion": "16094"

},

"items": \[\]

# Logs

"userAgent": "curl/8.14.1",

"objectRef": {

"resource": "secrets",

"namespace": "default",

"apiVersion": "v1"

},

"responseStatus": {

"metadata": {},

"code": 200

},

"requestReceivedTimestamp": "2026-11-28T00:07:50.757289Z",

"stageTimestamp": "2026-11-28T00:07:50.759129Z",

"annotations": {

"authentication.k8s.io/stale-token": "subject: system:serviceaccount:default:webapp-sa, seconds after warning threshold: 78",

"authorization.k8s.io/decision": "allow",

"authorization.k8s.io/reason": "RBAC: allowed by RoleBinding \\webapp-is-namespace-admin/default\\ of Role \\webapp-sa\\ to ServiceAccount \\webapp-sa/default\\"

}
