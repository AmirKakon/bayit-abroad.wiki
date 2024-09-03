Bayit Abroad is a platform designed to help individuals rent household, kid, and shabbat appliances when traveling abroad. Bayit Abroad provides a user-friendly and efficient rental service to meet your needs. By selecting the items you desire and selecting the rental dates, you can have a transparent and quick overview of the cost of the rental. As a growing company, we are always eager to provide what you need by adding items in the additional notes and are always looking to expand in your city.

We deliver and pick up right to your door so that you have a hassle-free experience with us.
By signing up to our website, you can view and track the orders that you have made.

## Features
* User can create new orders according to their prefered items and travel dates.
* Item prices are updates real time with usd/nis conversion rates.
* User can select delivery dates and total price will be calculated accordingly.
* User will receive email upon completing order to be able to review later. Email has redirect link to order summary on the website.
* User can search for order after it has been created by orderId.
* User can request to see the company in any city.
* User can contact the company via email or whatsapp.
* User can sign up and log in to the account.
* Logged in users can edit their name, and view orders that they have created in the past.
* Backend is built on RESTful concept.
* Backend has parameter checker and error handling.
* Backend has implementation for JWT authroization on every api call, with an auth token of 15 min and refresh token of 30 days. (currently not in use)
* Backend uses env variables to run development or production endpoints.


## Technologies Used
* **Frontend**: React.js for building an interactive and responsive user interface.
* **Backend**: Node.js and Express.js to handle server-side logic and API requests. Server is sitting in Firebase Cloud Functions.
* **Database**: Firebase Cloud Firestore for easy integration.
* **Authentication**: Firebase Email Authentication. In the future - JSON Web Tokens (JWT) for secure user authentication.
* **Styling**: Material-UI for consistent and visually appealing design elements.
* **Deployment**: The application is hosted on Firebase Hosting platform.
* **Repository**: Github repository using the Major.Minor.Patch version control, and Github Actions for deployment automations.

## Future Features
1. The option to edit/delte forms that have been submitted
2. logged in user will have contact information autofilled.
2. limiting user access wthout logging in. and adding anti harvesting to creating a new order.
2. Management portal for the employees to view orders and update statuses.
3. Allow to send messages to the company with questions/concerns (only if logged in), and allows the company to contact the user if there is missing items or missing details in the order.
3. Delivery and pickup app for delivery drivers. This would include the order details, contact information of the recipient, and an option to write if an item was returned damaged or broken.
4. Form items databsae table to hold actual amount of each item in warehouse. and display this in the UI.
5. Full authentication with backend using JWT. (The backbone currently exists, need to implement unique uid for this to work)
6. Payment from the website (via Stripe)

## References
1. [Use Case Strategy](https://docs.google.com/document/d/1o6XdqlS6M1dP0dLtRmSM4XhfcEMVto1ziQOFg0Kf4GI/edit?usp=sharing)
2. [User Journey Map](https://docs.google.com/document/d/1qvJuCf3CayO8x-FqWuXtavmTaFCL4pxgsXhqfxxknEY/edit?usp=sharing)
3. [Diagrams](https://github.com/AmirKakon/bayit-abroad/wiki/Diagrams)