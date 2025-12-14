# Singapore Technical Compliance Checklist (PDPA Focus)

**Disclaimer**: This is a technical checklist for software developers to implement privacy-by-design features. It is NOT legal advice. Consult a qualified Singapore lawyer for legal compliance.

## Personal Data Protection Act (PDPA) Requirements

### 1. Consent Obligation
- [ ] **Cookie Banner**: Implement a clear consent banner for tracking cookies.
- [ ] **Sign-Up Forms**: clear check boxes for marketing consent (cannot be pre-checked).
- [ ] **Privacy Policy Link**: Must be visible on every page (footer).

### 2. Purpose Limitation Obligation
- [ ] **Data Collection**: Only collect data fields strictly necessary for the service (e.g., don't ask for NRIC unless required by law).

### 3. Access and Correction Obligation
- [ ] **User Dashboard**: Allow users to view their profile data.
- [ ] **Edit Profile**: Allow users to correct errors in their personal data.

### 4. Retention Limitation Obligation
- [ ] **Data Cleanup Script**: Implement a cron job or feature to anonymize/delete user accounts that have been inactive for X years (as per your policy) or upon request.

### 5. Protection Obligation
- [ ] **Encryption**: All data at rest (database) and in transit (HTTPS/TLS) must be encrypted.
- [ ] **Access Control**: Strict IAM roles for developers accessing the production database.

## Business Registration (ACRA)
- [ ] Once revenue generating, register as a Sole Proprietorship or Pte Ltd via BizFile+.
