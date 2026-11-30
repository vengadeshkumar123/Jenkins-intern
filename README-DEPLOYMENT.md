# GoCart - Jenkins CI + Amazon ECR + Argo CD GitOps

This package combines the uploaded GoCart Next.js application with deployment files for the existing Kubernetes cluster.

## Target flow

GitHub (`Jenkins-intern`) -> Jenkins builds the GoCart image -> Amazon ECR -> Jenkins updates `k8s-files/deployment.yaml` in GitHub -> Argo CD watches the same GitHub path and syncs Kubernetes.

Jenkins does **not** run `kubectl` and does not deploy directly. Argo CD performs deployment from Git.

## Project facts checked from the supplied ZIP

- Next.js 15.3.5 application
- Node.js 22 Docker build
- Application listens on port 3000
- Existing Dockerfile builds the Next.js app
- Prisma schema declares PostgreSQL, but the supplied package manifest has no Prisma dependency and source search did not find Prisma client usage or API route handlers. This deployment therefore packages the supplied Next.js application as-is; it does not provision or configure a PostgreSQL database.

## 1. Put these files in GitHub

Copy the contents of this package into the root of:
`https://github.com/vengadeshkumar123/Jenkins-intern`

Keep the application source at repository root, so `Dockerfile`, `package.json`, `app/`, `components/`, and `Jenkinsfile` are all at the root.

Commit and push to branch `main`.

## 2. Create the ECR repository

Run once from an AWS CLI identity with ECR repository creation permission:

```bash
aws ecr create-repository --repository-name gocart --region ap-south-1
```

If it already exists, continue.

## 3. Jenkins prerequisites

The Jenkins agent needs Docker CLI and daemon, AWS CLI, Git, and AWS credentials through its EC2 instance profile.

The Jenkins IAM role needs ECR push permissions for account `113056210430`, region `ap-south-1`, repository `gocart`: `ecr:GetAuthorizationToken` on `*`, and `ecr:BatchCheckLayerAvailability`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`, `ecr:PutImage` on the `gocart` repository.

In Jenkins Credentials, create/verify a **Username with password** credential:
- ID: `passwd`
- Username: your GitHub username
- Password: a GitHub Personal Access Token with repository Contents read/write permission

The pipeline uses `gitUsernamePassword` from the Jenkins Git plugin. Ensure the Git and Git Client plugins are installed.

Create a Pipeline job:
- Definition: Pipeline script from SCM
- SCM: Git
- Repository URL: `https://github.com/vengadeshkumar123/Jenkins-intern.git`
- Branch: `*/main`
- Script path: `Jenkinsfile`

## 4. First Jenkins build

Run the Jenkins job. It checks out the repository, builds the Docker image, logs in to ECR using the Jenkins EC2 IAM role, pushes a unique build tag and `latest`, then updates `k8s-files/deployment.yaml` and pushes that manifest commit to `main`.

The manifest commit includes `[skip ci]` to prevent an endless rebuild loop.

## 5. ECR pull authentication on Kubernetes

The deployment references the existing `vscart/ecr-registry-secret` secret named `ecr-registry-secret`.

ECR login tokens expire after 12 hours. Refresh the secret on the Kubernetes master when it expires:

```bash
kubectl create secret docker-registry ecr-registry-secret \
  --namespace=vscart \
  --docker-server=113056210430.dkr.ecr.ap-south-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password="$(aws ecr get-login-password --region ap-south-1)" \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl patch serviceaccount default -n vscart \
  -p '{"imagePullSecrets":[{"name":"ecr-registry-secret"}]}'
```

Do not commit ECR tokens or application secrets to Git.

## 6. Create the Argo CD Application

Only after the first Jenkins build has pushed an image tag and updated the manifest, run on the Kubernetes master:

```bash
kubectl apply -f argocd/application.yaml
```

Argo CD watches `k8s-files/` on branch `main` and automatically syncs changes.

Check:

```bash
kubectl get applications -n argocd
kubectl get pods,svc -n vscart
kubectl rollout status deployment/gocart -n vscart
```

## Important notes

- This is a single Next.js container image, not separate frontend/backend images.
- Kubernetes Service is ClusterIP. It is reachable inside the cluster; external access (Ingress or LoadBalancer) is a separate step.
- The existing `vscart` namespace and `ecr-registry-secret` are reused.
- The ECR token refresh is a temporary learning setup. For long-running use, configure a supported ECR kubelet credential provider or an automated credential refresh solution.
- No application source code has been changed as part of this DevOps package.
