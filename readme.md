# Kubernetes manifests and usage

This repository contains a few example Kubernetes YAML files and a Kind cluster config. Below are short explanations for each file and common commands to create, inspect, and delete the objects.

- **File:** [deployment.yaml](deployment.yaml)
	- **What it is:** A `Deployment` named `nginx-deployment` which runs 3 replicas of the `nginx:latest` container and exposes container port 80.
	- **Create:**

		```bash
		kubectl apply -f deployment.yaml
		```

	- **Inspect:**

		```bash
		kubectl get deployments
		kubectl describe deployment nginx-deployment
		kubectl get pods -l app=nginx
		```

	- **Delete:**

		```bash
		kubectl delete -f deployment.yaml
		```

- **File:** [replicaSet.yaml](replicaSet.yaml)
	- **What it is:** A `ReplicaSet` named `frontend` that ensures 3 replicas of the `gb-frontend:v5` container (labels: `app: guestbook`, `tier: frontend`).
	- **Create:**

		```bash
		kubectl apply -f replicaSet.yaml
		```

	- **Inspect:**

		```bash
		kubectl get replicasets
		kubectl describe rs frontend
		kubectl get pods -l tier=frontend
		```

	- **Delete:**

		```bash
		kubectl delete -f replicaSet.yaml
		```

- **File:** [pod.yaml](pod.yaml)
	- **What it is:** A single `Pod` named `my-pod` running `nginx:latest` (container port 80). Use this for simple testing or debugging.
	- **Create:**

		```bash
		kubectl apply -f pod.yaml
		```

	- **Inspect:**

		```bash
		kubectl get pods
		kubectl describe pod my-pod
		kubectl logs my-pod        # shows container logs
		```

	- **Delete:**

		```bash
		kubectl delete -f pod.yaml
		# or delete by name:
		kubectl delete pod my-pod
		```

- **File:** [kubeConfig.yaml](kubeConfig.yaml)
	- **What it is:** A Kind cluster configuration that defines one control-plane node and two worker nodes. This is used by `kind` to create a local Kubernetes cluster for testing.
	- **Create (Kind):**

		```bash
		kind create cluster --config=kubeConfig.yaml
		```

	- **Inspect cluster:**

		```bash
		kubectl cluster-info
		kubectl get nodes
		```

	- **Delete (Kind):**

		```bash
		kind delete cluster
		```

Tips:
- To list all objects in the current namespace: `kubectl get all`.
- Use `kubectl apply -f <file>` to create or update defined objects declaratively.
- Use `kubectl delete -f <file>` to remove objects created from that file.
- For troubleshooting, `kubectl describe <type> <name>` and `kubectl logs <pod>` are useful.

If you want, I can also add example `kubectl` output or extend this README with a quick start section.

   