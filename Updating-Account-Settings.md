**Author**: Carlycia

How to view and update your personal account information, manage your password, and convert your student account to an alumni account in GradPace.

> **Note:** Several account settings features—including changing your password while logged in and the **Convert to Alumni** button—are planned. The steps below describe how account management works today and how planned settings will work once added. Screenshots will be added as features are built.

## Before you start
- You need an active GradPace account with a verified email address. If you haven't created or verified your account yet, see [[Account Registration and Login|Account-Registration-and-Login]].
- You must be logged in to view your account details.

## Steps

### Step 1: Log in to GradPace
1. Open the [[Login Page|Login-Page]], enter your **Email** and **Password**, and wait for the Cloudflare human check to show **Success!**.
2. Click **Log in**.

### Step 2: Open Account Settings
1. From your [[Student Profile|Student-Profile]] or top navigation bar, click your account menu and select **Account Settings**.


### Step 3: Update your name or email address
1. On the **Account Settings** page, review your stored account details:
   - **First name** and **Last name** 
   - **Email address** (
2. Edit the fields you want to change and click **Save Changes**.
3. If you change your email address, check your inbox for a verification email and click **Verify my email** to confirm the new address.


### Step 4: Change your password
  1. On the [[Login Page|Login-Page]], click **Forgot password?**, enter your email address, and click **Send reset link**.
  2. Open the email titled **"Reset your GradPace password"** within **10 minutes**, click **Reset your password**, and enter a new password that meets all GradPace password rules (8–64 characters, at least 1 uppercase letter, 1 number, 1 special character from `!@#$%^&*`, no repeated/sequential characters like `aaaa` or `1234`.
- **Planned in Account Settings:** Once the in-app password form is added to Account Settings, you will enter your **Current password**, **New password**, and **Confirm new password**, then click **Change password**.

### Step 5: Convert to an Alumni account (Planned)
1. Once you have graduated, open **Account Settings** and click the **Convert to Alumni** button (visible only on student accounts).
2. Enter your graduation date (today or any past date; future dates are not allowed) and confirm.
3. For full details on what stays on your profile and what happens next, see [[Converting to Alumni|Converting-to-Alumni]].


## Good to know
- **What stays safe:** Your password is never stored as plain text—only as a one-way cryptographic hash—and your first and last names are encrypted in the database.
- **Role restrictions:** Signing up always creates a student account. You cannot change your own account into an Administrator account from Account Settings.

## Troubleshooting

| Problem | What to do |
| :--- | :--- |
| I don't see a way to change my password while logged in. | That page is not in the prototype yet. Log out and use **Forgot password?** on the [[Login Page|Login-Page]] to reset it via email. |
| "A user with that email already exists." | Another account already uses that email address (regardless of uppercase or lowercase letters). Choose a different email. |
| A password error appears (e.g., missing uppercase letter or special character). | Make sure your new password is 8–64 characters long and includes at least 1 uppercase letter, 1 number, and 1 character from `!@#$%^&*`, with no sequences like `1234`. |
| I don't see the **Convert to Alumni** button. | The button is planned for a future release and is not yet in the prototype UI. Once built, it will only appear on student accounts that have not yet converted. |
| I was logged out while editing my settings. | Prototype login tokens expire after about **60 minutes**. Log back in via the [[Login Page|Login-Page]] and re-enter your changes. |

## Behind the scenes
For developers working on the prototype, account data and password changes interact with these authentication endpoints:

| Endpoint | What it does |
| :--- | :--- |
| `GET /api/auth/me/` | Retrieves the logged-in user's details, including name, email, role, and email verification status. |
| `POST /api/auth/password/change/` | Changes the password of a logged-in user on the server (backend endpoint exists; frontend UI is planned). |
| `POST /api/auth/password/reset/` | Sends a 10-minute password reset link to the user's email address (limited to 5 requests per hour). |
| `POST /api/auth/logout/` | Invalidates the user's refresh token and clears the browser session. |