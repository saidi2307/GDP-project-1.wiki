# Test Plan: Wholesale System

## 1. Login and Registration for Customer:

### General Working Cases:
1. Verify that a user can successfully register with valid username and password.
2. Verify that a registered user can login with valid credentials.

### Edge/Special Working Cases:
1. Test with maximum allowed length of username and password.
2. Test with alphanumeric characters, special characters, and spaces in username and password.

### Error Cases:
1. Attempt to register with an existing username and verify appropriate error message is displayed.
2. Attempt to login with invalid username/password and verify appropriate error message is displayed.

## 2. Password Reset for Customer:

### General Working Cases:
1. Verify that a user can successfully request a password reset with valid username.
2. Verify that the user receives a reset code via email for password reset.
3. Verify that the user can reset the password with a valid reset code.

### Edge/Special Working Cases:
1. Test password reset with special characters in username.
2. Test password reset with an expired reset code.

### Error Cases:
1. Attempt to reset password with an invalid username and verify appropriate error message is displayed.
2. Attempt to reset password with an incorrect reset code and verify appropriate error message is displayed.

## 3. Maintain Customer Details:

### General Working Cases:
1. Verify that customer details can be updated successfully.
2. Verify that customer details are displayed correctly after update.

### Edge/Special Working Cases:
1. Test with maximum allowed length of fields for customer details.
2. Test with special characters and spaces in customer details.

### Error Cases:
1. Attempt to update customer details with invalid data and verify appropriate error message is displayed.
2. Attempt to access customer details with invalid credentials and verify access is denied.

## 4. Maintain Details of Customers from whom Manager has to Buy Stock:

### General Working Cases:
1. Verify that manager can add customer details from whom to buy stock.
2. Verify that manager can view and update customer details.

### Edge/Special Working Cases:
1. Test with a large number of customers in the list.
2. Test with special characters in customer details.

### Error Cases:
1. Attempt to add customer details with incomplete information and verify appropriate error message is displayed.
2. Attempt to update customer details with invalid data and verify appropriate error message is displayed.

## 5. Homepage with List of Categories:

### General Working Cases:
1. Verify that categories are displayed on the homepage.
2. Verify that clicking on a category redirects to the products page.

### Edge/Special Working Cases:
1. Test with a large number of categories.
2. Test with special characters in category names.

### Error Cases:
1. Verify appropriate error handling if categories fail to load.
2. Verify error handling if categories page is accessed without authentication.

## 6. User Profile Management:

### General Working Cases:
1. Verify that user can update their profile information.
2. Verify that updated profile information is displayed correctly.

### Edge/Special Working Cases:
1. Test with maximum allowed length of fields for user profile.
2. Test with special characters and spaces in user profile fields.

### Error Cases:
1. Attempt to update profile with invalid data and verify appropriate error message is displayed.
2. Attempt to access profile page without authentication and verify access is denied.

## 7. Products Display:

### General Working Cases:
1. Verify that products are displayed under appropriate categories.
2. Verify that clicking on a product displays its details.

### Edge/Special Working Cases:
1. Test with a large number of products.
2. Test with special characters in product names and descriptions.

### Error Cases:
1. Verify appropriate error handling if products fail to load.
2. Verify error handling if product details page is accessed without authentication.


