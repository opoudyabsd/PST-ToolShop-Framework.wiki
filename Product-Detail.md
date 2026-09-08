[← Back to User Stories](User-Stories)

---

# Product Detail

# [UR]002-PD - ProductDetail

> As a visitor, I want to view a product's details, add it to my cart, or save it to my favorites, so that I can purchase it or come back to it later.
> 

## Acceptance Criteria:

### [**AC1 – Product information shown**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac1-product-information-shown)

**Given** I am on the product detail page
**Then** the product image, name, description, price, category badge, and brand badge are shown.

### [**AC2 – Quantity selector**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac2-quantity-selector)

**Given** the product is in stock
**Then** a quantity input field is displayed with plus (+) and minus (-) buttons
**And** the default quantity is 1.

### [**AC3 – Increase quantity**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac3-increase-quantity)

**Given** the quantity input is displayed
**When** I click the plus button
**Then** the quantity increases by 1.

### [**AC4 – Decrease quantity**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac4-decrease-quantity)

**Given** the quantity is greater than 1
**When** I click the minus button
**Then** the quantity decreases by 1.

### [**AC5 – Minimum quantity**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac5-minimum-quantity)

**Given** the quantity is 1
**When** I click the minus button
**Then** the quantity remains at 1.

### [**AC6 – Manual quantity entry**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac6-manual-quantity-entry)

**Given** the quantity input is displayed
**When** I type a number directly into the input field
**Then** the quantity is updated to the entered value
**And** the value is clamped between 1 and 999,999,999.

### [**AC7 – Add to cart**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac7-add-to-cart)

**Given** a valid quantity is selected
**When** I click the "Add to Cart" button
**Then** the product is added to the cart with the selected quantity
**And** a success message "Product added to shopping cart." is displayed.

### [**AC8 – Out of stock**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac8-out-of-stock)

**Given** the product is not in stock and is not a rental item
**Then** the "Add to Cart" button is disabled
**And** "Out of stock" is shown in red.

### [**AC9 – Related products**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac9-related-products)

**Given** the product detail page is displayed
**Then** related products are shown below the main information.

### [**AC10 – Add to Favorites button**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac10-add-to-favorites-button)

**Given** I am on the product detail page
**Then** an "Add to Favorites" button is displayed.

### [**AC11 – Adding a favorite**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac11-adding-a-favorite)

**Given** I am logged in
**When** I click "Add to Favorites"
**Then** a success message "Product added to your favorites list." is displayed.

### [**AC12 – Duplicate favorite**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac12-duplicate-favorite)

**Given** the product is already in my favorites
**When** I click "Add to Favorites"
**Then** the message "Product already in your favorites list." is displayed.

### [**AC13 – Not logged in**](https://testsmith-io.github.io/practice-software-testing/#/user-stories/v4?id=ac13-not-logged-in)

**Given** I am not logged in
**When** I click "Add to Favorites"
**Then** the message "Unauthorized, can not add product to your favorite list." is displayed.

---