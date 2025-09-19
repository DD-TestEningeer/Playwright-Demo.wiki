# 📑 Web Automation – Complete Interactions Notes

## **Objective**

By the end of this guide, learners will be able to:

* Understand all types of **Web UI interactions**
* Handle **text inputs, buttons, dropdowns, checkboxes, radio buttons, links, alerts, frames, and dynamic elements**
* Apply **best practices** for reliable automation

---

## **1. Page Navigation**

### **Operations**

* **Open URL**
* **Navigate back/forward**
* **Refresh page**
* **Get page title/URL**

### **Examples**

```javascript
// Playwright
await page.goto('https://example.com');
await page.reload();
await page.goBack();
await page.goForward();
const title = await page.title();
const url = page.url();
```

**Best Practices**

* Wait for page load before interacting
* Use explicit waits instead of sleep for stability

---

## **2. Text Fields / Input Boxes**

### **Operations**

* Enter text (`sendKeys` / `fill`)
* Clear text (`clear`)
* Read text (`getValue`)
* Handle dynamic placeholders

### **Example**

```javascript
await page.fill('#username', 'testuser');       // Enter text
await page.fill('#password', 'password123');   // Enter password
const value = await page.inputValue('#username'); // Get text
```

**Tips**

* Always **wait for element to be visible** before entering text
* Use **wrapper functions** for repeated text entry

---

## **3. Buttons / Clickable Elements**

### **Operations**

* Click button
* Double click
* Right click / context click
* Hover before clicking

### **Example**

```javascript
await page.click('#loginBtn');         // Single click
await page.dblclick('#editBtn');       // Double click
await page.click('#menu', {button: 'right'}); // Right click
await page.hover('#menu');             // Hover
```

**Best Practices**

* Use **unique locators** (id, data-testid)
* Wait until **button is clickable**

---

## **4. Links / Navigation Anchors**

### **Operations**

* Click links
* Verify link text
* Get href attribute

### **Example**

```javascript
await page.click('a[href="/dashboard"]');  
const linkText = await page.textContent('a#homeLink');  
const href = await page.getAttribute('a#homeLink', 'href');
```

**Tip:** Avoid hard-coded waits; use `waitForNavigation` when clicking links that load new pages.

---

## **5. Dropdowns / Select Boxes**

### **Operations**

* Select by **visible text**
* Select by **value**
* Select by **index**
* Handle **multi-select** dropdowns

### **Example**

```javascript
// Single select
await page.selectOption('#country', { label: 'India' });
await page.selectOption('#country', { value: 'IN' });
await page.selectOption('#country', { index: 3 });

// Multi-select
await page.selectOption('#colors', [{ label: 'Red' }, { label: 'Blue' }]);
```

**Tips**

* Prefer `data-testid` for stable locators
* Always validate **selected option**

---

## **6. Checkboxes**

### **Operations**

* Check / uncheck
* Verify state

### **Example**

```javascript
const checkbox = page.locator('#agree');
if (!(await checkbox.isChecked())) {
    await checkbox.check();  // Check
}
await checkbox.uncheck();     // Uncheck
```

**Tip:** Avoid hard-coded waits; always **check current state** before action.

---

## **7. Radio Buttons**

### **Operations**

* Select option
* Verify selected option

### **Example**

```javascript
await page.check('input[name="gender"][value="male"]');  
const isSelected = await page.isChecked('input[name="gender"][value="male"]');  
```

**Best Practices**

* Use **name + value locators** for radio buttons
* Never click blindly; verify first

---

## **8. Alerts / Pop-ups / Dialogs**

### **Operations**

* Accept alert
* Dismiss alert
* Get alert text
* Enter text in prompt

### **Example**

```javascript
page.on('dialog', async dialog => {
    console.log(dialog.message());
    await dialog.accept('InputText');  // Accept with text (if prompt)
});
await page.click('#triggerAlert');      // Trigger alert
```

**Tip:** Always handle alerts in **test scope** to avoid blocking execution.

---

## **9. Frames / iFrames**

### **Operations**

* Switch to frame
* Interact with elements inside frame

### **Example**

```javascript
const frame = page.frame({ name: 'frame1' });
await frame.fill('#username', 'testuser');
await frame.click('#submit');
```

**Tips**

* Use **frame name or URL** to locate frame
* Always **wait for frame to load**

---

## **10. Tables / Dynamic Data**

### **Operations**

* Read rows/columns
* Click button in table row
* Verify cell data

### **Example**

```javascript
const rows = page.locator('table#users tbody tr');
const count = await rows.count();
for (let i=0; i<count; i++) {
    const username = await rows.nth(i).locator('td.username').textContent();
    if(username === 'testuser') {
        await rows.nth(i).locator('button.delete').click();
    }
}
```

**Tip:** Use **locator chaining** to interact with dynamic table elements reliably.

---

## **11. Mouse / Keyboard Interactions**

### **Operations**

* Hover, drag and drop, scroll, keyboard shortcuts

### **Example**

```javascript
await page.hover('#menu');                        // Hover
await page.dragAndDrop('#source', '#target');    // Drag and drop
await page.keyboard.press('Enter');              // Keyboard action
await page.keyboard.type('Hello World');         // Type text
```

**Tip:** Use Playwright’s **built-in wait** with these actions for stability.

---

## **12. File Upload / Download**

### **File Upload**

```javascript
await page.setInputFiles('input[type="file"]', 'path/to/file.txt');
```

### **File Download**

```javascript
const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.click('#downloadBtn')
]);
console.log(await download.path());
```

**Best Practices**

* Validate file exists after upload/download
* Use temp folder for testing

---

## **13. Waiting / Synchronization**

### **Operations**

* Wait for element visible / clickable
* Wait for network idle
* Explicit wait vs auto-wait

### **Example**

```javascript
await page.waitForSelector('#submit', { state: 'visible' });
await page.waitForLoadState('networkidle');
```

**Tip:** Avoid `sleep` or `wait(5000)`; prefer Playwright auto-wait.

---

## **14. Assertions / Validations**

### **Operations**

* Validate element visible / text / value
* Validate page title / URL

### **Example**

```javascript
const title = await page.title();
expect(title).toBe('Dashboard');
await expect(page.locator('#welcome')).toHaveText('Welcome, TestUser');
await expect(page.locator('#submit')).toBeVisible();
```

---

## **15. Screenshots / Visual Validation**

### **Operations**

* Capture screenshot
* Capture element screenshot

### **Example**

```javascript
await page.screenshot({ path: 'reports/screenshots/fullpage.png', fullPage: true });
await page.locator('#logo').screenshot({ path: 'reports/screenshots/logo.png' });
```

**Tip:** Useful for regression & debugging failed tests

---

## **16. Drag and Drop / Slider / Complex Interactions**

### **Drag and Drop**

```javascript
await page.dragAndDrop('#source', '#target');
```

### **Slider**

```javascript
await page.locator('#slider').dragTo(page.locator('#targetPos'));
```

**Tip:** Use bounding box or coordinates for precision if element doesn’t support native drag.

---

## **17. Frames / Modal / Pop-up Windows**

### **Modal**

```javascript
await page.locator('#openModal').click();
await page.locator('#modalClose').click();
```

### **New Window / Tab**

```javascript
const [newPage] = await Promise.all([
    context.waitForEvent('page'),
    page.click('#openNewTab')
]);
await newPage.waitForLoadState();
```

---

## **18. Best Practices for Web Interactions**

1. **Always wait for element** visibility before actions
2. Prefer **stable locators**: id, data-testid, name
3. Avoid hard-coded sleeps; use **auto-wait / explicit wait**
4. Use **wrapper methods** for repeated actions
5. Validate **state before clicking** (checkbox, radio, button)
6. Capture **screenshots/videos** for failed interactions

---

