# Playwright Assertions – Comprehensive Documentation

**Objective:**

* Understand **all types of assertions in Playwright**
* Learn **how and when to use them**
* Apply **examples with HTML elements and Playwright code snippets**
* Suitable for **QA learners practicing web automation**

---

## **1. Visibility Assertions**

**Purpose:**

* Verify that an element is visible on the page (not hidden, not `display:none`, not `visibility:hidden`).

**HTML Example:**

```html
<button id="submitBtn">Submit</button>
```

**Playwright Code:**

```javascript
await expect(page.locator('#submitBtn')).toBeVisible();
```

**Notes:**

* Fails if the element exists but is hidden.
* Can include a timeout for dynamic pages:

```javascript
await expect(page.locator('#submitBtn')).toBeVisible({ timeout: 5000 });
```

---

## **2. Hidden Assertions**

**Purpose:**

* Verify that an element is hidden (invisible) on the page.

**HTML Example:**

```html
<div id="popup" style="display:none;">Hidden Popup</div>
```

**Playwright Code:**

```javascript
await expect(page.locator('#popup')).toBeHidden();
```

**Notes:**

* Works for elements removed from the DOM or invisible.
* Useful for modal dialogs, notifications, or loaders.

---

## **3. Enabled / Disabled Assertions**

**Purpose:**

* Validate if an element (input, button, etc.) is interactable or disabled.

**HTML Examples:**

```html
<input id="username" type="text" disabled>
<input id="email" type="email">
```

**Playwright Code:**

```javascript
await expect(page.locator('#username')).toBeDisabled();
await expect(page.locator('#email')).toBeEnabled();
```

**Notes:**

* Checks if user can interact with elements.
* Works on form controls, buttons, and input fields.

---

## **4. Checked / Unchecked Assertions**

**Purpose:**

* Validate **checkboxes or radio buttons** if they are checked or unchecked.

**HTML Example:**

```html
<input type="checkbox" id="subscribe" checked>
<input type="radio" name="gender" value="male">
```

**Playwright Code:**

```javascript
await expect(page.locator('#subscribe')).toBeChecked();
await expect(page.locator('input[name="gender"]')).toBeUnchecked();
```

**Notes:**

* Ideal for verifying form selections.
* Works with `checkbox`, `radio`, or any element with `checked` property.

---

## **5. Text Assertions**

**Purpose:**

* Verify the **visible text content** of an element.

**HTML Example:**

```html
<p id="welcomeText">Welcome, John Doe!</p>
```

**Playwright Code:**

```javascript
await expect(page.locator('#welcomeText')).toHaveText('Welcome, John Doe!');
await expect(page.locator('#welcomeText')).toContainText('John Doe');
```

**Notes:**

* `toHaveText` → exact match
* `toContainText` → partial match
* Works for labels, buttons, paragraphs, headers, and links.

---

## **6. Attribute Assertions**

**Purpose:**

* Validate element attributes like `placeholder`, `type`, `href`, `src`, `class`.

**HTML Example:**

```html
<input id="username" type="text" placeholder="Enter Username">
```

**Playwright Code:**

```javascript
await expect(page.locator('#username')).toHaveAttribute('placeholder', 'Enter Username');
await expect(page.locator('#username')).toHaveAttribute('type', 'text');
```

**Notes:**

* Useful for verifying accessibility or dynamic attributes.
* Can be used with any HTML element.

---

## **7. Value Assertions**

**Purpose:**

* Verify the **value inside input, textarea, or select** elements.

**HTML Example:**

```html
<input id="email" type="email" value="test@example.com">
```

**Playwright Code:**

```javascript
await expect(page.locator('#email')).toHaveValue('test@example.com');
```

**Notes:**

* Works with `<input>`, `<textarea>`, and `<select>` elements.

---

## **8. Count / Length Assertions**

**Purpose:**

* Validate **number of elements matching a locator**.

**HTML Example:**

```html
<input class="input-field">
<input class="input-field">
<input class="input-field">
```

**Playwright Code:**

```javascript
await expect(page.locator('.input-field')).toHaveCount(3);
```

**Notes:**

* Useful for lists, tables, dropdown options, and repeated form fields.

---

## **9. URL Assertions**

**Purpose:**

* Verify that the **current page URL** matches expected URL.

**Playwright Code:**

```javascript
await expect(page).toHaveURL('https://example.com/dashboard');
```

**Notes:**

* Supports **exact match** or **regex**:

```javascript
await expect(page).toHaveURL(/dashboard/);
```

---

## **10. Title Assertions**

**Purpose:**

* Validate the **title of the page**.

**Playwright Code:**

```javascript
await expect(page).toHaveTitle('Dashboard - Example App');
await expect(page).toHaveTitle(/Dashboard/);
```

**Notes:**

* Useful for navigation, redirects, and page load validation.

---

## **11. Timeout / Wait Assertions**

**Purpose:**

* Wait for an element to meet condition (visible, hidden, enabled) with **custom timeout**.

**Playwright Code:**

```javascript
await expect(page.locator('#submitBtn')).toBeVisible({ timeout: 5000 });
await expect(page.locator('#popup')).toBeHidden({ timeout: 3000 });
```

**Notes:**

* Useful for dynamic or slow-loading elements.

---

## **12. Negation Assertions (`not`)**

**Purpose:**

* Validate the **opposite of a condition**.

**Playwright Code:**

```javascript
await expect(page.locator('#popup')).not.toBeVisible();
await expect(page.locator('#submitBtn')).not.toBeDisabled();
```

**Notes:**

* Works with all Playwright assertion types.

---

## **13. Collection Assertions**

**Purpose:**

* Validate **multiple elements** together.

**HTML Example:**

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

**Playwright Code:**

```javascript
const items = page.locator('ul li');
await expect(items).toHaveCount(3);
await expect(items.nth(0)).toHaveText('Item 1');
await expect(items.nth(2)).toHaveText('Item 3');
```

---

## **14. Custom Assertions**

**Purpose:**

* Validate **complex logic** not covered by built-in assertions.

**HTML Example:**

```html
<div id="score">85</div>
```

**Playwright Code:**

```javascript
const score = await page.locator('#score').textContent();
expect(Number(score)).toBeGreaterThan(80);
```

**Notes:**

* Useful for numeric comparisons, calculations, or conditional validations.

---

## Summary Table – All Assertion Types

| Assertion Type         | Description                         | Example Playwright Code                                                                    |
| ---------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------ |
| Visibility             | Element is visible                  | `await expect(page.locator('#submitBtn')).toBeVisible();`                                  |
| Hidden                 | Element is hidden                   | `await expect(page.locator('#popup')).toBeHidden();`                                       |
| Enabled / Disabled     | Element is interactable or disabled | `await expect(page.locator('#email')).toBeEnabled();`                                      |
| Checked / Unchecked    | Checkbox / Radio state              | `await expect(page.locator('#subscribe')).toBeChecked();`                                  |
| Text                   | Element text                        | `await expect(page.locator('#welcomeText')).toHaveText('Welcome');`                        |
| Attribute              | HTML attribute                      | `await expect(page.locator('#username')).toHaveAttribute('placeholder','Enter Username');` |
| Value                  | Input / Textarea / Select value     | `await expect(page.locator('#email')).toHaveValue('test@example.com');`                    |
| Count / Length         | Number of elements                  | `await expect(page.locator('.input-field')).toHaveCount(3);`                               |
| URL                    | Current page URL                    | `await expect(page).toHaveURL('https://example.com/dashboard');`                           |
| Title                  | Page title                          | `await expect(page).toHaveTitle('Dashboard - Example App');`                               |
| Timeout / Wait         | Wait for condition                  | `await expect(page.locator('#submitBtn')).toBeVisible({ timeout: 5000 });`                 |
| Negation (`not`)       | Opposite condition                  | `await expect(page.locator('#popup')).not.toBeVisible();`                                  |
| Collection             | Multiple elements                   | `await expect(items).toHaveCount(3);`                                                      |
| Custom / JS Evaluation | Complex logic                       | `expect(Number(score)).toBeGreaterThan(80);`                                               |

---
