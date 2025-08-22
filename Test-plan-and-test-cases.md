# Test documentation

## Test Plan
Based on ISO ISO-29119-3.

1. Epic and General Test Effort Estimate
- **Epic:** Purchase of products
- **Effort:** 32 hours

***

2. User Stories and Test Effort Estimation
- **Code:** TC01
- **Description:** Validate the flow of purchase with a value of less than $500,00
    - As a user, I access the e-commerce platform
    - Add products to cart with a value of less than $500,00
    - Click the button "Complete Purchase" 
    - And get a message of "Purchase Complete!"
- **Effort:** 20 minutes

- **Code:** TC02
- **Description:** Validate the flow of purchase with a value of more than $500,00 with valid credentials
    - As a user, I access the e-commerce platform
    - Add products to cart with a value of more than $500,00
    - Click the button "Complete Purchase" 
    - Insert a valid login and password
    - And get a message of "Purchase Complete!"
- **Effort:** 30 minutes 

- **Code:** TC03
- **Description:** Validate the flow of purchase with a value of more than $500,00 with invalid credentials
    - As a user, I access the e-commerce platform
    - Add products to cart with a value of more than $500,00
    - Click the button "Complete Purchase" 
    - Insert an invalid login and password
    - And get a message of "Invalid credentials" in the login modal
- **Effort:**  30 minutes

***

3. Test Conditions and Layers
US Code: US Description
- **Code:** 1
- **Condition:** Have the application running on port 3000
- **Layer:** API

***

4. Exploratory Test Missions
- To find flaws in authentication logic and purchase validation, especially in edge scenarios.

***

5. Non-Functional Tests
- Tests with K6: Performance and load.

***

6. Test automation
- The test automation was developed in Cypress at this repository

7. Mapping Test Data
- Test data is used for a user login:
> email: "test@test.com",
> password: "test123"

***

8. Known Defects
- Bug in the Shopping cat:
    - When the user clicks the "Complete Purchase" button and then clicks outside the modal, the item remains in the cart, resulting in a duplicate payment.
    - evidence: 
![bug-shopping-cart](https://github.com/user-attachments/assets/a3696798-746a-4a0e-b28c-b6b3642266ec)

