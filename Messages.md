[← Back to User Stories](User-Stories)

---

# Messages

# [UR]016-MSG- Messages

> As an authenticated user, I want to view my contact messages and reply to them, so that I can follow up on my inquiries.
> 

## Acceptance Criteria:

### [**AC1 – Messages list**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-messages-list)

**Given** I am logged in
**When** I navigate to my messages page
**Then** a paginated table is displayed with columns: subject, message (truncated to 50 chars), status badge (NEW / IN_PROGRESS / RESOLVED), date, and a details link.

### [**AC2 – Message detail**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-message-detail)

**Given** I click on a message
**Then** the original message is displayed (sender, subject, status, full text, timestamp)
**And** any replies are listed chronologically below.

### [**AC3 – Reply to message**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-reply-to-message)

**Given** I am on the message detail page
**When** I enter a reply and submit
**Then** the reply is added and the replies list is updated.

---