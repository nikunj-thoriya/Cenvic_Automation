# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: login/Login.spec.ts >> Login >> TC-LOGIN-022: To verify login trims leading spaces in the email field and proceeds
- Location: tests/login/Login.spec.ts:250:3

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected: "https://cenvicagencydev.alliancetek.net/app/dashboard"
Received: "https://cenvicagencydev.alliancetek.net/login"
Timeout:  13000ms

Call log:
  - Expect "toHaveURL" with timeout 13000ms
    29 × locator resolved to <html lang="en">…</html>
       - unexpected value "https://cenvicagencydev.alliancetek.net/login"

```

```yaml
- img "Logo Icon"
- heading "Voices That Convert." [level=1]
- heading "Collect, manage, and showcase authentic video testimonials that build trust and drive real business impact." [level=3]
- list:
  - listitem: QR-based video collection
  - listitem: Powerful analytics dashboard
  - listitem: Secure & compliant platform
- heading "CENVIC helped us turn real customer experiences into our strongest marketing asset." [level=3]
- paragraph: Mark Wood
- img "Login Cover"
- img "Cenvic Logo"
- heading "Welcome Back." [level=3]
- paragraph: Log in to your account below.
- group:
  - text: Email Address *
  - textbox "Email Address *":
    - /placeholder: Enter Your Email Address
    - text: nikunj.thoriya@alliancetek.com
  - text: Password *
  - textbox "Password *":
    - /placeholder: Enter Your Password
    - text: Abc@12340
  - button "Show password"
  - checkbox "Remember Me"
  - text: Remember Me
  - link "Forgot Password?":
    - /url: /forgot-password
  - button "Logging in…" [disabled]
  - paragraph:
    - text: Don't have an account?
    - link "Request Access.":
      - /url: /get-started
  - text: or
  - link "Back to Home":
    - /url: /
    - img
    - text: Back to Home
```

# Test source

```ts
  156 |   );
  157 | 
  158 |   test(
  159 |     'TC-LOGIN-014: To verify the password is masked by default',
  160 |     { tag: ['@Medium', '@Positive', '@Functional', '@UI', '@Security'] },
  161 |     async ({ loginPage }) => {
  162 |       await loginPage.goto();
  163 |       await loginPage.enterPassword(inputs.maskedPasswordSample);
  164 |       await expect(loginPage.passwordField).toHaveAttribute('type', 'password');
  165 |     },
  166 |   );
  167 | 
  168 |   test(
  169 |     'TC-LOGIN-015: To verify Show password reveals the password and Hide password masks it again',
  170 |     { tag: ['@Medium', '@Positive', '@Functional', '@UI'] },
  171 |     async ({ loginPage }) => {
  172 |       await loginPage.goto();
  173 |       await loginPage.enterPassword(inputs.maskedPasswordSample);
  174 |       await loginPage.showPasswordButton.click();
  175 |       await expect(loginPage.passwordField).toHaveAttribute('type', 'text');
  176 |       await loginPage.hidePasswordButton.click();
  177 |       await expect(loginPage.passwordField).toHaveAttribute('type', 'password');
  178 |     },
  179 |   );
  180 | 
  181 |   test(
  182 |     'TC-LOGIN-016: To verify the Remember Me checkbox can be checked and unchecked',
  183 |     { tag: ['@Low', '@Positive', '@Functional', '@UI'] },
  184 |     async ({ loginPage }) => {
  185 |       await loginPage.goto();
  186 |       await loginPage.rememberMeCheckbox.check();
  187 |       await expect(loginPage.rememberMeCheckbox).toBeChecked();
  188 |       await loginPage.rememberMeCheckbox.uncheck();
  189 |       await expect(loginPage.rememberMeCheckbox).not.toBeChecked();
  190 |     },
  191 |   );
  192 | 
  193 |   test(
  194 |     'TC-LOGIN-017: To verify clicking the Remember Me label toggles the checkbox',
  195 |     { tag: ['@Low', '@Positive', '@Functional', '@UI', '@Regression'] },
  196 |     async ({ loginPage }) => {
  197 |       await loginPage.goto();
  198 |       await loginPage.rememberMeLabel.click();
  199 |       await expect(loginPage.rememberMeCheckbox).toBeChecked();
  200 |       await loginPage.rememberMeLabel.click();
  201 |       await expect(loginPage.rememberMeCheckbox).not.toBeChecked();
  202 |     },
  203 |   );
  204 | 
  205 |   test(
  206 |     'TC-LOGIN-018: To verify the Forgot Password link opens its page and Back to Login returns to the Login page',
  207 |     { tag: ['@Medium', '@Positive', '@Functional', '@UI', '@Integration'] },
  208 |     async ({ page, loginPage }) => {
  209 |       await loginPage.goto();
  210 |       await loginPage.forgotPasswordLink.click();
  211 |       await expect(page).toHaveURL(routes.forgotPassword);
  212 |       await loginPage.backToLoginButton.click();
  213 |       await loginPage.expectLoaded();
  214 |     },
  215 |   );
  216 | 
  217 |   test(
  218 |     'TC-LOGIN-019: To verify the Request Access link opens its page and the Login link returns to the Login page',
  219 |     { tag: ['@Medium', '@Positive', '@Functional', '@UI', '@Integration'] },
  220 |     async ({ page, loginPage }) => {
  221 |       await loginPage.goto();
  222 |       await loginPage.requestAccessLink.click();
  223 |       await expect(page).toHaveURL(routes.requestAccess);
  224 |       await loginPage.loginLink.click();
  225 |       await loginPage.expectLoaded();
  226 |     },
  227 |   );
  228 | 
  229 |   test(
  230 |     'TC-LOGIN-020: To verify the Back to Home link returns to the home page',
  231 |     { tag: ['@Low', '@Positive', '@Functional', '@UI', '@Integration'] },
  232 |     async ({ homePage, loginPage }) => {
  233 |       await loginPage.goto();
  234 |       await loginPage.backToHomeLink.click();
  235 |       await homePage.expectLoaded(routes.home);
  236 |     },
  237 |   );
  238 | 
  239 |   test(
  240 |     'TC-LOGIN-021: To verify login with an email missing the domain extension shows the valid email message',
  241 |     { tag: ['@Medium', '@Negative', '@Functional', '@Validation', '@UI'] },
  242 |     async ({ loginPage }) => {
  243 |       await loginPage.goto();
  244 |       await loginPage.login(inputs.emailWithoutDomainExtension, inputs.unregisteredPassword);
  245 |       await loginPage.expectValidationMessage(messages.invalidEmail);
  246 |       await loginPage.expectLoaded();
  247 |     },
  248 |   );
  249 | 
  250 |   test(
  251 |     'TC-LOGIN-022: To verify login trims leading spaces in the email field and proceeds',
  252 |     { tag: ['@Medium', '@Positive', '@Functional', '@Validation'] },
  253 |     async ({ page, loginPage, userCredentials }) => {
  254 |       await loginPage.goto();
  255 |       await loginPage.login(`  ${userCredentials.username}`, userCredentials.password);
> 256 |       await expect(page).toHaveURL(routes.dashboard);
      |                          ^ Error: expect(page).toHaveURL(expected) failed
  257 |     },
  258 |   );
  259 | 
  260 |   test(
  261 |     'TC-LOGIN-024: To verify email case sensitivity during login',
  262 |     { tag: ['@Medium', '@Positive', '@Functional', '@Validation'] },
  263 |     async ({ page, loginPage, userCredentials }) => {
  264 |       await loginPage.goto();
  265 |       await loginPage.login(userCredentials.username.toUpperCase(), userCredentials.password);
  266 |       await expect(page).toHaveURL(routes.dashboard);
  267 |     },
  268 |   );
  269 | 
  270 |   test(
  271 |     'TC-LOGIN-025: To verify email addresses containing valid special characters',
  272 |     { tag: ['@Medium', '@Positive', '@Functional', '@Validation'] },
  273 |     async ({ page, loginPage }) => {
  274 |       for (const email of inputs.standardSpecialCharacterEmails) {
  275 |         await loginPage.goto();
  276 |         await loginPage.login(email, inputs.unregisteredPassword);
  277 |         // A well-formed email passes the format check and reaches the server, which does not know it.
  278 |         await loginPage.expectToast(messages.toastTitle, messages.emailNotRegistered);
  279 |         await expect(page.getByText(messages.invalidEmail, { exact: true })).toBeHidden();
  280 |       }
  281 |     },
  282 |   );
  283 | 
  284 |   test(
  285 |     'TC-LOGIN-027: To verify login prevents SQL injection attempts',
  286 |     { tag: ['@High', '@Negative', '@Functional', '@Validation', '@Security'] },
  287 |     async ({ loginPage }) => {
  288 |       await loginPage.goto();
  289 |       await loginPage.loginByTyping(inputs.sqlInjectionEmail, inputs.sqlInjectionPassword);
  290 |       await loginPage.expectValidationMessage(messages.invalidEmail);
  291 |       await loginPage.expectLoaded();
  292 |     },
  293 |   );
  294 | 
  295 |   test(
  296 |     'TC-LOGIN-028: To verify the account is not locked after repeated failed login attempts',
  297 |     { tag: ['@High', '@Negative', '@Functional', '@Security'] },
  298 |     async ({ page, loginPage, userCredentials }) => {
  299 |       for (let attempt = 0; attempt < lockout.failedAttempts; attempt++) {
  300 |         await loginPage.goto();
  301 |         await loginPage.login(userCredentials.username, inputs.incorrectPassword);
  302 |         await loginPage.expectLoginRejected();
  303 |       }
  304 | 
  305 |       // Account lockout is not implemented, so the valid credentials must still work.
  306 |       await loginPage.goto();
  307 |       await loginPage.login(userCredentials.username, userCredentials.password);
  308 |       await expect(page).toHaveURL(routes.dashboard);
  309 |     },
  310 |   );
  311 | 
  312 |   test(
  313 |     'TC-LOGIN-029: To verify login keyboard navigation using Tab and Enter',
  314 |     { tag: ['@Medium', '@Positive', '@Functional', '@Accessibility'] },
  315 |     async ({ page, loginPage, userCredentials }) => {
  316 |       await loginPage.goto();
  317 |       await loginPage.emailField.focus();
  318 |       await page.keyboard.type(userCredentials.username);
  319 |       await page.keyboard.press('Tab');
  320 |       await expect(loginPage.passwordField).toBeFocused();
  321 |       await page.keyboard.type(userCredentials.password);
  322 |       await page.keyboard.press('Enter');
  323 |       await expect(page).toHaveURL(routes.dashboard);
  324 |     },
  325 |   );
  326 | 
  327 |   test(
  328 |     'TC-LOGIN-030: To verify Remember Me persistence after closing and reopening the browser',
  329 |     { tag: ['@Medium', '@Positive', '@Functional', '@Integration', '@Security'] },
  330 |     async ({ page, loginPage, userCredentials, browser }) => {
  331 |       await loginPage.goto();
  332 |       await loginPage.rememberMeCheckbox.check();
  333 |       await loginPage.login(userCredentials.username, userCredentials.password);
  334 |       await expect(page).toHaveURL(routes.dashboard);
  335 | 
  336 |       // Simulate closing and reopening the browser: carry the saved storage state into a brand-new context.
  337 |       const storageState = await page.context().storageState();
  338 |       const reopenedContext = await browser.newContext({ storageState });
  339 |       const reopenedPage = await reopenedContext.newPage();
  340 |       await reopenedPage.goto(routes.dashboard);
  341 |       await expect(reopenedPage).toHaveURL(routes.dashboard);
  342 |       await reopenedContext.close();
  343 |     },
  344 |   );
  345 | 
  346 |   test(
  347 |     'TC-LOGIN-032: To verify the login page is usable on a mobile viewport',
  348 |     { tag: ['@Low', '@Positive', '@Functional', '@UI', '@Regression'] },
  349 |     async ({ page, loginPage, userCredentials }) => {
  350 |       await page.setViewportSize(MOBILE_VIEWPORT);
  351 |       await loginPage.goto();
  352 |       await expect(loginPage.emailField).toBeVisible();
  353 |       await expect(loginPage.passwordField).toBeVisible();
  354 |       await expect(loginPage.loginButton).toBeVisible();
  355 |       await expectNoHorizontalOverflow(page);
  356 |       await loginPage.login(userCredentials.username, userCredentials.password);
```