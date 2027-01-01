# Microsoft 365 and SharePoint online implementation project.


**Project type:** *Microsoft 365 | Cloud Collaboration | Document Management | Digital Transformation.* 

**Organizational coverage:** *Seven departments across six field site office with country head quarter based in Addis Ababa Ethiopia as well as regional & global offices in Europe & USA.*

**Organization type:** *Humanitarian aid organization*

**Project roles:** *SharePoint site administrator on E3 and MS Global adminstrator on MS 365 Business Basic*

---

## 1. Project Background

Humanitarian aid organizations in Ethiopia operates from a central headquarters in the capital Addis Ababa and six field offices, implementing humanitarian programs/projects  supporting  vulnerable communities.

The organization has six depertiments that are organized into seven departments designating the Senior management team (SMT) as one separate department in this project. The six distinct departiments are  Programs, Finance, Human Resources and Administration, Logistics, Security, and IT. Each department generates, receives, manages, and shares significant amounts of organizational information and documents.

Managing information across headquarters and geographically distributed field offices has been creating  challenges, including:

- Fragmented document storage across individual computers.
- Communication chaos as email client is used by all users as a means of communication.
- Difficulty accessing organizational documents from different field locations.
- Inefficient document sharing and collaboration among departments.
- Lack of centralized document management and version control.
- Inconsistent document approval and review processes.
- Challenges maintaining information security and controlling access to confidential documents that include:
  - Procurment tracker
  - wharehouse items tracker
  - fleet dispatching
  - recruitment tracker
  - employee list, pipeline
- Difficulty preserving institutional knowledge when employees leave the organization.
- Difficulty/absense of evolving and dynamic executive and operational reporting system  for  senior management and operation teams

To address these challenges, the organization intends to implement **Microsoft 365e** as its centralized document management, intranet, and collaboration platform.

## 2. Project Purpose

The purpose of this project is to implement Microsoft SharePoint Online as a centralized organizational information management and collaboration platform aiming at the goal of balancing structure and simplicity consistent with:
- organizational structure
- department & sub-department configuration
- head quarter & field site offices configuration
- projects (Grants) and their life cycle.

The platform will provide departments and field offices with secure, structured, and controlled access to organizational documents, information, resources, and collaborative workspaces.

## 3. Project Objectives

The project aims to:

1. Establish a centralized SharePoint Online environment for organizational document management.
2. Create dedicated SharePoint sites for departments and sub departiments and field offices.
3. Facilitate secure document sharing and collaboration between headquarters and field offices.
4. Establish standardized document libraries, folders, metadata, and naming conventions.
5. Implement role-based access controls to protect confidential and sensitive information.
6. Introduce document versioning, workflows, and document lifecycle management.
7. Develop an organizational intranet under the global tenant for sharing announcements, policies, procedures, guidelines, and other institutional resources.
8. Improve information accessibility and organizational communication across all six field locations.
9. Strengthen institutional knowledge management and document retention.
10.Integrate SharePoint with Microsoft Teams, OneDrive, and other relevant Microsoft 365 services.

## 4. Organizational Structure and SharePoint Architecture

### 4.1 Organizational Structure

The fundamental organizational structure of the most majority Humanitarian aid organizations operating in Ethiopia is divided in to two major parts under the head of country mission also known as country director. These two parts are program (main function) and Operation (support function). While the subdepartment or function groups under the program unit varies (or uniquely depend on projects configuration), the operation unit part has predictable and consistence departmental configuration. The following picture shows universal model of the organizational structure of International Medical Corps-Ethiopia mission for which Microsoft 365 was implemented as digital transformation after Microsoft Enterprise license was donated. 

<img width="1266" height="594" alt="Screenshot 2026-12-29 023055" src="https://github.com/user-attachments/assets/7af2600b-7ed6-441f-8a6b-3fbf8be6c8b9" />


<!--- #Add actual -->


### 4.2 Proposed SharePoint Site Architecture

The proposed and implemented SharePoint site architecture was designed with flat +Hub SharePoint architecture as shown below .


```mermaid
flowchart TB
    A["Microsoft 365 Tenant"] --> B["SharePoint Online"]
    B --> C["Organization Intranet / Home Site"]

    C --> D["Program Hub"]
    C --> E["Corporate Services Hub"]
    C --> F["Logistics Hub"]
    C --> G["Field Operations Hub"]
    C --> H["IT Site"]
    C --> I["Security Site"]

    D --> D1["Grants Site"]
    D --> D2["MEAL Site"]
    D --> D3["Health Site"]
    D --> D4["WASH Site"]
    D --> D5["Nutrition Site"]
    D --> D6["GBV Site"]

    E --> E1["Finance Site"]
    E --> E2["HR Site"]
    E --> E3["Administration Site"]

    F --> F1["Procurement Site"]
    F --> F2["Warehouse Site"]
    F --> F3["Fleet Site"]

    G --> G1["Field Office 1"]
    G --> G2["Field Office 2"]
    G --> G3["Field Office 3"]
    G --> G4["Field Office 4"]
    G --> G5["Field Office 5"]
    G --> G6["Field Office 6"]

    classDef tenant fill:#183B63,color:#fff,stroke:#183B63
    classDef hub fill:#DCEBFA,color:#17365D,stroke:#4385C5
    classDef site fill:#E3F2E8,color:#174D2B,stroke:#55A36C
    class A,B,C tenant
    class D,E,F,G hub
    class D1,D2,D3,D4,D5,D6,E1,E2,E3,F1,F2,F3,G1,G2,G3,G4,G5,G6,H,I site

```
Pic: flat-Architecture approached used to organize and share resources on SharePoint online.
  
| SharePoint site | Main purpose |
|---|---|
| Organizational Intranet | Organization-wide communication and resources |
| Senior managment twam(SMT) | Leadership and management documents |
| Programs | Program management and technical documentation |
| Grants | Donor agreements, proposals and grant reporting |
| MEAL | Monitoring, evaluation, accountability and learning |
| Health | Health program documentation |
| WASH | WASH program documentation |
| Nutrition | Nutrition program documentation |
| GBV | Restricted protection and GBV documentation |
| Finance | Budgets, accounting and financial reports |
| HR & Administration | HR and administrative documentation |
| Logistics | Procurement, warehouse and fleet documentation |
| Security | Security plans, incident reporting and assessments |
| IT | IT policies, assets, systems and technical documentation |
| Field Offices 1–6 | Field-level operational documents and collaboration |



## 5. Project Scope

### 5.1 In-Scope Activities

The project will include:

- SharePoint Online tenant and environment assessment.
- SharePoint architecture and information architecture design.
- Creation and configuration of departmental SharePoint sites.
- Creation and configuration of six field-office sites.
- Development of the organizational intranet.
- Configuration of document libraries, folders, metadata and content types.
- User and group permissions configuration.
- Document versioning and retention configuration.
- Implementation of document approval workflows.
- Migration of existing organizational documents.
- Integration with Microsoft Teams and OneDrive.
- User training and capacity building.
- Documentation and handover to the IT department.

### 5.2 Out-of-Scope Activities

Unless separately approved, the following are excluded:

- Development of a completely customized enterprise application.
- Replacement of specialized humanitarian program management systems.
- Replacement of financial management and HR information systems.
- Development of a full beneficiary management or case management database.
- Migration of unrelated legacy applications.
- Extensive custom software development.

## 6. Major Project Components

| Component | Description |
|---|---|
| SharePoint environment setup | Configure SharePoint Online and administrative settings. |
| Organizational intranet | Create the central organizational communication portal. |
| Departmental sites | Establish department-specific collaboration environments. |
| Field-office sites | Establish secure workspaces for six field offices. |
| Document management | Configure document libraries, metadata and versioning. |
| Access management | Configure permissions and security groups. |
| Workflow automation | Implement document review and approval workflows using Power Automate. |
| Microsoft 365 integration | Integrate SharePoint with Teams, OneDrive and relevant services. |
| Data migration | Migrate existing documents and organizational resources. |
| Training | Train administrators, site owners and end users. |

## 7. Document Management and Information Architecture

A standardized document management structure will be developed across departments.

### 7.1 Example: Programs SharePoint Site

The Programs SharePoint site may contain the following areas:

```text
Programs (SharePoint Site)
│
├── Grants
│   ├── Donor Agreements
│   ├── Proposals
│   ├── Grant Budgets
│   └── Donor Reports
│
├── MEAL
│   ├── Assessments
│   ├── Monitoring Reports
│   ├── Evaluation Reports
│   ├── PDM Reports
│   └── Accountability and Learning
│
├── Health
│   ├── Health Assessments
│   ├── Activity Reports
│   └── Technical Guidelines
│
├── WASH
│   ├── WASH Assessments
│   ├── Implementation Reports
│   └── Technical Guidelines
│
├── Nutrition
│   ├── Nutrition Assessments
│   └── Program Reports
│
└── GBV
    └── Restricted Documentation
```

The same approach will be used for Finance, HR & Administration, Logistics, Security, and IT.

### 7.2 Document Classification

The organization should establish a document classification framework.

| Classification | Examples | Access |
|---|---|---|
| Public | Public organizational policies, publications | Public or all authorized users |
| Internal | General procedures, templates, guidelines | Organization staff |
| Confidential | Financial, HR and management documents | Authorized personnel |
| Highly restricted | GBV case records, sensitive security reports | Specifically authorized personnel |

Sensitive beneficiary information, survivor records and other highly confidential information must receive additional safeguards. SharePoint should not automatically become the storage location for identifiable case records unless the organization has approved an appropriate data protection and access-control design.

## 8. Security and Access Management

Security is a critical component because the organization operates across multiple geographical locations and manages sensitive humanitarian information.

The implementation will include:

- Microsoft Entra ID identity and access management.
- Multi-factor authentication (MFA).
- Role-based SharePoint permissions.
- Department-specific security groups.
- Field-office-specific access groups.
- Restricted access to sensitive documents.
- External sharing restrictions.
- Document version history.
- Audit logging and monitoring.
- Retention and information protection policies.
- Regular access reviews.

**Example:** A Finance employee should access authorized Finance documents without automatically receiving access to confidential HR or GBV documents.

Permissions should generally be assigned through Microsoft 365 or Entra ID security groups rather than individual users.

## 9. Implementation Methodology and Activities

The project will be implemented through the following phases.

| Phase | Key activities | Deliverables |
|---|---|---|
| 1. Assessment and planning | Requirements gathering, stakeholder consultations, existing document assessment | Requirements and assessment report |
| 2. Architecture design | Site structure, navigation, information architecture and permissions design | SharePoint architecture document |
| 3. Environment setup | Configure tenant settings, security and SharePoint environment | Configured SharePoint environment |
| 4. Site development | Create intranet, departmental and six field-office sites | Operational SharePoint sites |
| 5. Configuration | Document libraries, metadata, workflows and permissions | Configured document management system |
| 6. Data migration | Clean, organize and migrate existing documents | Migrated organizational documents |
| 7. Testing | Functional, security, access and user acceptance testing | Testing and acceptance reports |
| 8. Training | Train administrators, site owners and end users | Training materials and reports |
| 9. Deployment | Organization-wide rollout and support | Live SharePoint environment |
| 10. Handover | Technical documentation and operational handover | Handover and closure report |

## 10. Project Timeline

An indicative implementation timeline is 12 weeks.

| Phase | Indicative schedule |
|---|---|
| Assessment and planning | Weeks 1–2 |
| Architecture and design | Weeks 2–3 |
| Environment configuration | Weeks 3–4 |
| Site development | Weeks 4–6 |
| Workflows and security | Weeks 6–7 |
| Data migration | Weeks 7–9 |
| Testing and validation | Weeks 9–10 |
| Training and deployment | Weeks 10–11 |
| Handover and closure | Week 12 |

Some activities may overlap to improve implementation efficiency. The final schedule should be confirmed after requirements assessment.

## 11. Project Stakeholders and Responsibilities

| Stakeholder | Responsibilities |
|---|---|
| Country Director | Project sponsorship and strategic oversight |
| IT Department | Technical leadership and implementation |
| Department Heads | Requirements, approvals and departmental coordination |
| Field Office Managers | Field-office requirements and coordination |
| Departmental Site Owners | Content and access management |
| End Users | Platform utilization and feedback |
| HR Department | Staff communication and change management |
| Information Security / Data Protection Focal Point | Data protection and security oversight |
| External Microsoft 365 Consultant | Technical design and implementation support, if required |

## 12. Expected Project Deliverables

At the completion of the project, the organization should have:

1. A fully configured SharePoint Online environment.
2. A centralized organizational intranet.
3. Dedicated departmental SharePoint sites.
4. Six operational field-office SharePoint sites.
5. Standardized document libraries and information architecture.
6. Configured security groups and access permissions.
7. Document approval and review workflows.
8. Migrated and organized organizational documents.
9. Integration with Microsoft Teams and OneDrive.
10. User training and technical documentation.
11. SharePoint administration and governance guidelines.
12. Project testing, acceptance and handover reports.

## 13. Risks and Mitigation Measures

| Potential risk | Mitigation |
|---|---|
| Poor internet connectivity at field offices | Assess connectivity, optimize synchronization and provide appropriate offline working procedures. |
| Unauthorized access to confidential documents | Implement least-privilege access and periodic access reviews. |
| Resistance to adopting the platform | Conduct awareness sessions and practical user training. |
| Poor document organization | Establish document classification and naming standards. |
| Data migration errors | Perform data cleansing, pilot migration and validation. |
| Excessive permission complexity | Use structured security groups and centralized governance. |
| Data loss during migration | Maintain verified backups and migration rollback procedures. |
| Limited user adoption | Appoint departmental champions and monitor adoption. |
| Misconfiguration of external sharing | Apply tenant-wide sharing policies and site-level restrictions. |

## 14. Monitoring and Success Indicators

The project's success will be measured using the following proposed indicators.

| Indicator | Proposed target |
|---|---:|
| Departmental SharePoint sites established | 100% |
| Field-office sites established | 6 of 6 |
| Organizational intranet operational | 100% |
| Target documents migrated and validated | At least 95% |
| Target users trained | At least 90% |
| Critical security permissions tested | 100% |
| Document versioning configured | 100% |
| User acceptance testing completed | 100% |
| Departmental site owners appointed | 100% |

These are proposed targets and should be confirmed during project planning.

## 15. Sustainability and Post-Implementation Support

To ensure long-term sustainability, the organization will establish a SharePoint governance framework covering:

- SharePoint administration and ownership.
- Site creation and lifecycle management.
- Document classification and retention.
- User onboarding and offboarding.
- Permissions management.
- Document sharing and external access.
- Content review and archival.
- Regular security assessments.
- User support and continuous improvement.

The IT department will be responsible for technical administration, while departmental site owners will manage departmental content and access requests.

## 16. Expected Organizational Benefits

The implementation is expected to provide the following benefits.

### Improved Collaboration

Staff at headquarters and all six field offices will be able to collaborate and access authorized organizational documents.

### Centralized Information Management

Organizational documents will be maintained in structured and centrally managed repositories.

### Improved Document Control

Version history, document approval and access permissions will improve accountability and reduce document duplication.

### Enhanced Information Security

Sensitive organizational information will be protected through controlled access and appropriate security policies.

### Institutional Knowledge Preservation

Organizational policies, procedures, reports and historical documents will be retained in an organized environment.

### Improved Operational Efficiency

Staff will spend less time searching for information, requesting documents and manually sharing files.

### Better Organizational Communication

The intranet will provide a common platform for announcements, policies, guidelines and organizational updates.

## 17. Proposed Final Project Architecture

The recommended high-level architecture is:

```text
                   ORGANIZATIONAL USERS
             Headquarters + Six Field Offices
                            |
                            v
                    MICROSOFT ENTRA ID
              Identity | Authentication | MFA
                            |
                            v
                   SHAREPOINT ONLINE
             Organizational Intranet / Hub
                            |
          +-----------------+------------------+
          |                 |                  |
          v                 v                  v
   Departmental Sites  Field Office Sites  Shared Resources
          |                 |                  |
          +-----------------+------------------+
                            |
                            v
                    MICROSOFT 365
          +-----------------+------------------+
          |                 |                  |
          v                 v                  v
    Microsoft Teams      OneDrive        Power Automate
    Collaboration        Personal files  Workflows
```

Microsoft 365 cloud services and security policies support the entire environment.

## 18. Conclusion

The implementation of Microsoft SharePoint Online will establish a centralized and secure organizational information management platform that connects headquarters and six field offices.

Through the implementation of departmental collaboration sites, field-office workspaces, organizational intranet, document management, access controls, and automated workflows, the organization will improve information accessibility, operational efficiency, collaboration, and institutional knowledge management.

The project will contribute to the organization's broader digital transformation by establishing a standardized, scalable, and sustainable information management environment.

---

## Recommended Supporting Artifacts for an IT Portfolio

To demonstrate the technical and project-management aspects of this implementation, include the following supporting artifacts:

1. **SharePoint organizational site architecture diagram** — illustrates the intranet, departmental sites, and six field-office sites.
2. **SharePoint document library and permission structure diagram** — explains document organization, security groups, and access boundaries.
3. **Microsoft 365 integration and network architecture diagram** — illustrates how users, Microsoft Entra ID, SharePoint Online, Teams, OneDrive, and Power Automate work together.
4. **Document approval workflow diagram** — illustrates document submission, review, approval, and publication.
5. **Project implementation timeline** — presents the implementation phases and milestones.
6. **User acceptance testing checklist** — documents how the solution was tested and accepted.


