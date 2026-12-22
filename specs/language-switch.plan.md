# tour-home test plan

## Application Overview

The feature is the home page of the LEGO® KSA Certified Store (QA, /saudi-en/ and /saudi-ar/) and everything you can reach from it. The header has the language switch, the logo, the SHOP BY / EXCLUSIVE / NEW menu, search, wishlist, mini cart and the account menu. The body has the hero banner, the quick-link tiles, product carousels with Add to Cart / PreOrder / Add to Wish List, promo banners with 'Shop now' and the 'Read All About It' articles. The footer has CMS links, the newsletter form and store/social links. Each link and button must open the correct page, carousels must scroll both ways, and everything must work the same way in Arabic.

Start: https://elegoqa.me-retail.com/saudi-en/. Written by QA Forge from a recorded walkthrough; approved by the tester.

## Test Scenarios

### 1. tour-home

**Seed:** `tests/seed.spec.ts`

#### 1.1 TC-HOME-LANGUAGESWIT-001 Switch the home page from English to Arabic with 'العربية'

**Scenario:** Clicking 'العربية' opens the Arabic home page with Arabic menu and banner texts  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R1

**Steps:**
1. Open the English home page
2. Click the Arabic language link
3. Arabic home page opens
4. Arabic heading is shown
5. English switch is offered
6. Hero offer button is in Arabic
7. Arabic menu/tile text is shown
8. It is the home page

**Expected Results:**
- /saudi-ar/ opens. Heading, menu, hero buttons and tiles are in Arabic and the 'English' link is shown.

#### 1.2 TC-HOME-LANGUAGESWIT-002 Arabic site is laid out right-to-left and fully translated

**Scenario:** All header, hero, tiles, carousels and footer on /saudi-ar/ are mirrored (RTL) and have no English leftovers  
**Priority:** p1 · **Suites:** regression · **Covers:** R1 · **Manual** (a person checks this)

**Steps:**
1. Open /saudi-ar/
2. Check that the LEGO logo and the menu 'تسوق حسب', 'حصري', 'جديد' sit on the right and search, wishlist and cart sit on the left
3. Check that the search placeholder is in Arabic
4. Check that the hero buttons 'تسوق الآن' and 'عرض بنسبة 25%' and the six tiles (جديد ... عروض) run right-to-left
5. Scroll through the carousels, promo banners, 'Read All About It' and the footer, and note any untranslated English text (except product names that are configured in English) and any element that is not mirrored
6. Check that carousel arrows point the right way for RTL

**Expected Results:**
- Everything is right-to-left and in Arabic. Arrows and alignment are mirrored correctly.

#### 1.3 TC-HOME-LANGUAGESWIT-003 Switch back from Arabic to English with 'English'

**Scenario:** Clicking 'English' on /saudi-ar/ opens /saudi-en/ with English texts  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R2

**Steps:**
1. Open the Arabic home page
2. Click English
3. English home page opens
4. English heading is shown
5. Menu is in English
6. Hero button is in English
7. Arabic switch is offered

**Expected Results:**
- /saudi-en/ opens with all texts back in English.

#### 1.4 TC-HOME-LANGUAGESWIT-004 Language switch keeps login state and cart count

**Scenario:** A logged-in user with items in the cart switches EN → AR → EN, and the login and cart count stay the same  
**Priority:** p1 · **Suites:** regression · **Covers:** R3 · **Manual** (a person checks this)

**Steps:**
1. Sign in as the test user on /saudi-en/ (cart has 3 items)
2. Note the cart badge (3) and the account menu 'You are now logged in as: test test'
3. Click 'العربية'
4. Check that the Arabic header still shows the user as logged in (not 'تسجيل الدخول') and the cart badge shows (3)
5. Reload /saudi-ar/ and check again
6. Click 'English' and check login and cart (3) once more

**Expected Results:**
- Login state and cart count are the same in both languages.

#### 1.5 TC-HOME-HEADER-001 'store logo' returns to the home page from other pages

**Scenario:** Clicking the logo from a category page and a CMS page opens /saudi-en/  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R4

**Steps:**
1. Open the Architecture category
2. SHOP BY in header
3. EXCLUSIVE in header
4. NEW in header
5. Click the logo
6. Home page opens
7. It is the home page
8. Open FAQ
9. Click the logo
10. Home page opens again
11. Home heading shown

**Expected Results:**
- The logo always opens the home page /saudi-en/.

#### 1.6 TC-HOME-MAINMENU-001 SHOP BY opens a panel with all subcategories

**Scenario:** Clicking SHOP BY shows Themes, Interests, Age, Price, LEGO® Merchandise, Occasions, Hard to find, Retiring Soon and Coming soon  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R5

**Steps:**
1. Open the home page
2. Open SHOP BY
3. Themes shown
4. Interests shown
5. Age shown
6. Price shown
7. LEGO® Merchandise shown
8. Occasions shown
9. Hard to find shown
10. Retiring Soon shown
11. Coming soon shown

**Expected Results:**
- The panel opens with all nine subcategories readable.

#### 1.7 TC-HOME-MAINMENU-002 SHOP BY > Themes > Architecture opens the Architecture category

**Scenario:** A Themes child opens its category page with matching heading, breadcrumb and products  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R6

**Steps:**
1. Open the home page
2. Open SHOP BY
3. Open Themes
4. Theme children shown
5. Theme children shown
6. Open Architecture
7. Architecture URL
8. It is a category page
9. Heading matches
10. Breadcrumb Shop by
11. Breadcrumb Themes
12. Products are listed

**Expected Results:**
- The Architecture category page opens with the correct breadcrumb and products.

#### 1.8 TC-HOME-MAINMENU-003 Another Themes child (City) opens its own category

**Scenario:** Any child of a SHOP BY subcategory, not only Architecture, opens a matching category page with products  
**Priority:** p1 · **Suites:** regression · **Covers:** R6

**Steps:**
1. Open the home page
2. Open SHOP BY
3. Open Themes
4. Open City
5. It is a category page
6. Heading matches City
7. URL is under themes
8. Products are listed

**Expected Results:**
- Each child opens its own category with matching heading and products.

#### 1.9 TC-HOME-MAINMENU-004 EXCLUSIVE and NEW go straight to their category pages

**Scenario:** EXCLUSIVE and NEW have no subcategory panel and open their category pages directly  
**Priority:** p1 · **Suites:** smoke, regression · **Covers:** R7

**Steps:**
1. Open the home page
2. Click EXCLUSIVE
3. Exclusive URL
4. Category page
5. Products listed
6. Back to home
7. Click NEW
8. New URL
9. NEW heading
10. Products listed

**Expected Results:**
- Both menu items open their category pages directly.

#### 1.10 TC-HOME-SEARCH-001 Search starts only from 3 characters

**Scenario:** 2 characters show no suggestions; 3 characters show suggestions  
**Priority:** p0 · **Suites:** smoke, regression · **Covers:** R8, R9

**Steps:**
1. Open the home page
2. Type 2 characters
3. No suggestion box for 2 characters
4. Type 3 characters
5. Search For suggestions shown
6. View All link shown
7. Products block shown

**Expected Results:**
- No suggestions for 2 characters; suggestions appear at 3.

#### 1.11 TC-HOME-SEARCH-002 Item number suggestion opens the product page

**Scenario:** Typing part of an item number shows suggestions, and clicking '416 97' opens Turtle Protection Vehicle  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R9, R10

**Steps:**
1. Open the home page
2. Type 416
3. Suggestions shown
4. View All shown
5. Click the item-number suggestion
6. Product URL
7. Product page
8. Title matches
9. Price and add to cart visible

**Expected Results:**
- The product page of item 41697 opens.

#### 1.12 TC-HOME-SEARCH-003 Keyword (product name) search suggestion opens a product

**Scenario:** A text keyword (name class) shows product suggestions, and any suggested product opens its page  
**Priority:** p1 · **Suites:** regression · **Covers:** R9, R10

**Steps:**
1. Open the home page
2. Type a name keyword
3. Suggestions shown
4. Open any suggested product
5. Product page opens
6. Price and add to cart visible

**Expected Results:**
- Suggestions match the name, and the clicked product opens.

#### 1.13 TC-HOME-SEARCH-004 Suggestion price matches the product page price

**Scenario:** The price shown in search suggestions equals the price on the product page (SAR 99 for Turtle Protection Vehicle)  
**Priority:** p1 · **Suites:** regression · **Covers:** R11

**Steps:**
1. Open the home page
2. Search the item number
3. Suggestion price is 99
4. Right product
5. Product page price SAR 99

**Expected Results:**
- The suggestion shows 99, the same as the product page.

#### 1.14 TC-HOME-SEARCH-005 'Clear Field' empties the search and closes suggestions

**Scenario:** After typing, the cross appears. Clicking it clears the field and the suggestion box closes  
**Priority:** p1 · **Suites:** regression · **Covers:** R12

**Steps:**
1. Open the home page
2. Type 416
3. Suggestions shown
4. Clear cross shown
5. Click the cross
6. Suggestions closed
7. Empty field shows placeholder

**Expected Results:**
- Field is cleared and suggestions close.

#### 1.15 TC-SEARCH-GEN-001 Search with Enter opens results, and a term with no results is handled

**Scenario:** Pressing Enter opens the full search results page. A nonsense term shows an empty-results page, not an error  
**Priority:** p1 · **Suites:** regression · **Covers:** C3

**Steps:**
1. Open the home page
2. Type 416
3. Press Enter
4. Search results page
5. Query in URL
6. Results listed
7. Type a term with no results
8. Press Enter
9. Still a search page, no error
10. Query in URL

**Expected Results:**
- Results page for 416. A clear no-results message for zzqxwv.

#### 1.16 TC-SEARCH-GEN-002 Search with special characters and surrounding spaces

**Scenario:** '<>' is not executed or broken, and '  416  ' is trimmed and still finds products  
**Priority:** p2 · **Suites:** regression · **Covers:** C3

**Steps:**
1. Open the home page
2. Type special characters
3. Press Enter
4. Search page opens safely
5. Back to home
6. Type 416 with spaces
7. Suggestions still shown
8. View All shown

**Expected Results:**
- No script or page error for '<>'. Spaces are ignored for '  416  '.

#### 1.17 TC-HOME-SEARCH-006 Arabic search on /saudi-ar/

**Scenario:** Search with Arabic text and with an item number works on the Arabic site and opens Arabic pages  
**Priority:** p2 · **Suites:** regression · **Covers:** C3, R1 · **Manual** (a person checks this)

**Steps:**
1. Open /saudi-ar/
2. Type an Arabic product word, e.g. 'لامبورغيني', into the search field
3. Check that suggestions appear in Arabic, right-aligned
4. Click a suggestion and check that the /saudi-ar/ product page opens
5. Repeat with '416' and with 2 characters (no suggestions)

**Expected Results:**
- Arabic search behaves like English search and stays on /saudi-ar/.

#### 1.18 TC-WISHLIST-HEADER-001 Wishlist icon opens the wishlist page

**Scenario:** Logged-in user clicks the heart, /saudi-en/wishlist/ opens, and its products match the header count  
**Priority:** p1 · **Suites:** smoke, regression · **Covers:** R13

**Steps:**
1. Open the home page
2. Open sign in
3. Enter email
4. Enter password
5. Sign in
6. Click the heart
7. Wishlist page opens
8. First page shows 10 items
9. Second page available for the remaining items

**Expected Results:**
- Wishlist page opens, and the number of products equals the header count.

#### 1.19 TC-HOME-MINICART-001 Mini cart opens and closes

**Scenario:** Clicking the cart icon opens the mini cart with Qty, Remove, 'Checkout Securely', 'View and Edit Cart'. 'Close' closes it and you stay on the page  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R14

**Steps:**
1. Open the home page
2. Open sign in
3. Enter email
4. Enter password
5. Sign in
6. Open the mini cart
7. Count matches the badge
8. Qty shown
9. Remove shown
10. Checkout button shown
11. Edit cart link shown
12. Close the mini cart
13. Mini cart closed
14. Still on the home page

**Expected Results:**
- The mini cart shows the right count and closes without leaving the page.

#### 1.20 TC-ACCOUNT-ACCOUNTMENU-001 Account menu 'My Account' opens the account page

**Scenario:** Logged-in user opens the account menu ('You are now logged in as: test test') and 'My Account' opens /saudi-en/customer/account/  
**Priority:** p1 · **Suites:** smoke, regression · **Covers:** R15

**Steps:**
1. Open the home page
2. Open sign in
3. Enter email
4. Enter password
5. Sign in
6. Open My Account
7. Not redirected to login
8. My Info shown
9. My Order shown
10. My Address shown
11. My Wishlist shown
12. Logout shown

**Expected Results:**
- The account page of the logged-in user opens.

#### 1.21 TC-ACCOUNT-ACCOUNTMENU-002 Logout signs the user out

**Scenario:** After Logout, 'You are signed out' shows, the header offers 'Sign In', and the account page needs login again  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R16

**Steps:**
1. Open the home page
2. Open sign in
3. Enter email
4. Enter password
5. Sign in
6. Open My Account
7. Click Logout
8. Signed out page
9. Signed out message
10. Back to home
11. Sign In offered
12. Try the account page
13. Redirected to login

**Expected Results:**
- The user is logged out everywhere.

#### 1.22 TC-LOGIN-ACCOUNTMENU-001 Sign in with valid credentials

**Scenario:** The login page has all its elements, and valid credentials log in and return to the home page  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R17

**Steps:**
1. Open the home page
2. Open sign in
3. Login page opens
4. Show Password shown
5. Forgot password link
6. Register link
7. Enter email
8. Enter password
9. Sign in
10. Back on home
11. Open My Account
12. Logged in

**Expected Results:**
- The user is logged in and back on the home page.

#### 1.23 TC-LOGIN-ACCOUNTMENU-002 Sign in with a wrong password is refused

**Scenario:** A wrong password shows an error and the user stays logged out  
**Priority:** p1 · **Suites:** regression · **Covers:** R18

**Steps:**
1. Open the home page
2. Open sign in
3. Enter email
4. Enter wrong password
5. Try to sign in
6. Still on login page
7. Try the account page
8. Still logged out

**Expected Results:**
- Error message, no login.

#### 1.24 TC-LOGIN-ACCOUNTMENU-003 Sign in with empty Email and Password

**Scenario:** Submitting empty fields shows required-field errors  
**Priority:** p2 · **Suites:** regression · **Covers:** R18

**Steps:**
1. Open the home page
2. Open sign in
3. Submit empty form
4. Email required error
5. Password required error
6. Still on login page

**Expected Results:**
- Required errors on Email and Password.

#### 1.25 TC-HOME-HEROBANNER-001 Hero banner 'Shop now' and '25% Offer' open '2 FOR 25% OFF'

**Scenario:** Both hero buttons open /saudi-en/lego-2-for-25off with products  
**Priority:** p0 · **Suites:** sanity, smoke, regression · **Covers:** R19

**Steps:**
1. Open the home page
2. Click hero Shop now
3. Offer category
4. Heading matches
5. Products listed
6. Back home
7. Click 25% Offer
8. Same offer category
9. Products listed

**Expected Results:**
- Both buttons open the 2 FOR 25% OFF category.

#### 1.26 TC-HOME-PROMOBANNERS-001 Every home page banner button opens a matching page

**Scenario:** Each banner 'Shop now' (hero, Speed Champions, Technic, City, Icons, F1, Saudi National day 'BUY 2 GET 1') opens a page that matches the banner and lists products  
**Priority:** p1 · **Suites:** regression · **Covers:** R19

**Steps:**
1. Open the home page
2. Open every banner button and check its landing page

**Expected Results:**
- Every banner opens the right category with products.

#### 1.27 TC-HOME-QUICKLINKS-001 Quick-link tiles open their own category pages

**Scenario:** New, Exclusive, Bestsellers, Hard to find, Vehicles and Offers each open their category  
**Priority:** p0 · **Suites:** smoke, regression · **Covers:** R20

**Steps:**
1. Open the home page
2. Click New tile
3. New category
4. Products listed
5. Back
6. Click Exclusive tile
7. Exclusive category
8. Products listed
9. Back
10. Click Bestsellers tile
11. Bestsellers category
12. Products listed
13. Back
14. Click Hard to find tile
15. Hard to find category
16. Products listed
17. Back
18. Click Vehicles tile
19. Cars category
20. Products listed
21. Back
22. Click Offers tile
23. Offers category
24. Products listed

**Expected Results:**
- Each tile opens its own category with products.

#### 1.28 TC-HOME-PRODUCTCAROU-001 Section 'View All' links open their categories

**Scenario:** Vehicles section 'View All' opens /saudi-en/shop-by/interest/vehicles (different from the Vehicles tile by design, Q2), and New sets 'View All' opens /saudi-en/new  
**Priority:** p1 · **Suites:** regression · **Covers:** R20

**Steps:**
1. Open the home page
2. Click Vehicles View All
3. Vehicles category
4. Heading VEHICLES
5. Products listed
6. Back
7. Click New sets View All
8. New category
9. Products listed

**Expected Results:**
- Each View All opens its own section category.

#### 1.29 TC-HOME-LANGUAGESWIT-005 Arabic home page buttons and tiles open Arabic categories

**Scenario:** On /saudi-ar/ the hero offer, tiles and 'شاهد الكل' open the /saudi-ar/ versions of the categories  
**Priority:** p1 · **Suites:** regression · **Covers:** R1, R19, R20

**Steps:**
1. Open the Arabic home page
2. Click the Arabic 25% offer
3. Arabic offer category
4. Products listed
5. Back
6. Click Exclusive
7. Arabic exclusive category
8. Products listed
9. Back
10. Click Offers
11. Arabic offers category
12. Back
13. Every Arabic banner button opens a matching page

**Expected Results:**
- All links stay on /saudi-ar/ and open the right categories.

#### 1.30 TC-HOME-NEWSLETTER-001 Newsletter refuses empty and invalid emails

**Scenario:** 'Subscribe' with an empty field, 'test@' or 'abc' shows a validation error and does not subscribe  
**Priority:** p1 · **Suites:** regression · **Covers:** C1

**Steps:**
1. Open the home page
2. Submit empty
3. Required error
4. Enter test@
5. Submit
6. Invalid email error
7. Enter abc
8. Submit
9. Invalid email error

**Expected Results:**
- Validation errors, nothing is sent.
