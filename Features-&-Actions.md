Core Components, Pages, Actions, and Methods for TasteLocal

## Components:

- DishCard: Displays image, name, price, and short description of a dish.
- VendorProfile: Shows vendor details, ratings, menu, and delivery info.
- ReviewList: Lists user reviews and ratings for dishes/vendors.
- SearchBar: Input for searching dishes or vendors by name/location.
- OrderSummary: Displays current cart contents, prices, and checkout button.
- MapView: Shows vendors or delivery tracking on a map.
- LanguageSelector: Dropdown for switching app language.
- DishCategoryList: Horizontal/vertical list of dish categories.
- RatingStars: For displaying and submitting star ratings.
- NotificationBanner: For showing push notifications or alerts.
## Pages:

- HomePage: Landing page with featured dishes, search, and categories.
- Login/RegisterPage: User authentication (login, register, password reset).
- DishDetailPage: Detailed view of a selected dish, with images, vendor info, and add-to-cart.
- VendorPage: Vendor profile, menu, reviews, and order options.
- CheckoutPage: Payment methods selection, delivery address, and order confirmation.
- OrderTrackingPage: Real-time order status and delivery tracking.
- ProfilePage: User details, order history, preferences.
- AdminDashboard: Manage users, vendors, transactions, and disputes.
- VendorDashboard: For vendors to manage menu, orders, analytics.
- CulturalInfoPage: Articles and educational content about local dishes.
- BulkOrderPage: For placing large/group orders (office/events).

## Actions:

- loginUser: Authenticate user credentials.
- registerUser: Create new user account.
- fetchDishes: Retrieve list of dishes based on filters/search.
- fetchVendors: Retrieve vendors by location/dish/category.
- placeOrder: Create a new order for selected dishes.
- trackOrder: Subscribe to real-time updates for a placed order.
- submitReview: Post a review/rating for a vendor or dish.
- updateProfile: Edit user account info or preferences.
- processPayment: Initiate and confirm payment transaction.
- adminPromoteVendor: Feature a vendor/dish.
- vendorUpdateMenu: Vendor updates dish info, pricing, or availability.
- getCulturalContent: Fetch articles, stories, or media about dishes.

## Methods (Sample Implementation-Level Functions):

- getDishesByCategory(categoryId): Returns dishes for a given category.
- searchVendors(query, location): Finds vendors matching query and location.
- calculateDeliveryFee(address, vendorLocation): Computes delivery cost.
- validatePayment(paymentInfo): Checks and processes payment data.
- getOrderStatus(orderId): Fetches the latest status of an order.
- saveReview(dishId, userId, rating, comment): Stores a review in the database.
- getUserOrderHistory(userId): Returns a user’s past orders.
- getVendorAnalytics(vendorId): Returns sales/review stats for vendor dashboard.
- fetchCulturalInfo(dishId): Retrieves educational content for a dish.