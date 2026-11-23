# Process: Account Registration and Login

**Authors**: Steve

How a visitor creates a GradPace account, logs in, and logs out.

> **Note:** This describes the prototype as it works today. Where the prototype does less than the product specification, see [Prototype compared with the product specification](#prototype-compared-with-the-product-specification). All accounts in the prototype are for demonstration.

## Before you start

- You need an **email address** and a **password** you can remember. GradPace doesn't send a confirmation email when you sign up, so the address isn't checked.
- Signing up always creates a **student** account. You become an alum later by [converting your account](Converting-to-Alumni). Administrator accounts are not created from the sign-up page.
- Your browser must be able to show the **Cloudflare human check** that appears on both forms. It stops automated sign-ups and can't be skipped.

## Registering

### Step 1: Open the sign-up page

Click **Sign up** at the top right of any GradPace page, or **Create an account** on the login page.

### Step 2: Fill in the form

Enter your **First name**, **Last name**, **Email**, **Password**, and **Confirm password**. When you click in the Password box, a list of the password rules appears underneath it.

![The Create your account page with empty First name, Last name, Email, Password and Confirm password fields, a Cloudflare check that says Success, and a Sign up button.](images/Sign-Up-Page.jpg)

*Figure 1: The sign-up page.*

![The sign-up page with the Password box selected and a list of the rules underneath it.](images/Sign-Up-Password-Rules.jpg)

*Figure 2: The password rules appear when you click in the Password box.*

### Step 3: Pass the human check

Wait for the Cloudflare box to say **Success!** The **Sign up** button stays disabled until it does.

### Step 4: Click Sign up

GradPace creates your account and **logs you in right away**, so you don't need to log in again. You are taken to profile setup, where you enter your academic details to create your [Student Profile](Student-Profile).

### Password rules

| Rule | Details |
|---|---|
| Length | 8 to 64 characters. |
| Uppercase letter | At least 1. |
| Number | At least 1. |
| Special character | At least 1 of `!@#$%^&*`. |
| Not too common | Not a common password and not a plain dictionary word. |
| No repeated or sequential characters | Nothing like `aaaa` or `1234`. |
| Not from a data breach | Checked against a public list of passwords that have appeared in known data breaches. If that check can't be reached, it is skipped. |

The two password boxes must match.

### What GradPace stores

Your first name, last name and email, a unique user ID, the **student** role, and your password. The password is never kept as typed, only as a scrambled version (a hash) that can't be turned back into the original. Names are also encrypted in the database.

## Logging in

### Step 1: Open the login page

Click **Log in** at the top right of any GradPace page.

### Step 2: Enter your details and pass the human check

Enter your **Email** and **Password**, then wait for the Cloudflare box to say **Success!**

![The Log in page with empty Email and Password fields, a Cloudflare check that says Success, and a Log in button.](images/Login-Page.jpg)

*Figure 3: The login page.*

> **Type your email exactly as you did when you signed up.** At the moment the part before the **@** is case-sensitive when you log in, so `Ada.L@example.com` and `ada.l@example.com` are treated as different. Registration, by contrast, ignores capitals when it checks whether an email is already taken.

### Step 3: Click Log in

If your details are right, you are taken to your **Profile** page. If you signed up but never finished profile setup, you are taken to **profile setup** instead.

If you are already logged in and open the login or sign-up page, GradPace sends you straight to your Profile.

## Staying logged in and logging out

- Your login lasts about **one hour**. The prototype doesn't renew it automatically, so after that you need to log in again.
- To log out, click **Log out** at the top right. This removes your login from your browser and cancels your long-lived login token on the server. If GradPace can't reach the server at that moment, it still logs you out in your browser.

## Limits and safety

| What | How it works |
|---|---|
| **Human check** | Cloudflare checks that a person is signing up or logging in. If it can't be reached, sign-up and login are blocked rather than allowed through. |
| **Attempt limits** | From one network, up to 5 sign-ups and 10 logins per minute. Past that you see *"Request was throttled. Expected available in 60 seconds."* and can try again after the wait. |
| **Failed logins** | The message doesn't say whether the email or the password was wrong. |
| **Deactivated accounts** | Can't log in, and see the same message as a wrong password. |

## Prototype compared with the product specification

Section 3 of the product specification describes registration (3.1.1.1.1, 3.1.2.1.1), login (3.1.1.1.2, 3.1.2.1.2) and password rules (3.1.2.1.3).

| Specification | In the prototype |
|---|---|
| **3.1.1.1.1** The registration form has First Name, Last Name, Email and Password. | The same four fields, plus **Confirm password** and the human check. |
| **FR-3.1.2.1.1-01** A duplicate email is rejected with *"An account with this email already exists."* | Rejected, ignoring capitals, with *"A user with that email already exists."* |
| **FR-3.1.2.1.1-02, 3.1.2.1.3** Passwords of 8 to 64 characters with an uppercase letter, a number and a special character from `!@#$%^&*`. | All enforced, with a separate message for each rule that fails. The prototype also rejects common passwords and dictionary words, repeated or sequential characters, and breached passwords. |
| **FR-3.1.2.1.1-03, -04** New accounts get the student role and store the name, email, hashed password and a unique ID. | Done. Names are also encrypted. |
| **FR-3.1.2.1.1-05** After sign-up, log the user in and send them to the Student Profile. | Done: you are logged in and sent to profile setup, where the Student Profile is created. |
| **FR-3.1.2.1.1-06, -07** Send a verification email with a single-use link, and mark the account verified when it is opened. | **Not built.** No email is sent and accounts are not marked verified. |
| **3.1.1.1.2** The login form has Email, Password and a Login button. | The same, plus the human check. |
| **FR-3.1.2.1.2-01** A login is rejected when the email or password doesn't match, ignoring capitals in the email. | Rejected when they don't match, but capitals in the email are **not** ignored yet (see the note under Logging in). |
| **FR-3.1.2.1.2-02** The message is *"Invalid email or password"*, without saying which was wrong. | It doesn't say which was wrong, but the wording is *"No active account found with the given credentials."* |
| **FR-3.1.2.1.2-03** A deactivated account is rejected. | Done. |
| **FR-3.1.2.1.2-04** A student goes to the Student Dashboard and an administrator to the Admin Dashboard. | After login you go to your Profile (or profile setup). There is no separate dashboard or administrator page in the prototype yet, so the Profile page is the student's main page. |
| *(not in the specification)* | A human check on both forms, attempt limits, and a **Confirm password** box. |

### Not in the prototype's pages yet

- **Forgot password and change password.** The server can already email a password-reset link and accept a new password, and a logged-in user can change their password. There is no page for either yet, so they can't be used from the website.

## Troubleshooting

| Problem | What to do |
|---|---|
| The **Sign up** or **Log in** button is greyed out. | The human check hasn't finished. Wait for it to say **Success!** If it never does, refresh the page, or turn off a browser extension that blocks it. |
| *"A user with that email already exists."* | You already have an account with that email, in any combination of capitals. [Log in](#logging-in) instead. |
| *"No active account found with the given credentials."* | The email or password is wrong, or the account is deactivated. Check that you typed the email exactly as you did at sign-up. |
| *"Request was throttled. Expected available in 60 seconds."* | You tried too many times in a minute. Wait a minute and try again. |
| *"Passwords do not match."* | The two password boxes are different. Retype both. |
| A password message appears (for example, *"This password must contain at least 1 uppercase letter."*). | Fix the rule it names. See [Password rules](#password-rules). Several messages can appear at once. |
| *"Ensure this field has no more than 64 characters."* | The password is too long. Use 64 characters or fewer. |
| I'm taken to profile setup after logging in. | You haven't finished setting up your [Student Profile](Student-Profile). Finish it and you will go to your Profile from then on. |
| I forgot my password. | There is no password reset page in the prototype yet (see [Not in the prototype's pages yet](#not-in-the-prototypes-pages-yet)). |

## Behind the scenes

For anyone working on the prototype, these are the endpoints behind the two forms.

| Endpoint | What it does |
|---|---|
| `POST /api/auth/register/` | Creates a student account and returns login tokens, so you are logged in immediately. Limited to 5 per minute. |
| `POST /api/auth/login/` | Checks the email and password and returns tokens. Limited to 10 per minute. |
| `POST /api/auth/refresh/` | Swaps a refresh token for a new one. Each use replaces the old one. The website doesn't call this yet. |
| `POST /api/auth/logout/` | Invalidates your refresh token. |
| `POST /api/auth/password/change/` | Changes the password of a logged-in user. |
| `POST /api/auth/password/reset/` and `.../confirm/` | Emails a reset link, then sets the new password. The response is the same whether or not the email has an account, so the form can't be used to find out who is registered. |
| `GET /api/auth/me/` | The logged-in user's details. |

A login gives two tokens: an **access token** that lasts 60 minutes and a **refresh token** that lasts 7 days. The website keeps them in the browser and sends the access token with each request. Both forms also send the Cloudflare human-check token, which the server confirms with Cloudflare before it checks the password.
