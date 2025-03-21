# 无线产品软件技术架构图谱

## 网络架构层（顶层）
```mermaid
graph LR
    A[组网架构] --> B[双机IRF]
    A --> C[双链路冗余]
    A --> D[N+1备份]
    
    E[云端运维] --> A
    F[本地运维] --> A

graph TD
    G[基础功能平台] --> H[AP管理系统]
    G --> I[终端管理平台]
    G --> J[射频调优引擎]

graph LR
    K[UI接入层] --> L[本地Web界面]
    K --> M[CLI命令行]
    K --> N[RESTful API]

graph TD
    网络架构层 --> 核心功能层
    核心功能层 --> 交互接口层
    交互接口层 --> 场景扩展层