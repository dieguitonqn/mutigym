# Context Map — propuesta
```mermaid
flowchart TD
 ORG[Organization] --> IAM
 IAM --> MEM[Member Management]
 MEM --> PLN[Training Planning]
 EXC[Exercise Catalog] --> PLN
 PLN --> TRN[Workout Tracking]
 MEM --> BOD[Body Assessment]
 MEM --> SUB[Membership Management]
 SUB <--> BIL[Billing and Payments]
 SUB <--> BKG[Scheduling and Booking]
 PLN --> NTF[Notifications]
 BKG --> NTF
 BIL --> NTF
 TRN --> REP[Reporting]
 BKG --> REP
 BIL --> REP
```
Flechas conceptuales de colaboración, no dependencias de paquetes definitivas. Auditoría y autorización transversales.
