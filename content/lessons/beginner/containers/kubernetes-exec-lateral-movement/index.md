---
title: "Kubernetes: Exec Activity and Lateral Movement"
weight: 6
summary: "Use an overly permissive service account to find other pods, exec into one, and then find that activity in the audit logs."
format: "Red and blue walkthrough"
---

## Check what the service account can do

```text
curl -s --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -X POST \
  https://kubernetes.default.svc/apis/authorization.k8s.io/v1/selfsubjectrulesreviews \
  -d '{"kind":"SelfSubjectRulesReview","apiVersion":"authorization.k8s.io/v1","spec":{"namespace":"default"}}'
```

![screenshot](images/image2.png)

Resource rules show unlimited access to verbs apigroups and resources.

We will query the pods within the namespace to find other pods we can laterally move to.

![screenshot](images/image1.png)

In this case, we have a foothold on apache server ppqhn, but we can laterally move to f5ng6 after we install kubectl.

## Enumerate

![screenshot](images/image5.png)

## Download

![screenshot](images/image6.png)

## Move laterally

![screenshot](images/image4.png)

## Find activity within logs

![screenshot](images/image3.png)
