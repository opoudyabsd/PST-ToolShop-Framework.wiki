# Product Overview – Test Cases

## Overview

* **User Story:** UR-001-PO – Product Overview
* **Feature:** Product Listing / Product Overview
* **Date Created:** 2026-05-16
* **Total Test Cases:** 32
* **Coverage:** SMOKE (6) | E2E (7) | REGRESSION (19)

## Acceptance Criteria Coverage

* **AC1 – Product grid displays:** TC-PO-SMOKE-001, TC-PO-E2E-001, TC-PO-REG-001, TC-PO-REG-002
* **AC2 – Product detail navigation:** TC-PO-SMOKE-002, TC-PO-E2E-001, TC-PO-REG-003
* **AC3 – Pagination:** TC-PO-SMOKE-003, TC-PO-E2E-002, TC-PO-REG-004, TC-PO-REG-005
* **AC4 – Search:** TC-PO-SMOKE-004, TC-PO-E2E-003, TC-PO-REG-006, TC-PO-REG-007, TC-PO-REG-008, TC-PO-REG-009
* **AC5 – Category filter:** TC-PO-SMOKE-005, TC-PO-E2E-004, TC-PO-E2E-005, TC-PO-REG-010, TC-PO-REG-011
* **AC6 – Parent/child category hierarchy:** TC-PO-REG-012, TC-PO-REG-013
* **AC7 – Brand filter:** TC-PO-E2E-005, TC-PO-REG-014, TC-PO-REG-015
* **AC8 – Combined filters:** TC-PO-E2E-005, TC-PO-REG-016
* **AC9 – Sort:** TC-PO-SMOKE-006, TC-PO-E2E-006, TC-PO-REG-017, TC-PO-REG-018
* **AC10 – Price slider defaults:** TC-PO-E2E-007, TC-PO-REG-019
* **AC11 – Price slider constraints:** TC-PO-E2E-007, TC-PO-REG-020, TC-PO-REG-021
* **AC12 – Discounted price display:** TC-PO-REG-022, TC-PO-REG-023
* **AC13 – Out of stock label:** TC-PO-REG-024

---

# SMOKE Tests

### TC-PO-SMOKE-001 | Product grid loads on home page

| Field | Value |
| --- | --- |
| **ID** | TC-PO-SMOKE-001 |
| **Priority** | Critical |
| **Related AC** | AC1 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Observe the main content area. |
| **Expected Result** | Product grid displays with multiple product cards visible on the home page. |

---

### TC-PO-SMOKE-002 | Clicking on a product card navigates to detail page

| Field | Value |
| --- | --- |
| **ID** | TC-PO-SMOKE-002 |
| **Priority** | Critical |
| **Related AC** | AC2 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Click on any visible product card. |
| **Expected Result** | User is navigated to the product detail page showing correct product name, image, price, and description. |

---

### TC-PO-SMOKE-003 | Pagination controls are displayed and functional

| Field | Value |
| --- | --- |
| **ID** | TC-PO-SMOKE-003 |
| **Priority** | Critical |
| **Related AC** | AC3 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Scroll to the bottom of the product grid. <br>

<br> 3. Click on page 2 in the pagination controls. |
| **Expected Result** | Pagination controls are visible below the product grid. <br>

<br> Clicking page 2 loads a new set of products different from page 1. |

---

### TC-PO-SMOKE-004 | Valid search returns matching results

| Field | Value |
| --- | --- |
| **ID** | TC-PO-SMOKE-004 |
| **Priority** | Critical |
| **Related AC** | AC4 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Type "pliers" into the search box. <br>

<br> 3. Press Enter or click the search button. |
| **Expected Result** | Product grid updates to display only products matching the query "pliers". |

---

### TC-PO-SMOKE-005 | Category filter updates the product grid

| Field | Value |
| --- | --- |
| **ID** | TC-PO-SMOKE-005 |
| **Priority** | Critical |
| **Related AC** | AC5 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate the filter panel on the left. <br>

<br> 3. Select a category (e.g., "Hand Tools"). |
| **Expected Result** | Product grid updates immediately to show only products belonging to the selected category. |

---

### TC-PO-SMOKE-006 | Sort dropdown is present and changes product order

| Field | Value |
| --- | --- |
| **ID** | TC-PO-SMOKE-006 |
| **Priority** | High |
| **Related AC** | AC9 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate the sort dropdown above the product grid. <br>

<br> 3. Select "Price (Low to High)". |
| **Expected Result** | Product grid reorders to display products in ascending price order, with the cheapest product appearing first. |

---

# E2E Tests

### TC-PO-E2E-001 | Full browse-to-detail user journey

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-001 |
| **Priority** | High |
| **Related AC** | AC1, AC2 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Verify that the product grid is visible with multiple cards. <br>

<br> 3. Note the name of the first product. <br>

<br> 4. Click on that product card. <br>

<br> 5. Verify the product detail page loads. |
| **Expected Result** | Home page shows product grid. Clicking a card navigates to the product detail page displaying the correct product name, image, price, and description matching what was shown on the card. |

---

### TC-PO-E2E-002 | Browse paginated results end-to-end

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-002 |
| **Priority** | High |
| **Related AC** | AC3 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Note product names on page 1. <br>

<br> 3. Click page 2 in pagination. <br>

<br> 4. Note product names on page 2. <br>

<br> 5. Navigate to the last available page. |
| **Expected Result** | Each page shows a different set of products. Pagination state (active page indicator) updates correctly on each navigation. Last page shows the remaining products. |

---

### TC-PO-E2E-003 | Search, view results, then clear restores full grid

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-003 |
| **Priority** | High |
| **Related AC** | AC4 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Count the total number of products shown. <br>

<br> 3. Type "hammer" in the search box and submit. <br>

<br> 4. Verify filtered results are shown. <br>

<br> 5. Clear the search input and submit again (or click a clear/reset button). |
| **Expected Result** | Search returns only products matching "hammer". After clearing the search, the full product grid is restored showing the same number of products as before the search. |

---

### TC-PO-E2E-004 | Filter by category then remove restores full grid

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-004 |
| **Priority** | High |
| **Related AC** | AC5 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Count total products displayed. <br>

<br> 3. Select the "Hand Tools" category in the filter panel. <br>

<br> 4. Verify grid shows only hand tools. <br>

<br> 5. Uncheck the "Hand Tools" category. |
| **Expected Result** | Selecting the category filters the grid to show only hand tool products. Unchecking the category restores the full product grid with the original product count. |

---

### TC-PO-E2E-005 | Combined category + brand filter narrows results

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-005 |
| **Priority** | High |
| **Related AC** | AC5, AC7, AC8 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Select a category (e.g., "Hand Tools"). <br>

<br> 3. Note the number of products shown. <br>

<br> 4. Select a brand filter (e.g., "ForgeFlex") while category is still active. <br>

<br> 5. Verify the product count decreases further. |
| **Expected Result** | Products shown match both the selected category AND the selected brand. The combination produces a narrower result set than either filter alone. |

---

### TC-PO-E2E-006 | Sort by price low-to-high full journey

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-006 |
| **Priority** | High |
| **Related AC** | AC9 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Open the sort dropdown and select "Price (Low to High)". <br>

<br> 3. Record the price of the first product. <br>

<br> 4. Record the price of the last visible product on the page. |
| **Expected Result** | Products are displayed in ascending price order. The first product has the lowest price on the page and the last product has a higher price. All prices appear in non-decreasing order when scanning the grid left-to-right, top-to-bottom. |

---

### TC-PO-E2E-007 | Price slider filters products within selected range

| Field | Value |
| --- | --- |
| **ID** | TC-PO-E2E-007 |
| **Priority** | High |
| **Related AC** | AC10, AC11 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate the price range slider in the filter panel. <br>

<br> 3. Verify default values are min $1 and max $100. <br>

<br> 4. Adjust the minimum slider to $20. <br>

<br> 5. Adjust the maximum slider to $50. <br>

<br> 6. Observe the product grid update. |
| **Expected Result** | Price slider defaults to min $1 / max $100. After adjusting to $20-$50, only products priced between $20 and $50 (inclusive) are shown in the grid. |

---

# REGRESSION Tests

### TC-PO-REG-002 | Product grid shows multiple items in grid layout

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-002 |
| **Priority** | Medium |
| **Related AC** | AC1 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Observe the layout of the product listing area. |
| **Expected Result** | Products are arranged in a multi-column grid layout (not a single-column list). Multiple products are visible simultaneously without scrolling. |

---

### TC-PO-REG-003 | Product card click URL contains product ID

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-003 |
| **Priority** | Medium |
| **Related AC** | AC2 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Click on any product card. <br>

<br> 3. Inspect the URL of the product detail page. |
| **Expected Result** | The browser URL changes to include a unique product identifier (e.g., /product/{id}). The ID in the URL corresponds to the clicked product. |

---

### TC-PO-REG-004 | Page 1 is active by default in pagination

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-004 |
| **Priority** | Medium |
| **Related AC** | AC3 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) without any query parameters. <br>

<br> 2. Inspect the pagination controls below the product grid. |
| **Expected Result** | Page 1 is highlighted/active in the pagination control by default when first visiting the page. |

---

### TC-PO-REG-006 | Search query under 3 characters is rejected

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-006 |
| **Priority** | High |
| **Related AC** | AC4 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Type "ab" (2 characters) into the search box. <br>

<br> 3. Press Enter or click search. |
| **Expected Result** | The search is not executed. The product grid remains unchanged. |

---

### TC-PO-REG-007 | Search query over 40 characters is rejected

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-007 |
| **Priority** | Medium |
| **Related AC** | AC4 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Type a string of 41+ characters into the search box (e.g., "abcdefghijklmnopqrstuvwxyzabcdefghijklmno"). <br>

<br> 3. Attempt to submit the search. |
| **Expected Result** | The search is not executed. The product grid remains unchanged. |

---

### TC-PO-REG-008 | Search with no matches shows empty state

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-008 |
| **Priority** | High |
| **Related AC** | AC4 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Type "xyznonexistentproduct999" into the search box. <br>

<br> 3. Submit the search. |
| **Expected Result** | The product grid area displays an empty state message "There are no products found". No product cards are shown. |

---

### TC-PO-REG-009 | Search resets all active category/brand filters

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-009 |
| **Priority** | High |
| **Related AC** | AC4 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Select a category filter (e.g., "Hand Tools"). <br>

<br> 3. Select a brand filter. <br>

<br> 4. Type "pliers" in the search box and submit. |
| **Expected Result** | Upon executing a search, all previously applied category and brand filters are cleared/reset. The search results show matching products regardless of category or brand. |

---

### TC-PO-REG-010 | Selecting multiple categories shows union of products

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-010 |
| **Priority** | High |
| **Related AC** | AC5 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Select category A (e.g., "Hand Tools") and note the product count. <br>

<br> 3. Also select category B (e.g., "Power Tools"). <br>

<br> 4. Observe the product grid. |
| **Expected Result** | The product grid shows all products from both selected categories combined (union). The product count is equal to or greater than when only one category was selected. |

---

### TC-PO-REG-011 | Unchecking all categories restores full grid

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-011 |
| **Priority** | Medium |
| **Related AC** | AC5 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Select one or more categories. <br>

<br> 3. One by one, uncheck all selected categories. |
| **Expected Result** | After all category checkboxes are unchecked, the product grid reverts to showing all products (full unfiltered grid). |

---

### TC-PO-REG-012 | Checking parent category auto-selects all children

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-012 |
| **Priority** | High |
| **Related AC** | AC6 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate a parent category in the filter panel that has sub-categories (e.g., "Power Tools" with children). <br>

<br> 3. Check the parent category checkbox. |
| **Expected Result** | All child/sub-category checkboxes under the parent are automatically checked. The product grid updates to show all products from the parent and all its sub-categories. |

---

### TC-PO-REG-013 | Unchecking all children also unchecks parent

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-013 |
| **Priority** | High |
| **Related AC** | AC6 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Expand a parent category with visible sub-categories. <br>

<br> 3. Check the parent category to select all children. <br>

<br> 4. Uncheck each child sub-category one by one until all are unchecked. |
| **Expected Result** | When all child/sub-category checkboxes are unchecked, the parent category checkbox also becomes unchecked (or indeterminate state clears). The product grid updates accordingly. |

---

### TC-PO-REG-014 | Brand filter shows only products from selected brand

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-014 |
| **Priority** | High |
| **Related AC** | AC7 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate the brand filter section. <br>

<br> 3. Select a single brand (e.g., "ForgeFlex"). <br>

<br> 4. Inspect each product card shown in the grid. |
| **Expected Result** | All products displayed belong only to the selected brand. No products from other brands are shown. |

---

### TC-PO-REG-015 | Multiple brand filters show combined results

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-015 |
| **Priority** | Medium |
| **Related AC** | AC7 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Select brand A and note the product count. <br>

<br> 3. Also select brand B. <br>

<br> 4. Note the updated product count. |
| **Expected Result** | Products from both brands A and B are displayed together. The product count is greater than or equal to selecting either brand alone. |

---

### TC-PO-REG-016 | Conflicting category+brand combination shows empty state

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-016 |
| **Priority** | Medium |
| **Related AC** | AC8 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Select a category that is unlikely to contain products from a specific brand (e.g., select a very narrow category). <br>

<br> 3. Select a brand that has no products in that category. |
| **Expected Result** | The product grid shows an empty state or zero results, with a message indicating no products match the combined filter criteria. |

---

### TC-PO-REG-017 | Sort Name Z-A orders products descending alphabetically

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-017 |
| **Priority** | Medium |
| **Related AC** | AC9 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Open the sort dropdown and select "Name (Z to A)". <br>

<br> 3. Observe the order of products in the grid. |
| **Expected Result** | Products are displayed in reverse alphabetical order by name. A product starting with a letter near Z appears before one starting with A. |

---

### TC-PO-REG-018 | Sort Price High to Low orders products descending

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-018 |
| **Priority** | Medium |
| **Related AC** | AC9 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Open the sort dropdown and select "Price (High to Low)". <br>

<br> 3. Observe the prices of products in the grid from first to last. |
| **Expected Result** | Products are displayed in descending price order. The first product has the highest price and prices decrease (or stay equal) as you scan through the grid. |

---

### TC-PO-REG-019 | Price slider defaults to min $1 / max $100

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-019 |
| **Priority** | High |
| **Related AC** | AC10 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate the price range slider in the filter panel. <br>

<br> 3. Inspect the current minimum and maximum values of the slider without touching it. |
| **Expected Result** | The price slider displays a default minimum value of $1 and a default maximum value of $100 when no price filter has been applied. |

---

### TC-PO-REG-020 | Price slider minimum cannot exceed maximum

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-020 |
| **Priority** | High |
| **Related AC** | AC11 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Locate the price range slider. <br>

<br> 3. Attempt to drag the minimum price handle past the maximum price handle. |
| **Expected Result** | The minimum slider handle cannot be dragged beyond the maximum slider handle. The UI prevents setting min > max (slider stops at the max position or snaps back). |

---

### TC-PO-REG-021 | All products after slider adjustment are within price range

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-021 |
| **Priority** | High |
| **Related AC** | AC11 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Set the price slider to min $10 and max $40. <br>

<br> 3. Inspect the price of every product card in the grid. |
| **Expected Result** | Every product displayed has a price between $10 and $40 inclusive. No product outside this range is shown. |

---

### TC-PO-REG-022 | Discounted product shows strikethrough original price

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-022 |
| **Priority** | High |
| **Related AC** | AC12 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Identify a product card that has a discount applied. <br>

<br> 3. Inspect the price display on that card. |
| **Expected Result** | The original (pre-discount) price is displayed with a strikethrough style. The discounted (sale) price is displayed prominently without strikethrough. |

---

### TC-PO-REG-023 | Discounted price is numerically lower than original

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-023 |
| **Priority** | Medium |
| **Related AC** | AC12 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Identify a product card with both an original and discounted price. <br>

<br> 3. Read the numeric values of both prices. |
| **Expected Result** | The discounted price value is strictly less than the original price value. The discount is correctly applied (e.g., original $50.00, discounted $35.00). |

---

### TC-PO-REG-024 | Out of stock product shows "Out of stock" label on card

| Field | Value |
| --- | --- |
| **ID** | TC-PO-REG-024 |
| **Priority** | High |
| **Related AC** | AC13 |
| **Steps** | 1. Navigate to [https://practicesoftwaretesting.com](https://practicesoftwaretesting.com) <br>

<br> 2. Browse the product grid or search for a known out-of-stock product. <br>

<br> 3. Locate a product card for an out-of-stock item. <br>

<br> 4. Inspect the card for stock status messaging. |
| **Expected Result** | The product card clearly displays an "Out of stock" label or badge. The label is visible without clicking into the product detail page. |