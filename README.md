## Hi there, I'm Andy Zhang (张夏) 👋

[![Microsoft](https://img.shields.io/badge/Microsoft-Principal%20SWE-0078D4?logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/azure/aks/what-is-aks)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Member-326CE5?logo=kubernetes&logoColor=white)](https://github.com/kubernetes/org/blob/main/config/kubernetes/org.yaml)
[![CNCF](https://img.shields.io/badge/CNCF-Contributor%20Award%202022-326CE5?logo=cncf&logoColor=white)](https://www.kubernetes.dev/community/awards/2022/#storage)

I'm a **Principal Software Engineer** at Microsoft, where I lead AI infrastructure and storage initiatives for [Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/what-is-aks). My current focus is **making LLM inference scalable and efficient on Kubernetes**. I also maintain [KAITO](https://github.com/kaito-project/kaito) and several Kubernetes CSI drivers, including [NFS](https://github.com/kubernetes-csi/csi-driver-nfs), [SMB](https://github.com/kubernetes-csi/csi-driver-smb), [Azure Disk](https://github.com/kubernetes-sigs/azuredisk-csi-driver), [Azure File](https://github.com/kubernetes-sigs/azurefile-csi-driver), and [Azure Blob](https://github.com/kubernetes-sigs/blob-csi-driver).

---

### 🚀 Open Source Projects I Maintain

#### 🤖 AI / LLM Inference on Kubernetes
| Project | Role | Description |
|---------|------|-------------|
| [KAITO()](https://github.com/kaito-project/kaito) | Maintainer | Kubernetes AI Toolchain Operator: Automates LLM inference, fine-tuning & RAG deployment on Kubernetes with managed GPU provisioning — covers similar inference scenarios to [Nvidia Dynamo](https://github.com/ai-dynamo/dynamo) and [llm-d](https://github.com/llm-d/llm-d) but as a Kubernetes-native operator |
| [KEDA-KAITO Scaler](https://github.com/kaito-project/keda-kaito-scaler) | Maintainer | KEDA external scaler that autoscales KAITO inference workloads based on pending request metrics |

#### 💾 Upstream Kubernetes Storage Drivers
| Project | Role | Stars |
|---------|------|-------|
| [https://github.com/kubernetes-csi/csi-driver-nfs](https://github.com/kubernetes-csi/csi-driver-nfs) | Owner | ![Stars](https://img.shields.io/github/stars/kubernetes-csi/csi-driver-nfs?style=flat-square&label=) |
| [https://github.com/kubernetes-sigs/sig-storage-local-static-provisioner](https://github.com/kubernetes-sigs/sig-storage-local-static-provisioner) | Owner | ![Stars](https://img.shields.io/github/stars/kubernetes-sigs/sig-storage-local-static-provisioner?style=flat-square&label=) |
| [https://github.com/kubernetes-csi/csi-driver-smb](https://github.com/kubernetes-csi/csi-driver-smb) | Owner | ![Stars](https://img.shields.io/github/stars/kubernetes-csi/csi-driver-smb?style=flat-square&label=) |

#### ☁️ Azure CSI drivers and Cloud Provider
| Project | Role |
|---------|------|
| [https://github.com/kubernetes-sigs/azuredisk-csi-driver](https://github.com/kubernetes-sigs/azuredisk-csi-driver) | Owner |
| [https://github.com/kubernetes-sigs/azurefile-csi-driver](https://github.com/kubernetes-sigs/azurefile-csi-driver) | Owner |
| [https://github.com/kubernetes-sigs/blob-csi-driver](https://github.com/kubernetes-sigs/blob-csi-driver) | Owner |
| [https://github.com/kubernetes-sigs/cloud-provider-azure](https://github.com/kubernetes-sigs/cloud-provider-azure) | Owner |

---

### 🏆 Highlights & Achievements

- 🥇 [**#1 CNCF project contributor in China (2024)**](https://all.devstats.cncf.io/d/66/developer-activity-counts-by-companies?orgId=1&var-period_name=Last%20year&var-metric=commits&var-repogroup_name=All&var-country_name=China&var-companies=All)
- 🏅 [**Kubernetes Contributor Award Winner (2022)**](https://www.kubernetes.dev/community/awards/2022/#storage) — SIG Storage
- 🏅 **Nominee — CNCF Top Committer Award (2025)**
- 🧑‍🏫 **Mentor** — [LFX Mentorship (Linux Community Bridge)](https://mentorship.lfx.linuxfoundation.org/project/cc183437-7d11-41f3-ab6f-015c63629b44), Mentored students on Kubernetes open-source contributions including CSI driver projects.

---

### 🎤 Conference Talks

| Year | Conference | Talk |
|------|-----------|------|
| 2026 | KubeCon North America | [Prefill Here, Decode There: Kubernetes-Native LLM Inference Disaggregation with KAITO and llm-d](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/co-located-events/cncf-hosted-co-located-schedule/?id=1263142) |
| 2025 | KubeCon Hong Kong | [Kata Confidential Containers Meet Persistent Storage: Overcoming CSI Driver Challenges](https://sched.co/1x5is) |
| 2024 | KubeCon Hong Kong | [Deep Dive Into Windows CSI Driver HostProcess Containers](https://sched.co/1eYaE) |
| 2020 | KubeCon Europe | [Deep Dive into Cloud Provider for Azure](https://sched.co/Zew3) |
| 2018 | LC3 China | [HOL: Build & Deploy a Basic Kubernetes Application using Azure Kubernetes Service](https://lc32018.sched.com/event/FKUH) |

---

### 📝 Recent Writing

- [Autoscale KAITO inference workloads on AKS using KEDA](https://blog.aks.azure.com/2026/02/03/autoscale-inference-workloads-with-kaito) — AKS Blog, Feb 2026

---

![Repos I contributed to](https://github-contrib-stats.vercel.app/andyzhangx/contributed.svg?max_repos=12)
