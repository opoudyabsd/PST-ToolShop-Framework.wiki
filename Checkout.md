[← Back to User Stories](User-Stories)

---

# Checkout

# [UR]004-CK_CR - Checkout - Cart Review

> As a customer, I want to review the items in my cart, including any applied discounts, so that I can verify my order is correct.
> 

## Acceptance Criteria:

### [**AC1 – Cart contents displayed**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-cart-contents-displayed)

**Given** I have items in my cart
**When** I navigate to the checkout page
**Then** a table is displayed with columns: Item, Quantity, Price, Total, and Actions.

### [**AC2 – Update quantity**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-update-quantity)

**Given** I change the quantity of a cart item
**Then** the item total and cart total are recalculated
**And** a confirmation message "Product quantity updated." is displayed.

### [**AC3 – Delete item**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-delete-item)

**Given** I click the delete button on a cart item
**Then** the item is removed from the cart
**And** the cart total is recalculated.

### [**AC4 – Empty cart**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-empty-cart)

**Given** I have no items in my cart
**Then** the message "Your shopping cart is empty" is displayed.

### [**AC5 – Proceed**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-proceed)

**Given** the cart contains at least one item
**When** I click "Proceed"
**Then** I advance to the next checkout step.

### [**AC6 – Discount badge on items**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac6-discount-badge-on-items)

**Given** a cart item has a discount
**Then** a discount badge is shown next to the product name
**And** both the original and discounted price are displayed.

### [**AC7 – Combined product discount**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac7-combined-product-discount)

**Given** the cart contains both rental and non-rental items
**Then** a 15% additional discount is applied to the cart subtotal
**And** the cart shows the subtotal, discount amount, and final total.

### [**AC8 – Combined discount removed**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac8-combined-discount-removed)

**Given** I remove all rental or all non-rental items
**Then** the 15% combined discount is removed
**And** the total reverts to the regular subtotal.

---

# [UR]005-CK_SI - Checkout - Sign In

> As a user who is not logged in, I want the possibility to log in during the checkout workflow, so that I can complete my purchase without leaving the checkout.
> 

## Acceptance Criteria:

### [**AC1 – Login step displayed for guests**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-login-step-displayed-for-guests)

**Given** I am not logged in
**And** I am on the checkout page
**When** I click "Proceed to Checkout" from the cart step
**Then** a login form is displayed as the next step in the checkout wizard.

### [**AC2 – Login form fields**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-login-form-fields)

**Given** the checkout login step is displayed
**Then** email and password fields are shown
**And** a submit button is available.

### [**AC3 – TOTP support during checkout login**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-totp-support-during-checkout-login)

**Given** I have TOTP enabled on my account
**When** I submit valid email and password on the checkout login step
**Then** a 6-digit TOTP input field is displayed
**And** I must enter a valid TOTP code to proceed.

### [**AC4 – Successful login during checkout**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-successful-login-during-checkout)

**Given** I enter valid credentials on the checkout login step
**When** I submit the form
**Then** I am authenticated
**And** I can proceed to the billing address step.

### [**AC5 – Already logged in**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-already-logged-in)

**Given** I am already logged in
**When** I reach the checkout login step
**Then** a message "You are already signed in as [First Name] [Last Name]" is displayed
**And** I can proceed directly to the billing address step.

---

# [UR]006-CK_BA - Checkout - Billing Address

> As a customer, I want to enter my billing address, pre-filled from my account if logged in, so that my invoice is accurate.
> 

## Acceptance Criteria:

### [**AC1 – Address form fields**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-address-form-fields)

**Given** I am on the billing address step
**Then** the following required fields are displayed:

- Street (max 70 characters)
- City (max 40 characters)
- State (max 40 characters)
- Country (max 40 characters)
- Postal code (max 10 characters)

### [**AC2 – Validation**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-validation)

**Given** I leave a required field empty
**Then** the field is highlighted as invalid
**And** the "Proceed" button is disabled.

### [**AC3 – Proceed to payment**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-proceed-to-payment)

**Given** all address fields are filled in
**When** I click "Proceed"
**Then** I advance to the payment step.

### [**AC4 – Pre-fill for logged-in users**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-pre-fill-for-logged-in-users)

**Given** I am logged in
**Then** the address fields are pre-filled with my account address details.

---

# [UR]007-CK_PA - Checkout - Payment (Advanced?)

> As a customer, I want to provide payment details specific to my chosen payment method, so that my payment is processed correctly.
> 

## Acceptance Criteria:

### [**AC1 – Payment method selection**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac1-payment-method-selection)

**Given** I am on the payment step
**Then** a dropdown is displayed with options:

- Bank Transfer
- Cash on Delivery
- Credit Card
- Buy Now Pay Later
- Gift Card

### [**AC2 – Bank Transfer fields**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac2-bank-transfer-fields)

**Given** I select "Bank Transfer"
**Then** these fields are displayed:

- Bank name (required, letters and spaces only)
- Account name (required, alphanumeric with spaces, periods, apostrophes, hyphens)
- Account number (required, digits only)

### [**AC3 – Credit Card fields**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac3-credit-card-fields)

**Given** I select "Credit Card"
**Then** these fields are displayed:

- Card number (format: XXXX-XXXX-XXXX-XXXX)
- Expiration date (format: MM/YYYY, must be a future date)
- CVV (3 or 4 digits)
- Card holder name (letters and spaces only)

### [**AC4 – Credit Card expiration validation**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac4-credit-card-expiration-validation)

**Given** I enter an expiration date in the past
**Then** the error "Expiration date must be in the future." is displayed.

### [**AC5 – Buy Now Pay Later**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac5-buy-now-pay-later)

**Given** I select "Buy Now Pay Later"
**Then** a "Monthly installments" dropdown is displayed with options: 3, 6, 9, 12.

### [**AC6 – Gift Card fields**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac6-gift-card-fields)

**Given** I select "Gift Card"
**Then** these fields are displayed:

- Gift card number (required, alphanumeric)
- Validation code (required, alphanumeric)

### [**AC7 – Cash on Delivery**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac7-cash-on-delivery)

**Given** I select "Cash on Delivery"
**Then** no additional fields are required.

### [**AC8 – Payment method change resets form**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac8-payment-method-change-resets-form)

**Given** I switch to a different payment method
**Then** the form resets and shows the new method's fields.

### [**AC9 – Successful order**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v5?id=ac9-successful-order)

**Given** valid payment details are provided
**When** I click confirm
**Then** the payment is validated, the order is placed, a confirmation with the invoice number is shown, and the cart is cleared
**And** a checkout confirmation email is sent to the customer.

---