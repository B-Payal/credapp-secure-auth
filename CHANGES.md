# Changes.md

## What I Found

After running the application and creating a test account, I inspected the database and found that the password was being stored in plain text.

Example user document before the fix:

```json
{
  "_id": "64f2a1b3...",
  "email": "test@example.com",
  "password": "password123"
}
```

The password field contained the actual password entered by the user instead of a hashed value.

**Category:** Plain Text Storage (Critical Risk)

This means anyone with database access could immediately read user passwords without needing to crack or decrypt anything.

---

## Checkpoint 1 — Signup

I traced the signup flow from the request body to the database save operation.

The signup controller was receiving `req.body.password` and directly storing it in the database using `User.create()` without applying any hashing or security transformation.

There was no call to `bcrypt.hash()` before saving the user.

This meant the password entered by the user was stored exactly as provided.

---

## Checkpoint 2 — Database Record

The stored password value was visible in plain text.

Example:

```json
"password": "password123"
```

This confirmed that passwords were not hashed and fell into the **Plain Text Storage** category.

---

## Checkpoint 3 — Login Comparison

The login controller was validating passwords using direct string comparison.

Before:

```javascript
if (user.password === password) {
  // login success
}
```

This approach only works when passwords are stored in plain text.

The code was not using `bcrypt.compare()` for secure password verification.

---

## Checkpoint 4 — User Model

I inspected the User model and found:

* No `pre('save')` hook for password hashing
* No bcrypt integration
* No automatic password protection before saving
* Password field was returned in queries unless explicitly excluded

The model relied entirely on the controller logic and provided no additional password security.

---

## Root Cause

The root cause was that the signup controller directly saved the password received from the request body into the database. Since no hashing function was applied before storage, passwords remained in plain text. The login controller also relied on direct string comparison, reinforcing the insecure design. Because of this implementation, any database leak would immediately expose all user passwords.

---

## Why This Is Dangerous

Plain text password storage creates a severe security risk. If an attacker gains access to the database through a breach, misconfiguration, compromised administrator account, or leaked backup, they can immediately view every user's password. Many users reuse passwords across multiple services such as email, banking, and social media accounts. An attacker could use these exposed credentials in credential-stuffing attacks and potentially gain access to accounts outside of this application. This turns a single database breach into a much larger security incident affecting users' entire digital lives.

---

## What I Fixed

### Fix 1 — Hash Passwords During Signup

**Before**

```javascript
const user = await User.create({
  email,
  password,
});
```

**After**

```javascript
import bcrypt from "bcryptjs";

const hashedPassword = await bcrypt.hash(password, 10);

const user = await User.create({
  email,
  password: hashedPassword,
});
```

Passwords are now converted into bcrypt hashes before being stored in the database.

---

### Fix 2 — Use bcrypt.compare() During Login

**Before**

```javascript
if (user.password === password) {
  // login success
}
```

**After**

```javascript
const isMatch = await bcrypt.compare(
  password,
  user.password
);

if (!isMatch) {
  return res.status(401).json({
    message: "Invalid credentials",
  });
}
```

The application now securely verifies passwords without ever exposing the original password.

---

## Verification

### Before Fix

Database record:

```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

Screenshot: `screenshots/before-db.png`

---

### After Fix

Database record:

```json
{
  "email": "test@example.com",
  "password": "$2b$10$XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
```

The password now begins with the bcrypt prefix `$2b$10$`, confirming successful hashing.

Screenshot: `screenshots/after-db.png`

---

### Functional Testing

✅ New user registration succeeds

✅ Password stored as bcrypt hash

✅ Login succeeds with correct credentials

✅ Login fails with incorrect credentials

✅ No plain text passwords visible in the database
