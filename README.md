# CST8913_Lab10
CloudMed Solutions Inc. – Zero Trust Azure Landing Zone Design
## 1. Company Overview
### Business Summary

CloudMed Solutions Inc. is a healthcare technology company providing secure cloud-based telemedicine and patient management services across Canada, the United States, and Europe.

Its flagship platform, MedConnect, enables:

- Secure telehealth consultations between doctors and patients
- Electronic Medical Record (EMR) management
- AI-driven health analytics
- Secure data sharing between healthcare providers

The platform handles highly sensitive patient data, making security and compliance critical.

### Why Zero Trust Architecture?

Healthcare systems are prime targets for cyberattacks due to sensitive medical information. Traditional perimeter security models are insufficient in cloud environments.

CloudMed adopts a Zero Trust model, which assumes:

- No user or system is automatically trusted
- Every access request must be verified
- Breaches are inevitable and must be contained

Zero Trust ensures continuous verification and minimizes risk exposure.

### Compliance and Operational Drivers

CloudMed must comply with:

**`HIPAA`** — Protection of healthcare data (USA)

**`GDPR`** — Privacy protection (Europe)

**`PIPEDA`** — Canadian data protection regulations

Operational goals include:

- Multi-region availability (Canada Central & West Europe)
- Secure workload isolation
- Centralized governance and monitoring
- Cost visibility and control

## 2. Governance and Identity
### Governance Model
#### Role-Based Access Control (RBAC)
| Role    | Permissions                                  |
| ------- | -------------------------------------------- |
| Admins  | Platform management & security configuration |
| DevOps  | Deploy and manage workloads                  |
| Finance | Cost monitoring and billing access           |


Access follows least privilege principles.

#### Azure Policy Implementation

Policies enforce organizational standards:

- Allowed regions: Canada Central, West Europe
- Mandatory resource tagging:
    - Environment
    - Owner
    - CostCenter
- Deny public IP creation
- Enforce encryption settings
  
#### Identity Security

CloudMed uses Azure Entra ID for centralized identity management.

Security controls include:

- Multi-Factor Authentication (MFA): this is highly recommended for more secure access.
- Conditional Access policies: with more conditions set, access will be narrow and more strict.
- Device compliance checks, this part would be handle by Azure intune, so that devices using to access are also managed.
- Risk-based sign-in evaluation
  
## 3. Network Architecture
#### Hub-and-Spoke Design

The landing zone uses a **Hub-and-Spoke topology** aligned with Zero Trust segmentation.

#### Hub VNet (Shared Services)

Contains centralized security and connectivity services:

- Azure Firewall
- Azure Bastion
- Private DNS Zones
- Log Analytics Workspace
- VPN/ExpressRoute Gateway

#### Spoke VNets (Workloads)

Each workload tier is isolated:

| Spoke      | Purpose               |
| ---------- | --------------------- |
| App Spoke  | Web & mobile frontend |
| API Spoke  | Backend services      |
| Data Spoke | Azure SQL & Storage   |

#### Network Isolation
- Subnet separation per tier
- Network Security Groups (NSGs)
- No direct internet exposure
- All traffic inspected via Firewall
  
#### East–West Traffic Control
- Spokes communicate through the Hub firewall only
- Private Endpoints used for PaaS services
- Public access disabled for databases

This prevents lateral movement during a breach.

## 4. Zero Trust Controls
### Verify Explicitly
- Azure Entra ID authentication
- MFA required for all users
- Conditional Access based on:
    - Location
    - Device compliance
    - Risk signals
### Least Privilege Access
- Minimal RBAC assignments
- Just-in-Time (JIT) admin access via Defender for Cloud
- Managed Identities for services
  
### Assume Breach

Security assumes attackers may already be inside.

Controls include:

- Network segmentation
- Encryption at rest and in transit
- Continuous logging
- Threat detection
  
### Design Examples
- Azure Bastion used instead of public VM access
- Private Link for Azure SQL access
- Policy denying public IP deployment
- Firewall inspection for all outbound traffic
- Centralized logging with Log Analytics

## 5. Monitoring, Compliance, and Cost
### Monitoring

CloudMed uses:

- Azure Monitor
- Log Analytics Workspace
- Microsoft Defender for Cloud

Capabilities:

- Threat detection
- Security posture monitoring
- Performance analytics
  
### Compliance Enforcement

Azure Policy ensures compliance by:

- Auditing configurations
- Blocking non-compliant resources
- Generating compliance reports
  
### Cost Management

Cost governance includes:

- Resource tagging strategy
- Azure Budgets and alerts
- Cost analysis dashboards

IT/Finance teams receive automated spending notifications, these are the alert set on min/max resource usage,
this is done based on tags that help to categorize and customize alerts.

## 6. Conceptual Landing Zone Diagram

### Zero Trust Labels

- Identity verification → Entra ID + MFA
- Network isolation → Hub-Spoke segmentation
- Data protection → Encryption + Private Link
- Monitoring → Defender + Log Analytics

## 7. Summary and Recommendations
### Design Rationale

This Zero Trust landing zone design provides:

- Strong identity-first security
- Segmented and controlled networking
- Regulatory compliance alignment
- Centralized governance and monitoring
- Scalable multi-region architecture

The architecture protects sensitive healthcare data while enabling secure global operations.
