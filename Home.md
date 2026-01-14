Welcome to the Playwright_Automation_VScode wiki!
1. Installation:
- Install Node JS
- Install IDE VS Code
- run "npm init playwright@latest"
- Setup github for the yml file and set true during the setup

=> Check playwright version "npm playwright -v"
=> For help run "npx playwright -h"

Setup the IDE
- Install Microsoft Playwright Extension "Playwright test for VSCode"
- From View->Command Palette type Playwright and install all the browser ext

2. Adding Trace
- Start

// adding trace options

await page.context().tracing.start({ screenshots: true, snapshots: true });

- Stop

// stop tracing and export it into a zip archive

await page.context().tracing.stop({ path: 'Test-trace.zip' });

- to view the trace file run: npx playwright show-trace Test-trace.zip

3. Object Selector Examples

//using any object property

await page.click('id=user-name');
await page.locator('id=user-name').fill('Edison');
await page.locator('[id=user-name]').fill('Einstein');

//using css selector

await page.locator('#login-button').click();

//using xpath selector

await page.locator('xpath=//input[@name="password"]').fill('Faraday');
await page.locator('//input[@name="password"]').fill('Saturday');

//using text selector

await page.locator('text=Login').click();
await page.locator('input:has-text("Login")').click(); 
