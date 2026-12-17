# Bug Reports: SafePay Demo Bank

## BUG-001: Transfer of exactly ₹5000 is rejected

- **Module:** Amount
- **Severity:** High
- **Priority:** High
- **Status:** Open
- **Reproducibility:** Reproduced in the scripted run
- **Environment:** Headless Chromium 159.0.8154.59 on Linux, 500 px wide window
- **Reported on:** 17 December 2026
- **Test case:** TC048
- **Preconditions:** App is open; logged in as demo / Test@123; fresh balance of ₹10000.00
- **Steps to reproduce:**
  1. Enter payee name Asha
  2. Enter account number 1234567890
  3. Enter amount 5000
  4. Click Send money
- **Expected result:** Transfer succeeds and balance becomes ₹5000.00
- **Actual result:** "Maximum amount is ₹5000" shows and balance stays ₹10000.00
- **Impact:** Customers cannot send the allowed maximum

**Screenshot:**

![BUG-001](screenshots/BUG-001.png)

## BUG-002: Invalid account numbers are accepted

- **Module:** Account
- **Severity:** High
- **Priority:** High
- **Status:** Open
- **Reproducibility:** Reproduced in the scripted run
- **Environment:** Headless Chromium 159.0.8154.59 on Linux, 500 px wide window
- **Reported on:** 17 December 2026
- **Test case:** TC036, TC039
- **Preconditions:** App is open; logged in as demo / Test@123; fresh balance of ₹10000.00
- **Steps to reproduce:**
  1. Enter payee name Asha
  2. Enter account number 12345678901 (11 digits)
  3. Enter amount 100
  4. Click Send money
- **Expected result:** "Account number must be 10 digits" shows
- **Actual result:** "Transfer successful" shows and money is deducted. 1234567890ab is also accepted (TC039)
- **Impact:** Money could go to a wrong account

**Screenshot:**

![BUG-002](screenshots/BUG-002.png)

## BUG-003: History search is case sensitive

- **Module:** History
- **Severity:** Low
- **Priority:** Medium
- **Status:** Open
- **Reproducibility:** Reproduced in the scripted run
- **Environment:** Headless Chromium 159.0.8154.59 on Linux, 500 px wide window
- **Reported on:** 17 December 2026
- **Test case:** TC077
- **Preconditions:** App is open; logged in as demo / Test@123; fresh balance of ₹10000.00
- **Steps to reproduce:**
  1. Send ₹100 to Asha (account 1234567890)
  2. Type asha in Search payee
- **Expected result:** The Asha transaction shows
- **Actual result:** "No transactions found" shows
- **Impact:** Users may think a transaction is missing

**Screenshot:**

![BUG-003](screenshots/BUG-003.png)
