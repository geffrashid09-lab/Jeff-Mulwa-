# Geoffrey Mutinda (Jeff Mulwa) — ICT Portfolio

I am Geoffrey Mutinda, also known as Jeff Mulwa, a Kenya-based Information Technology (IT) undergraduate at Mount Kenya University and an ICT trainee at Yatta Technical and Vocational College. I am developing practical skills in IT support, computer maintenance, networking and software development.

My approach is to learn by building: understand a problem, design a useful solution, implement it, test it and improve it through feedback.

## About me

- **Education:** Bachelor's Degree in Information Technology (IT) at Mount Kenya University (currently pursuing, 2026–present); currently undertaking training towards a Certificate in ICT at Yatta Technical and Vocational College (2026–present; certificate not yet awarded); KCSE at St. Michael Secondary School (2021–2024), mean grade C Plain
- **Scholarship:** My 2026 ICT training at Yatta Technical and Vocational College is supported through the KCB Tujiajiri Scholarship. This scholarship support is for my Yatta training, not my MKU degree.
- **Interests:** Full-stack development, backend engineering, database systems and technology for community development
- **Current focus:** JavaScript, SQL, PostgreSQL, authentication, API design, application security, testing and deployment
- **Location:** Nairobi, Kenya

## Skills and technologies

These reflect technologies and concepts I have used in coursework and practical projects. My experience is developing, and I continue to improve through implementation and testing.

- **IT support and hardware:** PC assembly, hardware troubleshooting, computer maintenance, Windows and application installation, antivirus installation, MS Office and basic user support
- **Networking:** LAN setup, IP addressing, network cabling and basic router configuration
- **Programming and web development:** HTML5, CSS3, JavaScript, React.js, Next.js and Django (practical exposure during the Swahilipot Technology Department attachment), Node.js (practical experience building Vercel serverless functions), Python (used to develop CLEARCALL), basic C and responsive layouts
- **Backend and data:** SQL, PostgreSQL, SQLite, Supabase backend architecture, database management, relational schema and migration planning, Supabase Auth, role-based access control (RBAC), Row Level Security (RLS), frontend/backend integration and REST API concepts
- **Application and video processing:** Streamlit (Python app framework), OpenCV (video/frame processing) and SHA-256 hashing (file-integrity verification)
- **Development environments and editors:** Windows, Ubuntu Linux through WSL, Visual Studio Code (VS Code), Windows Notepad and Docker Desktop (local development/container tooling)
- **Developer tools and deployment:** Git, GitHub, PowerShell, Supabase CLI, npm/npx, Vercel, custom-domain and DNS configuration guidance, domain connection and verification, deployment management, Render (static-site hosting and Git-connected deployments) and WordPress (website prototyping)
- **Workplace skills:** Typing, data entry, customer support, communication, teamwork and problem-solving

## Experience and practical ICT training

**ICT Trainee — Yatta Technical and Vocational College (2026–present; certificate not yet awarded)**

- Assembled and configured desktop computers for the college lab.
- Installed operating systems and applications.
- Provided basic technical support to students and staff.
- Practised network cabling and small LAN setups during class projects.

**Technology Department Attaché — Swahilipot Hub Foundation**

- Gained practical exposure to React.js, Next.js and Django through dynamic, user-focused web application development.
- Used Git and GitHub for version control, collaboration and project tracking.
- Assisted with software installation, networking, system maintenance, environment setup and technical troubleshooting.
- Applied problem-solving, communication, teamwork and time-management skills while contributing to Technology Department tasks.
- Also supported Swahilipot activities through LAN setup for the PIW, server cleaning and basic equipment maintenance, projector connections and Bolt brand-display support, and LED-screen status checks during the Blue Economy event and Swahili Cultural Festival.

**Student leadership**

- Served as class representative at Yatta Technical and Vocational College in 2026.
- Served as class representative at St. Michael Secondary School during 2021–2022.

## Selected projects

### 1. Thika FishLink

A community-focused fish marketplace and delivery-coordination platform being developed for Thika and the wider Kiambu County area. It aims to connect fish farmers, traders and customers through supplier applications, verified fish listings and order requests.

**Technology:** HTML, CSS, JavaScript, Supabase/PostgreSQL and Vercel.

**Current stage:** Development and controlled pilot preparation. End-to-end workflow verification, production release checks and onboarding of genuine suppliers remain before a wider pilot.

- [Project website](https://thika-fishlink.vercel.app)
- **Source code:** Private repository; access is not publicly listed.

### 2. Stellah’s Poultry Shop

A digital shop and business-management solution for a small poultry business in Thika. The project explores customer order requests, separate broiler and kienyeji batches, stock and sales records, delivery or collection workflows, and English/Kiswahili usability.

**Technology explored:** HTML, CSS, JavaScript, Node.js serverless functions on Vercel, API request handling, order validation, Supabase, authentication, database workflows and M-PESA Daraja sandbox testing.

**Current stage:** Ongoing development. Staff permissions, shared database-backed records, order validation and end-to-end operational testing still need completion. M-PESA work is sandbox/integration work and is not represented as live payment processing.

- [Project website](https://stellahs-poultry-shop.vercel.app)
- **Source code:** Private repository; access can be shared on request.

### 3. Yatta Technical and Vocational College — Student Website Prototype

A WordPress-based website prototype for Yatta Technical and Vocational College, using the institution name and motto, “Technology is the future,” as the foundation for a student-focused digital presence.

**Technology and experience:** WordPress content management and website prototyping.

**Current stage:** Prototype work; no public demo link is currently listed.

### 4. CLEARCALL — Football Decision Intelligence

An independent, research-first football incident assessment prototype focused initially on handball incidents. CLEARCALL organises match evidence and supports structured, human-reviewed assessments; it does not make or replace refereeing decisions.

**Phase 3 implementation:** A separate authenticated Streamlit workspace, owner/reviewer access controls, PostgreSQL row-level security, private evidence-storage lifecycle, trusted server-side SHA-256 verification, retry and audit handling, immutable evidence-object protections, and a 128 MiB upload limit. The hosted app passes its selected storage provider to the trusted Edge Function, which rejects provider mismatches before storage access or lifecycle changes. No automatic provider fallback is allowed.

**Validation completed:** 97 automated evidence-lifecycle tests passed, including the trusted Edge Function type-check and secret-resolution tests. All 11 PostgreSQL authorization tests passed, with all seven migrations applied in order. The disposable Local Supabase integration also passed with two temporary users, authentication, the trusted Edge Function, Storage HTTP, lifecycle/retry, revocation, RLS and the 128 MiB upload limit.

**Current stage:** Phase 3 remains in development. The Supabase integration path has been validated on an ephemeral local test stack, not a live hosted Supabase project. The R2 adapter and server-side verification path are implemented but have not been tested against a live Cloudflare R2 endpoint. The hosted application has not been deployed, and real-user or pilot readiness is not claimed.

**Technology:** Python, Streamlit, PostgreSQL, Supabase Auth and Storage, Edge Functions, S3-compatible R2 storage, OpenCV, SHA-256, GitHub Actions and automated integration testing.

**Source code:** Private development repository; access is not publicly listed. No public real-user demo is available.

### 5. SwahiliPot Connect — Institutional Attachment Portal

A collaborative institutional project developed with the SwahiliPot Connect owner, building on my earlier contribution in the Swahilipot Hub Foundation Technology Department. I worked directly with the owner through project planning and implementation, providing technical direction and hands-on collaboration, particularly on the backend and Supabase integration. I also guided the owner through custom-domain setup, DNS records, connecting the domain to Vercel, and deployment management. This was a shared effort, not a project I claim to have built independently.

The portal provides role-aware workspaces for institutional administrators, HR, department heads, supervisors, staff and attachées, with workflows for placement management, progress tracking, weekly reports, learning resources and messaging.

**Technology and applied skills:** React, Vite, TypeScript, Supabase backend architecture, PostgreSQL database management, schema and migration planning, Supabase Auth, role-based access control (RBAC), Row Level Security (RLS), Supabase Realtime, frontend integration, custom-domain and DNS configuration guidance, Vercel domain connection, deployment management, testing and GitHub Actions.

**Current stage:** Live production portal, with further institutional pilot-readiness checks ongoing. Remaining checks include reconciling the hosted migration ledger with repository migrations, administrator onboarding, browser-based acceptance testing and review of authentication, email, backup, MFA and privacy settings. A live deployment does not by itself mean every institutional workflow has passed acceptance.

- [Live portal](https://swahilipot-attachee-connect.vercel.app/)
- **Source code:** [Private collaborative repository](https://github.com/dulladollar254-ux/Swahilipot-Attachee-connect); access is restricted.

## 2026 development journey

My 2026 progress has moved across practical computer support and networking; responsive web applications for community and small-business needs; backend and database development; and Python-based research software involving video processing and evidence integrity. This reflects growing exposure to frontend development, backend logic, relational databases, deployment, access control and software testing.

### GitHub Wrapped 2026 snapshot

The GitHub Wrapped snapshot shared on 2 December 2026 reported **170 contributions**, **27 active days**, a **6-day longest streak** and **8 pull requests**. November was the strongest month, with **151 contributions**. These are point-in-time account activity metrics through December 2, not a measure of project quality or a final year-end total.


### Git Wrapped 2026 — ranking and activity snapshot

My Git Wrapped 2026 card for **@geffrashid09-lab** displays a **Top 50%** ranking. The same card reports **169 commits**, a **6-day streak**, **26 active days**, **November** as my best month and **Wednesday** as my best day. It also displays **Adventurer** as my power level.

The card's language panel reports **HTML 100%**. This is the language breakdown shown by that specific Wrapped snapshot; it should not be read as a complete account of every technology I have used or of activity in private repositories.

### Live GitShine profile

[View my live GitShine GitHub stats](https://gitshine.com/stats/geffrashid09-lab) · [View my 2026 GitHub Wrapped](https://gitshine.com/wrapped/geffrashid09-lab/2026)

[![Jeff Mulwa's GitHub stats on GitShine](https://gitshine.com/card/geffrashid09-lab)](https://gitshine.com/stats/geffrashid09-lab)

[![Jeff Mulwa's top GitHub languages](https://gitshine.com/card/geffrashid09-lab?layout=languages)](https://gitshine.com/stats/geffrashid09-lab)

GitShine refreshes current-year activity during the year. Its language breakdown is based on public, non-fork repositories, so it may not represent work in private repositories. Private contributions can appear only as an aggregate when the GitHub profile setting to show private contributions is enabled; private repository names and details are not displayed here.

## Achievements and learning

- **KCB Tujiajiri Scholarship (2026):** Supports my ICT Certificate training at Yatta Technical and Vocational College. KCB Foundation describes Tujiajiri as a vocational-skills and enterprise-development programme delivered through participating training institutions ([programme information](https://foundation.kcbgroup.com/programs/2jiajiri/)).
- **HudumaBox:** Entrepreneurship training certificate.
- **DigiKen:** Digital skills training certificate.
- **Swahilipot:** 2026 hackathon participation certificate.
- Built and deployed practical web application prototypes using GitHub and Vercel.
- Configured and maintained this portfolio as a Render Static Site connected to GitHub. The production service tracks the main branch, while this review version is deployed separately from the `portfolio/2026-developer-journey` branch.
- Practised relational database design, SQL migrations, authentication concepts, role-based permissions and Row Level Security.
- Built practical Node.js experience through Vercel serverless API functions for the Stellah’s Poultry Shop project, including request handling and order validation.

## Learning goals

I am continuing to build a strong foundation in programming, computer science, databases, backend development, API design, security, testing, deployment and system design. My longer-term goal is to grow into a capable full-stack developer with a backend engineering specialisation.

## Contact

- **Email:** [geffrashid09@gmail.com](mailto:geffrashid09@gmail.com)
- **GitHub:** [geffrashid09-lab](https://github.com/geffrashid09-lab)

Thank you for visiting my portfolio. I welcome constructive feedback, learning opportunities and collaboration on practical technology projects.

---

*Project statuses are kept honest and updated as implementation and testing progress.*
