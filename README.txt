FARMER'S MARKET - UI DESIGNS
============================

Full-colour designs for a responsive Farmer's Market marketplace with four
user roles: member, producer, transporter and administrator.

200 PNG images. Each one shows the full page length, so long pages are not
cut off at the screen height. Images are saved at 2x resolution, so a
390 px phone screen is 780 px wide.


BREAKPOINTS
-----------
Every page and every state is shown at three widths:

  phone-390      Small,  < 640 px      (designed at 390 px)
  tablet-768     Medium, 640-1023 px   (designed at 768 px)
  desktop-1440   Large,  >= 1024 px    (designed at 1440 px, content max 1200 px)


FILE NAMES
----------
  <page>_<state>_<breakpoint>.png

  Example: login_wrong-password_phone-390.png
           = Login page, wrong-password state, phone width.

Files in a folder sort so the three widths of one state sit together.


FOLDERS
-------
00_Style_Guide      Foundations (colour, type, spacing, radius, grid) and
                    components (buttons, fields, cards, badges, dialogs ...)
01_Shared           Site header (default and menu open) and the filter panel
02_Accounts         Login, password reset, sign up (all roles), awaiting approval
03_Member           Home, browse, product, producer profile and reviews,
                    cart / checkout / order placed, my orders, order detail,
                    favourites
04_Producer         Incoming orders, my products, add / edit product
05_Transporter      Orders ready to pick up, my deliveries
06_Admin            Users (block / unblock), producer and transporter approvals
07_Accessibility    Annotation sheets: keyboard / tab order, landmarks, screen
                    reader labels and contrast for the product page (desktop)
                    and checkout with errors (phone)


FEATURES -> SCREENS
-------------------
ACCOUNTS (all roles)
  Log in ........................ 02_Accounts/login/login_default_*
  Wrong email or password ....... 02_Accounts/login/login_wrong-password_*
  Account awaiting approval ..... 02_Accounts/login/login_awaiting-approval_*
  Blocked account ............... 02_Accounts/login/login_blocked_*
  Reset password ................ 02_Accounts/password-reset/*
  Sign up as member ............. 02_Accounts/signup/signup_member_*
  Sign up as producer ........... 02_Accounts/signup/signup_producer_*
  Sign up as transporter ........ 02_Accounts/signup/signup_transporter_*
  Sign-up form errors ........... 02_Accounts/signup/signup_errors_*
  Waiting for admin approval .... 02_Accounts/signup/signup_pending-*
  Navigation / account menu ..... 01_Shared/header/*

MEMBER
  Home (new and returning) ...... 03_Member/home/*
  Browse and search products .... 03_Member/browse/browse_products_*
  Browse producers .............. 03_Member/browse/browse_producers_*
  Map of producers .............. 03_Member/browse/browse_map_*
  Filter results ................ 03_Member/browse/browse_filters_*,
                                  01_Shared/filter-panel/*
  No search results ............. 03_Member/browse/browse_no-results_*
  Product details and stock ..... 03_Member/product/*
  Add to cart ................... 03_Member/product/product_added-to-cart_*
  Producer profile .............. 03_Member/producer-profile/*
  Write / edit a review
  (one per producer) ............ 03_Member/producer-profile/producer-profile_review-*,
                                  producer-profile_already-reviewed_*,
                                  producer-profile_not-ordered-yet_*
  Cart .......................... 03_Member/cart-checkout/cart_*
  Checkout (pay on delivery) .... 03_Member/cart-checkout/checkout_*
  Order confirmation ............ 03_Member/cart-checkout/order-placed_*
  Order history ................. 03_Member/my-orders/*
  Order tracking, one part
  per producer .................. 03_Member/order-detail/*
  Cancel part of an order ....... 03_Member/order-detail/order-detail_cancel-dialog_*,
                                  order-detail_part-cancelled_*
  Favourite producers ........... 03_Member/favourites/*

PRODUCER
  Incoming orders (pending) ..... 04_Producer/orders/producer-orders_pending_*
  Mark order part ready ......... 04_Producer/orders/producer-orders_marked-ready_*,
                                  producer-orders_ready-for-pickup_*
  Cancel an order part .......... 04_Producer/orders/producer-orders_cancel-dialog_*
  Order history ................. 04_Producer/orders/producer-orders_history_*
  Manage products ............... 04_Producer/my-products/*
  Add product (and errors) ...... 04_Producer/product-form/product-form_add*
  Edit product .................. 04_Producer/product-form/product-form_edit*

TRANSPORTER
  Orders ready to pick up ....... 05_Transporter/ready-for-pickup/*
  My deliveries ................. 05_Transporter/my-deliveries/my-deliveries_default_*
  Confirm delivery and payment .. 05_Transporter/my-deliveries/my-deliveries_confirm-delivery_*

ADMINISTRATOR
  View and search users ......... 06_Admin/users/admin-users_default_*
  Block / unblock a user ........ 06_Admin/users/admin-users_block-dialog_*
  Approve producers and
  transporters .................. 06_Admin/approvals/*


STATUS FLOW SHOWN IN THE DESIGNS
--------------------------------
Each order is split into one part per producer. Each part has its own status:
  Pending -> Ready -> Picked up -> Delivered
  (it can be Cancelled while it is still Pending)
Delivery is free. Payment is cash or card on delivery.


NOTES
-----
- The desktop "filters" screen shows the filter sidebar with filters applied;
  on phone and tablet the filters open as a panel.
- People, farms, products and prices in the designs are sample data.
