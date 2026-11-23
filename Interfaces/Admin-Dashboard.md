# Interface: Admin Dashboard

**Authors**: Dawson

The page where an administrator oversees GradPace users and the job and skill data that student benchmarks are built from.

> **Note:** In the current prototype, administrators use the **GradPace admin site**, a built-in management site that runs alongside GradPace. Everything on this page describes the admin site as it works today. A custom Admin Dashboard inside the main GradPace site, with user management and a data quality view, is planned. This page will be updated when it is added.

## Who can use it

Only accounts with **staff access** can open the admin site. Student and alumni accounts can't, even with the right email and password. Staff access is given by another administrator (see [Giving someone staff access](#giving-someone-staff-access)).

## Logging in

### Step 1: Open the admin site

Go to the GradPace site address followed by **/admin/**. The admin site has its own login page, separate from the main [Login Page](Login-Page).

### Step 2: Enter your email and password

The page is titled **Django administration**, the name of the tool the admin site is built with. Enter your **Email** and **Password** and click **Log in**. There is no Cloudflare check on this page.

![The Django administration login page with Email and Password fields and a Log in button.](images/Admin-Login.jpg)

*Figure 1: The admin site login page.*

### Step 3: Use the home page

After you log in, the **Site administration** page lists everything you can manage, grouped into sections. Click an item's name to see its list, **Add** to create a new one, or **Change** to edit existing ones. The **Recent actions** box on the right lists your latest changes.

![The Site administration page listing the Accounts, Authentication and Authorization, Intelligence, Surveys, and Token Blacklist sections, each item with Add and Change links, and a Recent actions box on the right.](images/Admin-Home.jpg)

*Figure 2: The admin site home page.*

## What you can manage

| Section | Items | What they are |
|---|---|---|
| **Accounts** | Custom users | Every GradPace account: students, alumni, and administrators. |
| | Student profiles, Alumni profiles, Admin profiles | The profile that goes with each kind of account. A student profile holds the student ID, university, major, location, target role, and readiness score. |
| | Taken classs, Certificates, Skills | The classes, certificates, and skills students have added to their profiles. |
| | Roles | The three account types: student, alumni, and admin. |
| **Intelligence** | Jobs | The 24 tech occupations students can be benchmarked against, with official U.S. Bureau of Labor Statistics wage and employment figures. Opening a job shows its skills underneath. |
| | Job skills | The skills each job asks for, with their type (essential, transferable, or software) and importance. |
| | Job postings | The 400 sample job postings that student benchmarks are built from. The companies are fictional. |
| | Event chats | Questions students have asked about [Local Events](Local-Events) and the answers they got. |
| **Surveys** | Alumni survey responses | Surveys submitted through the [Alumni Survey](Alumni-Survey). These are read-only, so this item has a **View** link instead of Add and Change. |
| **Authentication and Authorization** | Groups | Groups of permissions. Not used in the prototype. |
| **Token Blacklist** | Outstanding tokens, Blacklisted tokens | Login records used to sign people out. You don't need to change these. |

> The item names, such as "Custom users" and "Taken classs", are generated automatically by the admin site, which is why some read oddly.

## Managing users

### Finding a user

1. On the home page, click **Custom users** under **Accounts**.
2. Type all or part of an email address in the search box and click **Search**. You can only search by email, because names are encrypted in the database.

![The Select custom user to change page with a search box and columns for Email, First name, Last name, Role, and Is staff.](images/Admin-Users.jpg)

*Figure 3: The list of users.*

The list shows each user's **Email**, **First name**, **Last name**, **Role**, and **Is staff**, with a green check for staff accounts and a red cross for everyone else. Accounts created from the command line, such as the first administrator, show a dash for name and role.

### Deactivating an account

1. Click the user's email to open their account.
2. Under **Permissions**, untick **Active**.
3. Click **Save** at the bottom of the page.

The person can no longer log in, and sees the same message as a wrong password. Their data is kept. Tick **Active** again to restore the account. This is safer than deleting an account, which removes it permanently.

### Giving someone staff access

1. Open the user's account.
2. Under **Permissions**, tick **Staff status**.
3. Click **Save**.

They can now log in to the admin site. **Superuser status** gives them every permission without choosing them one by one, so only give it to people who need full control.

## Reviewing job data

Student readiness scores are measured against the job data, so mistakes here change students' scores.

### Browsing job postings

1. Click **Job postings** under **Intelligence**.
2. Use the **Filter** panel on the right to narrow the list **By seniority** (Intern, Entry level, Mid level, or Senior) or **By job**. Click **All** to clear a filter.

The list shows 100 postings per page, with page numbers at the bottom. Each row shows the **Job** (with its occupation code), the posting **Title**, **Seniority**, and **Company**.

![The Select job posting to change page listing postings with Job, Title, Seniority, and Company columns, and a Filter panel on the right with By seniority and By job lists.](images/Admin-Job-Postings.jpg)

*Figure 4: The job postings list with filters.*

### Editing a job posting

1. Click the posting's job name to open it. To create a new one instead, click **Add job posting** at the top right.
2. Change the fields you need. In the skills box, move skills between **Available** and **Chosen** with the arrow buttons.
3. Click **Save**.

A posting can only list skills that belong to its own job. If you choose a skill from a different job, the page shows *"Skills must belong to (job title)"* followed by the skills that don't fit, and doesn't save until you remove them.

### Checking a job's skills

1. Click **Jobs** under **Intelligence**, then click a job.
2. Its skills are listed at the bottom with their type and importance.

You can also click **Job skills** and use the **skill type** filter to see, for example, every software skill across all jobs.

## Reading alumni survey responses

1. Click **Alumni survey responses** under **Surveys**.
2. Filter by **industry**, either rating, or the date it was submitted, or search by email or job title.
3. Click a response to read it in full.

Responses can't be added or changed here. They come only from alumni submitting the survey, and are final once submitted.

## Logging out

Click **Log out** at the top right of any admin page. This signs you out of the admin site only, not the main GradPace site.

## Troubleshooting

| Problem | What to do |
|---|---|
| *"Please enter the correct email and password for a staff account."* | Either the email or password is wrong, or the account doesn't have staff access. Ask another administrator to check **Staff status** on your account. |
| I can't find a user by name. | Names are encrypted, so search by email instead. |
| *"Skills must belong to (job title): (skill names)"* when saving a posting. | The skills it names belong to a different job. Move them back to **Available**, then save again. |
| There is no **Add** button for alumni survey responses. | That's expected. Responses only come from alumni through the survey. |
| A user says they can't log in after I changed their account. | Check that **Active** is still ticked. |
