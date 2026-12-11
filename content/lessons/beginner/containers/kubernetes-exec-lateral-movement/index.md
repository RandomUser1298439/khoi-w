---
title: "Kubernetes: Exec Activity and Lateral Movement"
weight: 6
---

curl -s --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \\

-H "Authorization: Bearer \$TOKEN" \\

-H "Content-Type: application/json" \\

-X POST \\

https://kubernetes.default.svc/apis/authorization.k8s.io/v1/selfsubjectrulesreviews \\

-d '{"kind":"SelfSubjectRulesReview","apiVersion":"authorization.k8s.io/v1","spec":{"namespace":"default"}}'

![screenshot](images/image2.png)

Resource rules show unlimited access to verbs apigroups and resources

We will query the pods within the namespace to find other pods we can laterally move to

![screenshot](images/image1.png)

In this case, we have a foothold on apache server ppqhn, but we can laterally move to f5ng6 after we install kubectl.

# Enumerate

![screenshot](images/image5.png)

# Download

![screenshot](images/image6.png)

# Move Laterally

![screenshot](images/image4.png)

# Find Activity Within Logs

![screenshot](images/image3.png)
