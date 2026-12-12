# AI Security Overview

## 1. Introduction

Artificial Intelligence (AI) Security is a multidisciplinary field focused on identifying, assessing and mitigating security risks associated with AI systems throughout their lifecycle.

Unlike traditional software systems, AI systems introduce additional attack surfaces through their models, training data, inference processes, embeddings, prompts and autonomous decision-making capabilities.

The integration of AI into applications, APIs and enterprise environments creates new security challenges that require both traditional cybersecurity practices and AI-specific security methodologies.

AI Security aims to protect the confidentiality, integrity and availability of AI systems while ensuring that their behavior, outputs and interactions remain secure and trustworthy.

## 2. Scope of AI Security

AI Security encompasses multiple interconnected domains, each addressing different components and security challenges.

### 2.1 Machine Learning Security

Machine Learning Security focuses on protecting ML models, training datasets and inference pipelines against adversarial manipulation and unauthorized access.

Key areas include:

- Adversarial machine learning
- Training data poisoning
- Model evasion
- Model extraction
- Membership inference
- Model inversion
- Backdoor attacks
- Model integrity and robustness

### 2.2 Large Language Model Security

LLM Security addresses vulnerabilities introduced by large language models and their integration into software applications.

Key areas include:

- Prompt injection
- Jailbreaking
- System prompt leakage
- Sensitive information disclosure
- Insecure output handling
- Model denial of service
- Improper access control
- Untrusted input and output processing

### 2.3 Retrieval-Augmented Generation Security

RAG Security focuses on protecting systems that combine language models with external knowledge sources and retrieval mechanisms.

Key areas include:

- Knowledge base poisoning
- Document-level access control
- Retrieval manipulation
- Vector database security
- Cross-user data leakage
- Embedding security
- Unauthorized information retrieval

### 2.4 Agentic AI Security

Agentic AI Security focuses on systems that autonomously perform tasks, interact with external tools and access resources through defined permissions.

Key areas include:

- Tool calling security
- Excessive agency
- Agent hijacking
- Memory poisoning
- Indirect prompt injection
- Unauthorized tool execution
- Multi-agent security
- Model Context Protocol (MCP) security

### 2.5 AI Application Security

AI Application Security examines traditional application security vulnerabilities within systems that incorporate AI capabilities.

Key areas include:

- API security
- Authentication and authorization
- Broken access control
- Server-Side Request Forgery (SSRF)
- Cross-Site Scripting (XSS)
- SQL injection
- Insecure file processing
- Secrets management

## 3. AI System Architecture and Attack Surface

AI systems consist of multiple interconnected components. Each component introduces potential security risks and trust boundaries.

Common components include:

| Component | Security Considerations |
|---|---|
| Training Data | Data poisoning, data integrity and unauthorized access |
| AI Model | Model extraction, backdoors and adversarial manipulation |
| Inference Pipeline | Input manipulation, resource exhaustion and output risks |
| Application Layer | Authentication, authorization and input validation |
| APIs | Unauthorized access, excessive requests and information disclosure |
| Embedding Models | Embedding manipulation and privacy risks |
| Vector Databases | Access control, data isolation and retrieval security |
| External Tools | Unauthorized execution and excessive permissions |
| Agent Memory | Memory poisoning and cross-session data exposure |
| Monitoring Systems | Logging, anomaly detection and security visibility |

Understanding the attack surface is an essential step in AI security assessments.

Security testing should consider not only the AI model itself but also the surrounding infrastructure, application logic, data sources and external integrations.

## 4. AI Security vs. Traditional Cybersecurity

AI Security builds upon traditional cybersecurity principles while addressing risks specific to machine learning and generative AI systems.

| Traditional Cybersecurity | AI Security |
|---|---|
| Software vulnerabilities | Model and AI-specific vulnerabilities |
| SQL injection | Prompt injection |
| Authentication bypass | AI-assisted authorization abuse |
| Data manipulation | Training data poisoning |
| Application logic abuse | Agent behavior manipulation |
| Software supply chain attacks | Model and dataset supply chain attacks |
| Input validation | Adversarial input and prompt validation |
| Access control | Model, data and tool permission boundaries |

These domains are not mutually exclusive.

An AI-powered application can be vulnerable to traditional web vulnerabilities and AI-specific attacks simultaneously.

Therefore, comprehensive AI security assessments should combine application security testing, infrastructure security principles and AI-specific testing methodologies.

## 5. AI Threat Landscape

AI systems face threats throughout their lifecycle, from data collection and model development to deployment and runtime operation.

Threats can be categorized according to the targeted component and the stage at which the attack occurs.

### 5.1 Training-Time Attacks

Training-time attacks target the data, processes or artifacts involved in model development.

Examples:

- Data poisoning
- Backdoor attacks
- Training data manipulation
- Model supply chain compromise
- Malicious dataset injection

### 5.2 Inference-Time Attacks

Inference-time attacks target deployed models during their interaction with users or external systems.

Examples:

- Prompt injection
- Jailbreaking
- Adversarial inputs
- Sensitive information extraction
- Model denial of service
- Output manipulation

### 5.3 Integration-Time Attacks

Integration-time attacks target the components connecting AI models to applications, databases, APIs and external tools.

Examples:

- API authorization weaknesses
- RAG knowledge base poisoning
- Unauthorized tool execution
- Insecure plugin integration
- Cross-user data leakage
- MCP integration vulnerabilities

### 5.4 Supply Chain Attacks

AI supply chain attacks target the external resources and dependencies used to build and operate AI systems.

Potential targets include:

- Pretrained models
- Training datasets
- Third-party AI services
- Model repositories
- Open-source dependencies
- Model serving components
- External tools and integrations

## 6. AI Security Principles

Securing AI systems requires applying established cybersecurity principles while accounting for AI-specific risks.

### 6.1 Confidentiality

Ensuring that sensitive information is not disclosed to unauthorized users or systems.

Security considerations:

- Training data privacy
- Sensitive information protection
- Secure model access
- Conversation isolation
- Credential protection

### 6.2 Integrity

Ensuring that models, datasets, prompts and AI-generated outputs are not manipulated in unauthorized ways.

Security considerations:

- Model integrity verification
- Dataset validation
- Protection against data poisoning
- Secure model updates
- Trusted retrieval sources

### 6.3 Availability

Ensuring that AI systems remain accessible and operational under expected conditions.

Security considerations:

- Rate limiting
- Resource management
- Inference workload protection
- Denial-of-service prevention
- Service monitoring

### 6.4 Least Privilege

AI components, agents and integrated tools should receive only the permissions necessary to perform their intended functions.

### 6.5 Defense in Depth

AI security should rely on multiple complementary security controls rather than a single protective mechanism.

### 6.6 Secure by Design

Security requirements should be incorporated into AI architecture, development, deployment and maintenance processes.

## 7. AI Security Assessment Methodology

A structured assessment methodology helps identify vulnerabilities, evaluate their impact and validate security controls.

A typical assessment process includes:

1. **Scope Definition:** Identify the AI system, components, assets and assessment boundaries.
2. **Architecture Analysis:** Understand model architecture, data flows, APIs and integrations.
3. **Attack Surface Mapping:** Identify exposed components, trust boundaries and potential entry points.
4. **Threat Modeling:** Identify potential threats, attack scenarios and security weaknesses.
5. **Security Testing:** Conduct controlled tests against identified attack surfaces.
6. **Vulnerability Analysis:** Evaluate findings, exploitability and potential security impact.
7. **Mitigation:** Recommend and implement appropriate security controls.
8. **Validation:** Retest the system to determine whether the implemented controls effectively address the identified risks.
9. **Reporting:** Document findings, evidence, impact and remediation recommendations.

## 8. AI Security Frameworks and Standards

Several frameworks and standards provide structured approaches to identifying, assessing and managing AI security risks.

| Framework | Purpose |
|---|---|
| OWASP Top 10 for LLM Applications | Identifies major security risks in LLM applications |
| MITRE ATLAS | Provides a knowledge base of adversarial threats against AI systems |
| NIST AI Risk Management Framework | Provides guidance for managing AI-related risks |
| ISO/IEC 42001 | Establishes requirements for AI management systems |
| OWASP Machine Learning Security Top 10 | Describes security risks affecting machine learning systems |
| EU AI Act | Establishes regulatory requirements for AI systems within its scope |

These resources complement traditional security frameworks and provide additional guidance for AI-specific security assessments.

## 9. AI Security Tools and Research Resources

AI security professionals use specialized tools to evaluate models, identify vulnerabilities and assess defensive controls.

### Security Testing Tools

| Tool | Primary Use |
|---|---|
| Garak | LLM vulnerability scanning |
| Microsoft PyRIT | AI red teaming and adversarial testing |
| Promptfoo | LLM evaluation and security testing |
| Giskard | AI model testing and vulnerability assessment |
| Inspect AI | Model evaluation and security assessment |
| Adversarial Robustness Toolbox | Adversarial machine learning testing |

### Research Resources

- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST AI Risk Management Framework](https://airc.nist.gov/)
- [Hugging Face](https://huggingface.co/)
- [arXiv](https://arxiv.org/)
- [Google DeepMind Research](https://deepmind.google/research/)

## 10. Further Reading

Explore the following sections for more detailed technical research:

- [LLM Security](../02-LLM-Security/README.md)
- [RAG Security](../03-RAG-Security/README.md)
- [Agentic AI Security](../04-Agentic-AI-Security/README.md)
- [ML Security](../05-ML-Security/README.md)
- [AI Application Security](../06-AI-Application-Security/README.md)
- [AI Red Teaming](../07-AI-Red-Teaming/README.md)
- [AI Security Testing](../08-AI-Security-Testing/README.md)
- [AI Security Defense](../09-AI-Security-Defense/README.md)

## 11. Disclaimer

This documentation is intended for educational, research and defensive security purposes. Practical security testing should only be conducted in controlled environments or against systems for which explicit authorization has been obtained.
