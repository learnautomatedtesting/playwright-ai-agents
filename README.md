# Playwright AI Agents - Educational Examples

This repository demonstrates Playwright Test Agents using **https://practiceautomatedtesting.com** as a practice website. Learn how AI-powered test automation can plan, generate, and maintain tests automatically.

## What are Playwright Test Agents?

Playwright Test Agents are three specialized AI agents introduced in Playwright version 1.56+ that work together to automate the entire testing lifecycle:

### The Three Agents

#### 🎭 Planner Agent
**Purpose:** Explores your web application and creates comprehensive test plans

**What it does:**
- Navigates through your application automatically
- Identifies all interactive elements, forms, and user flows
- Analyzes critical paths and edge cases
- Generates detailed test scenarios in markdown format

**Example:** Creates a test plan for the shopping cart with scenarios for adding items, quantity changes, checkout flow, etc.

#### 🎭 Generator Agent
**Purpose:** Converts test plans into executable Playwright test code

**What it does:**
- Reads test plans created by the Planner
- Generates TypeScript/JavaScript test files
- Creates proper assertions and waits
- Follows Playwright best practices

**Example:** Converts the shopping cart plan into runnable `.spec.ts` files

#### 🎭 Healer Agent
**Purpose:** Monitors and fixes failing tests automatically

**What it does:**
- Runs your test suite continuously
- Identifies failures and analyzes root causes
- Detects UI changes (selector updates, timing issues)
- Suggests patches and re-runs tests
- Ensures test suite reliability over time

**Example:** Automatically updates selectors when a button ID changes from `add-to-cart` to `btn-add-cart`

## Why Use Test Agents?

### Traditional Testing Workflow
1. ⏰ Manually explore the application
2. ⏰ Manually write test scenarios
3. ⏰ Manually code the tests
4. ⏰ Manually debug failing tests
5. ⏰ Manually update tests when UI changes

**Time:** Hours to days per feature

### With AI Test Agents
1. ✅ Point the Planner at your app URL
2. ✅ Review and approve the test plan
3. ✅ Let Generator create the tests
4. ✅ Let Healer maintain them

**Time:** Minutes to hours per feature

## Practice Website

This repository uses **https://practiceautomatedtesting.com** which includes:
- **Web Elements Section:** Forms, dropdowns, checkboxes, alerts, and more
- **Shopping Section:** Product browsing, cart management, checkout flow
- **Various UI Components:** Perfect for learning test automation

## Installation & Setup

```bash
# 1. Clone this repository
git clone <your-repo-url>
cd playwright-ai-agents

# 2. Install dependencies
npm install

# 3. The agents are already configured!
# Check .claude/agents/ for agent configurations
```

### Project Structure

```
playwright-ai-agents/
├── .claude/
│   └── agents/
│       ├── playwright-test-planner.md    # 🎭 Planner configuration
│       ├── playwright-test-generator.md  # 🎭 Generator configuration
│       └── playwright-test-healer.md     # 🎭 Healer configuration
├── examples/
│   ├── test-plans/                       # Example test plans
│   │   ├── web-elements-plan.md
│   │   └── shopping-cart-plan.md
│   └── tests/                            # Example generated tests
│       ├── web-elements.spec.ts
│       └── shopping-cart.spec.ts
├── tests/                                # Your actual tests go here
├── .mcp.json                             # MCP server configuration
├── seed.spec.ts                          # Template for generated tests
├── playwright.config.ts                  # Playwright configuration
└── README.md
```

## Using the Agents

### Prerequisites
You need an AI coding assistant that supports Claude Code agents:
- **Claude Code CLI** (recommended)
- VS Code with compatible extensions
- Or other Claude Code-compatible tools

### Quick Start Guide

#### Step 1: Create a Test Plan with Planner

In your Claude Code conversation, type:

```
Use the planner agent to create a test plan for the web elements page at
https://practiceautomatedtesting.com/web-elements
```

The Planner will:
1. Navigate to the web elements page
2. Explore all interactive elements
3. Create scenarios for forms, dropdowns, checkboxes, etc.
4. Save as `test-plans/web-elements-plan.md`

#### Step 2: Generate Tests

```
Use the generator agent to create tests from the web elements test plan
```

The Generator will:
1. Read your test plan
2. Create `tests/web-elements.spec.ts`
3. Include proper assertions and selectors
4. Follow Playwright best practices

#### Step 3: Run Tests

```bash
npx playwright test
```

#### Step 4: Fix Failures with Healer

If tests fail:

```
Use the healer agent to fix the failing web elements tests
```

The Healer will:
1. Analyze the failure
2. Identify UI changes or timing issues
3. Update the test code
4. Re-run to verify the fix

## Example Workflows

### Example 1: Testing Web Elements

**Goal:** Test the form inputs, dropdowns, and checkboxes

**Prompt to Planner:**
```
Create a comprehensive test plan for https://practiceautomatedtesting.com/web-elements
Focus on:
- Input field validation
- Dropdown selections
- Checkbox interactions
- Button clicks
- Alert handling
```

**Expected Output:** `examples/test-plans/web-elements-plan.md` with scenarios like:
- Valid input submission
- Empty field validation
- Dropdown selection verification
- Multiple checkbox selection
- Alert message validation

**Prompt to Generator:**
```
Generate tests from examples/test-plans/web-elements-plan.md
```

**Expected Output:** `examples/tests/web-elements.spec.ts` with runnable tests

### Example 2: Testing Shopping Flow

**Goal:** Test adding products to cart and checkout

**Prompt to Planner:**
```
Create a test plan for the shopping functionality at
https://practiceautomatedtesting.com/shop
Include scenarios for:
- Browsing products
- Adding items to cart
- Updating quantities
- Removing items
- Checkout process
```

**Expected Output:** `examples/test-plans/shopping-cart-plan.md`

**Prompt to Generator:**
```
Generate tests from examples/test-plans/shopping-cart-plan.md
Save to examples/tests/shopping-cart.spec.ts
```

**Run tests:**
```bash
npx playwright test examples/tests/shopping-cart.spec.ts
```

## How the Agents Work Together

```
┌─────────────────────────────────────────────────────────┐
│    https://practiceautomatedtesting.com                 │
│    ├── Web Elements                                     │
│    └── Shopping                                         │
└─────────────────────────────────────────────────────────┘
                        │
                        ▼
            ┌─────────────────────┐
            │   🎭 Planner        │  Explores site
            │                     │  Creates test scenarios
            │  Output:            │  Documents user flows
            │  test-plan.md       │
            └─────────────────────┘
                        │
                        ▼
            ┌─────────────────────┐
            │  🎭 Generator       │  Reads test plan
            │                     │  Generates code
            │  Output:            │  Adds assertions
            │  *.spec.ts files    │
            └─────────────────────┘
                        │
                        ▼
            ┌─────────────────────┐
            │   🎭 Healer         │  Monitors tests
            │                     │  Detects failures
            │  Output:            │  Patches code
            │  Updated tests      │  Maintains suite
            └─────────────────────┘
```

## Educational Examples Included

This repository includes complete examples:

1. **`examples/test-plans/web-elements-plan.md`**
   - Form input testing scenarios
   - Dropdown selection tests
   - Checkbox interaction tests

2. **`examples/test-plans/shopping-cart-plan.md`**
   - Product browsing scenarios
   - Cart management tests
   - Checkout flow validation

3. **`examples/tests/web-elements.spec.ts`**
   - Generated test code for web elements
   - Shows proper Playwright patterns

4. **`examples/tests/shopping-cart.spec.ts`**
   - Generated shopping tests
   - Demonstrates e-commerce testing patterns

5. **`docs/healer-examples.md`**
   - Real-world healing scenarios
   - Before/after code comparisons

## Best Practices

### When to Use Test Agents

**✅ Great for:**
- Learning test automation
- Rapid test coverage for new features
- Exploring unfamiliar applications
- Generating baseline test suites
- Maintaining tests in fast-moving projects

**⚠️ May not be ideal for:**
- Complex business logic requiring deep domain expertise
- Tests with highly specific custom assertions
- When you need absolute control over every detail

### Tips for Success

1. **Start Small** - Begin with one section (e.g., just web elements)
2. **Review Plans** - Always review test plans before generating code
3. **Iterate** - Regenerate tests as you learn what coverage you need
4. **Customize Seed** - Update `seed.spec.ts` with your project helpers
5. **Learn** - Study generated code to improve your testing skills

## Customizing the Seed Template

Edit `seed.spec.ts` to include common setup:

```typescript
import { test, expect } from '@playwright/test';

test.describe('Test group', () => {
  test.beforeEach(async ({ page }) => {
    // Common setup for all generated tests
    await page.goto('https://practiceautomatedtesting.com');
  });

  test('seed', async ({ page }) => {
    // Agents will generate test code here
  });
});
```

## Running Tests

```bash
# Run all tests
npx playwright test

# Run specific test file
npx playwright test tests/web-elements.spec.ts

# Run in headed mode (see the browser)
npx playwright test --headed

# Run with UI mode (interactive debugging)
npx playwright test --ui

# Generate HTML report
npx playwright test --reporter=html
npx playwright show-report
```

## Playwright Configuration

Create `playwright.config.ts` for customization:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'https://practiceautomatedtesting.com',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});
```

## Troubleshooting

### Agents not responding?
- Ensure you're using Playwright 1.56+: `npm list @playwright/test`
- Verify `.mcp.json` exists in project root
- Check that your AI assistant supports Claude Code agents

### Tests failing?
- Use Healer agent to auto-fix
- Check selectors in browser DevTools
- Add more specific waits: `await page.waitForSelector()`

### Want to regenerate tests?
- Update the test plan manually
- Run Generator agent again
- Review changes before committing

## Learning Resources

- [Playwright Test Agents Docs](https://playwright.dev/docs/test-agents)
- [Playwright Documentation](https://playwright.dev)
- [Practice Website](https://practiceautomatedtesting.com)
- [Best Practices Guide](https://playwright.dev/docs/best-practices)

## Next Steps

1. **Try the Planner:** Create a test plan for web elements
2. **Generate Tests:** Convert your plan to code
3. **Run & Learn:** Execute tests and study the patterns
4. **Experiment:** Try the shopping section next
5. **Customize:** Adapt agents for your own projects

## License

ISC

---

**Start your test automation journey with AI! 🎭**
