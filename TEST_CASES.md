# Test Cases: SafePay Demo Bank

| ID | Module | Title | Preconditions | Test data / steps | Expected result | Priority | Actual result | Status |
|---|---|---|---|---|---|---|---|---|
| TC001 | Login | Valid login | Login page open | demo / Test@123 | Dashboard, "Welcome, demo" | High | Welcome, demo | Pass |
| TC002 | Login | Uppercase username | Login page open | DEMO / Test@123 | Login succeeds | High | Welcome, demo | Pass |
| TC003 | Login | Spaces around username | Login page open | " demo " / Test@123 | Login succeeds | High | Welcome, demo | Pass |
| TC004 | Login | Wrong password | Login page open | demo / abc | Invalid username or password | High | Invalid username or password | Pass |
| TC005 | Login | Wrong username | Login page open | admin / Test@123 | Invalid username or password | High | Invalid username or password | Pass |
| TC006 | Login | Password case | Login page open | demo / test@123 | Invalid username or password | High | Invalid username or password | Pass |
| TC007 | Login | Password trailing space | Login page open | demo / "Test@123 " | Invalid username or password | High | Invalid username or password | Pass |
| TC008 | Login | Both fields empty | Login page open | Click Log in | Enter username and password | High | Enter username and password | Pass |
| TC009 | Login | Empty username | Login page open | blank / Test@123 | Enter username and password | High | Enter username and password | Pass |
| TC010 | Login | Empty password | Login page open | demo / blank | Enter username and password | High | Enter username and password | Pass |
| TC011 | Login | Username only spaces | Login page open | spaces / Test@123 | Enter username and password | High | Enter username and password | Pass |
| TC012 | Login | SQL-like input | Login page open | ' OR 1=1 -- / x | Invalid username or password | High | Invalid username or password | Pass |
| TC013 | Login | Password masked | Login page open | Type password | Characters are hidden | High | Field type: password | Pass |
| TC014 | Login | Two failures then valid | Login page open | 2 wrong, then valid | Login succeeds | High | Welcome, demo | Pass |
| TC015 | Login | Lock after three | Login page open | 3 wrong passwords | Account locked | High | Account locked | Pass |
| TC016 | Login | Locked with valid data | Login page open | After lock, valid login | Account locked | High | Account locked | Pass |
| TC017 | Login | Empty tries not counted | Login page open | 3 empty clicks, then valid | Login succeeds | High | Welcome, demo | Pass |
| TC018 | Login | Lock clears on refresh | Login page open | Lock, refresh, valid login | Login succeeds | High | Welcome, demo | Pass |
| TC019 | Dashboard | Opening balance | Logged in | View dashboard | Balance: ₹10000.00 | Medium | Balance: ₹10000.00 | Pass |
| TC020 | Dashboard | Empty history | Logged in | View history | No transactions found | Medium | No transactions found | Pass |
| TC021 | Dashboard | All fields shown | Logged in | View form | Payee, account, amount, note shown | Medium | All shown | Pass |
| TC022 | Dashboard | Buttons shown | Logged in | View page | Send money, Clear, Log out shown | Medium | All shown | Pass |
| TC023 | Payee | Valid name | Logged in; account 1234567890 and amount 100 unless stated | Asha Rao | Transfer successful | Medium | Transfer successful | Pass |
| TC024 | Payee | Two letters | Logged in; account 1234567890 and amount 100 unless stated | Al | Transfer successful | Medium | Transfer successful | Pass |
| TC025 | Payee | One letter | Logged in; account 1234567890 and amount 100 unless stated | A | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC026 | Payee | 30 letters | Logged in; account 1234567890 and amount 100 unless stated | 30 x "a" | Transfer successful | Medium | Transfer successful | Pass |
| TC027 | Payee | 31 letters | Logged in; account 1234567890 and amount 100 unless stated | 31 x "a" | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC028 | Payee | Empty name | Logged in; account 1234567890 and amount 100 unless stated | blank | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC029 | Payee | Only spaces | Logged in; account 1234567890 and amount 100 unless stated | 3 spaces | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC030 | Payee | Digits in name | Logged in; account 1234567890 and amount 100 unless stated | Asha1 | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC031 | Payee | Symbols in name | Logged in; account 1234567890 and amount 100 unless stated | Asha@ | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC032 | Payee | Script text | Logged in; account 1234567890 and amount 100 unless stated | <b>x</b> | Enter a valid payee name | Medium | Enter a valid payee name | Pass |
| TC033 | Payee | Outer spaces trimmed | Logged in; account 1234567890 and amount 100 unless stated | " Asha " | History shows "Asha" | Medium | Asha, 1234567890, ₹100.00  | Pass |
| TC034 | Account | 10 digits | Logged in; payee Asha and amount 100 | 1234567890 | Transfer successful | Medium | Transfer successful | Pass |
| TC035 | Account | 9 digits | Logged in; payee Asha and amount 100 | 123456789 | Account number must be 10 digits | Medium | Account number must be 10 digits | Pass |
| TC036 | Account | 11 digits | Logged in; payee Asha and amount 100 | 12345678901 | Account number must be 10 digits | Medium | Transfer successful | Fail |
| TC037 | Account | Empty account | Logged in; payee Asha and amount 100 | blank | Account number must be 10 digits | Medium | Account number must be 10 digits | Pass |
| TC038 | Account | Letters | Logged in; payee Asha and amount 100 | abcdefghij | Account number must be 10 digits | Medium | Account number must be 10 digits | Pass |
| TC039 | Account | Letters after digits | Logged in; payee Asha and amount 100 | 1234567890ab | Account number must be 10 digits | Medium | Transfer successful | Fail |
| TC040 | Account | Space inside | Logged in; payee Asha and amount 100 | 12345 67890 | Account number must be 10 digits | Medium | Account number must be 10 digits | Pass |
| TC041 | Account | Hyphen | Logged in; payee Asha and amount 100 | 12345-67890 | Account number must be 10 digits | Medium | Account number must be 10 digits | Pass |
| TC042 | Account | Leading zeros | Logged in; payee Asha and amount 100 | 0000012345 | Accepted and shown with zeros | Medium | Asha, 0000012345, ₹100.00  | Pass |
| TC043 | Amount | Minimum | Logged in; payee Asha, account 1234567890, fresh balance | 1 | Success; balance ₹9999.00 | High | Transfer successful; Balance: ₹9999.00 | Pass |
| TC044 | Amount | Below minimum | Logged in; payee Asha, account 1234567890, fresh balance | 0.99 | Minimum amount is ₹1 | High | Minimum amount is ₹1; Balance: ₹10000.00 | Pass |
| TC045 | Amount | Zero | Logged in; payee Asha, account 1234567890, fresh balance | 0 | Minimum amount is ₹1 | High | Minimum amount is ₹1; Balance: ₹10000.00 | Pass |
| TC046 | Amount | Negative | Logged in; payee Asha, account 1234567890, fresh balance | -5 | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC047 | Amount | Just below maximum | Logged in; payee Asha, account 1234567890, fresh balance | 4999.99 | Success; balance ₹5000.01 | High | Transfer successful; Balance: ₹5000.01 | Pass |
| TC048 | Amount | Exactly maximum | Logged in; payee Asha, account 1234567890, fresh balance | 5000 | Success; balance ₹5000.00 | High | Maximum amount is ₹5000; Balance: ₹10000.00 | Fail |
| TC049 | Amount | Above maximum | Logged in; payee Asha, account 1234567890, fresh balance | 5000.01 | Maximum amount is ₹5000 | High | Maximum amount is ₹5000; Balance: ₹10000.00 | Pass |
| TC050 | Amount | Very large | Logged in; payee Asha, account 1234567890, fresh balance | 999999 | Maximum amount is ₹5000 | High | Maximum amount is ₹5000; Balance: ₹10000.00 | Pass |
| TC051 | Amount | One decimal | Logged in; payee Asha, account 1234567890, fresh balance | 10.5 | Success; ₹10.50 deducted | High | Transfer successful; Balance: ₹9989.50 | Pass |
| TC052 | Amount | Two decimals | Logged in; payee Asha, account 1234567890, fresh balance | 10.55 | Success; ₹10.55 deducted | High | Transfer successful; Balance: ₹9989.45 | Pass |
| TC053 | Amount | Three decimals | Logged in; payee Asha, account 1234567890, fresh balance | 10.555 | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC054 | Amount | Empty amount | Logged in; payee Asha, account 1234567890, fresh balance | blank | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC055 | Amount | Letters | Logged in; payee Asha, account 1234567890, fresh balance | abc | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC056 | Amount | Comma | Logged in; payee Asha, account 1234567890, fresh balance | 1,000 | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC057 | Amount | Currency symbol | Logged in; payee Asha, account 1234567890, fresh balance | ₹100 | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC058 | Amount | Trailing dot | Logged in; payee Asha, account 1234567890, fresh balance | 100. | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC059 | Amount | Exponent | Logged in; payee Asha, account 1234567890, fresh balance | 1e3 | Enter a valid amount | High | Enter a valid amount; Balance: ₹10000.00 | Pass |
| TC060 | Balance | Deduct once | Logged in; fresh balance; valid payee and account | Send 100 | Balance ₹9900.00 | High | Transfer successful; Balance: ₹9900.00 | Pass |
| TC061 | Balance | Deduct twice | Logged in; fresh balance; valid payee and account | Send 100 twice | Balance ₹9800.00 | High | Transfer successful; Balance: ₹9800.00 | Pass |
| TC062 | Balance | Decimal precision | Logged in; fresh balance; valid payee and account | Send 1.10, then 2.20 | Balance ₹9996.70 | High | Transfer successful; Balance: ₹9996.70 | Pass |
| TC063 | Balance | Failed transfer | Logged in; fresh balance; valid payee and account | Send 6000 | Balance unchanged | High | Maximum amount is ₹5000; Balance: ₹10000.00 | Pass |
| TC064 | Balance | Insufficient funds | Logged in; fresh balance; valid payee and account | Send 4000, 4000, 3000 | Third shows Insufficient balance | High | Insufficient balance; Balance: ₹2000.00 | Pass |
| TC065 | Balance | Use whole balance | Logged in; fresh balance; valid payee and account | Send 4000, 4000, 2000 | Balance ₹0.00 | High | Transfer successful; Balance: ₹0.00 | Pass |
| TC066 | Balance | Send from zero | Logged in; fresh balance; valid payee and account | After balance 0, send 1 | Insufficient balance | High | Insufficient balance; Balance: ₹0.00 | Pass |
| TC067 | Note | No note | Logged in; valid payee, account, amount | blank | Transfer successful | Low | Transfer successful | Pass |
| TC068 | Note | With note | Logged in; valid payee, account, amount | Rent | Note shown in history | Low | Asha, 1234567890, ₹100.00 Rent | Pass |
| TC069 | Note | 50 characters | Logged in; valid payee, account, amount | Type 50 | All accepted | Low | 50 characters accepted | Pass |
| TC070 | Note | 51 characters | Logged in; valid payee, account, amount | Type 51 | Only 50 accepted | Low | 50 characters accepted | Pass |
| TC071 | Note | Special characters | Logged in; valid payee, account, amount | #1 & <ok> | Shown as plain text | Low | Asha, 1234567890, ₹100.00 #1 & <ok> | Pass |
| TC072 | History | Entry details | Logged in; transfers to Asha and Ravi made | View history | Name, account, amount shown | Medium | Ravi, 1234567890, ₹100.00 Asha, 1234567890, ₹100.00  | Pass |
| TC073 | History | Newest first | Logged in; transfers to Asha and Ravi made | View order | Ravi above Asha | Medium | Ravi, 1234567890, ₹100.00  / Asha, 1234567890, ₹100.00  | Pass |
| TC074 | History | Failed not listed | Logged in; transfers to Asha and Ravi made | Make an invalid transfer | No new entry | Medium | 2 entries | Pass |
| TC075 | History | Full name search | Logged in; transfers to Asha and Ravi made | Asha | Only Asha shown | Medium | Asha, 1234567890, ₹100.00  | Pass |
| TC076 | History | Partial search | Logged in; transfers to Asha and Ravi made | Rav | Only Ravi shown | Medium | Ravi, 1234567890, ₹100.00  | Pass |
| TC077 | History | Lowercase search | Logged in; transfers to Asha and Ravi made | asha | Asha shown | Medium | No transactions found | Fail |
| TC078 | History | No match | Logged in; transfers to Asha and Ravi made | Zoya | No transactions found | Medium | No transactions found | Pass |
| TC079 | History | Clear search | Logged in; transfers to Asha and Ravi made | Delete search text | Both entries shown | Medium | 2 entries | Pass |
| TC080 | Form | Clear button | Logged in; form filled | Click Clear | All four fields empty | Medium | Fields empty | Pass |
| TC081 | Form | Clear keeps balance | Logged in; form filled | Click Clear | Balance unchanged | Medium | Balance: ₹9800.00 | Pass |
| TC082 | Form | Clear keeps history | Logged in; form filled | Click Clear | History unchanged | Medium | 2 entries | Pass |
| TC083 | Form | Reset after success | Logged in; form filled | Send valid transfer | Form is empty | Medium | Form empty | Pass |
| TC084 | Form | Keep data on error | Logged in; form filled | Send with bad amount | Entered values remain | Medium | Amount field: abc | Pass |
| TC085 | Session | Logout | Logged in | Click Log out | Login page, "Logged out" | Medium | Logged out | Pass |
| TC086 | Session | Fields cleared | Logged in | Log out | Username and password empty | Medium | Fields empty | Pass |
| TC087 | Session | Login again | Logged in | Make transfer, log out, log in | Balance and history kept | Medium | Balance: ₹9900.00; 1 entry | Pass |
| TC088 | Session | Refresh | Logged in | Reload page | Login page; data reset | Medium | Balance: ₹10000.00 | Pass |
| TC089 | Session | Back button | Logged in | Log out, press browser Back | Dashboard not shown | Medium | Dashboard not shown | Pass |
| TC090 | UI | Phone layout | App open | Open on phone | No sideways scrolling | Low | Emulated 360px screen, page width 360 | Pass |
| TC091 | UI | Desktop layout | App open | Open on computer | Form centred and readable | Low | Centred at 1280px | Pass |
| TC092 | UI | Chrome | App open | Run a transfer | Works | Low | Transfer successful (Chromium, not branded Chrome) | Pass |
| TC093 | UI | Second browser | App open | Run a transfer | Works | Low | Second browser not tested | Not run |
| TC094 | UI | Keyboard order | App open | Press Tab | Focus moves top to bottom | Low | payee, acc, amt, note, send, clear | Pass |
| TC095 | UI | Keyboard submit | App open | Tab to button, press Enter | Button action runs | Low | Transfer successful | Pass |
| TC096 | UI | Zoom 200% | App open | Zoom browser | Content usable | Low | Real browser zoom not tested | Not run |
| TC097 | UI | Field labels | App open | Use screen reader | Each field is announced | Low | Screen reader not available | Not run |
| TC098 | UI | Messages announced | App open | Trigger error with screen reader | Message is read | Low | Screen reader not available | Not run |
| TC099 | UI | Slow typing safety | App open | Double-click Send once filled | Only one transfer | Low | 1 entry | Pass |
| TC100 | UI | Placeholder text | App open | View fields | Each placeholder matches its field | Low | Payee name, Account number (10 digits), Amount, Note (optional), Search payee | Pass |
