Work Log — Zero Config
A minimal daily work log form for staff.
When submitted, it opens the user’s email app with all details pre-filled and addressed to arhodes@scramsystems.com.

How it works
Staff fill in:

Name

Date

Start and End times

Category

Optional: Client / Case # and Location

Notes

Click Send → Email draft opens in their default mail program.

Staff hit Send to submit.

Files
index.html — Main form

styles.css — Styling for the form

How to use
Upload the files to GitHub.

Enable GitHub Pages:

Go to Settings → Pages.

Select the main branch and root folder.

Save and wait for your site to go live.

Share the GitHub Pages link with your staff.

Change the recipient email (optional)
Open index.html in a text editor.

Find:

js
Copy
Edit
const to = "arhodes@scramsystems.com";
Replace with the desired email.

Save and commit.

Live deployment options
GitHub Pages (free)

Netlify (free tier)

Vercel (free tier)
