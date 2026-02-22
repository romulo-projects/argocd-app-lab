# ArgoCD GitOps Lab com Minikube

Laboratório prático de GitOps utilizando ArgoCD e Kubernetes (Minikube) com aplicação multi-serviço composta por frontend, backend e Redis.

---

## Objetivo

Demonstrar na prática:

- GitOps Workflow
- Continuous Reconciliation
- Drift Detection
- Auto-Prune
- Self-Heal
- Horizontal Pod Autoscaling (HPA)
- Deploy declarativo com Kustomize
- Git como Source of Truth

---

## Stack Utilizada

- Kubernetes (Minikube)
- ArgoCD
- Redis
- Node.js Voting App
- Kustomize

---

## Arquitetura

Frontend → Backend → Redis  
Gerenciado pelo ArgoCD sincronizado com este repositório Git.

---

## Pré-requisitos

- Docker instalado
- Minikube instalado
- Kubectl configurado
- ArgoCD já instalado no cluster

---

## 1. Iniciar o Minikube

```bash
minikube start --cpus=4 --memory=8192
````

Validar:

```bash
kubectl get nodes
```

---

## 2. Habilitar Metrics Server (necessário para HPA)

```bash
minikube addons enable metrics-server
```

Validar:

```bash
kubectl top nodes
```

Se retornar métricas, está correto.

---

## 3. Estrutura do Repositório

```
base/
 ├── namespace/
 ├── redis/
 ├── backend/
 ├── frontend/
 ├── config/
 ├── autoscaling/
 └── kustomization.yaml
```

O arquivo `kustomization.yaml` referencia todos os manifests.

---

## 4. Criar Application no ArgoCD

No ArgoCD UI:

* Repository URL: [https://github.com/SEU-USUARIO/argocd-real-app-lab](https://github.com/SEU-USUARIO/argocd-real-app-lab)
* Path: base
* Cluster: [https://kubernetes.default.svc](https://kubernetes.default.svc)
* Namespace: vote-app

Habilitar:

* Automatic Sync
* Auto-Prune
* Self-Heal

Criar aplicação.

---

## 5. Acessar a Aplicação no Minikube

Se o Service estiver como NodePort:

```bash
minikube service vote-frontend -n vote-app
```

Ou obter URL manual:

```bash
minikube service vote-frontend -n vote-app --url
```

Se o Service estiver como ClusterIP:

```bash
kubectl port-forward svc/vote-frontend -n vote-app 8081:80
```

Acesso:

[http://localhost:8081](http://localhost:8081)

---

## 6. Testes de GitOps

### 6.1 Drift Detection

Alterar manualmente o número de réplicas:

```bash
kubectl scale deployment vote-frontend -n vote-app --replicas=5
```

O ArgoCD irá reconciliar automaticamente para o valor definido no Git.

---

### 6.2 Auto-Prune

Remover o arquivo:

```
base/autoscaling/hpa.yaml
```

Fazer commit e push.

O ArgoCD removerá o recurso do cluster.

---

### 6.3 Alteração de Versão

Modificar a imagem no deployment do frontend:

```
image: dockersamples/examplevotingapp_vote:latest
```

Commit e push irão disparar sincronização automática.

---

### 6.4 Rollback

No ArgoCD UI:

Application → History → Rollback

Retornar para uma revisão anterior.

---

## 7. Testando HPA

Verificar:

```bash
kubectl get hpa -n vote-app
```

Gerar carga:

```bash
kubectl run -i --tty load-generator --rm --image=busybox -- /bin/sh
```

Dentro do container:

```bash
while true; do wget -q -O- http://vote-frontend.vote-app; done
```

Monitorar:

```bash
kubectl get hpa -n vote-app -w
```

---

## 8. Validação Geral

```bash
kubectl get all -n vote-app
kubectl get hpa -n vote-app
kubectl describe deployment vote-frontend -n vote-app
```

---

## Conceitos Demonstrados

* Desired State vs Live State
* Reconciliation Loop
* Infraestrutura Declarativa
* Controle de Drift
* Continuous Delivery com GitOps
* Escalabilidade automática

---

## Problemas Comuns

### HPA não escala

Verifique:

```bash
kubectl top pods -n vote-app
```

Se não houver métricas:

```bash
minikube addons enable metrics-server
```

---

### Aplicação não abre

Use sempre:

```bash
minikube service vote-frontend -n vote-app
```

---

## Próximos Passos

Possíveis evoluções do laboratório:

* Multi-ambiente (dev / stage / prod) com overlays
* Helm Chart
* App of Apps Pattern
* ArgoCD Image Updater
* Ingress Controller
* Pipeline CI publicando imagem automaticamente

---

Este laboratório valida o funcionamento completo de GitOps com ArgoCD em ambiente local usando Minikube.

```