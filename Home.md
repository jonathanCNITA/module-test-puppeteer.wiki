Welcome to the module-test-puppeteer wiki!

[doc puppeteer](https://developers.google.com/web/tools/puppeteer/)


**Read all tests**
```
npm test
```
**Read one test:**
````
$ npm test --runTestByPath signin.test.js
````

# Main elements

starting page
```
const timeout = 15000

describe("customName", () => {
  
    test('customMname', async () => {
    await page.goto('http://sitetotest.com')
    //-- write tests here
    }, timeout)

 
    beforeAll(async () => {
        // open tab in the browser
        page = await global.__BROWSER__.newPage()
    }, timeout)

})

```