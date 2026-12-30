# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: tests/hybrid.spec.ts >> Hybrid E2E Testing >> should create color via API and verify through UI
- Location: e2e/tests/hybrid.spec.ts:22:3

# Error details

```
Error: expect(received).toBe(expected) // Object.is equality

Expected: 201
Received: 200
```

# Test source

```ts
  1   | import { test, expect } from '../baseFixtures'
  2   | import { faker } from '@faker-js/faker'
  3   | 
  4   | /**
  5   |  * Test Suite: Hybrid E2E Testing
  6   |  *
  7   |  * This suite demonstrates how to use a hybrid testing approach. Instead of
  8   |  * relying entirely on the UI (which is slow and brittle) to set up test state,
  9   |  * we use direct backend API calls to quickly inject state, then use the UI
  10  |  * for the actual validations. This ensures fast execution and test isolation.
  11  |  */
  12  | test.describe('Hybrid E2E Testing', () => {
  13  |   let createdColorName: string | null = null
  14  | 
  15  |   test.afterEach(async ({ request }) => {
  16  |     if (createdColorName) {
  17  |       await request.delete(`/api/colors/${encodeURIComponent(createdColorName)}`).catch(() => {})
  18  |       createdColorName = null
  19  |     }
  20  |   })
  21  | 
  22  |   test('should create color via API and verify through UI', async ({ homePage, page, request }) => {
  23  |     const uniqueName = faker.string.alphanumeric(15)
  24  |     const newColor = { name: uniqueName, hex: '#8e44ad' }
  25  |     createdColorName = newColor.name
  26  | 
  27  |     // 1. Arrange - Use the API to set up the system's state before the test
  28  |     const createResponse = await request.post('/api/colors', {
  29  |       data: newColor
  30  |     })
> 31  |     expect(createResponse.status()).toBe(201)
      |                                     ^ Error: expect(received).toBe(expected) // Object.is equality
  32  | 
  33  |     // 2. Act - Navigate to the UI which will now fetch the new state
  34  |     await homePage.goto()
  35  | 
  36  |     // Since the dynamically-created color name isn't in en.json, labelFor()
  37  |     // returns the raw color name directly (t returns '' for unknown keys).
  38  |     const customBtn = page.getByRole('button', { name: `Change background to ${newColor.name}`, exact: true })
  39  | 
  40  |     // We use Playwright's waitForResponse to avoid static waits natively,
  41  |     // ensuring fast and deterministic execution.
  42  |     const responsePromise = page.waitForResponse(
  43  |       (resp) => resp.url().includes(`/api/colors/${newColor.name}`) && resp.status() === 200
  44  |     )
  45  |     await customBtn.click()
  46  |     await responsePromise
  47  | 
  48  |     // 3. Assert - Verify the behavior entirely via the UI layer
  49  |     await expect(homePage.currentColorText).toContainText(newColor.hex)
  50  | 
  51  |     // Check raw CSS to ensure correct visual rendering from DOM level
  52  |     await expect(homePage.header).toHaveCSS('background-color', 'rgb(142, 68, 173)')
  53  |   })
  54  | 
  55  |   test('pressing Enter on Cancel in ConfirmDialog does not delete persisted color', async ({
  56  |     homePage,
  57  |     page,
  58  |     request
  59  |   }) => {
  60  |     const uniqueName = `Cerulean ${faker.string.alphanumeric(8)}`
  61  |     const syntheticColor = { name: uniqueName, hex: '#007ba7' }
  62  |     createdColorName = syntheticColor.name
  63  | 
  64  |     const deleteRequests: string[] = []
  65  |     page.on('request', (req) => {
  66  |       if (req.method() === 'DELETE' && req.url().includes('/api/colors/')) {
  67  |         deleteRequests.push(req.url())
  68  |       }
  69  |     })
  70  | 
  71  |     await test.step('Arrange: seed synthetic color via API and open ConfirmDialog', async () => {
  72  |       const createResponse = await request.post('/api/colors', {
  73  |         data: syntheticColor
  74  |       })
  75  |       expect(createResponse.status()).toBe(201)
  76  |       expect(createResponse.headers()['content-type']).toContain('application/json')
  77  |       expect(await createResponse.json()).toMatchObject(syntheticColor)
  78  | 
  79  |       await homePage.goto()
  80  |       await homePage.openDeleteConfirm(syntheticColor.name)
  81  |       await expect(homePage.confirmCard).toBeVisible()
  82  |       await expect(homePage.confirmCancelBtn).toBeFocused()
  83  |     })
  84  | 
  85  |     await test.step('Act: press Enter while Cancel is focused', async () => {
  86  |       await page.keyboard.press('Enter')
  87  |     })
  88  | 
  89  |     await test.step('Assert: dialog closes, zero DELETE sent, and GET /api/colors retains color', async () => {
  90  |       await expect(homePage.confirmCard).not.toBeVisible()
  91  |       expect(deleteRequests).toHaveLength(0)
  92  |       await expect(page.getByRole('button', { name: `Edit color: ${syntheticColor.name}`, exact: true })).toBeVisible()
  93  | 
  94  |       const listResponse = await request.get('/api/colors')
  95  |       expect(listResponse.status()).toBe(200)
  96  |       expect(listResponse.headers()['content-type']).toContain('application/json')
  97  | 
  98  |       const colors = (await listResponse.json()) as Array<{ name: string; hex: string }>
  99  |       const persistedColor = colors.find((c) => c.name === syntheticColor.name)
  100 |       expect(persistedColor).toBeDefined()
  101 |       expect(persistedColor).toMatchObject(syntheticColor)
  102 |     })
  103 |   })
  104 | 
  105 |   test('an edit made in the UI is persisted', async ({ homePage, request }) => {
  106 |     const color = { name: `Teal ${faker.string.alphanumeric(8)}`, hex: '#008080' }
  107 |     const renamed = `Navy ${faker.string.alphanumeric(8)}`
  108 |     createdColorName = color.name
  109 |     expect((await request.post('/api/colors', { data: color })).status()).toBe(201)
  110 | 
  111 |     await homePage.goto()
  112 |     await homePage.clickEditChip(color.name)
  113 |     await homePage.pickerNameInput.fill(renamed)
  114 |     await homePage.pickerHexInput.fill('#000080')
  115 |     createdColorName = renamed
  116 |     await homePage.pickerSaveBtn.click()
  117 |     await expect(homePage.pickerCard).not.toBeVisible()
  118 | 
  119 |     const colors = (await (await request.get('/api/colors')).json()) as Array<{ name: string; hex: string }>
  120 |     expect(colors.find((c) => c.name === renamed)).toMatchObject({ name: renamed, hex: '#000080' })
  121 |     expect(colors.map((c) => c.name)).not.toContain(color.name)
  122 |   })
  123 | })
  124 | 
```