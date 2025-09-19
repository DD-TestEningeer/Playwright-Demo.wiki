# 📑 Playwright Locator Strategy

## **Objective**

* Learn locator strategies **with real-world examples**
* Understand which locator to choose for **stability and maintainability**
* Practice on publicly available test websites

---

## **1. By ID**

* **Use Case:** Unique elements
* **Sample Website:** [[Demo QA – Text Box](https://demoqa.com/text-box)](https://demoqa.com/text-box)
* **Element:** Full Name Input

```html
<input id="userName" type="text" />
```

* **Playwright Example:**

```javascript
await page.fill('#userName', 'John Doe');
```

---

## **2. By Class**

* **Use Case:** Styling or repeated elements
* **Sample Website:** [[The-Internet – Checkboxes](https://the-internet.herokuapp.com/checkboxes)](https://the-internet.herokuapp.com/checkboxes)
* **Element:** Checkbox container

```html
<input type="checkbox" class="checkbox">
```

* **Playwright Example:**

```javascript
await page.check('.checkbox');  // Checks the first checkbox
```

---

## **3. By Attribute**

* **Use Case:** Forms, buttons, dynamic elements
* **Sample Website:** [[Demo QA – Buttons](https://demoqa.com/buttons)](https://demoqa.com/buttons)
* **Element:** Double Click Button

```html
<button type="button" id="doubleClickBtn">Double Click Me</button>
```

* **Playwright Example:**

```javascript
await page.dblclick('button[type="button"]#doubleClickBtn');
```

---

## **4. By Text / has-text**

* **Use Case:** Buttons, links, visible text
* **Sample Website:** [[The-Internet – Add/Remove Elements](https://the-internet.herokuapp.com/add_remove_elements/)](https://the-internet.herokuapp.com/add_remove_elements/)
* **Element:** Add Element Button

```html
<button onclick="addElement()">Add Element</button>
```

* **Playwright Example:**

```javascript
await page.click('text=Add Element');
```

---

## **5. By Role**

* **Use Case:** Accessibility-compliant elements
* **Sample Website:** [[Demo QA – Radio Button](https://demoqa.com/radio-button)](https://demoqa.com/radio-button)
* **Element:** Yes Radio Button

```html
<input type="radio" id="yesRadio" name="like" value="yes" />
<label for="yesRadio">Yes</label>
```

* **Playwright Example:**

```javascript
await page.getByRole('radio', { name: 'Yes' }).check();
```

---

## **6. By Placeholder / Label**

* **Use Case:** Forms
* **Sample Website:** [[Demo QA – Text Box](https://demoqa.com/text-box)](https://demoqa.com/text-box)
* **Element:** Email Input

```html
<input id="userEmail" placeholder="name@example.com" type="email" />
```

* **Playwright Example:**

```javascript
await page.getByPlaceholder('name@example.com').fill('test@example.com');
```

---

## **7. By Data Attribute**

* **Use Case:** Stable, automation-specific identifiers
* **Sample Website:** [[Demo QA – Buttons](https://demoqa.com/buttons)](https://demoqa.com/buttons)
* **Element:** Double Click Button with data-testid (hypothetical example)

```html
<button data-testid="doubleClickBtn">Double Click Me</button>
```

* **Playwright Example:**

```javascript
await page.locator('[data-testid="doubleClickBtn"]').dblclick();
```

---

## **8. XPath**

* **Use Case:** Complex hierarchy or parent-child navigation
* **Sample Website:** [[The-Internet – Tables](https://the-internet.herokuapp.com/tables)](https://the-internet.herokuapp.com/tables)
* **Element:** Table cell (example: first row, last name)

```html
<table id="table1">
  <tbody>
    <tr>
      <td>Smith</td>
    </tr>
  </tbody>
</table>
```

* **Playwright Example:**

```javascript
await page.locator('//table[@id="table1"]/tbody/tr[1]/td[1]').textContent();
```

---

## **9. Chained / Nested Locators**

* **Use Case:** Elements within a parent container
* **Sample Website:** [[Demo QA – Forms](https://demoqa.com/text-box)](https://demoqa.com/text-box)
* **Element:** Current Address inside form container

```html
<div id="userForm">
  <textarea id="currentAddress"></textarea>
</div>
```

* **Playwright Example:**

```javascript
const form = page.locator('#userForm');
await form.locator('#currentAddress').fill('123 Main St');
```

---

## **10. Dynamic / Parameterized Locators**

* **Use Case:** Dynamic IDs or texts
* **Sample Website:** [[The-Internet – Dynamic Controls](https://the-internet.herokuapp.com/dynamic_controls)](https://the-internet.herokuapp.com/dynamic_controls)
* **Element:** Remove/Add button with dynamic text

```html
<button id="btn">Remove</button>
```

* **Playwright Example:**

```javascript
const action = 'Remove';
await page.locator(`text=${action}`).click();
```

---

## **11. Nested / Scoped Locators**

* **Use Case:** Avoid ambiguity in repeated sections
* **Sample Website:** [[The-Internet – Checkboxes](https://the-internet.herokuapp.com/checkboxes)](https://the-internet.herokuapp.com/checkboxes)
* **Element:** Second checkbox inside container

```html
<form id="checkboxes">
  <input type="checkbox"> <!-- 1st -->
  <input type="checkbox"> <!-- 2nd -->
</form>
```

* **Playwright Example:**

```javascript
const form = page.locator('#checkboxes');
await form.locator('input').nth(1).check(); // second checkbox
```

---

## **12. Locator Assertions**

* **Visibility:** `await expect(locator).toBeVisible();`
* **Text:** `await expect(locator).toHaveText('Expected Text');`
* **Count:** `await expect(locator).toHaveCount(3);`

**Example:**

```javascript
const addButton = page.locator('text=Add Element');
await expect(addButton).toBeVisible();
await addButton.click();
await expect(page.locator('button.added-manually')).toHaveCount(1);
```

