# Test Cases — Online Book Store System

Each test case below is written to be copied into Testworthy as one test case per row,
organized under the suite named in the **Suite** column. `Test Type` values map to the
assignment's required classification: **Smoke**, **Regression**, **Negative**, **Automation
Candidate** (a case may carry more than one tag — e.g. a Smoke case is usually also an
Automation Candidate once stable).

Test steps assume standard Online Book Store UI elements (Register, Login, Search box,
Add to Cart, Checkout, Place Order). Adjust field names/labels to match your actual
application's UI where they differ.

---

### Suite: User Registration (FR1)

**TC-001 — Register with valid details**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. Navigate to the Registration page.
  2. Enter a unique, valid name, email, and password (meeting complexity rules).
  3. Confirm the password and submit the form.
- Expected Result: Account is created; user is redirected to login or auto-logged in, and a confirmation message/email is shown/sent.

**TC-002 — Register with an email already in use**
- Priority: High | Type: Negative, Regression
- Steps:
  1. Navigate to Registration.
  2. Enter an email that already has an account; fill remaining fields validly.
  3. Submit.
- Expected Result: Form is rejected with a clear "email already registered" message; no duplicate account is created.

**TC-003 — Register with invalid email format**
- Priority: Medium | Type: Negative
- Steps:
  1. Navigate to Registration.
  2. Enter an invalid email (e.g. `user@@test`), fill remaining fields validly.
  3. Submit.
- Expected Result: Inline validation error shown; form is not submitted.

**TC-004 — Register with password below minimum requirements**
- Priority: Medium | Type: Negative
- Steps:
  1. Navigate to Registration.
  2. Enter a password shorter than the minimum length / missing required character classes.
  3. Submit.
- Expected Result: Validation error describing the password rule; form is not submitted.

**TC-005 — Register with required field left blank**
- Priority: Medium | Type: Negative
- Steps:
  1. Navigate to Registration.
  2. Leave the Name field blank; fill the rest validly.
  3. Submit.
- Expected Result: "Required field" error shown next to Name; form is not submitted.

---

### Suite: Login and Authentication (FR2)

**TC-006 — Login with valid credentials**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. Navigate to Login.
  2. Enter a registered account's valid email and password.
  3. Submit.
- Expected Result: User is logged in and redirected to the home/dashboard page; session is established.

**TC-007 — Login with incorrect password**
- Priority: High | Type: Negative, Regression
- Steps:
  1. Navigate to Login.
  2. Enter a valid email with an incorrect password.
  3. Submit.
- Expected Result: Generic "invalid credentials" error shown (does not reveal whether the email exists); user is not logged in.

**TC-008 — Login with unregistered email**
- Priority: Medium | Type: Negative
- Steps:
  1. Navigate to Login.
  2. Enter an email with no account, any password.
  3. Submit.
- Expected Result: Same generic "invalid credentials" error as TC-007; no account enumeration hint.

**TC-009 — Login with empty fields**
- Priority: Low | Type: Negative
- Steps:
  1. Navigate to Login.
  2. Leave email and password blank.
  3. Submit.
- Expected Result: Required-field validation errors shown; no request sent to the server.

**TC-010 — Session persists across page navigation**
- Priority: Medium | Type: Regression
- Steps:
  1. Log in successfully.
  2. Navigate to at least three different pages (catalog, cart, account).
- Expected Result: User remains logged in on every page; no unexpected logout.

**TC-011 — Logout ends the session**
- Priority: Medium | Type: Regression, Automation Candidate
- Steps:
  1. Log in.
  2. Click Logout.
  3. Use the browser Back button.
- Expected Result: User is logged out; protected pages redirect to Login instead of showing cached content.

---

### Suite: Browse Book Catalog (FR3)

**TC-012 — Catalog loads and lists books**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. Navigate to the Catalog page.
- Expected Result: A list/grid of books is shown with title, cover image, author, and price for each.

**TC-013 — Pagination/"load more" works**
- Priority: Medium | Type: Regression
- Steps:
  1. Navigate to Catalog.
  2. Go to page 2 (or click "Load more").
- Expected Result: A new, non-duplicated set of books is shown; page indicator/URL updates correctly.

**TC-014 — Filter catalog by category**
- Priority: Medium | Type: Regression
- Steps:
  1. Navigate to Catalog.
  2. Select a category filter (e.g. "Fiction").
- Expected Result: Only books in the selected category are shown; filter can be cleared to show all books again.

---

### Suite: Search Books (FR4)

**TC-015 — Search by exact title returns the book**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. Enter an exact, known book title into Search.
  2. Submit.
- Expected Result: The matching book appears in results.

**TC-016 — Search by partial keyword/author**
- Priority: Medium | Type: Regression
- Steps:
  1. Enter a partial title or author name into Search.
  2. Submit.
- Expected Result: All books whose title/author contains the keyword are returned.

**TC-017 — Search with no matching results**
- Priority: Medium | Type: Negative
- Steps:
  1. Enter a nonsense string unlikely to match any book (e.g. `zzqxnotabook123`).
  2. Submit.
- Expected Result: A clear "no results found" message is shown; page does not error out.

**TC-018 — Search with special characters/script injection attempt**
- Priority: High | Type: Negative
- Steps:
  1. Enter a string containing special characters/script tags (e.g. `<script>alert(1)</script>`).
  2. Submit.
- Expected Result: Input is safely escaped/sanitized; no script executes; a normal "no results" or safely-encoded result is shown.

---

### Suite: View Book Details (FR5)

**TC-019 — Book details page shows complete information**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. From Catalog or Search results, click a book.
- Expected Result: Details page shows title, author, price, description, cover image, and stock/availability status.

**TC-020 — Out-of-stock book is clearly marked and cannot be added to cart**
- Priority: Medium | Type: Negative, Regression
- Steps:
  1. Open the details page of a book marked out of stock.
  2. Attempt to click "Add to Cart".
- Expected Result: "Out of stock" label is visible; Add to Cart is disabled or blocked with a message.

---

### Suite: Add Books to Cart (FR6)

**TC-021 — Add a single in-stock book to the cart**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. Open an in-stock book's details page.
  2. Click "Add to Cart".
- Expected Result: Cart icon/count updates; book appears in the cart with quantity 1 and correct price.

**TC-022 — Update quantity in the cart**
- Priority: Medium | Type: Regression
- Steps:
  1. Add a book to the cart.
  2. Open the cart and increase the quantity to 3.
- Expected Result: Line total and cart total recalculate correctly for quantity 3.

**TC-023 — Remove a book from the cart**
- Priority: Medium | Type: Regression, Automation Candidate
- Steps:
  1. Add two different books to the cart.
  2. Remove one of them from the cart view.
- Expected Result: Only the removed book disappears; cart total updates to reflect the remaining book only.

**TC-024 — Cart persists after page refresh**
- Priority: Medium | Type: Regression
- Steps:
  1. Add a book to the cart.
  2. Refresh the page (or navigate away and back).
- Expected Result: The cart still contains the previously added book and correct quantity.

---

### Suite: Checkout Process (FR7)

**TC-025 — Complete checkout with valid shipping and test payment details**
- Priority: High | Type: Smoke, Automation Candidate
- Steps:
  1. Add at least one book to the cart.
  2. Proceed to Checkout.
  3. Enter valid shipping details and valid sandbox/test payment details.
  4. Review the order and click "Place Order".
- Expected Result: Order is placed successfully; user is taken to the Order Confirmation page.

**TC-026 — Checkout blocked with an empty cart**
- Priority: Medium | Type: Negative
- Steps:
  1. Ensure the cart is empty.
  2. Attempt to navigate directly to Checkout.
- Expected Result: User is redirected to the cart/catalog with a message, instead of reaching the payment step.

**TC-027 — Checkout rejects invalid/declined test payment details**
- Priority: High | Type: Negative, Regression
- Steps:
  1. Add a book to the cart and proceed to Checkout.
  2. Enter a sandbox "declined" test card number (or an invalid card number).
  3. Click "Place Order".
- Expected Result: A clear payment-failure message is shown; no order is created; cart contents are preserved so the user can retry.

**TC-028 — Checkout requires all mandatory shipping fields**
- Priority: Medium | Type: Negative
- Steps:
  1. Proceed to Checkout with items in the cart.
  2. Leave a required field blank (e.g. Address).
  3. Click "Place Order".
- Expected Result: Required-field validation error shown; order is not placed.

---

### Suite: Order Confirmation (FR8)

**TC-029 — Confirmation page shows correct order summary**
- Priority: High | Type: Smoke, Regression
- Steps:
  1. Complete a successful checkout (see TC-025).
- Expected Result: Confirmation page shows a unique order number, ordered items, quantities, prices, and total paid.

**TC-030 — Order confirmation email is sent**
- Priority: Medium | Type: Regression
- Steps:
  1. Complete a successful checkout using an account with a reachable test inbox.
  2. Check the inbox.
- Expected Result: A confirmation email arrives containing the order number and order summary.
