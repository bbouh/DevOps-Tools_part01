# دليل شامل: أدوات DevOps - الجزء الأول

> **التاريخ:** مارس 2026  
> **الغرض:** قائمة كاملة بجميع أدوات DevOps مع التفاصيل الكاملة  
> **ملاحظة:** ⚠️ = يتطلب اتصال إنترنت | 📦 = يمكن تشغيله Offline

---

## 📋 جدول المحتويات

1. [نظرة عامة على DevOps](#نظرة-عامة-على-devops)
2. [التحكم بالإصدارات (Version Control)](#التحكم-بالإصدارات)
3. [CI/CD أدوات التكامل والنشر](#cicd-أدوات-التكامل-والنشر)
4. [الحاويات (Containers)](#الحاويات-containers)
5. [تنسيق الحاويات (Orchestration)](#تنسيق-الحاويات-orchestration)
6. [البنية التحتية كشيفرة (IaC)](#البنية-التحتية-كشيفرة-iac)
7. [إدارة التهيئة (Configuration Management)](#إدارة-التهيئة-configuration-management)
8. [المراقبة والسجلات (Monitoring & Logging)](#المراقبة-والسجلات)
9. [الأمان وإدارة الأسرار](#الأمان-وإدارة-الأسرار)
10. [التثبيت Offline والحلول](#التثبيت-offline-والحلول)

---

## 1. نظرة عامة على DevOps

### 1.1 مراحل DevOps

```
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
  ↑                                                              ↓
  └──────────────────── Feedback Loop ─────────────────────────┘
```

### 1.2 الأدوات حسب المرحلة

| المرحلة | الأدوات الأساسية |
|---------|------------------|
| **Plan** | Jira, Azure DevOps, GitLab Issues |
| **Code** | Git, GitHub, GitLab, Bitbucket |
| **Build** | Maven, Gradle, npm, pip |
| **Test** | JUnit, Selenium, pytest, Jest |
| **Release** | Jenkins, GitLab CI, GitHub Actions |
| **Deploy** | Docker, Kubernetes, Helm |
| **Operate** | Ansible, Puppet, Chef, Terraform |
| **Monitor** | Prometheus, Grafana, ELK Stack |

---

## 2. التحكم بالإصدارات (Version Control)

### 2.1 Git - الأداة الأساسية

| الأداة | الوصف | الاتصال | التثبيت Offline |
|-------|-------|---------|-----------------|
| **Git** 📦 | نظام التحكم بالإصدارات الموزع | لا يحتاج | ✅ كامل |
| **git-lfs** 📦 | لإدارة الملفات الكبيرة | ⚠️ للمزامنة الأولية | ✅ |
| **git-flow** 📦 | نموذج تفرع Git | لا يحتاج | ✅ |

#### التثبيت Offline

**Ubuntu:**
```bash
# على جهاز متصل
apt download git git-lfs git-flow
apt-cache depends git | grep -v "Depends:" | xargs apt download

# نقل الحزم
# على جهاز Offline
sudo dpkg -i *.deb
```

**Rocky Linux:**
```bash
# على جهاز متصل
dnf download --resolve git git-lfs

# على جهاز Offline
sudo rpm -ivh *.rpm
```

### 2.2 منصات Git المستضافة

| المنصة | الوصف | الاتصال | حل Offline |
|--------|-------|---------|-----------|
| **GitHub** ⚠️ | منصة Git سحابية | إنترنت مطلوب | GitLab self-hosted |
| **GitLab** ⚠️/📦 | منصة DevOps كاملة | سحابي أو محلي | ✅ GitLab CE |
| **Bitbucket** ⚠️ | منصة Atlassian | إنترنت مطلوب | Bitbucket Server |
| **Gitea** 📦 | Git خفيف محلي | محلي بالكامل | ✅ كامل |
| **Gogs** 📦 | Git بسيط محلي | محلي بالكامل | ✅ كامل |

#### GitLab Community Edition - حل Offline مثالي

```bash
# تحميل GitLab CE
# Ubuntu
wget https://packages.gitlab.com/gitlab/gitlab-ce/packages/ubuntu/focal/gitlab-ce_16.9.0-ce.0_amd64.deb/download.deb -O gitlab-ce.deb

# Rocky Linux
wget https://packages.gitlab.com/gitlab/gitlab-ce/packages/el/9/gitlab-ce-16.9.0-ce.0.el9.x86_64.rpm/download.rpm -O gitlab-ce.rpm

# على جهاز Offline
# Ubuntu
sudo dpkg -i gitlab-ce.deb

# Rocky Linux
sudo rpm -ivh gitlab-ce.rpm

# إعداد GitLab
sudo gitlab-ctl reconfigure

# الوصول عبر: http://your-server-ip
```

#### Gitea - بديل خفيف الوزن

```bash
# تحميل binary
wget https://dl.gitea.com/gitea/1.21.7/gitea-1.21.7-linux-amd64 -O gitea

# على جهاز Offline
sudo mv gitea /usr/local/bin/
sudo chmod +x /usr/local/bin/gitea

# إنشاء مستخدم
sudo useradd -r -s /bin/false git

# إنشاء مجلدات
sudo mkdir -p /var/lib/gitea/{custom,data,log}
sudo chown -R git:git /var/lib/gitea

# تشغيل
sudo -u git gitea web -c /etc/gitea/app.ini

# الوصول عبر: http://localhost:3000
```

### 2.3 أدوات Git إضافية

| الأداة | الوصف | Offline |
|-------|-------|---------|
| **tig** 📦 | واجهة طرفية لـ Git | ✅ |
| **gitk** 📦 | واجهة رسومية | ✅ |
| **lazygit** 📦 | TUI حديث لـ Git | ✅ |
| **pre-commit** 📦 | إطار Git hooks | ✅ |

---

## 3. CI/CD أدوات التكامل والنشر

### 3.1 Jenkins - الأداة الأكثر شيوعاً

| المكون | الوصف | الاتصال | حل Offline |
|--------|-------|---------|-----------|
| **Jenkins** 📦 | خادم CI/CD | plugins تحتاج إنترنت | ✅ mirror محلي |
| **Jenkins X** ⚠️ | Jenkins لـ Kubernetes | إنترنت | صعب |

#### تثبيت Jenkins Offline

```bash
# على جهاز متصل
# Ubuntu
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo apt update
apt download jenkins default-jre-headless

# Rocky Linux
wget https://pkg.jenkins.io/redhat-stable/jenkins-2.440.1-1.1.noarch.rpm
dnf download java-17-openjdk-headless

# تحميل plugins يدوياً
# زيارة: https://plugins.jenkins.io/
# تحميل .hpi files للـ plugins المطلوبة

# على جهاز Offline
# Ubuntu
sudo dpkg -i *.deb

# Rocky Linux
sudo rpm -ivh *.rpm

# بدء الخدمة
sudo systemctl enable --now jenkins

# رفع plugins يدوياً
# نسخ .hpi files إلى:
sudo cp *.hpi /var/lib/jenkins/plugins/
sudo chown jenkins:jenkins /var/lib/jenkins/plugins/*.hpi
sudo systemctl restart jenkins
```

#### إنشاء Jenkins Plugin Mirror محلي

```bash
# على جهاز متصل
mkdir -p ~/jenkins-offline/plugins
cd ~/jenkins-offline/plugins

# قائمة plugins أساسية
PLUGINS=(
    "git"
    "workflow-aggregator"
    "docker-workflow"
    "kubernetes"
    "pipeline-stage-view"
    "blueocean"
    "ansible"
)

# تحميل plugins واعتمادياتها
for plugin in "${PLUGINS[@]}"; do
    wget https://updates.jenkins.io/latest/${plugin}.hpi
done

# إنشاء update center محلي
# استخدام nginx أو apache
sudo mkdir /var/www/html/jenkins-updates
sudo cp -r ~/jenkins-offline/plugins /var/www/html/jenkins-updates/

# على Jenkins Offline
# Manage Jenkins → Manage Plugins → Advanced
# Update Site URL: http://your-local-server/jenkins-updates/update-center.json
```

### 3.2 GitLab CI/CD

| المكون | الوصف | Offline |
|--------|-------|---------|
| **GitLab CI** 📦 | مدمج في GitLab | ✅ |
| **GitLab Runner** 📦 | تنفيذ المهام | ✅ |

#### تثبيت GitLab Runner Offline

```bash
# على جهاز متصل
# Ubuntu
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
apt download gitlab-runner

# Rocky Linux
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | sudo bash
dnf download gitlab-runner

# على جهاز Offline
sudo dpkg -i gitlab-runner*.deb  # Ubuntu
sudo rpm -ivh gitlab-runner*.rpm  # Rocky

# تسجيل runner
sudo gitlab-runner register \
  --url http://your-gitlab-server \
  --registration-token YOUR_TOKEN \
  --executor docker
```

### 3.3 GitHub Actions

| المكون | الوصف | Offline |
|--------|-------|---------|
| **GitHub Actions** ⚠️ | CI/CD سحابي | ❌ |
| **Act** 📦 | تشغيل Actions محلياً | ✅ محدود |

#### Act - تشغيل GitHub Actions محلياً

```bash
# على جهاز متصل
wget https://github.com/nektos/act/releases/download/v0.2.59/act_Linux_x86_64.tar.gz
tar xzf act_Linux_x86_64.tar.gz

# على جهاز Offline
sudo mv act /usr/local/bin/
sudo chmod +x /usr/local/bin/act

# الاستخدام
cd your-repo
act push  # تشغيل workflow محلياً
```

### 3.4 أدوات CI/CD أخرى

| الأداة | الوصف | Offline | حل |
|-------|-------|---------|-----|
| **CircleCI** ⚠️ | CI/CD سحابي | ❌ | CircleCI Server |
| **Travis CI** ⚠️ | CI/CD سحابي | ❌ | Travis CI Enterprise |
| **TeamCity** 📦 | JetBrains CI | ✅ | تثبيت محلي |
| **Bamboo** 📦 | Atlassian CI | ✅ | تثبيت محلي |
| **Drone** 📦 | CI خفيف | ✅ | self-hosted |
| **GoCD** 📦 | CI/CD pipeline | ✅ | self-hosted |

#### Drone - حل CI/CD خفيف Offline

```bash
# تحميل Drone
# على جهاز متصل
docker pull drone/drone:2
docker save drone/drone:2 -o drone.tar

docker pull drone/drone-runner-docker:1
docker save drone/drone-runner-docker:1 -o drone-runner.tar

# على جهاز Offline
docker load -i drone.tar
docker load -i drone-runner.tar

# تشغيل Drone Server
docker run -d \
  --name=drone \
  -p 80:80 \
  -v /var/lib/drone:/data \
  -e DRONE_GITEA_SERVER=http://gitea:3000 \
  -e DRONE_SERVER_HOST=drone.company.local \
  -e DRONE_SERVER_PROTO=http \
  drone/drone:2

# تشغيل Runner
docker run -d \
  --name=drone-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e DRONE_RPC_HOST=drone.company.local \
  drone/drone-runner-docker:1
```

---

## 4. الحاويات (Containers)

### 4.1 Docker - الأساس

| المكون | الوصف | Offline |
|--------|-------|---------|
| **Docker Engine** 📦 | محرك الحاويات | ✅ |
| **Docker Compose** 📦 | إدارة multi-container | ✅ |
| **Docker Registry** 📦 | مستودع صور محلي | ✅ |

#### تثبيت Docker Offline

```bash
# على جهاز متصل - Ubuntu
cd /tmp
wget https://download.docker.com/linux/ubuntu/dists/focal/pool/stable/amd64/containerd.io_1.6.28-1_amd64.deb
wget https://download.docker.com/linux/ubuntu/dists/focal/pool/stable/amd64/docker-ce_25.0.3-1~ubuntu.20.04~focal_amd64.deb
wget https://download.docker.com/linux/ubuntu/dists/focal/pool/stable/amd64/docker-ce-cli_25.0.3-1~ubuntu.20.04~focal_amd64.deb
wget https://download.docker.com/linux/ubuntu/dists/focal/pool/stable/amd64/docker-buildx-plugin_0.12.1-1~ubuntu.20.04~focal_amd64.deb
wget https://download.docker.com/linux/ubuntu/dists/focal/pool/stable/amd64/docker-compose-plugin_2.24.5-1~ubuntu.20.04~focal_amd64.deb

# على جهاز متصل - Rocky Linux
wget https://download.docker.com/linux/centos/9/x86_64/stable/Packages/containerd.io-1.6.28-3.1.el9.x86_64.rpm
wget https://download.docker.com/linux/centos/9/x86_64/stable/Packages/docker-ce-25.0.3-1.el9.x86_64.rpm
wget https://download.docker.com/linux/centos/9/x86_64/stable/Packages/docker-ce-cli-25.0.3-1.el9.x86_64.rpm
wget https://download.docker.com/linux/centos/9/x86_64/stable/Packages/docker-buildx-plugin-0.12.1-1.el9.x86_64.rpm
wget https://download.docker.com/linux/centos/9/x86_64/stable/Packages/docker-compose-plugin-2.24.5-1.el9.x86_64.rpm

# على جهاز Offline
# Ubuntu
sudo dpkg -i containerd.io_*.deb
sudo dpkg -i docker-ce-cli_*.deb
sudo dpkg -i docker-ce_*.deb
sudo dpkg -i docker-buildx-plugin_*.deb
sudo dpkg -i docker-compose-plugin_*.deb

# Rocky Linux
sudo rpm -ivh containerd.io-*.rpm
sudo rpm -ivh docker-ce-cli-*.rpm
sudo rpm -ivh docker-ce-*.rpm
sudo rpm -ivh docker-buildx-plugin-*.rpm
sudo rpm -ivh docker-compose-plugin-*.rpm

# بدء الخدمة
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

#### إنشاء Docker Registry محلي

```bash
# على جهاز متصل
docker pull registry:2
docker save registry:2 -o registry.tar

# على جهاز Offline
docker load -i registry.tar

# تشغيل Registry محلي
docker run -d \
  --name registry \
  -p 5000:5000 \
  -v /opt/docker-registry:/var/lib/registry \
  --restart=always \
  registry:2

# إعداد Docker للاستخدام registry غير آمن
sudo nano /etc/docker/daemon.json
{
  "insecure-registries": ["registry.local:5000"]
}

sudo systemctl restart docker

# push صور للمستودع المحلي
docker tag ubuntu:22.04 registry.local:5000/ubuntu:22.04
docker push registry.local:5000/ubuntu:22.04
```

#### تحميل صور Docker Offline

```bash
# على جهاز متصل - تحميل الصور الأساسية
IMAGES=(
    "ubuntu:22.04"
    "alpine:latest"
    "nginx:latest"
    "python:3.11"
    "node:20"
    "postgres:16"
    "redis:7"
    "mysql:8"
)

mkdir ~/docker-images
for image in "${IMAGES[@]}"; do
    docker pull $image
    filename=$(echo $image | tr '/:' '_')
    docker save $image -o ~/docker-images/${filename}.tar
done

# ضغط الصور
tar -czf docker-images.tar.gz ~/docker-images

# على جهاز Offline
tar -xzf docker-images.tar.gz
cd docker-images
for tar_file in *.tar; do
    docker load -i $tar_file
done
```

### 4.2 بدائل Docker

| الأداة | الوصف | Offline |
|-------|-------|---------|
| **Podman** 📦 | بديل Docker بدون daemon | ✅ |
| **containerd** 📦 | runtime مستقل | ✅ |
| **CRI-O** 📦 | runtime لـ Kubernetes | ✅ |
| **LXC/LXD** 📦 | حاويات نظام | ✅ |

#### Podman - بديل Docker

```bash
# Ubuntu
sudo apt install podman podman-compose

# Rocky Linux
sudo dnf install podman podman-compose

# استخدام مثل Docker
podman run -d nginx
podman ps
```

---

## 5. تنسيق الحاويات (Orchestration)

### 5.1 Kubernetes - المعيار الصناعي

| المكون | الوصف | Offline |
|--------|-------|---------|
| **kubectl** 📦 | أداة CLI | ✅ |
| **kubeadm** 📦 | إنشاء cluster | ✅ |
| **kubelet** 📦 | node agent | ✅ |
| **k3s** 📦 | Kubernetes خفيف | ✅ |
| **MicroK8s** 📦 | Kubernetes snap | ✅ |
| **kind** 📦 | K8s في Docker | ✅ |
| **minikube** 📦 | K8s محلي | ✅ |

#### تثبيت Kubernetes Offline الكامل

```bash
# على جهاز متصل - تحميل المكونات الأساسية

# 1. تحميل binaries
wget https://dl.k8s.io/release/v1.29.2/bin/linux/amd64/kubectl
wget https://dl.k8s.io/release/v1.29.2/bin/linux/amd64/kubeadm
wget https://dl.k8s.io/release/v1.29.2/bin/linux/amd64/kubelet

# 2. تحميل صور Kubernetes
kubeadm config images list --kubernetes-version v1.29.2
# Output:
# registry.k8s.io/kube-apiserver:v1.29.2
# registry.k8s.io/kube-controller-manager:v1.29.2
# registry.k8s.io/kube-scheduler:v1.29.2
# registry.k8s.io/kube-proxy:v1.29.2
# registry.k8s.io/coredns/coredns:v1.11.1
# registry.k8s.io/pause:3.9
# registry.k8s.io/etcd:3.5.10-0

mkdir ~/k8s-images
K8S_IMAGES=(
    "registry.k8s.io/kube-apiserver:v1.29.2"
    "registry.k8s.io/kube-controller-manager:v1.29.2"
    "registry.k8s.io/kube-scheduler:v1.29.2"
    "registry.k8s.io/kube-proxy:v1.29.2"
    "registry.k8s.io/coredns/coredns:v1.11.1"
    "registry.k8s.io/pause:3.9"
    "registry.k8s.io/etcd:3.5.10-0"
)

for image in "${K8S_IMAGES[@]}"; do
    docker pull $image
    filename=$(echo $image | tr '/:' '_')
    docker save $image -o ~/k8s-images/${filename}.tar
done

# 3. تحميل CNI Plugin (Calico/Flannel)
# Calico
wget https://github.com/projectcalico/calico/releases/download/v3.27.2/release-v3.27.2.tgz

# Flannel
wget https://github.com/flannel-io/flannel/releases/download/v0.24.2/flannel-v0.24.2-linux-amd64.tar.gz

# 4. تحميل حزم النظام
# Ubuntu
apt download kubelet kubeadm kubectl containerd

# Rocky Linux
dnf download kubelet kubeadm kubectl containerd

# على جهاز Offline
# 1. تثبيت binaries
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
sudo install -o root -g root -m 0755 kubeadm /usr/local/bin/kubeadm
sudo install -o root -g root -m 0755 kubelet /usr/local/bin/kubelet

# 2. تحميل الصور
cd k8s-images
for tar_file in *.tar; do
    docker load -i $tar_file
done

# 3. إنشاء cluster
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# 4. إعداد kubectl
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# 5. تثبيت CNI
kubectl apply -f calico.yaml
# أو
kubectl apply -f flannel.yaml
```

#### k3s - حل Kubernetes مبسط Offline

```bash
# على جهاز متصل
wget https://github.com/k3s-io/k3s/releases/download/v1.29.2+k3s1/k3s
wget https://github.com/k3s-io/k3s/releases/download/v1.29.2+k3s1/k3s-airgap-images-amd64.tar.gz
wget https://get.k3s.io -O install.sh

# على جهاز Offline
# 1. نقل الصور
sudo mkdir -p /var/lib/rancher/k3s/agent/images/
sudo cp k3s-airgap-images-amd64.tar.gz /var/lib/rancher/k3s/agent/images/

# 2. تثبيت k3s
sudo cp k3s /usr/local/bin/
sudo chmod +x /usr/local/bin/k3s

# 3. تشغيل
INSTALL_K3S_SKIP_DOWNLOAD=true ./install.sh

# إعداد kubectl
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```

### 5.2 أدوات إدارة Kubernetes

| الأداة | الوصف | Offline |
|-------|-------|---------|
| **Helm** 📦 | مدير حزم K8s | ✅ |
| **Kustomize** 📦 | إدارة manifests | ✅ |
| **ArgoCD** 📦 | GitOps CD | ✅ |
| **Flux** 📦 | GitOps toolkit | ✅ |
| **k9s** 📦 | TUI لـ K8s | ✅ |
| **kubectx/kubens** 📦 | تبديل contexts | ✅ |
| **Lens** 📦 | IDE لـ K8s | ✅ |

#### Helm Offline

```bash
# على جهاز متصل
wget https://get.helm.sh/helm-v3.14.2-linux-amd64.tar.gz
tar -xzf helm-v3.14.2-linux-amd64.tar.gz

# تحميل charts
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# تحميل charts محددة
helm pull stable/mysql --untar
helm pull bitnami/postgresql --untar

# على جهاز Offline
sudo mv linux-amd64/helm /usr/local/bin/helm

# تثبيت من ملف محلي
helm install mydb ./mysql
```

### 5.3 بدائل Kubernetes

| الأداة | الوصف | Offline |
|-------|-------|---------|
| **Docker Swarm** 📦 | orchestration بسيط | ✅ |
| **Nomad** 📦 | HashiCorp orchestrator | ✅ |
| **Rancher** 📦 | منصة إدارة K8s | ✅ |

---

## 6. البنية التحتية كشيفرة (IaC)

### 6.1 Terraform

| المكون | الوصف | Offline |
|--------|-------|---------|
| **Terraform** 📦 | IaC الرئيسي | ✅ |
| **Terraform Providers** ⚠️ | موفرو الخدمات | 🔄 mirror محلي |

#### Terraform Offline

```bash
# على جهاز متصل
wget https://releases.hashicorp.com/terraform/1.7.4/terraform_1.7.4_linux_amd64.zip
unzip terraform_1.7.4_linux_amd64.zip

# تحميل providers
mkdir -p ~/.terraform.d/plugins/registry.terraform.io/
# مثال: AWS provider
wget https://releases.hashicorp.com/terraform-provider-aws/5.38.0/terraform-provider-aws_5.38.0_linux_amd64.zip

# على جهاز Offline
sudo mv terraform /usr/local/bin/
sudo chmod +x /usr/local/bin/terraform

# إعداد plugin cache
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# استخدام plugin محلي
export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"
mkdir -p $TF_PLUGIN_CACHE_DIR
```

#### إنشاء Terraform Provider Mirror

```bash
# على جهاز متصل
terraform providers mirror /path/to/local/mirror

# على جهاز Offline
# إنشاء ملف إعداد
nano ~/.terraformrc
provider_installation {
  filesystem_mirror {
    path    = "/path/to/local/mirror"
    include = ["*/*"]
  }
}
```

### 6.2 أدوات IaC أخرى

| الأداة | الوصف | Offline |
|-------|-------|---------|
| **Pulumi** 📦 | IaC بلغات برمجة | ✅ محدود |
| **OpenTofu** 📦 | Terraform مفتوح المصدر | ✅ |
| **CloudFormation** ⚠️ | AWS IaC | ❌ |
| **Bicep** ⚠️ | Azure IaC | ❌ |

---

## 7. إدارة التهيئة (Configuration Management)

### 7.1 Ansible - الأكثر شيوعاً

| المكون | الوصف | Offline |
|--------|-------|---------|
| **Ansible** 📦 | أداة التهيئة | ✅ |
| **Ansible Tower/AWX** 📦 | واجهة رسومية | ✅ |
| **Ansible Collections** ⚠️ | مجموعات modules | 🔄 |

#### تثبيت Ansible Offline

```bash
# على جهاز متصل - تحميل Ansible وال dependencies
pip download ansible ansible-core -d ~/ansible-offline/

# تحميل collections
ansible-galaxy collection download community.general -p ~/ansible-collections/
ansible-galaxy collection download ansible.posix -p ~/ansible-collections/

# على جهاز Offline
cd ~/ansible-offline
pip install --no-index --find-links . ansible

# تثبيت collections
ansible-galaxy collection install ~/ansible-collections/*.tar.gz
```

### 7.2 أدوات Configuration Management أخرى

| الأداة | الوصف | Offline |
|-------|-------|---------|
| **Puppet** 📦 | إدارة تهيئة | ✅ |
| **Chef** 📦 | إدارة تهيئة | ✅ |
| **SaltStack** 📦 | إدارة تهيئة | ✅ |

#### Puppet Offline

```bash
# Ubuntu
wget https://apt.puppet.com/puppet8-release-focal.deb
sudo dpkg -i puppet8-release-focal.deb
apt download puppet-agent puppetserver

# Rocky Linux  
sudo rpm -Uvh https://yum.puppet.com/puppet8-release-el-9.noarch.rpm
dnf download puppet-agent puppetserver

# تثبيت Offline
sudo dpkg -i puppet-agent*.deb puppetserver*.deb  # Ubuntu
sudo rpm -ivh puppet-agent*.rpm puppetserver*.rpm  # Rocky
```

---

## 📊 ملخص الأدوات الأساسية

### DevOps Toolkit الأساسي Offline

```
1. Version Control:
   ✅ Git + GitLab CE/Gitea (محلي بالكامل)

2. CI/CD:
   ✅ Jenkins + GitLab CI + Drone

3. Containers:
   ✅ Docker + Podman + Local Registry

4. Orchestration:
   ✅ Kubernetes (k3s) + Helm

5. IaC:
   ✅ Terraform + Ansible

6. Configuration:
   ✅ Ansible + Puppet
```

---

**سيتم استكمال الجزء الثاني: المراقبة، الأمان، والتفاصيل الإضافية...**
