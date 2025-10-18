# Quick Start: Using Playwright Agents

The Playwright agents are already installed and ready to use! Follow these steps to generate test plans and tests for https://practiceautomatedtesting.com

## Step 1: Generate Test Plan with Planner Agent

### For Web Elements Section

In your Claude Code conversation, type:

```
Use the planner agent to create a comprehensive test plan for https://practiceautomatedtesting.com/web-elements

Focus on:
- Input field validation
- Dropdown selections
- Checkbox interactions
- Radio button selections
- Button clicks
- Form submissions

Save the test plan to examples/test-plans/web-elements-plan.md
```

**What the Planner will do:**
- Navigate to the web elements page
- Explore all interactive elements
- Identify test scenarios
- Create a detailed markdown test plan

### For Shopping Section

```
Use the planner agent to create a comprehensive test plan for https://practiceautomatedtesting.com/shop

Focus on:
- Product browsing and display
- Adding items to cart
- Cart management (add/remove/update quantities)
- Checkout process
- Form validation

Save the test plan to examples/test-plans/shopping-cart-plan.md
```

## Step 2: Generate Tests with Generator Agent

Once you have test plans, generate the actual test code:

### Generate Web Elements Tests

```
Use the generator agent to create tests from examples/test-plans/web-elements-plan.md

Generate tests for:
- Section 1: Text Input Field Testing
- Section 2: Email Field Testing
- Section 3: Dropdown Menu Testing
- Section 4: Checkbox Testing

Save to tests/web-elements.spec.ts
```

### Generate Shopping Tests

```
Use the generator agent to create tests from examples/test-plans/shopping-cart-plan.md

Generate tests for:
- Section 1: Product Browsing
- Section 2: Product Detail Page
- Section 3: Adding Items to Cart
- Section 4: Shopping Cart Management

Save to tests/shopping-cart.spec.ts
```

## Step 3: Run the Tests

```bash
# Run all tests
npx playwright test

# Run specific test file
npx playwright test tests/web-elements.spec.ts

# Run in headed mode (see browser)
npx playwright test --headed

# Run with UI mode (debug interactively)
npx playwright test --ui

# Run on specific browser
npx playwright test --project=chromium
```

## Step 4: Fix Failures with Healer Agent

If tests fail, use the Healer:

```
Use the healer agent to analyze and fix the failing tests in tests/web-elements.spec.ts

The following tests are failing:
- "Valid text input" test
- "Select single option" test

Please identify the issues and update the tests.
```

**What the Healer will do:**
- Run the failing tests
- Analyze the failures
- Identify selector changes or timing issues
- Patch the test code
- Re-run to verify fixes

## Understanding the Agents

### Planner Agent Tools
The planner can:
- Navigate pages (`browser_navigate`)
- Click elements (`browser_click`)
- Take snapshots (`browser_snapshot`)
- Type text (`browser_type`)
- Observe page structure
- Create comprehensive test scenarios

### Generator Agent Tools
The generator can:
- Read test plans (markdown files)
- Generate TypeScript test code
- Create proper assertions
- Follow Playwright best practices
- Structure tests with describe/test blocks

### Healer Agent Tools
The healer can:
- Run tests
- Analyze failures
- Navigate to failing pages
- Identify changed selectors
- Suggest code patches
- Re-run tests to verify

## Example Agent Invocations

### Example 1: Quick Single Feature Test

```
Use the planner agent to test the product search functionality at
https://practiceautomatedtesting.com/shop

Then use the generator agent to create tests/product-search.spec.ts from the plan
```

This will:
1. Planner creates test-plan.md
2. Generator creates product-search.spec.ts
3. You run the tests

### Example 2: Full E2E Shopping Flow

```
Use the planner agent to create an end-to-end shopping flow test:
1. Browse products
2. View product details
3. Add to cart
4. Update cart
5. Checkout

Save as examples/test-plans/e2e-shopping.md

Then generate the tests to tests/e2e-shopping.spec.ts
```

### Example 3: Healing a Failing Test

```
The test "Add item to cart" is failing with selector timeout.

Use the healer agent to:
1. Run the failing test
2. Identify why the selector doesn't work
3. Find the correct selector
4. Update the test
5. Verify it passes
```

## Tips for Success

1. **Be Specific with Planner**
   - Provide exact URLs
   - List specific features to test
   - Mention edge cases you care about

2. **Review Plans Before Generating**
   - Check that scenarios make sense
   - Add/remove scenarios as needed
   - Plans are markdown - easy to edit

3. **Generate Incrementally**
   - Start with 3-5 scenarios
   - Generate tests
   - Run and verify
   - Then add more

4. **Use Healer Proactively**
   - Don't wait for many failures
   - Fix one test at a time
   - Learn from the changes it makes

## Common Agent Prompts

### For Planner
- "Create a test plan for [URL] focusing on [features]"
- "Explore [page] and identify all user flows"
- "Plan tests for [feature] including edge cases"

### For Generator
- "Generate tests from [test-plan.md]"
- "Create tests for sections 1-3 of [plan]"
- "Convert [plan] to Playwright tests with assertions"

### For Healer
- "Fix failing tests in [test-file.spec.ts]"
- "Analyze why [test name] is timing out"
- "Update selectors in [file] to match current UI"

## Next Steps

1. **Start with Planner**: Create your first test plan for web elements
2. **Generate Tests**: Convert the plan to runnable code
3. **Run & Learn**: Execute tests and study the generated patterns
4. **Iterate**: Refine your plans and regenerate as needed
5. **Use Healer**: Let it maintain tests as the site changes

## File Locations

```
playwright-ai-agents/
├── .claude/agents/          # Agent configurations (already set up)
├── examples/
│   └── test-plans/          # Generated test plans go here
├── tests/                   # Generated tests go here
├── playwright.config.ts     # Already configured
└── seed.spec.ts            # Template for agents
```

Ready to start? Try generating your first test plan! 🎭
