[← Back to User Stories](User-Stories)

---

# Invoices

# [UR]015-INV- Invoices

> As an authenticated user, I want to view my invoices with discount details and download them as PDF, so that I can keep records of my purchases.
> 

## Acceptance Criteria:

### [**AC1 – Invoice list**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-invoice-list)

**Given** I am logged in
**When** I navigate to my invoices page
**Then** a paginated table is displayed with columns: invoice number, billing street, invoice date, total, and a details link.

### [**AC2 – Invoice detail**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-invoice-detail)

**Given** I click on an invoice
**Then** the detail page shows:

- invoice number, date, and total
- billing address (street, postal code, city, state, country)
- payment method and details
- product line items (quantity, name, price, line total)

### [**AC3 – Non-existent invoice**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-non-existent-invoice)

**Given** the invoice does not exist or does not belong to me
**Then** a "not found" message is displayed.

### [**AC4 – Discount on invoice**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-discount-on-invoice)

**Given** the invoice has a discount
**Then** the detail page shows the subtotal, discount percentage and amount, and final total.

### [**AC5 – Discounted line items**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-discounted-line-items)

**Given** a line item has a discount
**Then** the original price is shown with a strikethrough and the discounted price below.

### [**AC6 – PDF download button**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac6-pdf-download-button)

**Given** I am on the invoice detail page
**Then** a "Download PDF" button is displayed.

### [**AC7 – PDF generation status**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac7-pdf-generation-status)

**Given** the PDF is still being generated
**Then** the download button is disabled
**And** the system checks the status every 20 seconds.

### [**AC8 – Successful PDF download**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac8-successful-pdf-download)

**Given** the PDF generation is complete
**When** I click "Download PDF"
**Then** the PDF file is downloaded.

---