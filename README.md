# Alaa M. Batais · Project Gallery

**English** · [العربية](README.ar.md)

Cybersecurity and web development projects. Click any image to enlarge it. The gallery shows interface screenshots and illustrations. Source code for team and client projects stays in private repositories.

[Security](#security) · [Bookings & events](#events) · [Research & experiments](#research) · [Student initiatives](#community)

## Security

### ABG: Agent Behavior Guard
*Team project · IS CyberNext 2026 finalist (one of 14 projects in the final)*

Does an AI agent have permission to do what a user asks? ABG is a security gateway that checks an agent's permissions before its requests run, and holds requests that need approval.

**My role:**
- Led the development and testing of the security gateway: request routing, agent registry, permission checks, and automated tests for the approval, suspension and agent-key flows.
- Packaged the demo with Docker Compose.

<details>
<summary>View the interface mock-up</summary>

![Design mock-up showing allow and approval-required decisions](agent-guard.png)

</details>

### Trustera
*Lead developer, team of 4 · SAIF 2026 finalist, Cybersecurity & Defense Technologies track*

How can an organization be sure its partners receive only the data they are allowed to? Trustera compares the fields a data-sharing policy allows with what a partner's API actually returns, records evidence of each violation and shows the differences visually.

**My role:** led development of the platform and website, the policy-vs-response scanner, and the evaluation and test suites.

![Trustera interface with sample data](trustera.jpg)

### Waqaa · وقاء
An interactive demo that shows how a user can review a suspicious message or link and understand why it was flagged before deciding what to do. Scan results and reports are an educational simulation.

![Waqaa home screen](waqaa.jpg)

### Smart Camera Security · Graduation project, King Saud University
*Team of 6*

We built a smart camera system on a Raspberry Pi, with a dashboard that shows the live stream and security alerts and manages encryption and multi-factor authentication.

**My role:**
- Proposed the project's solution and workflow.
- Wrote the security architecture, system interfaces and proposed-solution chapters.
- Ran the man-in-the-middle and sniffing tests, using Wireshark to compare network traffic before and after HTTPS was enabled.

Service discovery, RTSP and brute-force testing, VLAN isolation and the monitoring dashboard were team work.

**Test result:** login credentials appeared in plain text in HTTP traffic inside the lab. After HTTPS was enabled, they were no longer readable in the packets we captured.

[View the team repository on GitHub](https://github.com/KSU-Smart-Camera-Security/Protecting-Smart-Cameras-from-Cyberattack)

![Illustration of the camera protection concept](camera.png)

### Security Awareness Analytics
*Individual*

An Arabic analytics dashboard I built on my own for a security awareness initiative. It includes group filters, reach metrics, a group ranking and CSV reports, so organizers can compare how groups engaged with awareness activities. The demo uses synthetic data.

![Analytics dashboard with sample data](site-4.jpg)

### Incident Investigation
**Digital forensics · CYB 445**
I correlated evidence extracted from disk images with network traffic and system logs, then compiled the findings in a report that shows how the events connect. Tools: Autopsy and Wireshark.

![Illustration of disk examination and timeline correlation](investigation.png)

### Security Assessment
**Security assessment · University lab**
I reviewed the exposed services in an isolated training environment and documented the findings in the lab report.

![Illustration of service review and documented findings](assessment.png)

## Events

### Padel Mutanffas · بادل متنفس
*Individual*

A booking interface that allocates 112 seats across 28 matches on seven courts. The screenshot shows a local copy with sample data.

![Padel match selection interface](padel-preview.jpg)

### Closing Ceremony · Student Partnership Program
*Individual: designed and developed from scratch*

Three interfaces for attendees, the organizing team and the stage screen, so each side sees what it needs during the ceremony.

![Illustration of the ceremony interfaces](ceremony.png)

### Hospital Appointment System · Patient records
*Individual training project · King Fahad Medical City (KFMC) co-op training*

A training application built with ASP.NET Core MVC and Entity Framework Core. It lets the user add a patient record, review its details, update it and delete it. This is a training project, not a hospital production system.

![Illustration of the record management cycle](hospital.png)

## Research

### AI and Cybersecurity
**AI and threat detection · University research**
I studied how AI techniques help analyze security events and highlight the patterns that deserve an analyst's attention.

![Illustration of pattern analysis with AI](ai-security.png)

### Trustera Trace
**Digital footprint · Early study**
I researched data sources and privacy requirements for an Arabic and English assistant that explains to users the impact of their online activity. The work covered the idea and its requirements only.

![Illustration of digital footprint and privacy](trace.png)

### Marathon Ranking
**Race results ranking · Java** · *Individual*
I used object-oriented programming to organize runner records, calculate results and output a ranked list of participants.

![Illustration of race result ranking](marathon.png)

### Automatic Parking Gate
**Parking gate · Arduino simulation**
I connected virtual sensors to a servo motor to simulate a gate that opens when a vehicle is detected and closes after it passes.

![Illustration of a gate reacting to vehicles](parking.png)

## Community

Small websites I designed to support student initiatives. Click an image to view it full size.

### Announcement Booking
A program member picks an available day to publish an announcement through a short form. [Visit the site](https://hrspp.netlify.app/)

<a href="site-11.jpg"><img src="site-11.jpg" width="340" alt="Choosing an announcement date"></a>

### Shafrah Camp · معسكر شفرة
A registration form that shows each applicant the questions that fit their earlier answers.

<a href="site-10.jpg"><img src="site-10.jpg" width="340" alt="Shafrah camp registration interface"></a>

### Tiqanah Vibes · مجلس تِقانة
A mobile attendance page that collects basic attendance details in one step.

<a href="site-12.jpg"><img src="site-12.jpg" width="340" alt="Council attendance registration"></a>

### Tiqanah Q&A · صندوق تِقانة
A box for audience questions that lets each participant choose to show or hide their name.

<a href="site-13.jpg"><img src="site-13.jpg" width="340" alt="Question submission form"></a>

---

[Portfolio](https://alaa-batais.sooomabatais.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/alaa-batais/)
