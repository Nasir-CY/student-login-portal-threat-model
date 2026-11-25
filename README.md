# student-login-portal-threat-model
STRIDE threat model of a student login portal: DFD, risk register, ISO 27001 and NIST 800-53 mapping.
Halisans Technologies
Analyst: [Nasir Olayinka] · Status: Production security audit
Executive summary
This repository documents a security assessment of a proposed Student Login Portal. Students can register, log in, and view their own academic profiles. The assessment uses an OWASP Threat Dragon data flow diagram (DFD), STRIDE threat identification, a risk register, security control mapping, and a risk treatment plan.
Application scope
- External entity: Student using a web browser
- Three application processes: Student Registration, Student Login, View Student Profile
- Data store: Student Database containing student accounts, password hashes, and academic profile records
- Known communication: Student/browser ↔ application via HTTPS/TLS
- To confirm with developers: backend-to-database protocol, database hosting, session mechanism, and authorization enforcement
- Out of scope: administrator functions, profile data import, penetration testing, and live production systems
