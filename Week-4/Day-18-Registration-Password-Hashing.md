# Day 18 - User Registration and Password Hashing

**Date:** 15 July 2026  
**Week:** 4

## 1. Objective

To implement user registration, input validation, password hashing and QR-based authentication in the Secure Shield project.

## 2. Concepts Covered

- User registration and form validation.
- Mobile number validation (10 digits).
- Duplicate email checking.
- Password hashing using `generate_password_hash()`.
- Password verification using `check_password_hash()`.
- TOTP authentication and QR code generation.

## 3. Practical / Tools Used

- Created `/` and `/register` routes using Flask.
- Implemented registration and password validation.
- Used `pyotp` and `qrcode` for QR-based authentication.
- Generated QR code images in the `static` folder.

## 4. Learning Outcome

Learned how to implement secure user registration, password hashing and QR-based authentication.
