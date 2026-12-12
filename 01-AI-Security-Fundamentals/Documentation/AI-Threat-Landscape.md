# AI Threat Landscape

## 1. Introduction

The AI threat landscape encompasses the threats, adversarial techniques, vulnerabilities and attack scenarios that target Artificial Intelligence systems throughout their lifecycle.

As AI technologies become integrated into applications, enterprise infrastructure, decision-making processes and autonomous systems, their attack surfaces expand beyond traditional software components.

Unlike conventional applications, AI systems introduce additional security challenges involving training data, model behavior, inference processes, prompts, embeddings, retrieval mechanisms and autonomous tool execution.

Threat actors may exploit weaknesses in these components to manipulate model outputs, extract sensitive information, compromise data integrity, disrupt services or gain unauthorized access to connected resources.

Understanding the AI threat landscape is essential for identifying potential attack scenarios, evaluating security risks and developing appropriate defensive strategies.

<img width="1774" height="887" alt="AI System Attack Surface Infographic" src="https://github.com/user-attachments/assets/653a3775-9705-4dbd-8d8b-12101fdc98b3" />

## 2. AI Threat Actors

AI systems may be targeted by different threat actors with varying motivations, capabilities and resources.

Understanding threat actors helps organizations identify potential attack objectives and establish appropriate security controls.

### 2.1 Cybercriminals

Cybercriminals target AI systems to obtain financial benefits, steal sensitive information or facilitate malicious activities.

Potential objectives include:

- Stealing proprietary AI models.
- Extracting sensitive information from AI applications.
- Abusing AI-powered services.
- Exploiting vulnerable AI integrations.
- Conducting automated fraud and social engineering.
- Disrupting AI services through resource exhaustion.

### 2.2 Malicious Insiders

Malicious insiders are individuals with legitimate access to an organization's AI systems who intentionally misuse their privileges.

Potential activities include:

- Unauthorized access to training datasets.
- Exfiltration of proprietary models.
- Manipulation of training data.
- Modification of model configurations.
- Abuse of privileged API access.
- Unauthorized disclosure of internal information.

### 2.3 Nation-State Actors

Nation-state actors may target AI systems for intelligence gathering, strategic advantage, espionage or disruption.

Potential objectives include:

- Intellectual property theft.
- AI research and model theft.
- Data exfiltration.
- Manipulation of AI-assisted decision-making.
- Compromise of AI supply chains.
- Disruption of critical AI-dependent services.

### 2.4 Competitors and Industrial Espionage Actors

Organizations or individuals may attempt to obtain proprietary AI technologies, datasets or intellectual property for competitive advantage.

Potential activities include:

- Model extraction.
- Unauthorized dataset acquisition.
- API-based model replication.
- Theft of proprietary algorithms.
- Access to confidential research.

### 2.5 Opportunistic Attackers

Opportunistic attackers target exposed or poorly configured AI services without necessarily having a specific organization or system in mind.

Their activities may include:

- Scanning publicly exposed AI endpoints.
- Exploiting insecure configurations.
- Abusing publicly accessible AI services.
- Testing known vulnerabilities.
- Attempting unauthorized access to exposed resources.

## 3. AI Attack Surface

The AI attack surface consists of all components, interfaces and interactions that may be targeted during an attack.

AI systems introduce additional attack surfaces beyond traditional application components.

<img width="1774" height="887" alt="AI System Attack Surface Infographic" src="https://github.com/user-attachments/assets/4200880e-723e-45ed-a19e-0f02c2c7e787" />

### 3.1 Data Layer

The data layer includes datasets used for training, fine-tuning, evaluation and retrieval.

Potential threats:

- Training data poisoning.
- Dataset manipulation.
- Unauthorized data access.
- Sensitive information exposure.
- Malicious document injection.
- Data integrity violations.

### 3.2 Model Layer

The model layer contains the AI model and its associated artifacts.

Potential threats:

- Model extraction.
- Model inversion.
- Membership inference.
- Backdoor attacks.
- Adversarial manipulation.
- Model tampering.
- Unauthorized model access.

### 3.3 Prompt and Input Layer

This layer handles user inputs, prompts and instructions provided to the model.

Potential threats:

- Direct prompt injection.
- Jailbreaking.
- Input manipulation.
- Context manipulation.
- Multimodal prompt injection.
- Instruction override.

### 3.4 Inference Layer

The inference layer processes inputs and generates model outputs.

Potential threats:

- Sensitive information disclosure.
- Resource exhaustion.
- Output manipulation.
- Model behavior manipulation.
- Inference-time adversarial attacks.

### 3.5 Application and API Layer

This layer connects AI models to user interfaces, backend services and external applications.

Potential threats:

- Broken authentication.
- Broken authorization.
- API abuse.
- SQL injection.
- Cross-Site Scripting (XSS).
- Server-Side Request Forgery (SSRF).
- Insecure output handling.
- Credential exposure.

### 3.6 Retrieval and Knowledge Layer

This layer includes document repositories, embedding models, retrieval systems and vector databases.

Potential threats:

- Knowledge base poisoning.
- Retrieval manipulation.
- Unauthorized document retrieval.
- Cross-tenant data leakage.
- Vector database access control weaknesses.
- Embedding manipulation.

### 3.7 Agent and Tool Layer

This layer includes AI agents, external tools, function calling mechanisms and integrated services.

Potential threats:

- Unauthorized tool execution.
- Excessive agency.
- Tool poisoning.
- Agent hijacking.
- Memory poisoning.
- Privilege escalation.
- Insecure external integrations.

### 3.8 Supply Chain Layer

The AI supply chain includes external models, datasets, libraries, dependencies and third-party services.

Potential threats:

- Malicious pretrained models.
- Compromised datasets.
- Vulnerable dependencies.
- Model repository compromise.
- Malicious model artifacts.
- Third-party service compromise.

## 4. AI Attack Categories

AI-related attacks can be classified according to their objectives, techniques and the components they target.

<img width="1774" height="887" alt="AI Attack Categories Infographic" src="https://github.com/user-attachments/assets/e2de661e-584c-4af9-be4e-18063ceabc0f" />

### 4.1 Adversarial Machine Learning Attacks

Adversarial machine learning attacks manipulate inputs, training data or model behavior to influence predictions and compromise model reliability.

Common techniques:

- Adversarial examples.
- Data poisoning.
- Model evasion.
- Model extraction.
- Membership inference.
- Model inversion.
- Backdoor attacks.

These attacks primarily target machine learning models and their associated data pipelines.

### 4.2 LLM-Specific Attacks

LLM-specific attacks exploit the behavior, instruction-following capabilities and application integrations of large language models.

Common techniques:

- Prompt injection.
- Indirect prompt injection.
- Jailbreaking.
- System prompt extraction.
- Sensitive information disclosure.
- Context manipulation.
- Denial of service.

These attacks may target the model directly or exploit weaknesses in the surrounding application.

### 4.3 RAG-Specific Attacks

RAG attacks target the interaction between language models and external knowledge sources.

Common techniques:

- Knowledge base poisoning.
- Malicious document injection.
- Retrieval manipulation.
- Unauthorized document retrieval.
- Cross-user data leakage.
- Embedding manipulation.

These attacks may compromise the integrity, confidentiality or reliability of retrieved information.

### 4.4 Agentic AI Attacks

Agentic AI attacks target systems that use autonomous or semi-autonomous agents to execute tasks and interact with external tools.

Common techniques:

- Tool calling abuse.
- Tool poisoning.
- Agent hijacking.
- Memory poisoning.
- Indirect prompt injection.
- Unauthorized tool execution.
- Excessive agency.

These attacks can have consequences beyond the model itself when agents possess permissions to interact with external systems.

### 4.5 Traditional Application Attacks Against AI Systems

AI-powered applications remain vulnerable to traditional application and infrastructure security weaknesses.

Examples:

- SQL injection.
- Cross-Site Scripting.
- Server-Side Request Forgery.
- Broken Access Control.
- Authentication bypass.
- Insecure deserialization.
- API vulnerabilities.
- Sensitive data exposure.

The presence of an AI model does not eliminate conventional application security risks.

## 5. Lifecycle-Based AI Threats

AI systems face different security threats depending on their lifecycle stage.

### 5.1 Data Collection and Preparation

This stage involves collecting, processing, cleaning and preparing datasets.

Potential threats:

- Unauthorized data collection.
- Data poisoning.
- Malicious dataset injection.
- Sensitive information inclusion.
- Data integrity manipulation.
- Dataset provenance issues.

### 5.2 Model Training and Fine-Tuning

During training and fine-tuning, models may be exposed to manipulated datasets, compromised dependencies or malicious training processes.

Potential threats:

- Training data poisoning.
- Backdoor insertion.
- Model tampering.
- Supply chain compromise.
- Unauthorized access to training resources.
- Model integrity violations.

### 5.3 Model Deployment

Deployment introduces risks related to model hosting, API exposure, configuration and integration.

Potential threats:

- Exposed model endpoints.
- Insecure API configurations.
- Weak authentication.
- Excessive permissions.
- Insecure model artifacts.
- Vulnerable dependencies.

### 5.4 Inference and Runtime

At runtime, AI systems process user inputs, retrieve information and generate outputs.

Potential threats:

- Prompt injection.
- Jailbreaking.
- Adversarial inputs.
- Sensitive information disclosure.
- Resource exhaustion.
- Unauthorized data access.
- Output manipulation.

### 5.5 Monitoring and Maintenance

AI systems require continuous monitoring, updates and security validation.

Potential threats:

- Undetected model manipulation.
- Insufficient security logging.
- Model drift affecting security controls.
- Insecure model updates.
- Persistent unauthorized access.
- Inadequate incident response.

## 6. Attack Objectives and Security Impacts

Threat actors may pursue different objectives depending on the targeted AI component and the capabilities of the system.

### 6.1 Confidentiality Violations

Confidentiality attacks aim to obtain information without authorization.

Examples:

- Training data extraction.
- Sensitive information disclosure.
- Model inversion.
- Membership inference.
- Unauthorized retrieval of private documents.
- API credential exposure.

Potential impact:

- Privacy violations.
- Intellectual property theft.
- Exposure of confidential information.
- Regulatory and compliance consequences.

### 6.2 Integrity Violations

Integrity attacks aim to manipulate data, models or outputs.

Examples:

- Data poisoning.
- Model tampering.
- Backdoor insertion.
- Retrieval manipulation.
- Prompt injection.
- Unauthorized model modifications.

Potential impact:

- Incorrect model predictions.
- Manipulated AI-generated content.
- Unreliable decision-making.
- Compromised business processes.

### 6.3 Availability Violations

Availability attacks aim to disrupt the operation of AI services.

Examples:

- Denial of service.
- Token exhaustion.
- Resource consumption attacks.
- Inference workload abuse.
- API flooding.

Potential impact:

- Service disruption.
- Increased operational costs.
- Reduced system performance.
- Unavailable AI services.

### 6.4 Unauthorized Actions

AI agents and integrated applications may introduce risks when models can execute tools or interact with external resources.

Examples:

- Unauthorized tool execution.
- Excessive agent permissions.
- Access control bypass.
- Unauthorized external API calls.
- Privilege escalation.

Potential impact:

- Unauthorized transactions.
- Data modification.
- Exposure of internal resources.
- Compromise of connected services.

## 7. Attack Vectors

An attack vector is the path or mechanism through which a threat actor attempts to compromise a system.

Common AI attack vectors include:

| Attack Vector | Description |
|---|---|
| User Input | Malicious prompts or manipulated user-provided content |
| External Documents | Malicious instructions embedded in retrieved documents |
| Training Datasets | Manipulated or malicious training samples |
| Model APIs | Exposed endpoints and insecure API implementations |
| Vector Databases | Weak access controls and unauthorized retrieval |
| External Tools | Malicious or insufficiently validated tool integrations |
| Model Repositories | Untrusted or compromised model artifacts |
| Third-Party Dependencies | Vulnerable or compromised software components |
| Multimodal Inputs | Malicious content embedded in images, audio or other supported formats |
| Agent Memory | Manipulated persistent information influencing future agent behavior |

Attack vectors should be analyzed in relation to the targeted asset, trust boundary and potential security impact.

## 8. AI Threat Classification

AI threats can be classified using several dimensions to support security analysis and risk assessment.

### 8.1 By Attack Timing

- Training-time attacks.
- Fine-tuning-time attacks.
- Deployment-time attacks.
- Inference-time attacks.
- Post-deployment attacks.

### 8.2 By Attacker Knowledge

**White-Box Attacks**

The threat actor has access to internal model information, such as architecture, parameters or gradients.

**Black-Box Attacks**

The threat actor interacts with the model through exposed interfaces without direct access to its internal implementation.

**Gray-Box Attacks**

The threat actor has partial knowledge of the model or its surrounding architecture.

### 8.3 By Attacker Access

- Remote attacks.
- Local attacks.
- API-based attacks.
- Insider-based attacks.
- Supply chain attacks.

### 8.4 By Security Objective

- Confidentiality attacks.
- Integrity attacks.
- Availability attacks.
- Unauthorized execution and access.
- Privacy attacks.

## 9. Threat Analysis and Risk Assessment

Identifying threats is only the first step in understanding AI security risks.

Organizations should evaluate potential attacks according to their likelihood, impact and the security controls already in place.

A basic risk assessment should consider:

### 9.1 Asset Identification

Identify the resources that require protection.

Examples:

- AI models.
- Training datasets.
- User information.
- System prompts.
- API credentials.
- Vector databases.
- Agent tools.
- Internal knowledge bases.

### 9.2 Threat Identification

Identify potential threat actors, attack vectors and attack scenarios.

### 9.3 Vulnerability Identification

Determine weaknesses that could enable the identified threats.

### 9.4 Impact Assessment

Evaluate the potential consequences for confidentiality, integrity and availability.

### 9.5 Risk Evaluation

Prioritize identified risks according to their likelihood, impact and organizational context.

### 9.6 Risk Mitigation

Define appropriate preventive, detective and corrective security controls.

## 10. AI Threat Landscape Mapping Frameworks

Several frameworks provide structured approaches to understanding and classifying AI-related threats.

### 10.1 MITRE ATLAS

MITRE ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems) is a knowledge base that documents adversarial tactics and techniques targeting AI-enabled systems.

It supports:

- AI threat identification.
- Adversarial technique classification.
- Attack scenario development.
- Threat modeling.
- Security assessment planning.

Official resource: https://atlas.mitre.org/

### 10.2 OWASP Top 10 for LLM Applications

OWASP provides a security-focused classification of common vulnerabilities affecting LLM applications.

It helps security professionals:

- Understand LLM-specific risks.
- Identify application-level weaknesses.
- Develop security test cases.
- Prioritize mitigations.
- Improve secure LLM application development.

Official resource: https://genai.owasp.org/

### 10.3 NIST AI Risk Management Framework

NIST AI RMF provides a structured approach to identifying, assessing and managing risks associated with AI systems.

Its core functions are:

- Govern.
- Map.
- Measure.
- Manage.

Official resource: https://airc.nist.gov/AI_RMF_Knowledge_Base/

These frameworks complement one another: MITRE ATLAS focuses on adversarial threats, OWASP highlights application vulnerabilities and NIST provides a broader risk management approach.

## 11. Defensive Considerations

Understanding the threat landscape helps organizations implement security controls that address different attack surfaces and attack objectives.

Important defensive considerations include:

- Implementing strong authentication and authorization.
- Applying least privilege to models, agents and integrated tools.
- Validating and monitoring input and output data.
- Protecting training datasets against unauthorized modification.
- Establishing document-level access controls in RAG systems.
- Isolating user sessions and sensitive information.
- Restricting agent tool permissions.
- Using sandboxing for potentially dangerous operations.
- Monitoring suspicious model interactions.
- Maintaining secure model and dependency supply chains.
- Conducting continuous security testing.
- Establishing incident response procedures for AI-related security events.

Security controls should be implemented in multiple layers because no single defensive mechanism can address every AI-related threat.

## 12. Further Reading

Explore the following documentation for more detailed technical analysis:

- [AI Security Overview](./AI-Security-Overview.md)
- [AI Attack Surface](./AI-Attack-Surface.md)
- [AI Security Lifecycle](./AI-Security-Lifecycle.md)
- [AI Threat Modeling](./AI-Threat-Modeling.md)
- [AI Security Principles](./AI-Security-Principles.md)
- [AI Security Assessment Methodology](./AI-Security-Assessment-Methodology.md)

## 13. References

- MITRE ATLAS: https://atlas.mitre.org/
- OWASP GenAI Security Project: https://genai.owasp.org/
- NIST AI Risk Management Framework: https://airc.nist.gov/AI_RMF_Knowledge_Base/
- NIST Adversarial Machine Learning: https://csrc.nist.gov/projects/ai
- Google Secure AI Framework (SAIF): https://saif.google/

## 14. Disclaimer

This documentation is intended for educational, research and defensive security purposes. Practical security testing should only be performed in controlled environments or against systems for which explicit authorization has been obtained.
