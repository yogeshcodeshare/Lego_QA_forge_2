# Feature: tour-home (home page)

Recorded <phone>:20 UTC from https://elegoqa.me-retail.com/saudi-en/ with QA Forge.

## What the feature does

The feature is the home page of the LEGO® KSA Certified Store (QA, /saudi-en/ and /saudi-ar/) and everything you can reach from it. The header has the language switch, the logo, the SHOP BY / EXCLUSIVE / NEW menu, search, wishlist, mini cart and the account menu. The body has the hero banner, the quick-link tiles, product carousels with Add to Cart / PreOrder / Add to Wish List, promo banners with 'Shop now' and the 'Read All About It' articles. The footer has CMS links, the newsletter form and store/social links. Each link and button must open the correct page, carousels must scroll both ways, and everything must work the same way in Arabic.

## Rules

- **R1** Clicking 'العربية' in the top bar opens /saudi-ar/ with heading 'متجر LEGO® المعتمد في السعودية'. The whole site is in Arabic and laid out right-to-left: menu, search placeholder, banner buttons and tiles are all mirrored.  
  _"if we clicked on Arabic language word ... The whole website will converted into a Arabic language"_
- **R2** Clicking 'English' on the Arabic site opens /saudi-en/ with heading 'LEGO® KSA CERTIFIED STORE' and all texts back in English.  
  _"if a user wanted to see the website in English so he just wanted to click on a English word"_
- **R3** Switching language keeps the same login state and the same cart count (for example cart (3) stays (3)).  
  _"(implied)"_
- **R4** The header shows the LEGO logo and three menu items: SHOP BY, EXCLUSIVE and NEW. Clicking the logo ('store logo') from any page opens the home page /saudi-en/.  
  _"top side it shows the Lego icon ... three categories are there shop by exclusive and new ... just have to click on a left side Uh Lego Uh logo"_
- **R5** Clicking SHOP BY opens a panel with the subcategories Themes, Interests, Age, Price, LEGO® Merchandise, Occasions, Hard to find, Retiring Soon and Coming soon. The panel shows readable content, not an empty or white area.  
  _"If I clicked on Shopify it shows the subcategory as a theme interest age Price Lego merchandise"_
- **R6** Clicking a SHOP BY subcategory (for example Themes) shows its child list (Architecture, Batman™, BrickHeadz ...). Clicking ANY child opens its category page: the heading matches the child name, the breadcrumb is Home > Shop by > [subcategory], and products are listed (for example Architecture → /saudi-en/shop-by/themes/lego-architecture, 11 products).  
  _"user if clicked on any of the Sub category like architecture It will ended on a product listing page or a category page"_
- **R7** EXCLUSIVE and NEW have no subcategory panel. Clicking them goes straight to their category page.  
  _"inside the exclusion you there is no any subcategory"_
- **R8** Clicking the search icon opens the 'Enter Keyword or Item' field. Typing 1 or 2 characters returns no search and no suggestions.  
  _"if we add two letters it Uh search anything we required to at least add three characters"_
- **R9** After 3 or more characters (text or part of an item number), a suggestion box appears with matching products (image, name, price), a 'View All' link with the count, and 'Search For' suggestions.  
  _"at least we can add three digits then only it will search ... it also search given some suggestions"_
- **R10** Clicking ANY product or item-number suggestion opens that product's page (for example '416 97' → /saudi-en/turtle-protection-vehicle-41697).  
  _"if any user clicked over there it will open that particular"_
- **R11** The price shown for a product in the search suggestions matches the price on its product page.  
  _"(implied)"_
- **R12** Once something is typed in the search field, a cross ('Clear Field') appears on the right. Clicking it empties the field and closes the suggestions.  
  _"cross symbol icon is there for clear field When user clicked on it it will clear the Fields"_
- **R13** Clicking the heart icon ('Wishlist N items') opens /saudi-en/wishlist/ and shows the saved products. The item count in the header matches the number of products on the wishlist page.  
  _"I clicked on heart symbol Which is a wish list okay it will directly land it on a wishlist page"_
- **R14** Clicking the cart icon ('My Cart N items') opens the mini cart. It lists the products in the cart with Qty and Remove, plus 'Checkout Securely' and 'View and Edit Cart'. The 'N Items in Cart' text matches the header badge. 'Close' closes the mini cart and you stay on the same page.  
  _"Beside this wish list it is a cart icon So a mini card it is opening"_
- **R15** When logged in, the account icon opens a menu with 'You are now logged in as: [first last]', MY ACCOUNT and LOGOUT. 'My Account' opens /saudi-en/customer/account/.  
  _"After sign in if we click on Same on the type account and clicked on my account It moves to the my account page"_
- **R16** Clicking Logout opens /saudi-en/customer/account/logoutSuccess/ ('You are signed out'). Afterwards the account icon offers 'Sign In' instead of the logged-in menu.  
  _"You just log out"_
- **R17** When logged out, 'Sign In' opens the Account login page with Email, Password (with 'Show Password'), 'Sign In', 'Forgot Your Password?' and 'Register'. Valid credentials log you in and send you back to the home page.  
  _"we have to put email address and password and clicked on sign in So it will sign in"_
- **R18** Signing in with a wrong password or empty fields shows an error, and you stay logged out on the login page.  
  _"(implied)"_
- **R19** In the hero banner, both 'Shop now' and '25% Offer' open the category page '2 FOR 25% OFF' (/saudi-en/lego-2-for-25off).  
  _"one is a shop now button And 25% offer ... check it is redirecting in a proper page or not"_
- **R20** Each quick-link tile (New, Exclusive, Bestsellers, Hard to find, Vehicles, Offers) opens its own category page: /new, /exclusive, /bestsellers, /shop-by/hard-to-find, /shop-by/interest/cars and /lego-offers-sale.  
  _"these are the some category like a new exclusive best of hard to find and vehicle"_

## Questions and answers

- **The 'Turtle Protection Vehicle' search suggestion shows price 58, but the product page shows SAR 99. Is one of these a sale or special price, or is this a bug? Which price is correct?**  
  product page price is a valid
- **The 'Vehicles' quick-link tile goes to /saudi-en/shop-by/interest/cars, but the Vehicles section's 'View All' goes to /saudi-en/shop-by/interest/vehicles (373 products). Should both open the same category?**  
  No, As per redirection it open different category
- **The Arabic home page shows different products in the Vehicles carousel than the English one (for example Mercedes-AMG G 63 and Lamborghini Huracán vs Ford Model T and McLaren P1™), and in the screenshot it shows 'تسجيل الدخول' (Sign in) while the English site was logged in as test test. Should content and login carry over between EN and AR?**  
  NO Data show in En or Ar will be different it will configure from Admin.
- **What should 'PreOrder' do: add to cart with a pre-order note, open a separate flow, or ask the user to log in? And when a logged-out user clicks 'Add to Wish List', should they be sent to Sign In?**  
  Pre-order Item has date on product details page. 
Pre-order item we can order but it delivered on the date which mention in product details page.
- **In the SHOP BY screenshot the dropdown panel looks blank/white while it opens. Is that only an animation, or a rendering defect? Also, you called 'Read All About It' 'not fully developed'. Which of its parts are in scope now?**  
  Rendering effect ... 
Shop by has different sub catergories inside it.

## Extra checks chosen

- Newsletter 'Sign Up for Our Newsletter:' field: submit it empty, with an invalid email (e.g. 'test@', 'abc'), with an already-subscribed email and with a very long email, then click 'Subscribe': The tester only tried the happy path and saw a 'thank you' message. Missing validation or duplicate handling lets junk data in and leaves users without feedback. Check that the message is shown in both English and Arabic.
- Contact Us form (/saudi-en/contact): click 'Submit' with Name, Email, Phone Number and 'What’s on your mind?' empty, then with an invalid email, letters in Phone Number and a very long message: In the recording the fields were only clicked, never filled or submitted. Each required field needs a clear validation message, and a valid submit must show a success message.
- Search 'Enter Keyword or Item': test a term with no results, special characters and spaces (e.g. '<>', '  416  '), Arabic text on /saudi-ar/, and press Enter to open the full results page: Only '416' and 'qw' were tried. A no-results state, input handling and the results page reached with Enter are common failure points, and a script-like input can reveal an XSS problem.
- Broken links and images: check every home page and footer link (social icons, 'Google Store', 'Apple Store', Aramex tracking, 'Replace missing parts') and look for missing images. The top bar already : The recording shows 404.png in the announcement bar, and the FAQ link 'Replace missing parts' points to /en-us/service/replacementparts/, which looks like a different site. The footer links 'Delivery and Returns', 'FAQ's' and 'Replacement Parts and Instructions' on Wishlist and My Account all go to /saudi-en/, the home page. External links should open the correct target, ideally in a new tab.
- Wishlist limit: with 20/20 items, the 'Wishlist is Full' popup and 'Manage wishlist' work. After removing one item, 'Add to Wish List' works again and the header count updates: The tester hit the 20-product limit (step 51) but did not check what happens next. Counters drifting out of sync between the header, the popup and /saudi-en/wishlist/ is a common bug.
- Product carousels and promo cards: 'Add to Cart' updates the mini cart count, 'PreOrder' behaves differently (label/message), 'Out of Stock Online'/'Notify me' products cannot be added to the cart, an: The tester said Add to Cart and PreOrder 'have different meanings' but never tested either. Wrong stock or preorder handling directly affects orders.
- Mobile and tablet layout: check the header menu, search, mini cart, swipe on the carousels and the mobile hero banner (Hero_Banner_Mobile_EN_1.jpg) at about 375px and 768px, in English and in Arabic R: The site has separate mobile banner images, so mobile is clearly in scope, but the walkthrough was desktop only. RTL layout often breaks only on small screens.
- Basic <token>: you can reach and use the menu, search, carousel arrows, FAQ questions and the mini cart 'Close' button with the keyboard only, the focus outline is visible, images have meaningfu: Generic alt texts like 'lego thumbnail1' and 'Desktop banner' and icon-only buttons are a problem for screen-reader users. Keyboard access to dropdowns and carousels often fails.

## Test cases created

- [TC-HOME-LANGUAGESWIT-001](../../../../testcases/home/TC-HOME-LANGUAGESWIT-001.json) Switch the home page from English to Arabic with 'العربية'
- [TC-HOME-LANGUAGESWIT-002](../../../../testcases/home/TC-HOME-LANGUAGESWIT-002.json) Arabic site is laid out right-to-left and fully translated
- [TC-HOME-LANGUAGESWIT-003](../../../../testcases/home/TC-HOME-LANGUAGESWIT-003.json) Switch back from Arabic to English with 'English'
- [TC-HOME-LANGUAGESWIT-004](../../../../testcases/home/TC-HOME-LANGUAGESWIT-004.json) Language switch keeps login state and cart count
- [TC-HOME-HEADER-001](../../../../testcases/home/TC-HOME-HEADER-001.json) 'store logo' returns to the home page from other pages
- [TC-HOME-MAINMENU-001](../../../../testcases/home/TC-HOME-MAINMENU-001.json) SHOP BY opens a panel with all subcategories
- [TC-HOME-MAINMENU-002](../../../../testcases/home/TC-HOME-MAINMENU-002.json) SHOP BY > Themes > Architecture opens the Architecture category
- [TC-HOME-MAINMENU-003](../../../../testcases/home/TC-HOME-MAINMENU-003.json) Another Themes child (City) opens its own category
- [TC-HOME-MAINMENU-004](../../../../testcases/home/TC-HOME-MAINMENU-004.json) EXCLUSIVE and NEW go straight to their category pages
- [TC-HOME-SEARCH-001](../../../../testcases/home/TC-HOME-SEARCH-001.json) Search starts only from 3 characters
- [TC-HOME-SEARCH-002](../../../../testcases/home/TC-HOME-SEARCH-002.json) Item number suggestion opens the product page
- [TC-HOME-SEARCH-003](../../../../testcases/home/TC-HOME-SEARCH-003.json) Keyword (product name) search suggestion opens a product
- [TC-HOME-SEARCH-004](../../../../testcases/home/TC-HOME-SEARCH-004.json) Suggestion price matches the product page price
- [TC-HOME-SEARCH-005](../../../../testcases/home/TC-HOME-SEARCH-005.json) 'Clear Field' empties the search and closes suggestions
- [TC-SEARCH-GEN-001](../../../../testcases/search/TC-SEARCH-GEN-001.json) Search with Enter opens results, and a term with no results is handled
- [TC-SEARCH-GEN-002](../../../../testcases/search/TC-SEARCH-GEN-002.json) Search with special characters and surrounding spaces
- [TC-HOME-SEARCH-006](../../../../testcases/home/TC-HOME-SEARCH-006.json) Arabic search on /saudi-ar/
- [TC-WISHLIST-HEADER-001](../../../../testcases/wishlist/TC-WISHLIST-HEADER-001.json) Wishlist icon opens the wishlist page
- [TC-HOME-MINICART-001](../../../../testcases/home/TC-HOME-MINICART-001.json) Mini cart opens and closes
- [TC-ACCOUNT-ACCOUNTMENU-001](../../../../testcases/account/TC-ACCOUNT-ACCOUNTMENU-001.json) Account menu 'My Account' opens the account page
- [TC-ACCOUNT-ACCOUNTMENU-002](../../../../testcases/account/TC-ACCOUNT-ACCOUNTMENU-002.json) Logout signs the user out
- [TC-LOGIN-ACCOUNTMENU-001](../../../../testcases/login/TC-LOGIN-ACCOUNTMENU-001.json) Sign in with valid credentials
- [TC-LOGIN-ACCOUNTMENU-002](../../../../testcases/login/TC-LOGIN-ACCOUNTMENU-002.json) Sign in with a wrong password is refused
- [TC-LOGIN-ACCOUNTMENU-003](../../../../testcases/login/TC-LOGIN-ACCOUNTMENU-003.json) Sign in with empty Email and Password
- [TC-HOME-HEROBANNER-001](../../../../testcases/home/TC-HOME-HEROBANNER-001.json) Hero banner 'Shop now' and '25% Offer' open '2 FOR 25% OFF'
- [TC-HOME-PROMOBANNERS-001](../../../../testcases/home/TC-HOME-PROMOBANNERS-001.json) Every home page banner button opens a matching page
- [TC-HOME-QUICKLINKS-001](../../../../testcases/home/TC-HOME-QUICKLINKS-001.json) Quick-link tiles open their own category pages
- [TC-HOME-PRODUCTCAROU-001](../../../../testcases/home/TC-HOME-PRODUCTCAROU-001.json) Section 'View All' links open their categories
- [TC-HOME-LANGUAGESWIT-005](../../../../testcases/home/TC-HOME-LANGUAGESWIT-005.json) Arabic home page buttons and tiles open Arabic categories
- [TC-HOME-NEWSLETTER-001](../../../../testcases/home/TC-HOME-NEWSLETTER-001.json) Newsletter refuses empty and invalid emails

## Steps

1. Open /saudi-en/  
   _Okay so this is the home page of a QA environment_

   ![Step 1](screenshots/01.jpg)

2. Click link "العربية"  
   _Uh in the left side it is showing the Lego certified store okay then beside this the language is there uh if we want this whole website it's converted into two different languages one is English and another is Arabic if we clicked on Arabic language word_

   ![Step 2](screenshots/02.jpg)

3. Lands on home page "متجر LEGO® المعتمد في السعودية"

   ![Step 3](screenshots/03.jpg)

4. Click link "English"  
   _The whole website will converted into a Arabic language okay and if a user wanted to see the website in English so he just wanted to click on a English word_

   ![Step 4](screenshots/04.jpg)

5. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _Okay Then In the left side it shows the left side top side it shows the Lego icon okay logo of a website then beside this three categories are there shop by exclusive and new Okay_

   ![Step 5](screenshots/05.jpg)

6. Click element div.menu-container.horizontal-menu > div.menu.horizontal > ul.md-top-menu-items > li.showonclick.dropdown:nth-of-type(1)  
   _If I clicked on Shopify it shows the subcategory as a theme interest age_

   ![Step 6](screenshots/06.jpg)

7. Click link "Themes"  
   _Price Lego merchandise of oceans and different days if uh if any user can click like a on a theme I clicked so it will shows the different Subcategories as well okay and user if clicked on any of the_

   ![Step 7](screenshots/07.jpg)

8. Click link "Architecture"  
   _Sub category like architecture_

   ![Step 8](screenshots/08.jpg)

9. Lands on category page "Architecture"  
   _It will ended on a product listing page or a category page okay so this is the architecture category page again he wanted to go to home you just have to click on a left side Uh Lego_

   ![Step 9](screenshots/09.jpg)

10. Click link "store logo"  
   _Uh logo_

   ![Step 10](screenshots/10.jpg)

11. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _So we come uh to the Homepage exclusion new at the category in inside the exclusion you there is no any subcategory okay So next is search_

   ![Step 11](screenshots/11.jpg)

12. Type "416" into combobox "Enter Keyword or Item"  
   _When I clicked on search icon It opens the search field where we can add Either a text Sq ID so tax minimum 3 text we require to add if we add two letters it Uh search anything we required to at least add three characters Okay then see the I added three character bum then only it is searching Four one six C416 I added this Skuid each item has a SQL ID of a 5-digit 5 or more So I at least we can add three digits then only it will search okay and it also search given some suggestions like a below search for it is showing_

   ![Step 12](screenshots/12.jpg)

13. Click link "416 97"  
   _Four one six nine seven so if if any user clicked over there it will open that particular right Okay_

   ![Step 13](screenshots/13.jpg)

14. Lands on product page "Turtle Protection Vehicle"  
   _So that particular item it is open_

   ![Step 14](screenshots/14.jpg)

15. Click link "store logo"

   ![Step 15](screenshots/15.jpg)

16. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _Again we are going to home Then beside this search icon_

   ![Step 16](screenshots/16.jpg)

17. Type "qw" into combobox "Enter Keyword or Item"  
   _It has a yes yes of course in a search If Add any letters At right side of this letter it is a cross symbol icon is there for clear field_

   ![Step 17](screenshots/17.jpg)

18. Click button "Clear Field"  
   _When user clicked on it it will clear the Fields Then next beside this search It shows the_

   ![Step 18](screenshots/18.jpg)

19. Click link "Wishlist 20 items" near "3 3items"

   ![Step 19](screenshots/19.jpg)

20. Lands on page "Wishlist"  
   _Heart symbol which is a favorite okay I clicked on heart symbol Which is a wish list okay it will directly land it on a wishlist page_

   ![Step 20](screenshots/20.jpg)

21. Click link "My Cart 3 3 items"  
   _Beside this wish list it is a cart icon So a mini card it is opening okay mini card is opening so_

   ![Step 21](screenshots/21.jpg)

22. Click button "Close"  
   _And above icon_

   ![Step 22](screenshots/22.jpg)

23. Click element ul.header.links > li.customer-welcome:nth-of-type(2) > span.customer-name > button.action.switch

   ![Step 23](screenshots/23.jpg)

24. Click link "Logout" near "You are now logged in as: test test"  
   _About the card icon it shows the user login or not okay so here here it is uh not any logging_

   ![Step 24](screenshots/24.jpg)

25. Lands on page "You are signed out"  
   _You just log out And you are signing required again we have to click code same icon_

   ![Step 25](screenshots/25.jpg)

26. Click link "Sign In"

   ![Step 26](screenshots/26.jpg)

27. Lands on page "Account"  
   _So it will landed on Login page_

   ![Step 27](screenshots/27.jpg)

28. Click textbox "Email"

   ![Step 28](screenshots/28.jpg)

29. Click textbox "Password Password"

   ![Step 29](screenshots/29.jpg)

30. Click button "Sign In"  
   _Uh we have to put email address and password and clicked on sign in_

   ![Step 30](screenshots/30.jpg)

31. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _So it will sign in okay_

   ![Step 31](screenshots/31.jpg)

32. Click element ul.header.links > li.customer-welcome:nth-of-type(2) > span.customer-name._shown > button.action.switch  
   _After sign in if we click on Same on the type account and clicked on my account_

   ![Step 32](screenshots/32.jpg)

33. Click link "My Account"

   ![Step 33](screenshots/33.jpg)

34. Lands on page /saudi-en/customer/account/

   ![Step 34](screenshots/34.jpg)

35. Click link "store logo"  
   _It moves to the my account page_

   ![Step 35](screenshots/35.jpg)

36. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _After this on home page it start with a banner Banner has a_

   ![Step 36](screenshots/36.jpg)

37. Click link "Shop now" near "Build your dream ride"  
   _Buttons one is a shop now button_

   ![Step 37](screenshots/37.jpg)

38. Lands on category page "2 FOR 25% OFF"

   ![Step 38](screenshots/38.jpg)

39. Click link "store logo"

   ![Step 39](screenshots/39.jpg)

40. Lands on home page "LEGO® KSA CERTIFIED STORE"

   ![Step 40](screenshots/40.jpg)

41. Click link "25% Offer"

   ![Step 41](screenshots/41.jpg)

42. Lands on category page "2 FOR 25% OFF"

   ![Step 42](screenshots/42.jpg)

43. Click link "store logo"

   ![Step 43](screenshots/43.jpg)

44. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _And 25% offer like a one or two buttons will be there oh no Manner We have to clicked over there and check it is redirecting in a proper page or not Again there adds up these are the some category like a new exclusive_

   ![Step 44](screenshots/44.jpg)

45. Screenshot of the page at this moment

   ![Step 45](screenshots/45.jpg)

46. Click link "View All" near "Build your dream ride"  
   _New exclusive best of hard to find and vehicle and dislike then subsection is there like a vehicle see the vehicle beside this vehicle section view all button is there if we clicked on view all_

   ![Step 46](screenshots/46.jpg)

47. Lands on category page "VEHICLES"

   ![Step 47](screenshots/47.jpg)

48. Click link "store logo"  
   _It will landed on a vehicle category see okay_

   ![Step 48](screenshots/48.jpg)

49. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _And same category has some items that is show under vehicle okay these are the some items Each item has a Left side_

   ![Step 49](screenshots/49.jpg)

50. Click link "Add to Wish List" near "McLaren P1™"

   ![Step 50](screenshots/50.jpg)

51. Click button "Close" near "20/20"  
   _Wish list icon if user clicked it will it will added in a wish list Then below that the name is there uh item Uh photo And if any tags is available then tags are also there amount is showing_

   ![Step 51](screenshots/51.jpg)

52. Click element div.block.widget > div.block-content > div.products.products-grid > ol.product-items.widget-product-grid  
   _Uh before a button there are two buttons add two card buttons Or pre-order button So both has a different meanings Ah below has the same feature test here also it I have four different features as well as shop now button if user clicked on either I don't know photo or a shop now_

   ![Step 52](screenshots/52.jpg)

53. Screenshot of the page at this moment  
   _It will land it on a particular category page like below also here here it is also one Banner so the_

   ![Step 53](screenshots/53.jpg)

54. Screenshot of the page at this moment  
   _Uh 96 and something_

   ![Step 54](screenshots/54.jpg)

55. Click link "Shop now" near "Saudi National day 96th offer"  
   _Okay so there also have a shop now button if we clicked it will it will land on_

   ![Step 55](screenshots/55.jpg)

56. Lands on category page "BUY 2 GET 1"

   ![Step 56](screenshots/56.jpg)

57. Click link "store logo"  
   _Ah different category like a bag by to get one okay_

   ![Step 57](screenshots/57.jpg)

58. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _Like that below different section like a new sets_

   ![Step 58](screenshots/58.jpg)

59. Click link "View All" near "New sets"

   ![Step 59](screenshots/59.jpg)

60. Lands on category page "NEW"  
   _And view all button is there so when we clicked on view all it will land on_

   ![Step 60](screenshots/60.jpg)

61. Click link "store logo"  
   _A new category_

   ![Step 61](screenshots/61.jpg)

62. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _So we have to check all the Ah redirections here As well as all the items are left scroll labor or not_

   ![Step 62](screenshots/62.jpg)

63. Click element div.products.products-grid > ol.product-items.widget-product-grid > li.product-item:nth-of-type(2) > div.product-item-info

   ![Step 63](screenshots/63.jpg)

64. Click link "Shop now" near "Speed, Precision, Passion."  
   _Left to right buttons I have showing properly or not symbols are correct or not each Banner has one button that it is_

   ![Step 64](screenshots/64.jpg)

65. Lands on category page "Formula 1®"

   ![Step 65](screenshots/65.jpg)

66. Click link "store logo"

   ![Step 66](screenshots/66.jpg)

67. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _Uh redirecting in a correct Oh category page or not that we have to check Ah we checked all the Buttons scroll right side left side scrolling correct or not each banner has button again that all things we have to check Ah in the left in the below read all about it it a new section_

   ![Step 67](screenshots/67.jpg)

68. Click button "Next articles"  
   _Ah right it just created it is not a full Leaf developed feature okay_

   ![Step 68](screenshots/68.jpg)

69. Click button "Previous articles"  
   _So it is a small feature and below_

   ![Step 69](screenshots/69.jpg)

70. Click link "Find a Lego store"

   ![Step 70](screenshots/70.jpg)

71. Lands on page "LEGO KSA Stores"  
   _There are different CMS pages okay find the Lego store we have to just click it will land it on a store locator page where left side Different stores are there and right side it shows the Map inside this map okay We have to check why it is Okay then_

   ![Step 71](screenshots/71.jpg)

72. Click link "About Us"

   ![Step 72](screenshots/72.jpg)

73. Lands on page "About Us"  
   _About us page_

   ![Step 73](screenshots/73.jpg)

74. Click link "FAQ"  
   _Then FAQ Pages_

   ![Step 74](screenshots/74.jpg)

75. Lands on page "FAQ"

   ![Step 75](screenshots/75.jpg)

76. Tick checkbox "Where do you deliver?"

   ![Step 76](screenshots/76.jpg)

77. Tick checkbox "Do you deliver internationally?"

   ![Step 77](screenshots/77.jpg)

78. Tick checkbox "Can I track my order?"

   ![Step 78](screenshots/78.jpg)

79. Tick checkbox "Do you have stores where I can try the items?"  
   _See in the epic you when user clicked on any question it will show the answer of that question okay_

   ![Step 79](screenshots/79.jpg)

80. Click link "Store Locator" near "About Us"

   ![Step 80](screenshots/80.jpg)

81. Lands on page "LEGO KSA Stores"  
   _Then store locator again And maybe some loading option is there_

   ![Step 81](screenshots/81.jpg)

82. Click link "Delivery Information"

   ![Step 82](screenshots/82.jpg)

83. Lands on page "Delivery Information"  
   _Then delivery information page_

   ![Step 83](screenshots/83.jpg)

84. Click link "Term & Conditions"

   ![Step 84](screenshots/84.jpg)

85. Lands on page "Terms & Conditions"  
   _Then legal terms and condition page_

   ![Step 85](screenshots/85.jpg)

86. Click link "Privacy Policy"

   ![Step 86](screenshots/86.jpg)

87. Lands on page "Privacy Policy"  
   _Privacy policy page_

   ![Step 87](screenshots/87.jpg)

88. Click link "Contact Us"

   ![Step 88](screenshots/88.jpg)

89. Lands on page "Contact Us"  
   _Contact us_

   ![Step 89](screenshots/89.jpg)

90. Click textbox "Name"  
   _Okay here in the contact there's a_

   ![Step 90](screenshots/90.jpg)

91. Click textbox "Email"

   ![Step 91](screenshots/91.jpg)

92. Click textbox "Phone Number"

   ![Step 92](screenshots/92.jpg)

93. Click textbox "What’s on your mind?"  
   _Then email phone number and whatever message and then we have to just click on submit it will submit things okay_

   ![Step 93](screenshots/93.jpg)

94. Click link "store logo"

   ![Step 94](screenshots/94.jpg)

95. Lands on home page "LEGO® KSA CERTIFIED STORE"  
   _So that way all the CMS Pages it's completed then Uh if user wanted to subscribe_

   ![Step 95](screenshots/95.jpg)

96. Click textbox "Sign Up for Our Newsletter:"  
   _Uh means he if we put the mail_

   ![Step 96](screenshots/96.jpg)

97. Click button "Subscribe"  
   _Id And subscribe it will get all the offers and all the things okay Okay the message is also come aside thank you for_

   ![Step 97](screenshots/97.jpg)

98. Screenshot of the page at this moment  
   _Okay then Uh there are different uh Twitter then insta Facebook and YouTube URLs up there okay On Google Play button is there Apple Store also there it will redirect it correctly or not that we have to check to okay So this is the full Home page guide_

   ![Step 98](screenshots/98.jpg)

99. Click link "العربية"

   ![Step 99](screenshots/99.jpg)

100. Lands on home page "متجر LEGO® المعتمد في السعودية"  
   _Ah yes of course all the features are also available in the Arabic language as well same way Okay so all the checks we have to do in a Arabic as well_

   ![Step 100](screenshots/100.jpg)


## What the tester explained

This is the home page of a QA environment in the left side it is showing the Lego certified store then beside this the language is there if we want this whole website it's converted into two different languages one is English and another is Arabic if we clicked on Arabic language word.

The whole website will converted into a Arabic language and if a user wanted to see the website in English so he just wanted to click on a English word then.

In the left side it shows the left side top side it shows the Lego icon logo of a website then beside this three categories are there shop by exclusive and new.

If I clicked on Shopify it shows the subcategory as a theme interest age price Lego merchandise of oceans and different days if any user can click like a on a theme I clicked so it will shows the different.

Subcategories as well and user if clicked on any of the sub category like architecture it will ended on a product listing page or a category page this is the architecture category page again he wanted to go to home you just have to click on a left side lego logo so we come to the.

Homepage exclusion new at the category in inside the exclusion you there is no any subcategory so next is search when I clicked on search icon.

It opens the search field where we can add either a text sq ID so tax minimum 3 text we require to add if we add two letters it search anything we required to at least add three characters.

Then see the I added three character bum then only it is searching four one six c416 I added this skuid each item has a SQL ID of a 5-digit 5 or more.

So I at least we can add three digits then only it will search and it also search given some suggestions like a below search for it is showing.

Four one six nine seven so if any user clicked over there it will open that particular right so that particular item it is open again we are going to home then beside this search icon it has a yes of course in a search if add any letters.

At right side of this letter it is a cross symbol icon is there for clear field when user clicked on it will clear the fields then next beside this search it shows the.

Heart symbol which is a favorite I clicked on heart symbol which is a wish list it will directly land it on a wishlist page beside this wish list it is a cart icon.

So a mini card it is opening mini card is opening so and above icon about the card icon it shows the user login or not here it is not any logging you just log out.

And you are signing required again we have to click code same icon so it will landed on login page we have to put email address and password and clicked on sign in so it will sign in.

After sign in if we click on Same on the type account and clicked on my account it moves to the my account page after this on home page it start with a banner has a buttons one is a shop now button.

And 25% offer like a one or two buttons will be there oh no manner we have to clicked over there and check it is redirecting in a proper page or not.

Again there adds up these are the some category like a new exclusive new exclusive best of hard to find and vehicle and dislike then subsection is there like a vehicle see the vehicle beside this vehicle section view all button is there if we clicked on view all.

It will landed on a vehicle category see and same category has some items that is show under vehicle these are the some items each item has a left side.

Wish list icon if user clicked it will added in a wish list then below that the name is there item photo and if any tags is available then tags are also there amount is showing.

Before a button there are two buttons add two card buttons or pre-order button so both has a different meanings below has the same feature test here also it.

I have four different features as well as shop now button if user clicked on either I don't know photo or a shop now it will land it on a particular category page like below also here it is also one Banner so the 96 and something.

There also have a shop now button if we clicked it will land on different category like a bag by to get one like that below different section like a new sets.

And view all button is there so when we clicked on view all it will land on a new category so we have to check all the redirections here as well as all the items are left scroll labor or not.

Left to right buttons I have showing properly or not symbols are correct or not each Banner has one button that it is redirecting in a correct.

Oh category page or not that we have to check we checked all the buttons scroll right side left side scrolling correct or not each banner has button again that all things we have to check.

In the left in the below read all about it a new section right it just created it is not a full Leaf developed feature so it is a small feature and below.

There are different CMS pages find the Lego store we have to just click it will land it on a store locator page where left side different stores are there and right side it shows the map inside this map we have to check why it is then about us page then FAQ Pages.

See in the epic you when user clicked on any question it will show the answer of that question then store locator again and maybe some loading option is there then delivery information page then legal terms and condition page privacy policy page contact us here in the contact there's a.

Then email phone number and whatever message and then we have to just click on submit it will submit things so that way all the CMS Pages it's completed then if user wanted to subscribe means he if we put the mail.

Id And subscribe it will get all the offers and all the things the message is also come aside thank you for then there are different Twitter then insta Facebook and YouTube URLs up there.

On Google Play button is there Apple Store also there it will redirect it correctly or not that we have to check to so this is the full home page guide.

Yes of course all the features are also available in the Arabic language as well same way all the checks we have to do in a Arabic as well.
