# NEXCAMP – Week 1 Group Documentation

| Project Title: | Group: G-13<br>NEXCAMP – AI-Driven Campus Intelligence System |
| :--- | :--- |
| **Institute:** | Panjabrao Deshmukh Polytechnic, Amravati |
| **Department:** | Computer Engineering |
| **Milestone:** | Week 1 – Problem Identification and Project Planning |
| **Reporting Period:** | 15–24 December 2026 |
| **Group Members:** | Bharat Talekar, Arjun Choudhari, Kartik Ambhore |
| **Project Guide:** | Ku. S. S. Patil |

---

## 1. Individual Contribution – Bharat Talekar (Group Leader)

**Assigned responsibility:** Project brainstorming, comparison of ideas, and coordination of project selection.

### Work completed

- Reviewed common campus activities and considered difficulties that can arise when notices, attendance details, and student information are maintained in separate places.
- Brainstormed three possible project ideas:
  1. **NEXCAMP – AI-Driven Campus Intelligence System:** A role-based platform bringing selected campus information and services together.
  2. **AI-Powered Campus Helpdesk:** A helpdesk that answers common student and staff questions using approved college information.
  3. **Smart Academic Monitoring System:** A system that helps authorized staff review attendance and academic progress.
- Compared the ideas using practical considerations such as usefulness, initial development effort, technical feasibility, and scope for future expansion.
- Recommended NEXCAMP because it can be developed in stages and can bring multiple related campus functions into one platform.
- Coordinated the initial discussion of the project direction and identified points that require confirmation from the project guide.

### Initial comparison

| Project idea | Usefulness (1–5) | Ease of initial development (1–5) | Expansion potential (1–5) |
| :--- | :---: | :---: | :---: |
| NEXCAMP | 5 | 3 | 5 |
| AI-Powered Campus Helpdesk | 4 | 4 | 3 |
| Smart Academic Monitoring System | 4 | 3 | 4 |


## 2. Individual Contribution – Arjun Choudhari

**Assigned responsibility:** Real-world problem identification and preparation of the problem statement.

### Work completed

- Examined campus-related activities where students, faculty, and administrative staff may need to access or update information.
- Identified possible issues when notices, attendance records, and reports are maintained using separate manual records or disconnected digital tools.
- Considered how scattered information may make it harder to locate the latest update and may lead to repeated data entry.
- Identified the main stakeholder groups affected by the problem: students, faculty members, department heads, and college management.
- Prepared an initial problem statement for the proposed system.
- Noted that the team must validate these observations through discussion with students/staff or feedback from the guide before presenting them as confirmed problems at the institute.

### Initial problem statement

> Campus notices, attendance records, and reports may be maintained through separate manual records and unconnected digital tools. Students and staff may find it difficult to access current information, while repeated data entry can make record management less efficient. This situation needs to be verified at our institute. NEXCAMP proposes a role-based platform to bring selected campus information and services together.

### Outcome

A preliminary campus problem and a 4-line problem statement were prepared. Local validation is a next step; no institute-specific survey findings are claimed at this stage.


### Outcome

NEXCAMP was proposed as the preferred project. Discussed them with our guide, and picked the most practical one.


## 3. Individual Contribution – Kartik Ambhore

**Assigned responsibility:** Project goals, target users, proposed functions, scope, and limitations.

### Work completed

- Converted the proposed project idea into clear initial goals.
- Identified the main user groups and considered the information or functions each group may require.
- Defined a manageable first version so that the project can be developed within the available time and resources.
- Separated core functions from optional future features, particularly the AI-based campus helpdesk.
- Listed practical limitations involving data access, privacy, internet availability, accuracy, integration, and development resources.

### Proposed project goals

- Provide role-based access to relevant campus information.
- Make selected notices and attendance information available through one platform.
- Provide useful dashboards for authorized users.
- Protect personal information through suitable access controls.
- Explore an AI-based campus helpdesk using approved information, if feasible.

### Target users and expected use

| User | Proposed use |
| :--- | :--- |
| Students | View notices and their own attendance information. |
| Faculty | Record attendance and publish notices, subject to permissions. |
| HODs | Review department-level information and summaries. |
| College management | View institution-level summaries and reports. |
| Administrator | Manage user accounts, roles, and basic system settings; exact permissions to be finalized. |

### Initial scope

The first version is proposed as a web-based platform with sign-in, role-based access, notices, attendance records, and basic dashboards. An AI campus assistant may be considered as an optional feature after the core functions are assessed.

### Initial limitations

- The system depends on accurate data and authorized access to college information.
- Internet access may be required for normal use.
- Personal and academic information must be protected.
- AI responses, if added, may be incomplete or incorrect and should use approved sources.
- Integration with existing college systems may be limited by access and compatibility.
- The project must remain within the team's time, skills, and available resources.

### Outcome

Initial goals, users, scope, and limitations were documented to guide requirements analysis.


---

## 4. Consolidated Group Report

### 4.1 Project overview

NEXCAMP is proposed as an AI-Driven Campus Intelligence System. Its aim is to provide a common digital platform for selected campus information and services through role-based access.

### 4.2 Problem identified

Campus information may be spread across manual records, notice boards, messaging groups, and separate digital tools. This can make information harder to locate and may cause repeated work. The team will verify the actual situation at the institute before finalizing requirements.

### 4.3 Ideas considered and proposed selection

The group considered NEXCAMP, an AI-Powered Campus Helpdesk, and a Smart Academic Monitoring System. NEXCAMP was proposed because it offers a broader platform that can be implemented in manageable stages. Guide approval is pending confirmation.

### 4.4 Problem statement

> Campus notices, attendance records, and reports may be maintained through separate manual records and unconnected digital tools. Students and staff may find it difficult to access current information, while repeated data entry can make record management less efficient. This situation needs to be verified at our institute. NEXCAMP proposes a role-based platform to bring selected campus information and services together.

### 4.5 Goals

- Provide role-based access to relevant campus information.
- Make selected notices and attendance information available through one platform.
- Provide dashboards for authorized users.
- Protect personal information through access controls.
- Explore an AI helpdesk using approved information, if feasible.

### 4.6 Users and proposed functions

The proposed users are students, faculty, HODs, college management, and system administrators. Initial functions may include sign-in, role-based permissions, notices, attendance records, and basic dashboards. Exact permissions and data access will be finalized during requirements analysis.

### 4.7 System overview diagram

The diagram shows the main user groups and the proposed modules of the initial NEXCAMP platform.

```mermaid
flowchart TD
    S[Students] --> N[NEXCAMP Platform]
    F[Faculty] --> N
    H[HOD] --> N
    M[Management / Admin] --> N

    N --> A[Secure Sign-in and Role-Based Access]

    A --> B[Notices]
    A --> C[Attendance]
    A --> D[Dashboards]
    A --> E[Admin / Settings]

    style N fill:#1D3B63,color:#FFFFFF,stroke:#1D3B63
    style A fill:#E5F3EB,stroke:#286B50,color:#111111
    style B fill:#FFF8E5,stroke:#A66A19,color:#111111
    style C fill:#FFF8E5,stroke:#A66A19,color:#111111
    style D fill:#FFF8E5,stroke:#A66A19,color:#111111
    style E fill:#FFF8E5,stroke:#A66A19,color:#111111
```

### 4.8 Role-based access flowchart

This flow explains how a user is expected to access only the functions permitted for their role.

```mermaid
flowchart TD
    A([Start]) --> B[Open NEXCAMP]
    B --> C[Enter Login Details]
    C --> D{Validate Credentials}

    D -->|Invalid| E[Show Login Error]
    E -->|Retry| C

    D -->|Valid| F[Identify User Role]
    F --> G[Load Permitted Dashboard]
    G --> H[Access Allowed Modules]
    H --> I([End])

    style A fill:#E5F3EB,stroke:#286B50,color:#111111
    style I fill:#E5F3EB,stroke:#286B50,color:#111111
    style D fill:#FFF8E5,stroke:#A66A19,color:#111111
    style E fill:#FDECEC,stroke:#A12D2D,color:#111111
```

### 4.9 Proposed development workflow

This is the team's planned sequence of work. It is a planning flow, not a claim that development is complete.

```mermaid
flowchart TD
    A[Collect Requirements] --> B[Finalize Scope]
    B --> C[Design UI and Database]
    C --> D[Develop Core Modules]
    D --> E[Test and Fix Issues]
    E --> F[Review with Guide / Users]
    F --> G[Improve and Document]

    style A fill:#EAF1F8,stroke:#315A80,color:#111111
    style B fill:#EAF1F8,stroke:#315A80,color:#111111
    style C fill:#EAF1F8,stroke:#315A80,color:#111111
    style D fill:#EAF1F8,stroke:#315A80,color:#111111
    style E fill:#EAF1F8,stroke:#315A80,color:#111111
    style F fill:#EAF1F8,stroke:#315A80,color:#111111
    style G fill:#E5F3EB,stroke:#286B50,color:#111111
```

### 4.10 Scope and limitations

**In the initial scope:** web-based access, sign-in, role-based permissions, notices, attendance records, and basic dashboards.

**Possible future feature:** AI campus helpdesk based on approved college information.

**Not planned for the initial version:** fee payment, payroll, biometric or face-recognition attendance, IoT-based functions, replacement of a complete LMS or university examination system, and multi-college deployment.

The project depends on data accuracy, permissions, internet availability, privacy safeguards, compatibility with existing systems, and available development time. The technology stack and database are not finalized.

### 4.11 Team responsibilities

| Member | Main responsibility |
| :--- | :--- |
| Bharat Talekar | Brainstorm project ideas, compare options, coordinate project selection. |
| Arjun Choudhari | Identify the campus problem and prepare the problem statement. |
| Kartik Ambhore | Define goals, users, initial scope, and limitations. |

### 4.12 Week 1 status and next steps

- Three project ideas have been identified and compared.
- NEXCAMP has been proposed as the preferred idea.
- A preliminary problem statement, goals, users, scope, and limitations have been drafted.
- Guide discussion/approval and local validation of the problem are still to be confirmed.
- Next, the team should collect feedback from the guide and intended users, finalize requirements, and revise the scope accordingly.

---

## 5. References

- Moodle, **Moodle Learning Management System**, https://moodle.org/
- National Institute of Standards and Technology, **AI Risk Management Framework**, https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Foundation, **OWASP Top 10**, https://owasp.org/www-project-top-ten/
- UNESCO, **Artificial Intelligence in Education**, https://www.unesco.org/en/digital-education/artificial-intelligence
- EDUCAUSE, **Higher Education Technology and Digital Transformation Resources**, https://www.educause.edu/

