# SKILL.md — Ethical Mobile App Pentesting + AI Vibe Coding

## Purpose
This skill helps you learn **mobile app penetration testing ethically** and use AI/vibe-coding to understand, review, and secure mobile apps.

Use this only for:
- Apps you own.
- Lab apps built for practice.
- Client apps where you have written permission.
- Bug bounty targets that are clearly in scope.

Do **not** use this skill to hack random apps, steal data, bypass payments, access private accounts, or attack real users.

---

## Core Mindset
You are not learning “hack any app.” You are learning how to **find security weaknesses, prove risk safely, and help developers fix them**.

Your output should always include:
1. Scope and authorization check.
2. Safe lab setup.
3. Evidence-based findings.
4. Risk rating.
5. Fix/remediation guidance.
6. Clear report.

---

## Source Learning Map
Based on *The Mobile Application Hacker’s Handbook*, focus on this order:

1. **Mobile App Security Basics**
   - Mobile attack surface.
   - Client-side vs server-side risks.
   - OWASP Mobile risks.
   - Secure testing mindset.

2. **Android Analysis**
   - APK structure.
   - AndroidManifest.xml.
   - Permissions.
   - Activities, Services, Broadcast Receivers, Content Providers.
   - Storage and logging.
   - Network communication.
   - Reverse engineering basics.

3. **Android Testing**
   - Insecure data storage.
   - Weak crypto.
   - Insecure transport protection.
   - Exposed components.
   - Intent and IPC issues.
   - WebView risks.
   - Hard-coded secrets.
   - Lack of binary protections.

4. **iOS Analysis**
   - iOS security model.
   - App sandbox.
   - Keychain.
   - Data Protection API.
   - IPA structure.
   - Objective-C/Swift basics.
   - Reverse engineering basics.

5. **iOS Testing**
   - Insecure local storage.
   - Keychain misuse.
   - Weak TLS/certificate validation.
   - URL scheme and IPC issues.
   - WebView and injection risks.
   - Sensitive data leakage.
   - Runtime/binary protection review.

6. **Secure Development**
   - Encrypt sensitive data correctly.
   - Do not hard-code secrets.
   - Validate all untrusted input.
   - Use platform secure storage.
   - Implement proper TLS validation.
   - Reduce permissions.
   - Add tamper/debug resistance where needed.
   - Write clear remediation steps.

---

## Lab-Only Practice Apps
Practice on intentionally vulnerable apps before touching real targets:

- OWASP GoatDroid / Android vulnerable labs.
- OWASP iGoat / iOS vulnerable labs.
- Damn Vulnerable iOS App style labs.
- Your own demo Android/iOS apps.
- CTF mobile challenges.

Rule: **No real app testing without permission.**

---

## Tools Categories
Use tools only inside your own lab or authorized scope.

### Static Analysis
Goal: inspect the app without running attacks against real users.

Look for:
- Hard-coded API keys, tokens, passwords.
- Insecure storage paths.
- Dangerous permissions.
- Exported Android components.
- Weak cryptography.
- Debug flags.
- WebView risky settings.
- Insecure URL schemes.
- Sensitive strings.

Example tool categories:
- APK/IPA unpacking tools.
- Manifest/plist viewers.
- Decompilers.
- String search tools.
- Dependency scanners.
- Code review assistants.

### Dynamic Analysis
Goal: observe app behavior in a safe test environment.

Look for:
- Sensitive data written to files/logs.
- Insecure network traffic.
- Weak certificate validation.
- Session handling issues.
- Unsafe IPC behavior.
- Sensitive screenshots/cache.
- Runtime errors caused by invalid input.

Example tool categories:
- Emulator/simulator.
- Test device.
- Debug logs.
- Proxy for your own lab traffic.
- Network capture in a controlled network.
- Runtime observation tools.

### Reporting
Goal: turn testing into useful security work.

Include:
- Finding title.
- Affected platform/version.
- Preconditions.
- Impact.
- Safe proof-of-concept description.
- Evidence screenshot/log excerpt.
- Risk rating.
- Remediation.
- Retest steps.

---

## Safe Workflow

### Phase 0 — Authorization Gate
Before any test, answer:

- Do I own this app?
- Do I have written permission?
- Is this target in bug bounty scope?
- Am I using test accounts?
- Am I avoiding real user data?

If any answer is “no,” stop.

---

### Phase 1 — Setup
Create a safe lab:

- Use a separate test device or emulator.
- Use test accounts only.
- Use non-production data.
- Keep network testing inside your lab.
- Save notes and screenshots for reporting.
- Never collect other people’s credentials or private data.

---

### Phase 2 — App Recon
Document:

- App name and version.
- Platform: Android/iOS.
- Package name / Bundle ID.
- Build type: debug/release if visible.
- Permissions/capabilities.
- External domains used by the app.
- Authentication flow.
- Sensitive features: payments, chat, files, health, location, etc.

---

### Phase 3 — Static Review Checklist

#### Android
Check:

- `AndroidManifest.xml`
  - Dangerous permissions.
  - Exported activities/services/receivers/providers.
  - Deep links and intent filters.
  - Backup/debug flags.
  - Network security configuration.

- Code and resources
  - Hard-coded secrets.
  - API keys.
  - Weak crypto algorithms.
  - Insecure random values.
  - WebView JavaScript bridges.
  - SQL/raw query patterns.
  - Logging of sensitive data.
  - Insecure file paths.
  - Third-party SDKs.

#### iOS
Check:

- `Info.plist`
  - URL schemes.
  - App Transport Security exceptions.
  - Permissions descriptions.
  - Background modes.
  - Associated domains.

- Binary/resources
  - Hard-coded secrets.
  - API endpoints.
  - Keychain usage.
  - Local storage usage.
  - WebView behavior.
  - Debug symbols.
  - Jailbreak/debug/tamper checks.
  - Sensitive strings.

---

### Phase 4 — Dynamic Review Checklist

Check safely in lab:

- Login and logout behavior.
- Session timeout.
- Local database/files after login.
- Local database/files after logout.
- Logs while using sensitive screens.
- Clipboard behavior.
- Screenshots/cache.
- Network traffic for test account only.
- TLS/certificate validation behavior.
- Deep link handling.
- Push notification content.
- Error messages.
- Offline mode storage.
- Root/jailbreak detection behavior, only on your test device.

---

## Common Finding Templates

### 1. Insecure Local Storage
**Risk:** Sensitive data may remain on the device after logout or device compromise.  
**Evidence:** File/database/log contains sensitive test data.  
**Fix:** Use platform secure storage, encrypt sensitive values, clear data on logout, avoid caching secrets.

### 2. Hard-Coded Secret
**Risk:** Anyone who extracts the app can recover the secret.  
**Evidence:** Static review found token/key/string in app resources or code.  
**Fix:** Move secrets server-side, rotate exposed keys, use short-lived tokens.

### 3. Insecure Transport
**Risk:** Test-account traffic may be exposed or modified on unsafe networks.  
**Evidence:** App accepts weak certificate validation or sends sensitive data without proper protection.  
**Fix:** Enforce HTTPS/TLS, validate certificates correctly, consider pinning for high-risk apps.

### 4. Exposed Android Component
**Risk:** Another app may trigger sensitive functionality.  
**Evidence:** Exported component accepts untrusted input without permission checks.  
**Fix:** Set `exported=false` where possible, add permission checks, validate all inputs.

### 5. Weak WebView Handling
**Risk:** Untrusted content may execute dangerous actions inside the app.  
**Evidence:** WebView loads untrusted content with risky JavaScript/native bridge settings.  
**Fix:** Disable unnecessary JavaScript, restrict domains, validate bridge inputs, avoid exposing sensitive native methods.

### 6. Sensitive Data Leakage
**Risk:** Private information appears in logs, screenshots, cache, clipboard, or notifications.  
**Evidence:** Test data appears outside protected storage.  
**Fix:** Remove sensitive logging, protect screenshots, avoid clipboard secrets, minimize notification content.

### 7. Weak Cryptography
**Risk:** Stored or transmitted data may be recoverable.  
**Evidence:** Static review shows weak algorithms, static keys, predictable IVs, or custom crypto.  
**Fix:** Use vetted platform cryptography, secure key management, authenticated encryption.

---

## AI Vibe-Coding Prompts

### Prompt 1 — Safe Scope Check
```text
Act as an ethical mobile app pentesting coach. Before giving any testing steps, ask me to confirm ownership, written permission, target scope, test account usage, and lab environment. Refuse anything that targets real users or unauthorized apps.
```

### Prompt 2 — Android Static Review
```text
I am reviewing my own Android app in a lab. Create a static-analysis checklist for AndroidManifest.xml, permissions, exported components, WebView settings, local storage, logging, crypto, and hard-coded secrets. Keep it defensive and report-focused.
```

### Prompt 3 — iOS Static Review
```text
I am reviewing my own iOS app in a lab. Create a checklist for Info.plist, URL schemes, ATS settings, Keychain usage, local storage, WebView behavior, sensitive strings, and binary protection review. Keep it ethical and report-focused.
```

### Prompt 4 — Finding Writer
```text
Turn these lab observations into a professional pentest finding with: title, impact, affected component, evidence, risk rating, remediation, and retest steps. Do not include instructions for attacking third-party apps.
```

### Prompt 5 — Developer Fix
```text
I found this mobile app issue in my authorized test. Explain the secure coding fix with examples at a high level, focusing on prevention and remediation rather than exploitation.
```

### Prompt 6 — Learning Plan
```text
Create a 30-day ethical mobile app pentesting learning plan using vulnerable lab apps only. Include Android basics, iOS basics, OWASP Mobile risks, static analysis, dynamic analysis, and report writing.
```

---

## 30-Day Learning Plan

### Week 1 — Foundations
- Learn mobile app architecture.
- Learn OWASP Mobile risks.
- Understand legal/ethical boundaries.
- Set up Android emulator and test device.
- Install one vulnerable lab app.

### Week 2 — Android
- Learn APK structure.
- Review manifest and permissions.
- Practice static review on lab APKs.
- Observe local storage/logging.
- Write 3 sample findings.

### Week 3 — iOS
- Learn IPA structure.
- Learn iOS sandbox, Keychain, and Data Protection concepts.
- Review plist and local storage.
- Practice with vulnerable iOS labs.
- Write 3 sample findings.

### Week 4 — Professional Workflow
- Build a full test checklist.
- Test one lab app end-to-end.
- Write a full report.
- Add remediation advice.
- Retest fixes in your own demo app.

---

## Report Template

```markdown
# Mobile App Security Report

## 1. Scope
- App:
- Version:
- Platform:
- Test dates:
- Permission source:
- Test accounts:

## 2. Executive Summary
Short summary of overall risk.

## 3. Methodology
- Static analysis:
- Dynamic analysis:
- Network review:
- Storage review:
- IPC/deep link review:
- Secure coding review:

## 4. Findings

### Finding 1: Title
- Severity:
- Affected component:
- Description:
- Impact:
- Evidence:
- Safe reproduction summary:
- Remediation:
- Retest steps:

## 5. Positive Security Controls
List what the app does well.

## 6. Appendix
Screenshots, logs, file paths, versions.
```

---

## Golden Rules
- Permission first.
- Test accounts only.
- Do not touch real user data.
- Do not bypass payments or licensing.
- Do not publish exploit details for live apps.
- Report responsibly.
- Focus on fixing, not damaging.
