# RUNBOOK: Group-based access to WordPress

**What it does:** Restricts the WordPress SSO app in Authentik to the HR-fed `dept-avengers` group. Members can launch it, and everyone else is refused at the identity provider.

**When to run it:** Once in this lab. At a real company, a department that needs the app should get access by binding its existing HR-fed group to the application. Nobody should be added one at a time, and nobody should hand-build a new group. The request should come through an access request with an approver, and the new binding should be checked at the next access review.

**Before you run it:**
1. In Authentik, open Directory > Groups and confirm the `dept-` group exists for each subunit (Group A = `dept-avengers`, Group B = `dept-asgardian-allies`).
2. Compare each group's Users tab with the same subunit in OrangeHRM (PIM > Employee List). The lists must match.
3. If they don't match, trust HR. Re-run the Joiner/Mover from the dashboard. Don't edit the group by hand, and don't create a second group by hand.
4. In WordPress (miniOrange SAML 2.0 SSO > Attribute/Role Mapping), confirm Default Role is **Subscriber**, so anyone who arrives through SSO lands in the lowest-privilege role.

**Run order:**
1. Applications > Applications > WordPress > Policy / Group / User Bindings > Create or bind... > Bind a group > `dept-avengers`. Leave Negate off and keep the suggested Order.
2. Confirm the Policy engine mode is **ANY**.
3. Delete the one-off user binding left over from Lab 3.

Bind the group *before* deleting the user binding. If you reverse the order, the app has no bindings for a moment, and Authentik treats an app with no bindings as **open to everyone who can log in**. Binding the group first keeps the app closed the whole time.

**How you know it worked:**

| Who | Dashboard | Direct SSO URL (`/application/saml/wordpress/sso/binding/init/`) |
|---|---|---|
| Group A member (`dept-avengers`) | WordPress tile is shown | Lands in WordPress, signed in |
| Group B member (`dept-asgardian-allies`) | No tile ("No Applications available") | **Permission denied** |
| Employee HR moved from Avengers to X-Men in Lab 1 | No tile | **Permission denied**, with no change to the binding |

A hidden tile alone proves nothing. The direct-URL denial is the real control.

**If it goes wrong:** If a Group B member still gets in, check two things:
1. **Where the binding sits.** It must be on the WordPress *application*, not on a flow, and it must be a *group* binding for Group A.
2. **Leftover user bindings.** In ANY mode, a single user binding lets that person in no matter what HR says. Delete any per-person rows.

If you lock yourself out of WordPress admin, sign in locally at `/wp-login.php`. Local admin is separate from SSO.
