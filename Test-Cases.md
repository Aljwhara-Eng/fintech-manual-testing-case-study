# Manual Software Testing – Test Cases

## Project Overview
A collection of manual software testing scenarios for a generic financial application.

The test cases cover product management, investment operations, validation, document downloads, performance information, and risk indicators.

---

## 1. Product Creation & Asset Information

### TC001 – Select Investment Strategy When Creating a Product

**Preconditions:**
- User is logged into the application.
- The Create Product screen is open.

**Test Steps:**
1. Navigate to the Create Product screen.
2. Display the available investment strategies.
3. Select an investment strategy.
4. Click the Create or Confirm button.

**Expected Result:**
- The selected investment strategy is displayed in the new product details.
- The product is successfully created with the selected strategy.
- No unexpected errors or warning messages appear.

**Actual Result:** Product was successfully created with the selected strategy.

**Status:** Pass

### TC002 – Verify Asset Allocation Percentages and Colors

**Preconditions:**
- User is logged into the application.
- An investment product containing multiple asset types is available.

**Test Steps:**
1. Navigate to the product details page.
2. Locate the asset allocation section or chart.
3. Verify that the allocation percentages total 100%.
4. Check that each asset type is represented by the correct color.
5. Verify that labels and legends match the corresponding asset types.

**Expected Result:**
- Asset allocation percentages are displayed accurately.
- Total allocation equals 100%.
- Colors, labels, and legends are displayed consistently.

**Actual Result:** Asset allocation was displayed with correct percentages, colors, and matching labels.

**Status:** Pass

### TC003 – Verify Asset Details

**Preconditions:**
- User is logged into the application.
- An investment product with multiple assets is available.

**Test Steps:**
1. Open the product details page.
2. Locate the asset list or allocation chart.
3. Select an individual asset.
4. Review the displayed asset information.

**Expected Result:**
- Asset details are displayed correctly.
- Asset name, market, investment strategy, and risk level are visible.

**Actual Result:** Asset details were displayed correctly.

**Status:** Pass

---

## 2. Investment Amount & Validation

### TC004 – Add Investment Amount Using a Valid Value

**Preconditions:**
- User is logged into the application.
- An active investment product is available.

**Test Steps:**
1. Open the product details page.
2. Select the option to add an investment amount.
3. Enter a valid numeric amount within the allowed limits.
4. Confirm the transaction.

**Expected Result:**
- The investment amount is added successfully.
- The transaction is completed without errors.

**Actual Result:** Valid amount was added successfully and the transaction was confirmed.

**Status:** Pass

### TC005 – Prevent Investment Using Non-Numeric Values

**Preconditions:**
- User is logged into the application.
- An active investment product is available.

**Test Steps:**
1. Open the product details page.
2. Select the option to add an investment amount.
3. Enter letters or special characters instead of a numeric value.
4. Attempt to confirm the transaction.

**Expected Result:**
- The system prevents the invalid transaction.
- A validation error message is displayed.

**Actual Result:** Non-numeric input was rejected and an error message was displayed.

**Status:** Pass

### TC006 – Validate Minimum Investment Amount

**Preconditions:**
- User is logged into the application.
- An active investment product is available.
- A minimum investment limit is configured.

**Test Steps:**
1. Open the product details page.
2. Select the option to add an investment amount.
3. Enter an amount below the minimum allowed limit.
4. Attempt to confirm the transaction.

**Expected Result:**
- The system prevents the transaction.
- A validation message displays the minimum allowed amount.

**Actual Result:** An amount below the minimum limit was rejected and an error message was displayed.

**Status:** Pass

### TC007 – Validate Maximum Investment Amount

**Preconditions:**
- User is logged into the application.
- An active investment product is available.
- A maximum investment limit is configured.

**Test Steps:**
1. Open the product details page.
2. Select the option to add an investment amount.
3. Enter an amount above the maximum allowed limit.
4. Attempt to confirm the transaction.

**Expected Result:**
- The system prevents the transaction.
- A validation message displays the maximum allowed amount.

**Actual Result:** An amount above the maximum limit was rejected and an error message was displayed.

**Status:** Pass

### TC008 – Display Error Message When Balance Is Insufficient

**Preconditions:**
- User is logged into the application.
- An active investment product is available.
- The user's available balance is lower than the intended investment amount.

**Test Steps:**
1. Open the product details page.
2. Select the option to add an investment amount.
3. Enter an amount greater than the available balance.
4. Attempt to confirm the transaction.

**Expected Result:**
- The system prevents the transaction.
- An insufficient balance error message is displayed.

**Actual Result:** The system prevented the transaction and displayed an insufficient balance error message.

**Status:** Pass

---

## 3. Auto-Invest Functionality

### TC009 – Enable and Disable Auto-Invest

**Preconditions:**
- User is logged into the application.
- An active investment product is available.

**Test Steps:**
1. Open the product details page.
2. Locate the Auto-Invest toggle.
3. Enable Auto-Invest.
4. Verify the activation confirmation.
5. Disable Auto-Invest.
6. Verify the deactivation confirmation.

**Expected Result:**
- Auto-Invest can be enabled and disabled successfully.
- Appropriate confirmation messages are displayed.

**Actual Result:** Auto-Invest was enabled and disabled successfully, with confirmation messages displayed.

**Status:** Pass

**Observation:** A UI background color consistency issue was noted.

### TC010 – Verify Auto-Invest Status Persistence

**Preconditions:**
- User is logged into the application.
- An active investment product is available.
- Auto-Invest has been enabled or disabled.

**Test Steps:**
1. Open the product details page.
2. Set Auto-Invest to ON or OFF.
3. Close the application completely.
4. Reopen the application and log in.
5. Navigate back to the product details page.
6. Check the Auto-Invest status.

**Expected Result:**
- The Auto-Invest status remains unchanged after reopening the application.

**Actual Result:** Auto-Invest status persisted correctly after reopening the application.

**Status:** Pass

---

## 4. Product Management

### TC011 – Change Product Name Successfully

**Preconditions:**
- User is logged into the application.
- An active investment product is available.

**Test Steps:**
1. Open the product details page.
2. Select the Edit Product Name option.
3. Enter a new valid product name.
4. Click Save or Confirm.

**Expected Result:**
- The product name is updated successfully.
- The new name is displayed correctly.

**Actual Result:** Product name was changed and saved successfully.

**Status:** Pass

---

## 5. Document Download Verification

### TC012 – Download Compliance Certificate

**Preconditions:**
- User is logged into the application.
- An active investment product is available.
- A compliance certificate is available for the product.

**Test Steps:**
1. Open the product details page.
2. Locate the certificate download option.
3. Click Download.
4. Open the downloaded file.

**Expected Result:**
- The certificate downloads successfully.
- The downloaded PDF is readable and opens without errors.

**Actual Result:** The certificate downloaded successfully and was readable.

**Status:** Pass

### TC013 – Download Product Factsheet

**Preconditions:**
- User is logged into the application.
- An active investment product is available.
- A product factsheet is available.

**Test Steps:**
1. Open the product details page.
2. Locate the Factsheet download option.
3. Click Download.
4. Open the downloaded file.

**Expected Result:**
- The factsheet downloads successfully in PDF format.
- The file opens without errors.

**Actual Result:** File downloaded successfully without errors.

**Status:** Pass

---

## 6. Product Performance Information

### TC014 – View Historical Product Performance

**Preconditions:**
- User is logged into the application.
- Historical performance data is available for the product.

**Test Steps:**
1. Open the product details page.
2. Navigate to the Historical Performance section.
3. Review the displayed chart.

**Expected Result:**
- The historical performance chart is displayed correctly.
- Performance data is presented accurately.

**Actual Result:** Chart was displayed correctly without errors.

**Status:** Pass

### TC015 – Verify Compound Return Display

**Preconditions:**
- User is logged into the application.
- Valid compound return data is available.

**Test Steps:**
1. Open the product details page.
2. Locate the Compound Return section.
3. Refresh the displayed data or reopen the page.
4. Review the compound return value.

**Expected Result:**
- The compound return value is displayed correctly.
- The displayed value updates when refreshed data is available.

**Actual Result:** Compound return value was displayed successfully.

**Status:** Pass

**Observation:** The UI display was not clear.

---

## 7. Withdrawal Functionality

### TC016 – Verify Withdraw Amount Button Functionality

**Preconditions:**
- User is logged into the application.
- An active investment with a withdrawable balance is available.

**Test Steps:**
1. Open the product details page.
2. Click the Withdraw Amount button.
3. Review the displayed withdrawal process steps.

**Expected Result:**
- Withdrawal process steps are displayed correctly.
- The available actions are functional.

**Actual Result:** Withdrawal steps were displayed and worked without errors.

**Status:** Pass

---

## 8. Risk Indicator Verification

### TC017 – Verify Risk Indicator

**Preconditions:**
- User is logged into the application.
- A product with a defined risk level is available.

**Test Steps:**
1. Open the product details page.
2. Locate the Risk Meter section.
3. Review the displayed risk level.

**Expected Result:**
- The Risk Meter displays the correct risk level according to the product configuration.

**Actual Result:** An error occurred while displaying the Risk Meter. The risk level was not displayed correctly.

**Status:** Fail

---

## Test Execution Summary

- Total Test Cases: 17
- Passed: 16
- Failed: 1

