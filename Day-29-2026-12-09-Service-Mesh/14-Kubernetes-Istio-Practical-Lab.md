# 14 – Kubernetes and Istio Practical Lab

## Lab purpose
Practice the concepts using a disposable Kubernetes environment. This is a guided lab template, not evidence that commands have already been executed. Run it only in a cluster where you have permission and sufficient resources.

## Prerequisites
- A working Kubernetes cluster and `kubectl` access.
- Istio release compatible with the Kubernetes version.
- `istioctl` installed and available in PATH.
- Permission to create namespaces, deployments, services, and mesh resources.

Check the environment:

```bash
kubectl version
kubectl get nodes
istioctl version
```

## 1. Install Istio (demo profile for learning only)
Download the official Istio release using the installation instructions for your environment, then run:

```bash
istioctl install --set profile=demo -y
kubectl get pods -n istio-system
```

The demo profile is intended for learning and evaluation, not production. Review official installation guidance and profile trade-offs before using it.

## 2. Enroll a namespace
```bash
kubectl create namespace mesh-lab
kubectl label namespace mesh-lab istio-injection=enabled
```

The label enables automatic sidecar injection in common sidecar-based Istio installations. Exact behavior depends on the selected mode and version.

## 3. Deploy sample workloads
```bash
kubectl apply -n mesh-lab -f https://raw.githubusercontent.com/istio/istio/release-1.27/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl get pods -n mesh-lab
kubectl get services -n mesh-lab
```

Use a sample manifest compatible with the installed Istio version. Confirm the upstream sample URL and release branch before running it.

## 4. Inspect injection and proxy status
```bash
kubectl get pods -n mesh-lab
kubectl describe pod -n mesh-lab <pod-name>
istioctl proxy-status
istioctl analyze -n mesh-lab
```

In a sidecar deployment, inspect whether the expected proxy container is present. In ambient mode, use the relevant ambient status and ztunnel inspection commands for that version.

## 5. Inspect traffic and logs
```bash
kubectl logs -n mesh-lab <pod-name> -c istio-proxy
kubectl get endpointslices -n mesh-lab
kubectl get pods -n istio-system
```

Generate requests using the sample application's documented test path or a temporary curl pod. Record response codes, latency, and proxy logs.

## 6. Security exercise
Before enabling strict mTLS, verify all intended workloads are enrolled and compatible. Then, in a dedicated lab namespace, apply an Istio PeerAuthentication policy:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: mesh-lab
spec:
  mtls:
    mode: STRICT
```

Apply and validate:

```bash
kubectl apply -f peer-authentication.yaml
kubectl get peerauthentication -n mesh-lab
```

If traffic fails, inspect workload enrollment, certificates, trust configuration, and proxy logs. Do not apply strict mode broadly to a shared cluster without an impact assessment.

## 7. Traffic-splitting exercise
Create two versions of a sample service and configure a VirtualService and DestinationRule appropriate to the installed Istio version. Send a controlled test load and verify that traffic distribution follows the configured weights. Keep the manifest and observations as evidence.

## 8. Evidence to capture
- Kubernetes version and node status.
- Istio version and installation profile.
- Namespace labels.
- Workload and proxy container status.
- `istioctl proxy-status` output.
- Security policy manifest and validation.
- Traffic-splitting manifest and observed results.
- Relevant proxy logs and troubleshooting notes.

## 9. Cleanup
Remove only the resources created for this lab:

```bash
kubectl delete namespace mesh-lab
```

Uninstall Istio only if this was a dedicated disposable cluster and you understand the impact:

```bash
istioctl uninstall --purge -y
kubectl delete namespace istio-system
```

## Lab report template
- Objective:
- Environment:
- Commands executed:
- Expected result:
- Actual result:
- Errors:
- Troubleshooting:
- Evidence:
- Outcome:
- Lessons learned:

## Important
Do not report a lab as completed until you have run the commands and captured actual outputs. Replace placeholders such as `<pod-name>` before execution.
