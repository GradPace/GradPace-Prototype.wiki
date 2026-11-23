# Interface: Login Page

**Authors**: Dawson

The page where a returning user signs in to GradPace with their email and password.

> **Note:** This describes the prototype as it works today. This page covers what is on the login page. For the full login process, including what happens after you log in, verifying your email, and resetting a forgotten password, see [Account Registration and Login](Account-Registration-and-Login).

## Opening the login page

Any of these will take you there:

- Click **Log in** at the top right of any GradPace page.
- Click **Already have an account? Sign in** on the [Landing Page](Landing-Page).
- Click **Log out**. GradPace signs you out and opens the login page.

If you are already logged in and open the login page, GradPace skips it and takes you straight to your [Student Profile](Student-Profile).

## What you see

![The Log in page with empty Email and Password fields, a Cloudflare check that says Success, and a Log in button.](images/Login-Page.jpg)

*Figure 1: The login page.*

| Part | What it does |
|---|---|
| **Top bar** | The same top bar as every GradPace page. See [The top bar](Landing-Page#the-top-bar). |
| **New to GradPace? Create an account** | Opens the sign-up page, for anyone who doesn't have an account yet. |
| **Email** | The email address you signed up with. Capital letters don't matter. |
| **Password** | Your password. It is hidden as you type, and capital letters do matter. |
| **Forgot password?** | Opens the page where you ask for a password reset link. See [Resetting a forgotten password](Account-Registration-and-Login#resetting-a-forgotten-password). |
| **Cloudflare check** | A quick check that a person, not a program, is logging in. It runs on its own and says **Success!** when it passes. |
| **Log in** | Sends your email and password. It stays greyed out until the Cloudflare check passes. |

## Using the login page

### Step 1: Enter your email and password

Type your **Email** and **Password**. Both are required, so the page won't send the form if either is empty.

### Step 2: Wait for the Cloudflare check

Wait until the Cloudflare box says **Success!** The **Log in** button turns on once it does.

### Step 3: Click Log in

If your email and password are right, GradPace sends you to one of these:

- your **Profile** page, if you have finished profile setup
- **profile setup**, if you signed up but never finished it
- the **Verify your email** page, if you haven't verified your email yet

If something is wrong, a red message appears above the form and the Cloudflare check runs again, so you can fix it and try again. See [Troubleshooting](#troubleshooting).

## Troubleshooting

| Problem | What to do |
|---|---|
| The **Log in** button is greyed out. | The Cloudflare check hasn't finished. Wait for **Success!** If it never appears, refresh the page or turn off any browser extension that blocks it. |
| *"No active account found with the given credentials."* | The email or password is wrong, or the account has been deactivated. Check both, keeping in mind the password is case-sensitive. If you've forgotten it, click **Forgot password?** |
| *"Request was throttled. Expected available in ..."* | Too many login attempts from your network in a short time. Wait for the time shown, then try again. |
| *"Failed to fetch"* | GradPace's server couldn't be reached. Check your internet connection and try again in a few minutes. |
| I don't have an account. | Click **Create an account** at the top of the form. |
| I open the login page and land on my profile instead. | You are already logged in. Click **Log out** first if you want to log in as someone else. |

For more error messages, see the [troubleshooting table](Account-Registration-and-Login#troubleshooting) on the Account Registration and Login page.
