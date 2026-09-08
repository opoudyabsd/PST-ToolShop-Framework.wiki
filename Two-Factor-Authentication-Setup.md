[← Back to User Stories](User-Stories)

---

# Two-Factor Authentication Setup

# [UR]011-FP - Forgot Password

> As an authenticated user, I want to set up TOTP two-factor authentication, so that my account is protected with an additional security layer.
> 

## Acceptance Criteria:

### [**AC1 – TOTP setup section**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-totp-setup-section)

**Given** I am on my profile page
**Then** a "Setup two factor authentication" section is displayed.

### [**AC2 – QR code displayed**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-qr-code-displayed)

**Given** the TOTP setup section is shown
**Then** a QR code is displayed that I can scan with my authenticator app.

### [**AC3 – Manual secret entry**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-manual-secret-entry)

**Given** the TOTP setup section is shown
**Then** the secret key is also displayed as text for manual entry.

### [**AC4 – Verification**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-verification)

**Given** I enter a valid 6-digit code from my authenticator app
**When** I click "Verify TOTP"
**Then** the message "TOTP verified and enabled successfully." is displayed.

### [**AC5 – Invalid code**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-invalid-code)

**Given** I enter an incorrect code
**Then** an error message is displayed.

### [**AC6 – Restricted for test accounts**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac6-restricted-for-test-accounts)

**Given** I am logged in as [**customer@practicesoftwaretesting.com**](mailto:customer@practicesoftwaretesting.com) or [**admin@practicesoftwaretesting.com](mailto:admin@practicesoftwaretesting.com)
Then** TOTP setup is denied with "Access denied: If you want to configure TOTP, please create your own account."

---