# Process: Account Registration and Login

**Authors**: Steve

How a visitor creates a GradPace account, verifies their email, logs in, resets a forgotten password, and logs out.

> **Note:** This describes the prototype as it works today. All accounts in the prototype are for demonstration.

## Before you start

- You need an **email address you can open** and a **password** you can remember. GradPace emails a verification link to the address you sign up with, and a password reset link to it if you forget your password.
- Signing up always creates a **student** account. You become an alum later by [converting your account](Converting-to-Alumni). Administrator accounts are not created from the sign-up page.
- Your browser must be able to show the **Cloudflare human check** that appears on the sign-up and login forms. It stops automated sign-ups and can't be skipped.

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

GradPace creates your account and **logs you in right away**, so you don't need to log in again. It also **emails you a link to verify your email address**, and takes you to the **Verify your email** page. You can't go on to profile setup until you have verified. See [Verifying your email](#verifying-your-email).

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

Your first name, last name and email, whether your email has been verified, a unique user ID, the **student** role, and your password. The password is never kept as typed, only as a scrambled version (a hash) that can't be turned back into the original. Names are also encrypted in the database.

## Verifying your email

Until your email is verified, GradPace keeps you on the **Verify your email** page. It names the address the link was sent to and has two buttons.

![The Verify your email page, which says GradPace sent a link to the address and has an I've verified my email button and a Resend the email button.](images/Verify-Your-Email-Page.jpg)

*Figure 3: The Verify your email page.*

### Step 1: Open the email

Right after you sign up, GradPace sends an email with the subject **"Verify your GradPace email address"** from `noreply@gradpace.steyaert.xyz`. If you don't see it, check your spam folder.

![The verification email in a webmail inbox. It greets the reader by first name, has a Verify my email button and a link to copy, and says the link works for 7 days.](images/Verification-Email.jpg)

*Figure 4: The verification email.*

### Step 2: Click Verify my email

Click **Verify my email**, or copy the link into your browser. A page opens and says **Your email is verified**.

![The Your email is verified page, with a Go to your profile button.](images/Email-Verified-Page.jpg)

*Figure 5: The page the link opens.*

### Step 3: Continue

Click **Go to your profile**. If you haven't set up your [Student Profile](Student-Profile) yet, you are taken to profile setup first. If you still have the Verify your email page open in another tab, click **I've verified my email** there to continue.

### If the email doesn't arrive

Click **Resend the email** on the Verify your email page. GradPace sends a new link to the same address and says **"We sent a new link to ..."**. You can resend up to 5 times an hour.

### Good to know

- The link works for **7 days**. Opening it again later just says **Already verified**. If the link is wrong or has expired, the page says **This link doesn't work**: log in and use **Resend the email** to get a new one.
- **I've verified my email** says **"Not verified yet"** if you click it before you have opened the link.
- If you log in again before verifying, you are taken back to the Verify your email page.
- The hold is on the pages: until you verify, the profile pages are not available to you.

## Logging in

### Step 1: Open the login page

Click **Log in** at the top right of any GradPace page.

### Step 2: Enter your details and pass the human check

Enter your **Email** and **Password**, then wait for the Cloudflare box to say **Success!**

![The Log in page with empty Email and Password fields, a Cloudflare check that says Success, and a Log in button.](images/Login-Page.jpg)

*Figure 6: The login page.*

> **Capital letters in your email don't matter.** `Ada.L@example.com`, `ada.l@example.com` and `ADA.L@EXAMPLE.COM` all log in to the same account. The same is true at sign-up, where an email that differs only by capitals counts as already taken.

### Step 3: Click Log in

Where you go next depends on your account:

- If your email is **not verified yet**, you are taken to the **Verify your email** page.
- If it is verified and you have a profile, you are taken to your **Profile** page.
- If it is verified but you never finished profile setup, you are taken to **profile setup**.

If you are already logged in and open the login or sign-up page, GradPace sends you straight to your Profile.

Forgot your password? Click **Forgot password?** under the password box. See [Resetting a forgotten password](#resetting-a-forgotten-password).

## Resetting a forgotten password

### Step 1: Ask for a reset link

On the login page, click **Forgot password?**. Enter your email and click **Send reset link**.

![The Forgot your password page with an Email field and a Send reset link button.](images/Forgot-Password-Page.jpg)

*Figure 7: The forgot password page.*

The page then says **Check your email**. It says the same thing whether or not that address has a GradPace account, so nobody can use the form to find out who is registered.

### Step 2: Open the email

You get an email with the subject **"Reset your GradPace password"**. Click **Reset your password**. The link works for **10 minutes**.

### Step 3: Choose a new password

The **Choose a new password** page opens. Enter your new password twice. The password rules appear when you click in the first box and are the same as [at sign-up](#password-rules).

![The Choose a new password page with New password and Confirm new password fields and a Change password button.](images/Reset-Password-Page.jpg)

*Figure 8: The page where you choose a new password.*

### Step 4: Log in with the new password

Click **Change password**. The page says **Your password has been changed**. Click **Log in** and use your new password.

> **Changing your password signs you out everywhere.** Any other browser or device where you were logged in has to log in again with the new password.

## Staying logged in and logging out

- Your login lasts about **one hour**. The prototype doesn't renew it automatically, so after that you need to log in again.
- To log out, click **Log out** at the top right. This removes your login from your browser and cancels your long-lived login token on the server. If GradPace can't reach the server at that moment, it still logs you out in your browser.

## Limits and safety

| What | How it works |
|---|---|
| **Human check** | Cloudflare checks that a person is signing up or logging in. If it can't be reached, sign-up and login are blocked rather than allowed through. |
| **Attempt limits** | From one network, up to 5 sign-ups and 10 logins per minute, and up to 5 password reset requests per hour. Past that you see *"Request was throttled. Expected available in ..."* with the wait time, and can try again after it. |
| **Resending the verification email** | Up to 5 times an hour for each account. |
| **Failed logins** | The message doesn't say whether the email or the password was wrong. |
| **Deactivated accounts** | Can't log in, and see the same message as a wrong password. |
| **Reset requests** | The page gives the same answer for every address, so it can't be used to find out who has an account. |

### Not in the prototype's pages yet

- **Change password while logged in.** The server supports it, but there is no page for it yet. Use **Forgot password?** instead.

## Troubleshooting

| Problem | What to do |
|---|---|
| The **Sign up** or **Log in** button is greyed out. | The human check hasn't finished. Wait for it to say **Success!** If it never does, refresh the page, or turn off a browser extension that blocks it. |
| *"A user with that email already exists."* | You already have an account with that email, in any combination of capitals. [Log in](#logging-in) instead. |
| *"No active account found with the given credentials."* | The email or password is wrong, or the account is deactivated. Check both, and remember that the password is case-sensitive even though the email is not. If you've forgotten the password, [reset it](#resetting-a-forgotten-password). |
| *"Request was throttled. Expected available in ..."* | You tried too many times in a short while. Wait for the time shown and try again. Password resets and resends are limited to 5 an hour. |
| *"Passwords do not match."* | The two password boxes are different. Retype both. |
| A password message appears (for example, *"This password must contain at least 1 uppercase letter."*). | Fix the rule it names. See [Password rules](#password-rules). Several messages can appear at once. |
| *"Ensure this field has no more than 64 characters."* | The password is too long. Use 64 characters or fewer. |
| I'm on the Verify your email page and can't get to my profile. | Your email isn't verified yet. Open the link in the email, then click **I've verified my email**. |
| The verification email didn't arrive. | Check your spam folder and that you typed the address correctly. Then click **Resend the email** on the Verify your email page. |
| The verification page says **This link doesn't work**. | The link is incomplete or older than 7 days. Log in and click **Resend the email** for a new one. |
| *"Not verified yet. Open the link in the email we sent you, then try again."* | You clicked **I've verified my email** before opening the link. Open the link first. |
| I'm taken to profile setup after verifying. | You haven't finished setting up your [Student Profile](Student-Profile). Finish it and you will go to your Profile from then on. |
| The reset email didn't arrive. | Check your spam folder, and that you used the address you signed up with. For safety, GradPace says "Check your email" for any address, so the page can't tell you whether an account exists. Try again after a few minutes. |
| *"Invalid or expired reset link."* | The reset link works for 10 minutes, and stops working as soon as the password has been changed. [Ask for a new link](#resetting-a-forgotten-password). |

## Behind the scenes

For anyone working on the prototype, these are the endpoints behind the forms.

| Endpoint | What it does |
|---|---|
| `POST /api/auth/register/` | Creates a student account, emails the verification link, and returns login tokens, so you are logged in immediately. Limited to 5 per minute. |
| `POST /api/auth/verify-email/` | Takes the signed token from the emailed link and marks the account verified. Returns whether it was already verified. A bad or expired token is a 400. Limited to 20 per hour. |
| `POST /api/auth/verify-email/resend/` | For a logged-in user: sends the verification link again to the address on the account, unless it is already verified. Limited to 5 per hour per user. |
| `POST /api/auth/login/` | Checks the email and password (ignoring capitals in the email) and returns tokens. Limited to 10 per minute. |
| `POST /api/auth/refresh/` | Swaps a refresh token for a new one. Each use replaces the old one. The website doesn't call this yet. |
| `POST /api/auth/logout/` | Invalidates your refresh token. |
| `POST /api/auth/password/change/` | Changes the password of a logged-in user. There is no page for it yet. |
| `POST /api/auth/password/reset/` | Emails a reset link to the address, if it has an account. The response is the same either way. Limited to 5 per hour. Used by the Forgot password page. |
| `POST /api/auth/password/reset/confirm/` | Sets the new password from the link's `uid` and `token`, and signs out every session. Used by the Choose a new password page. |
| `GET /api/auth/me/` | The logged-in user's details, including whether the email is verified. |

A login gives two tokens: an **access token** that lasts 60 minutes and a **refresh token** that lasts 7 days. The website keeps them in the browser and sends the access token with each request. The sign-up and login forms also send the Cloudflare human-check token, which the server confirms with Cloudflare before it does anything else.

The emails are sent through GradPace's own mail server, in the background, so a slow or failed email never holds up sign-up. The signed verification link carries the user's ID, their email and a timestamp, so nothing about it is stored. The Verify your email hold is on the website's profile pages only: the API itself doesn't refuse an unverified account, so it can still log in.
