# 📑 Playwright Keywords for Web Automation

**Objective:**

* Cover **all possible Playwright keywords** used in real-world automation projects
* Include **category, one-line explanation, and example**
* Serve as a **training-ready reference for learners and teams**

---

## **1. Test Suite / Test Case Keywords**

| Keyword             | Category   | Explanation                     | Example                                                          |
| ------------------- | ---------- | ------------------------------- | ---------------------------------------------------------------- |
| `test.describe()`   | Test Suite | Group related tests together    | `test.describe('Login Suite', () => { /* tests */ });`           |
| `test()`            | Test Case  | Define an individual test       | `test('Verify login', async ({ page }) => {});`                  |
| `test.only()`       | Test Case  | Run only this test              | `test.only('Login test', async ({ page }) => {});`               |
| `test.skip()`       | Test Case  | Skip this test                  | `test.skip('Skip test', async ({ page }) => {});`                |
| `test.fixme()`      | Test Case  | Mark test as broken / needs fix | `test.fixme('Feature not implemented', async ({ page }) => {});` |
| `test.beforeAll()`  | Hook       | Run once before all tests       | `test.beforeAll(async () => {});`                                |
| `test.afterAll()`   | Hook       | Run once after all tests        | `test.afterAll(async () => {});`                                 |
| `test.beforeEach()` | Hook       | Run before each test            | `test.beforeEach(async ({ page }) => {});`                       |
| `test.afterEach()`  | Hook       | Run after each test             | `test.afterEach(async ({ page }) => {});`                        |

---

## **2. Browser / Context Keywords**

| Keyword                | Category | Explanation                     | Example                                                       |
| ---------------------- | -------- | ------------------------------- | ------------------------------------------------------------- |
| `chromium.launch()`    | Browser  | Launch Chromium browser         | `const browser = await chromium.launch({ headless: false });` |
| `firefox.launch()`     | Browser  | Launch Firefox                  | `const browser = await firefox.launch();`                     |
| `webkit.launch()`      | Browser  | Launch WebKit                   | `const browser = await webkit.launch();`                      |
| `browser.newContext()` | Context  | Create isolated browser session | `const context = await browser.newContext();`                 |
| `context.newPage()`    | Page     | Open new page in context        | `const page = await context.newPage();`                       |
| `browser.close()`      | Browser  | Close browser                   | `await browser.close();`                                      |
| `context.close()`      | Context  | Close browser context           | `await context.close();`                                      |

---

## **3. Page Navigation Keywords**

| Keyword                   | Category   | Explanation           | Example                                       |
| ------------------------- | ---------- | --------------------- | --------------------------------------------- |
| `page.goto()`             | Navigation | Navigate to URL       | `await page.goto('https://example.com');`     |
| `page.reload()`           | Navigation | Reload page           | `await page.reload();`                        |
| `page.goBack()`           | Navigation | Go back in history    | `await page.goBack();`                        |
| `page.goForward()`        | Navigation | Go forward in history | `await page.goForward();`                     |
| `page.waitForLoadState()` | Wait       | Wait for page load    | `await page.waitForLoadState('networkidle');` |

---

## **4. Locators / Element Keywords**

| Keyword                   | Category | Explanation                    | Example                                                           |
| ------------------------- | -------- | ------------------------------ | ----------------------------------------------------------------- |
| `page.locator()`          | Locator  | Locate element using CSS/XPath | `const btn = page.locator('#submit');`                            |
| `page.getByText()`        | Locator  | Locate element by text         | `await page.getByText('Login').click();`                          |
| `page.getByRole()`        | Locator  | Locate by ARIA role            | `await page.getByRole('button', { name: 'Submit' }).click();`     |
| `page.getByPlaceholder()` | Locator  | Locate input by placeholder    | `await page.getByPlaceholder('Username').fill('admin');`          |
| `locator.first()`         | Locator  | Get first element              | `await page.locator('.item').first().click();`                    |
| `locator.nth(index)`      | Locator  | Get nth element                | `await page.locator('.item').nth(2).click();`                     |
| `locator.last()`          | Locator  | Get last element               | `await page.locator('.item').last().click();`                     |
| `locator.filter()`        | Locator  | Filter elements by conditions  | `await page.locator('li').filter({ hasText: 'Active' }).click();` |
| `locator.locator()`       | Locator  | Nested locator inside another  | `await page.locator('ul').locator('li').click();`                 |

---

## **5. Element Interaction Keywords**

| Keyword                    | Category    | Explanation                      | Example                                                      |
| -------------------------- | ----------- | -------------------------------- | ------------------------------------------------------------ |
| `fill()`                   | Interaction | Enter text                       | `await page.fill('#username', 'admin');`                     |
| `type()`                   | Interaction | Type text character by character | `await page.type('#username', 'admin');`                     |
| `click()`                  | Interaction | Click element                    | `await page.click('#loginBtn');`                             |
| `dblclick()`               | Interaction | Double click element             | `await page.dblclick('#editBtn');`                           |
| `hover()`                  | Interaction | Hover over element               | `await page.hover('#menu');`                                 |
| `press()`                  | Interaction | Press key                        | `await page.press('#username', 'Enter');`                    |
| `check()`                  | Interaction | Check checkbox/radio             | `await page.check('#subscribe');`                            |
| `uncheck()`                | Interaction | Uncheck checkbox                 | `await page.uncheck('#subscribe');`                          |
| `selectOption()`           | Interaction | Select dropdown option           | `await page.selectOption('#country', 'India');`              |
| `focus()`                  | Interaction | Focus element                    | `await page.locator('#username').focus();`                   |
| `scrollIntoViewIfNeeded()` | Interaction | Scroll element into view         | `await page.locator('#bottomBtn').scrollIntoViewIfNeeded();` |
| `clear()`                  | Interaction | Clear input value                | `await page.locator('#search').clear();`                     |

---

## **6. Wait / Synchronization Keywords**

| Keyword              | Category | Explanation                        | Example                                                           |
| -------------------- | -------- | ---------------------------------- | ----------------------------------------------------------------- |
| `waitForSelector()`  | Wait     | Wait for element                   | `await page.waitForSelector('#submitBtn');`                       |
| `waitForTimeout()`   | Wait     | Wait fixed milliseconds            | `await page.waitForTimeout(3000);`                                |
| `waitForLoadState()` | Wait     | Wait until page load               | `await page.waitForLoadState('domcontentloaded');`                |
| `locator.waitFor()`  | Wait     | Wait until locator meets condition | `await page.locator('#submitBtn').waitFor({ state: 'visible' });` |

---

## **7. Assertion Keywords**

| Keyword             | Category  | Explanation                     | Example                                                                                    |
| ------------------- | --------- | ------------------------------- | ------------------------------------------------------------------------------------------ |
| `expect()`          | Assertion | Base assertion method           | `await expect(page.locator('#submitBtn')).toBeVisible();`                                  |
| `toBeVisible()`     | Assertion | Verify element is visible       | `await expect(page.locator('#submitBtn')).toBeVisible();`                                  |
| `toBeHidden()`      | Assertion | Verify element is hidden        | `await expect(page.locator('#popup')).toBeHidden();`                                       |
| `toBeEnabled()`     | Assertion | Verify element is enabled       | `await expect(page.locator('#email')).toBeEnabled();`                                      |
| `toBeDisabled()`    | Assertion | Verify element is disabled      | `await expect(page.locator('#username')).toBeDisabled();`                                  |
| `toBeChecked()`     | Assertion | Verify checkbox/radio checked   | `await expect(page.locator('#subscribe')).toBeChecked();`                                  |
| `toBeUnchecked()`   | Assertion | Verify checkbox/radio unchecked | `await expect(page.locator('#subscribe')).toBeUnchecked();`                                |
| `toHaveText()`      | Assertion | Verify exact text               | `await expect(page.locator('#welcome')).toHaveText('Hello');`                              |
| `toContainText()`   | Assertion | Verify partial text             | `await expect(page.locator('#welcome')).toContainText('Hello');`                           |
| `toHaveValue()`     | Assertion | Verify input value              | `await expect(page.locator('#email')).toHaveValue('test@example.com');`                    |
| `toHaveAttribute()` | Assertion | Verify attribute value          | `await expect(page.locator('#username')).toHaveAttribute('placeholder','Enter Username');` |
| `toHaveCount()`     | Assertion | Verify number of elements       | `await expect(page.locator('.list-item')).toHaveCount(5);`                                 |
| `toHaveURL()`       | Assertion | Verify current page URL         | `await expect(page).toHaveURL('https://example.com/dashboard');`                           |
| `toHaveTitle()`     | Assertion | Verify page title               | `await expect(page).toHaveTitle('Dashboard');`                                             |
| `not`               | Assertion | Negate assertion                | `await expect(page.locator('#popup')).not.toBeVisible();`                                  |

---

## **8. Frames / Iframe Keywords**

| Keyword           | Category | Explanation                  | Example                                                                              |
| ----------------- | -------- | ---------------------------- | ------------------------------------------------------------------------------------ |
| `frameLocator()`  | Frame    | Locate element inside iframe | `const frame = page.frameLocator('#iframeID'); await frame.locator('#btn').click();` |
| `page.frame()`    | Frame    | Access frame by name or URL  | `const frame = page.frame({ name: 'frameName' });`                                   |
| `frame.locator()` | Frame    | Locate element inside frame  | `await frame.locator('#submit').click();`                                            |

---

## **9. Dialog / Alert Keywords**

| Keyword             | Category | Explanation                   | Example                                                          |
| ------------------- | -------- | ----------------------------- | ---------------------------------------------------------------- |
| `page.on('dialog')` | Dialog   | Handle alert, confirm, prompt | `page.on('dialog', async dialog => { await dialog.accept(); });` |
| `dialog.accept()`   | Dialog   | Accept alert/prompt           | `await dialog.accept();`                                         |
| `dialog.dismiss()`  | Dialog   | Dismiss alert/prompt          | `await dialog.dismiss();`                                        |
| `dialog.message()`  | Dialog   | Get dialog message            | `console.log(dialog.message());`                                 |

---

## **10. Mouse / Keyboard Keywords**

| Keyword                 | Category | Explanation            | Example                               |
| ----------------------- | -------- | ---------------------- | ------------------------------------- |
| `page.mouse.move(x,y)`  | Mouse    | Move mouse pointer     | `await page.mouse.move(100,200);`     |
| `page.mouse.click(x,y)` | Mouse    | Click at coordinates   | `await page.mouse.click(150,250);`    |
| `page.mouse.down()`     | Mouse    | Mouse button down      | `await page.mouse.down();`            |
| `page.mouse.up()`       | Mouse    | Mouse button up        | `await page.mouse.up();`              |
| `page.keyboard.type()`  | Keyboard | Type text via keyboard | `await page.keyboard.type('Hello');`  |
| `page.keyboard.press()` | Keyboard | Press key              | `await page.keyboard.press('Enter');` |
| `page.keyboard.down()`  | Keyboard | Key down               | `await page.keyboard.down('Shift');`  |
| `page.keyboard.up()`    | Keyboard | Key up                 | `await page.keyboard.up('Shift');`    |

---

## **11. File Upload / Download Keywords**

| Keyword                         | Category      | Explanation              | Example                                                                                                |
| ------------------------------- | ------------- | ------------------------ | ------------------------------------------------------------------------------------------------------ |
| `page.setInputFiles()`          | File Upload   | Upload file              | `await page.setInputFiles('#fileInput', 'C:/test.txt');`                                               |
| `page.waitForEvent('download')` | File Download | Wait for download        | `const [download] = await Promise.all([ page.waitForEvent('download'), page.click('#downloadBtn') ]);` |
| `download.path()`               | File Download | Get downloaded file path | `console.log(await download.path());`                                                                  |

---

## **12. Screenshot / Video Keywords**

| Keyword             | Category   | Explanation           | Example                                                                          |
| ------------------- | ---------- | --------------------- | -------------------------------------------------------------------------------- |
| `page.screenshot()` | Screenshot | Capture screenshot    | `await page.screenshot({ path: 'screen.png', fullPage: true });`                 |
| `recordVideo`       | Video      | Record test execution | `const context = await browser.newContext({ recordVideo: { dir: 'videos/' } });` |

---

## **13. Browser Context / Cookies / Storage Keywords**

| Keyword                                                    | Category     | Explanation               | Example                                                                |
| ---------------------------------------------------------- | ------------ | ------------------------- | ---------------------------------------------------------------------- |
| `context.cookies()`                                        | Cookies      | Get all cookies           | `const cookies = await context.cookies();`                             |
| `context.addCookies()`                                     | Cookies      | Add cookies to context    | `await context.addCookies([{ name:'token', value:'abc' }]);`           |
| `page.evaluate()`                                          | JS Execution | Run JS in browser context | `const title = await page.evaluate(() => document.title);`             |
| `page.evaluate(() => localStorage.setItem('key','value'))` | Storage      | Set local storage         | `await page.evaluate(() => localStorage.setItem('username','admin'));` |

---

## **14. Debug / Utility Keywords**

| Keyword              | Category | Explanation                              | Example                                                                 |
| -------------------- | -------- | ---------------------------------------- | ----------------------------------------------------------------------- |
| `page.pause()`       | Debug    | Pause execution for Playwright Inspector | `await page.pause();`                                                   |
| `console.log()`      | Debug    | Print values                             | `console.log(await page.locator('#username').inputValue());`            |
| `locator.evaluate()` | Utility  | Execute JS on element                    | `const val = await page.locator('#username').evaluate(el => el.value);` |

---

**This document includes all Playwright keywords and methods used in industry-standard web automation**, covering:

* **Test suite / test case management**
* **Hooks / setup / teardown**
* **Page navigation & waits**
* **Locators & element interactions**
* **Assertions**
* **Frames, dialogs, multiple pages**
* **Mouse & keyboard actions**
* **File upload/download, screenshots/videos**
* **Browser context, cookies, storage**
* **Debugging & utilities**
