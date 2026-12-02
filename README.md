# Entra Conditional Access Lab: break-glass account, report-only policies and sign-in log analysis

A hands-on lab in a personal Microsoft 365 trial tenant. I set up an emergency-access (break-glass) account, replaced security defaults with Conditional Access, built two policies in **report-only** mode, tested them with the **What If** tool, and then checked what the policies *would* have done to a real sign-in using the Entra **sign-in logs**.

The point of the lab: change identity controls without locking anyone out, and prove the effect before enforcing anything.

```mermaid
flowchart LR
    A[Break-glass account] --> B[Security defaults off]
    B --> C[CA01 + CA02 report-only]
    C --> D[What If tests]
    D --> E[Real sign-in]
    E --> F[Sign-in log: would it have blocked?]
```

## Environment

| Item | Detail |
|---|---|
| Tenant | Personal Microsoft 365 Business Premium trial (lab only) |
| Admin account | Day-to-day Global Administrator |
| Break-glass account | Cloud-only, unlicensed, Global Administrator, own MFA method |
| Test user | One standard user, used for the sign-in tests |
| Test sign-in | Browser on an unenrolled Windows laptop (not managed by Intune) |
| Tools | Entra admin center: Conditional Access, What If, Sign-in logs, Roles and administrators |

## 1. Emergency-access (break-glass) account

I created a dedicated emergency account before changing any policy, so there would always be a way back in if a policy locked everyone out.

- Cloud-only, on the tenant's `onmicrosoft.com` domain (no dependency on a custom domain or on-premises identity).
- **Unlicensed**, with the **Global Administrator** role assigned permanently.
- Its own MFA method registered, and the credentials stored in a password manager. It is not used for routine admin work.
- **Excluded from every Conditional Access policy I created.**

![Break-glass account created, unlicensed](screenshots/01-Break-Glass-User-Created-No-Licence-REDACTED.png)

The role assignment shows both the break-glass account and the normal admin account as Global Administrators, so losing either one does not lock me out of the tenant.

![Global Administrator assignments](screenshots/11-Global-Administrator-Assignments-Break-Glass-REDACTED.png)

## 2. Security defaults replaced by Conditional Access

Security defaults were **Enabled**. Conditional Access cannot be used alongside them, so I switched them off (reason given: planning to use Conditional Access).

| Before | After |
|---|---|
| ![Security defaults enabled](screenshots/02-Security-Defaults-Enabled-Before-REDACTED.png) | ![Security defaults disabled](screenshots/03-Security-Defaults-Disabled-After-REDACTED.png) |

**Side effect I did not expect.** When disabling, I ticked the option to replace security defaults by enabling Conditional Access policies. Entra then created **four Microsoft-managed policies, all switched On**: block legacy authentication, MFA for Azure management, MFA for all users, and MFA for admins. They sit alongside my own policies in the list below.

![Policy list: CA01 plus the four Microsoft-managed policies](screenshots/04-CA-Policies-List-CA01-Report-only-and-Microsoft-managed-REDACTED.png)

## 3. The two policies I built (report-only)

| Policy | Who | What | Grant control | State |
|---|---|---|---|---|
| **CA01** Require MFA, all users | All users, break-glass excluded | All resources | Require multifactor authentication | Report-only |
| **CA02** Require compliant device | One test user, break-glass excluded | All resources | Require device to be marked as compliant | Report-only |

CA02 was scoped to a single test user first. Entra pre-filled the device-platform condition so that Android, iOS, macOS and Linux are excluded, which means CA02 only evaluates **Windows** sign-ins.

![CA02 policy details](screenshots/05-CA02-Policy-Details-Report-only-REDACTED.png)

## 4. Testing with the What If tool

What If shows which policies would apply to a given user, app, client app and platform, without anyone signing in. I ran it for the test user, Exchange Online, browser client:

| Platform | Result |
|---|---|
| **Windows**: 3 policies apply (Microsoft's MFA for all users, CA01, CA02) | ![What If Windows](screenshots/06-What-If-Windows-3-Policies-Apply.png) |
| **iOS**: only 2 apply; CA02 does not | ![What If iOS](screenshots/07-What-If-iOS-2-Policies-Apply.png) |

The **Policies that will not apply** tab gives the reason for each. CA02 is listed with the reason **Device platform**; the other Microsoft policies are skipped for other reasons (Users and groups, Client app, Cloud apps). A policy only applies when user, app, client app and platform all match.

![iOS: CA02 not applied because of Device platform](screenshots/08-What-If-iOS-CA02-Not-Applied-Device-Platform.png)

## 5. A real sign-in, read from the sign-in logs

I signed in as the test user from a private browser window on a Windows laptop that is **not enrolled in Intune**, so it is an unmanaged device from the tenant's point of view. Because Microsoft's "MFA for all users" policy is enforced, the user was asked to register and use MFA (Microsoft Authenticator) before getting in.

The user's **Authentication methods** page confirms the registration: Microsoft Authenticator on a phone, set as the default sign-in method and used during the test.

![Test user's registered authentication method](screenshots/12-Test-User-Authentication-Methods-Authenticator-REDACTED.png)

In the sign-in log, the successful sign-in shows:

- **Authentication requirement: Multifactor authentication**, status **Success**.
- **Conditional Access tab (enforced policies):** Microsoft's MFA for all users = **Success**; the other three Microsoft policies = **Not applied**.
- **Report only tab:** CA01 = **Report-only: Success**; CA02 = **Report-only: Failure**.

![Report-only results](screenshots/09-SignIn-Log-Report-Only-CA01-Success-CA02-Failure-REDACTED.png)

![Conditional Access tab, enforced policies](screenshots/10-SignIn-Log-Conditional-Access-Tab-Enforced-Policies-REDACTED.png)

**What that tells me:** CA01 would let this user in (MFA satisfied). CA02 *would have blocked* this sign-in, because the laptop is not enrolled in Intune and so cannot be marked compliant. Report-only mode let me see that impact without locking the user out. Failed password attempts earlier in the same session show **Not applied** for Conditional Access, because they fail at the password step before any policy is evaluated.

## Limitations

- Both of my own policies are **report-only**. I did not switch either to On, so nothing in this lab enforces a block.
- CA02 only covers Windows and one test user, and I did not test a sign-in from an Intune-enrolled, compliant device (the sign-in test used an unenrolled laptop). The expected result for a compliant device would be a report-only success for CA02, but I have not shown that.
- The four Microsoft-managed policies overlap CA01 and are already enforced, so CA01's report-only result is less informative than CA02's.
- No alerting on break-glass sign-ins was configured (in a real tenant I would alert on every use).
- Privileged Identity Management and access reviews are out of scope (they need higher licences).

## What I learned

- Build the emergency account first, and exclude it from every policy.
- Report-only mode is how you test a Conditional Access change safely, and the sign-in log's **Report only** tab is where the answer is.
- What If tells you which policies *apply*; it does not know whether a device is compliant. The sign-in log tells you what actually happened.
- Disabling security defaults can create Microsoft-managed policies depending on the option chosen, so check the policy list afterwards.
- A policy applies only when user, app, client app and device platform all match.

---

*All screenshots are redacted with black boxes (names, email addresses, tenant ID, IP addresses). This is a lab tenant; no production data is involved.*
