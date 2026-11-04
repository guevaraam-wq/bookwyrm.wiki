### Misuse Case 1: Steal User Session

**Primary Actor:** Attacker

**Goal:** Gain unauthorized access to another user's BookWyrm account by stealing or reusing their session token.

**Preconditions:**
- The victim has a BookWyrm account and is logged in.
- The attacker has a way to obtain or intercept the victim's session token.
- The stolen session is still valid.

**Attack Steps:**

1. The attacker attempts to obtain a valid session token belonging to another user.
2. The attacker uses the stolen token to send requests to BookWyrm.
3. The application checks whether the session is valid.
4. If the session is accepted, the attacker gains access to the victim's account.
5. The attacker attempts to view private account information or perform actions as the victim.

**Intervention Points and Security Controls:**

1. **During token theft:** Secure and HttpOnly cookies, HTTPS, and protection against cross-site scripting can reduce opportunities to steal session tokens.
2. **During session validation:** The application should validate session tokens and reject expired or invalid sessions.
3. **During sensitive actions:** Additional authentication checks can help prevent an attacker from making important account changes.

**Consequences:**

If successful, the attacker could impersonate the victim, access private information, or make unauthorized changes to the account.

If the security controls work, the attack may be prevented or its impact reduced.

**STRIDE Category:** Spoofing

**OWASP Top 10 Category:** A07:2021 – Identification and Authentication Failures
<img width="949" height="453" alt="image" src="https://github.com/user-attachments/assets/3dcadd19-0632-4691-b136-d7e87998cbdf" />


### Misuse Case 2: Modify Another User's Review

**Primary Actor:** Attacker

**Goal:** Change or delete another user's book review without permission.

**Preconditions:**
- The attacker has access to a BookWyrm account.
- Another user has already posted a book review.
- The attacker can attempt to submit an unauthorized request to modify that review.

**Attack Steps:**

1. The attacker logs into their own BookWyrm account.
2. The attacker finds a book review written by another user.
3. The attacker attempts to send a request to edit or delete that review.
4. The application processes the request and checks the user's permissions.
5. If the application does not properly verify ownership, the attacker could modify or delete the review.

**Intervention Points and Security Controls:**

1. **During the modification request:** The application should verify that the user is authenticated.
2. **During the ownership check:** The application should confirm that the review belongs to the user making the request.
3. **Before saving changes:** The application should reject unauthorized modifications and avoid updating the database.

**Consequences:**

If successful, the attacker could change or delete another user's review, damaging the accuracy and integrity of BookWyrm's information.

If the security controls work, the application rejects the unauthorized request and keeps the original review unchanged.

**STRIDE Category:** Tampering

**OWASP Top 10 Category:** A01:2021 – Broken Access Control

### Trust Boundary Explanation

The BookWyrm application has several trust boundaries where information moves between different parts of the system.

**1. User to Application**

Users send login information, book reviews, and reading history files through their browsers. The Django application is responsible for validating this input and checking sessions before processing protected requests.

**2. Unauthenticated to Authenticated Operations**

BookWyrm must check that users are logged in and have permission to perform certain actions. For example, a user should only be able to edit their own reviews. Authentication and authorization checks are the responsibility of the application.

**3. Application to Database**

BookWyrm stores user accounts, reviews, and reading information in its database. The application should check permissions before changing protected records. The database should also use restricted access credentials.

**4. Application to External Services**

BookWyrm retrieves book information from external services. Even when the service is legitimate, returned information should be treated as untrusted. The application's connector and validation logic are responsible for checking external data.

### Potential Missing Security Checks

The diagram identifies checks that need to be verified in the actual code, including review ownership validation, session handling, and validation of imported or externally retrieved data. These are potential gaps to investigate, not confirmed vulnerabilities.

### Problematic Trust Assumption

One dangerous assumption would be that information coming from the database or an external book service is automatically safe. BookWyrm should not trust data simply because it comes from another system or an internal component.

<img width="1329" height="340" alt="image" src="https://github.com/user-attachments/assets/68e764f4-7e45-4362-8567-5cc05b526ebd" />


### Threat 1: Account Impersonation Through Login

**Asset:** User accounts and passwords

**STRIDE Category:** Spoofing

**OWASP Top 10 Category:** A07:2021 – Identification and Authentication Failures

**Threat Description:**

An attacker could attempt to impersonate another BookWyrm user by using stolen login credentials or a stolen session token. If successful, the attacker could access the victim's account without permission.

**Likelihood:** Medium

An attacker could attempt to obtain credentials through phishing, password reuse, or other methods. However, successfully accessing an account would require valid credentials or an exploitable authentication weakness.

**Impact:** High

An attacker could access private account information, change account settings, or perform actions while pretending to be another user.

**Risk Score:** 6 (Medium likelihood × High impact)

**Architectural Mitigation:**

The Django authentication and session-handling layer should verify user identities and reject invalid sessions. Protected views should require authentication, and sensitive operations should verify authorization.

Relevant components to inspect include BookWyrm's authentication views, Django session configuration, and permission checks.

**Trust Boundary:** User to Application and Unauthenticated to Authenticated Operations (Crossings 1 and 3).

**Security Control:** Authentication checks, secure session cookies, and authorization checks for protected actions.


### Threat 2: Unauthorized Modification of Book Reviews

**Asset:** Book reviews

**STRIDE Category:** Tampering

**OWASP Top 10 Category:** A01:2021 – Broken Access Control

**Threat Description:**

An attacker could attempt to change or delete another user's book review without permission. If BookWyrm does not properly verify ownership, an attacker might be able to modify reviews that do not belong to them.

**Likelihood:** Medium

An attacker could attempt to manipulate requests to edit or delete another user's review. However, the attack would only succeed if the application has a weakness in its authorization checks.

**Impact:** High

Unauthorized changes could damage the integrity of book reviews, spread false information, or delete content created by legitimate users.

**Risk Score:** 6 (Medium likelihood × High impact)

**Architectural Mitigation:**

The Django view responsible for editing or deleting reviews should verify that the authenticated user owns the review before allowing changes.

The authorization check should happen in the application layer before any database update. Requests from unauthorized users should be rejected.

Relevant components to inspect include BookWyrm's review-handling views and review models.

**Trust Boundary:** Unauthenticated to Authenticated Operations and Application to Database (Crossings 3 and 2).

**Security Control:** Server-side review ownership checks and authorization before database modifications.


### Threat 3: Database Overload Through Reading History Imports

**Asset:** BookWyrm database

**STRIDE Category:** Denial of Service (DoS)

**OWASP Top 10 Category:** A04:2021 – Insecure Design

**Threat Description:**

An attacker could attempt to overload BookWyrm by uploading extremely large reading history files or repeatedly submitting import requests. If the application does not properly limit these requests, it could consume excessive server and database resources.

**Likelihood:** Medium

Reading history imports are a normal BookWyrm feature. An attacker could attempt to abuse this feature by submitting unusually large files or many requests. The attack would depend on insufficient resource limits.

**Impact:** High

Excessive import processing could slow down the application, overload the database, or prevent legitimate users from accessing BookWyrm.

**Risk Score:** 6 (Medium likelihood × High impact)

**Architectural Mitigation:**

The import-handling layer should enforce file size limits, validate uploaded files, and restrict the number of imports a user can submit within a certain period.

The application should also limit background processing and database resource usage to prevent a single import from overwhelming the system.

**Relevant File:** `bookwyrm/views/imports/import_data.py`

**Trust Boundary:** User to Application and Application to Database (Crossings 1 and 2).

**Security Controls:** File size validation, rate limiting, and import processing limits.

**Expected Result:**

Oversized or excessive import requests should be rejected or limited before they consume significant application or database resources.


### Security Bug 1: Server-Side Request Forgery (SSRF)

**CVE:** CVE-2022-23644

**Affected Versions:** BookWyrm versions before 0.3.0

**Severity:** High (CVSS 8.8)

**OWASP Top 10:** A10:2021 – Server-Side Request Forgery (SSRF)

**What Was the Bug?**

BookWyrm had a security vulnerability in its book cover loading feature. A logged-in attacker could provide a URL that caused the BookWyrm server to send requests to unintended destinations.

**Root Cause:**

The application did not sufficiently restrict the URLs used to retrieve book covers. This meant user-controlled input could influence where the server sent requests.

**How Was It Fixed?**

The vulnerability was patched in BookWyrm version 0.3.0. Administrators were advised to upgrade to this version or later.

**Was the Fix Structural or Narrow?**

The published advisory confirms that the vulnerable feature was patched, but it does not provide enough detail to determine whether the fix addressed all similar URL-fetching paths or only the affected functionality. Reviewing the patch would be necessary to classify it confidently.

**Why Does This Matter?**

An attacker could potentially use the vulnerable server to access internal services or send unintended requests to other systems. This could expose sensitive information or affect the security of the server.

**Source:** https://github.com/bookwyrm-social/bookwyrm/security/advisories/GHSA-5m7g-66h6-5cvq


### Security Bug 2: Tabnabbing Vulnerability

**CVE:** CVE-2022-35953

**Affected Versions:** BookWyrm versions before 0.4.5

**Severity:** High (CVSS 7.1 according to GitHub's published score)

**OWASP Top 10 Category:** A04:2021 – Insecure Design (proposed mapping)

**What Was the Bug?**

Some links in BookWyrm were vulnerable to tabnabbing, a type of phishing attack. An attacker could potentially redirect a user to a malicious website through vulnerable links.

**Root Cause:**

The vulnerability involved unsafe link or redirect behavior that could allow users to be directed to untrusted websites. The published vulnerability record classifies this as CWE-601, URL Redirection to Untrusted Site.

**How Was It Fixed?**

BookWyrm patched the vulnerability in version 0.4.5. Updating to this version or later addresses the documented issue.

**Was the Fix Structural or Narrow?**

The vulnerability record confirms the patch but does not establish whether the developers fixed all similar links or only the affected locations. The actual code changes would need to be reviewed to determine whether the fix was structural or narrow.

**Why Does This Matter?**

A user might believe they are still interacting with a trusted BookWyrm page when they have actually been redirected to a malicious website. This could expose them to phishing attempts or credential theft.

**Source:** https://github.com/bookwyrm-social/bookwyrm/security/advisories/GHSA-xq42-mq5w-m24x


## Part 6: Software Supply Chain Analysis

### 1. Software Bill of Materials (SBOM)

I used Syft to generate a Software Bill of Materials for my BookWyrm Docker image. The SBOM identifies the packages and dependencies included in the application.

The Docker SBOM contained 4,239 components, including operating-system packages, Python libraries, and files. I identified 157 unique Python package names in the scan.

I saved the results in `docs/sbom-docker.json`.

### 2. Vulnerability Scan

I used Grype to scan the SBOM for known security vulnerabilities. The scan reported 185 vulnerability matches with available fixes.

The scan found vulnerabilities in several dependencies, including Django, Pillow, aiohttp, and mistune.

I saved the results in `docs/vulnerability-scan.json`.

### 3. Selected Vulnerability

**Dependency:** aiohttp

**Installed version:** 3.14.3

**Security advisory:** GHSA-2g87-pp6c-29x5

**Severity:** High according to Grype; Moderate according to the official advisory

**Fixed version:** 3.14.4

**OWASP category:** A06:2021 – Vulnerable and Outdated Components

The vulnerability involves excessive memory or CPU usage caused by specially crafted requests. This could allow an attacker to exhaust server resources and cause a denial of service.

The main security concern is availability. Confidentiality and integrity are not directly identified as impacts in the advisory.

### 4. How BookWyrm Uses This Dependency

BookWyrm uses aiohttp to communicate with external services.

I found the following examples:

- `bookwyrm/connectors/connector_manager.py:38` creates an aiohttp client session.
- `bookwyrm/connectors/abstract_connector.py:102` sends HTTP GET requests.
- `bookwyrm/connectors/abstract_connector.py:117` processes JSON responses.
- `bookwyrm/models/activitypub_mixin.py:580` sends HTTP POST requests.

This confirms that BookWyrm uses the dependency in its application code.

However, I could not confirm that the specific vulnerable functionality is reachable through these operations. The vulnerability is confirmed at the dependency level, but application-level exploitability remains uncertain.

### 5. Recommended Security Improvement

I recommend upgrading aiohttp from version 3.14.3 to version 3.14.4 or a newer compatible patched release.

After upgrading, developers should run the automated tests, verify that external book searches and ActivityPub communication still work, rebuild the Docker image, and scan the dependencies again.

The upgrade should require relatively little development effort, although testing is necessary to ensure compatibility.

Regular dependency scanning would also help BookWyrm identify vulnerable packages earlier.

### 6. Supply Chain Risks and Limitations

BookWyrm depends on many third-party libraries. Vulnerabilities in these libraries can introduce security risks even when BookWyrm's own code is functioning correctly.

The SBOM shows which dependencies are included in the Docker image, but it does not prove that every reported vulnerability can be exploited.

Using Syft and Grype regularly, reviewing security advisories, and keeping dependencies updated would improve software supply chain security.

### Direct Dependencies vs. SBOM Components

I examined BookWyrm's `pyproject.toml` file to identify its declared dependencies.

BookWyrm declares 42 main application dependencies, along with 3 explicitly constrained indirect dependencies and 16 development dependencies. This gives a total of 61 declared dependency entries.

The Docker SBOM generated using Syft contains 4,239 components.

The SBOM contains significantly more components because it includes transitive dependencies, operating-system packages, and files included in the Docker image, rather than only the dependencies explicitly listed by the project.

### Release Provenance and Build Integrity

I examined `.github/workflows/container.yml` to see how BookWyrm builds and publishes its container images.

The workflow uses GitHub Actions and a reusable Docker build workflow. It includes the following settings:

```yaml
sbom: true
sign: false
```

This shows that SBOM generation is enabled, but container image signing is disabled.

The workflow also grants `id-token: write` permission, which can support signing attestations using GitHub OIDC. However, this permission alone does not confirm that signed build attestations are being published.

Based on the workflow configuration, I could not establish that someone downloading a BookWyrm release image could cryptographically verify that it was built from the claimed source commit.

**OWASP Category:** A08:2021 – Software and Data Integrity Failures.

**Recommended Improvement:**

I recommend enabling container image signing and publishing verifiable build provenance attestations during releases. This would allow users to verify the origin of published images and help detect unauthorized modifications.

The main cost to maintainers would be configuring and maintaining the signing process, managing permissions, and ensuring that the release workflow continues to work correctly.

This would improve the security of BookWyrm's software supply chain.

### References

- [[aiohttp Security Advisory GHSA-2g87-pp6c-29x5](https://github.com/aio-libs/aiohttp/security/advisories/GHSA-2g87-pp6c-29x5)](https://github.com/aio-libs/aiohttp/security/advisories/GHSA-2g87-pp6c-29x5)
- [[OWASP A06:2021 – Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)
- [[Syft](https://github.com/anchore/syft)](https://github.com/anchore/syft)
- [[Grype](https://github.com/anchore/grype)](https://github.com/anchore/grype)


## Part 7: Implement a Security Control

### Security Issue

BookWyrm's login system did not enforce a limit on repeated failed login attempts. This could allow an attacker to repeatedly guess passwords and potentially gain unauthorized access to a user's account.

### Security Control Implemented

I implemented login rate limiting using Django's cache system.

The system now:

- Allows five failed login attempts per IP address within five minutes.
- Returns HTTP 429 when the limit is exceeded.
- Temporarily blocks additional login attempts, even if the correct password is entered.
- Resets the failed-attempt counter after successful authentication.
- Preserves existing login features, including two-factor authentication and password reset redirects.

### Testing

Before implementing the security control, I created a test that attempted to log in after five incorrect passwords.

The test failed because BookWyrm returned HTTP 302 instead of the expected HTTP 429.

After implementing the security control, Codex reported that all 15 login tests passed.

The tests covered blocking repeated attempts, expiration of the blocking period, resetting the counter, and handling different IP addresses.

### Limitations

Because the rate limit is based on IP addresses, multiple users sharing the same IP address could be temporarily blocked. Attackers using different IP addresses could also avoid the limit. Reverse-proxy configuration must preserve the correct client IP address for the protection to work as intended.

### GitHub Commit

[[A5-Fix: Rate limit failed login attempts](https://github.com/guevaraam-wq/bookwyrm/commit/056ab0d74)](https://github.com/guevaraam-wq/bookwyrm/commit/056ab0d74)

This security control helps reduce the risk of brute-force password attacks against BookWyrm.



### Before and After: Login Rate Limiting

**File:** `bookwyrm/views/landing/login.py`

**Before the fix (original lines 39–49):**

```python
login_form = forms.LoginForm(request.POST)
username = login_form.infer_username()
password = login_form.data.get("password")
user = authenticate(request, username=username, password=password)

if user is not None:
```

Previously, BookWyrm authenticated login attempts without checking how many times an IP address had entered an incorrect password.

**After the fix (new lines 41–47):**

```python
cache_key = f"login-failures:{request.META.get('REMOTE_ADDR', '')}"
if cache.get(cache_key, 0) >= 5:
    return HttpResponse(
        "Too many login attempts. Please try again later.", status=429
    )
```

The login view now checks how many failed attempts came from the same IP address. After five failures, additional attempts return HTTP 429.

**After the fix (new line 57):**

```python
cache.delete(cache_key)
```

When authentication succeeds, the system clears the failed-attempt counter.

**After the fix (new lines 100–107):**

```python
# Keep a five-minute window starting with the first failed attempt.
if not cache.add(cache_key, 1, timeout=300):
    try:
        cache.incr(cache_key)
    except ValueError:
        cache.add(cache_key, 1, timeout=300)
```

When authentication fails, the system records the attempt in Django's cache. The counter expires after five minutes.

### Why This Control Belongs in the Login View

The login view handles incoming authentication requests, making it the appropriate place to check failed login attempts before calling Django's authentication system.

This control helps mitigate the account impersonation threat identified in Part 4 of my threat model.

### Test Results

Before implementation, the new rate-limiting test failed because the sixth attempt returned HTTP 302 instead of HTTP 429.

After implementation, all 15 login tests passed, as reported by Codex.

**Test command:**

```bash
./bw-dev dev pytest bookwyrm/tests/views/landing/test_login.py -v
```

### Limitations

The control does not completely prevent brute-force attacks. Attackers using multiple IP addresses could avoid the limit, and users sharing an IP address could temporarily block each other. Reverse-proxy configuration also affects whether the application sees the correct client IP.

**Security fix commit:** [[056ab0d74](https://github.com/guevaraam-wq/bookwyrm/commit/056ab0d74)](https://github.com/guevaraam-wq/bookwyrm/commit/056ab0d74)


### Trust Boundary Protected

**Crossing 1: User to Application**

This security control protects Crossing 1 from my Part 3 trust boundary diagram. This is where an unauthenticated user sends login credentials from their browser to the BookWyrm application.

Previously, the login view did not limit repeated failed authentication attempts. The new rate-limiting control checks the number of failed attempts from an IP address before processing another login request.

This helps mitigate **Threat 1: Account Impersonation Through Login** from my STRIDE threat model.

The control belongs in `bookwyrm/views/landing/login.py` because that component handles login requests and can reject excessive attempts before authentication occurs.

The control does not prevent stolen-session attacks, credential theft, or attempts distributed across multiple IP addresses.