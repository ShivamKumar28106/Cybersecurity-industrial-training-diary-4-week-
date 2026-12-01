# Day 19 - Multi-Step Authentication and Brute Force Protection

**Date:** 16 July 2026  
**Week:** 4

## 1. Objective

To implement multi-step login authentication and basic brute force protection in the Secure Shield project.

## 2. Concepts Covered

- Multi-step authentication.
- Failed login attempt tracking.
- Brute force protection.
- Time-based One-Time Password (TOTP).
- Security code verification.
- Email OTP authentication.
- Security event logging.

## 3. Practical / Tools Used

- Set maximum login attempts to 3 with a 60-second block.
- Implemented `/login`, `/otp`, `/security-code` and `/email-otp` routes.
- Added email OTP expiry of 5 minutes.
- Used Flask-Mail and PyOTP for authentication.
- Added security event logging.

## 4. Learning Outcome

Learned how to implement multiple authentication steps, failed-login protection and email OTP verification.
