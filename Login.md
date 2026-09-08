[← Back to User Stories](User-Stories)

---

# Login

# [UR]009-LG - Login

> As a registered user, I want to log in with my credentials or via social login, with support for two-factor authentication, so that I can securely access my account.
> 

## Acceptance Criteria:

---

### [**AC1 – Login form**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-login-form)

**Given** I navigate to the login page
**Then** email and password fields are displayed
**And** a "Sign in with Google" button is shown.

### [**AC2 – Successful login**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-successful-login)

**Given** I enter valid credentials
**When** I submit the form
**Then** I am redirected based on my role: `/account` for users, `/admin/dashboard` for admins.

### [**AC3 – Invalid credentials**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-invalid-credentials)

**Given** I enter incorrect credentials
**Then** the error "Invalid email or password" is displayed.

### [**AC4 – Account locking**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-account-locking)

**Given** I have entered incorrect credentials 3 times consecutively
**When** I try to log in again
**Then** the error "Account locked, too many failed attempts. Please contact the administrator." is displayed
**And** the API returns HTTP 423.

![state-transistion-diagram.png](state-transistion-diagram.png)

### [**AC5 – Admin accounts are exempt from locking**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-admin-accounts-are-exempt-from-locking)

**Given** I am logging in as an admin
**Then** the account is never locked regardless of failed attempts.

### [**AC6 – Disabled account**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac6-disabled-account)

**Given** my account has been disabled by an administrator
**When** I try to log in with valid credentials
**Then** the error "Account disabled." is displayed
**And** I am not authenticated.

### [**AC7 – TOTP prompt**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac7-totp-prompt)

**Given** I have TOTP enabled on my account
**When** I submit valid email and password
**Then** a 6-digit TOTP input field is displayed.

### [**AC8 – Valid TOTP code**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac8-valid-totp-code)

**Given** I enter a valid TOTP code
**Then** I am fully authenticated and redirected.

### [**AC9 – Invalid TOTP code**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac9-invalid-totp-code)

**Given** I enter an incorrect TOTP code
**Then** the error "Invalid TOTP" is displayed.

### [**AC10 – Google social login**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac10-google-social-login)

**Given** I click "Sign in with Google"
**Then** a popup (500x400px) opens for Google authentication
**And** on success, I am logged in and redirected to my account.

---