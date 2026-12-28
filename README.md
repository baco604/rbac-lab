# rbac-lab: Group-based access control with Authentik and WordPress

Built in a personal lab. This lab puts role-based access control in front of a SAML app: **whether someone can reach WordPress is decided by their HR department**, not by individual tickets.

It builds on my earlier labs:
- [jml-lab](https://github.com/baco604/jml-lab): OrangeHRM (HR) feeds `dept-` groups in Authentik through joiner/mover/leaver scripts
- [authentik-mfa-lab](https://github.com/baco604/authentik-mfa-lab): MFA on every sign-in
- [sso-lab](https://github.com/baco604/sso-lab): SAML SSO from Authentik into WordPress

## What I built

- **Groups come from HR, not by hand.** Group A is `dept-avengers` and Group B is `dept-asgardian-allies`. I used the groups my JML scripts already maintain and checked each member list against OrangeHRM before touching access. I didn't create any groups or edit any membership.
- **One group binding replaced a per-person binding.** The WordPress application is bound to `dept-avengers`, with the policy engine in ANY mode. I bound the group first and then deleted the Lab 3 test user's binding, so the app was never left with zero bindings, which in Authentik means open to everyone.
- **Least-privilege default inside the app.** Anyone who arrives through SSO lands in WordPress as Subscriber.

## Two layers of RBAC

| Layer | Question | Where it's enforced | This lab |
|---|---|---|---|
| 1. Reach the app | Can this person get to WordPress at all? | Identity provider (Authentik binding) | ✅ Built and tested |
| 2. Inside the app | What can they do once there? | The application, from a group claim | Default role set to Subscriber. Per-group role mapping comes in Lab 5 (Grafana/OIDC), because the free WordPress SAML plugin doesn't support it |

## Testing (the deny case too)

| Test | Result |
|---|---|
| Group A member's dashboard | WordPress tile shown; launched it and landed in WordPress |
| Group B member's dashboard | No tile |
| Group B member types the IdP-initiated SSO URL directly | **Permission denied** at Authentik |
| Employee HR moved from Avengers to X-Men in Lab 1 | No tile, and **Permission denied** at the direct URL. Nobody touched the binding; the HR move removed the access |
| Built-in admin account (not in Group A), after cleanup | **Permission denied** at the direct URL |

I tested the moved employee and the Group B member with Authentik's Impersonate feature. Each impersonation records a reason in the audit log.

## Screenshots

Usernames are blurred.

**Group A members (fed from HR)**
![Group A members](screenshots/01-group-a-members.png)

**WordPress application bindings**
![Bindings](screenshots/02-wordpress-bindings.png)

**Group A member sees the WordPress tile**
![Group A tile](screenshots/03-group-a-dashboard-tile.png)

**Group B member sees no tile...**
![Group B no tile](screenshots/04-group-b-no-tile.png)

**...and is refused at the direct SSO URL**
![Group B denied](screenshots/05-group-b-direct-url-denied.png)

**Employee moved by HR: no tile, and refused at the direct URL**
![Moved user no tile](screenshots/06-moved-user-no-tile.png)
![Moved user denied](screenshots/07-moved-user-direct-url-denied.png)

**Even the admin is refused once the last per-person binding is gone**
![Admin denied](screenshots/08-admin-direct-url-denied.png)

## Cleanup: no exceptions left

After testing, one per-person binding was left over from earlier SSO work: one for the built-in admin account. In ANY mode, a single user binding lets that person in whatever HR says, which is exactly the exception this lab replaces. I deleted it. The WordPress app now has **one binding, `dept-avengers`**, and the admin account is refused at the direct SSO URL like any other non-member. Admin work in WordPress uses its separate local login (`/wp-login.php`), not SSO.

## How this maps to other platforms (concepts, not hands-on claims)

| What I built in Authentik | Microsoft Entra ID | Okta | Active Directory |
|---|---|---|---|
| HR-fed `dept-` groups | Dynamic group on the department attribute | Group rule on department | Security group kept in step by a provisioning script |
| Group bound to the app | Enterprise app, assignment required, group assigned | App assigned to the group | AD FS access control policy: permit specific group |
| Non-member refused at the URL | AADSTS50105 (user not assigned) | Unassigned users can't sign in | AD FS issues no token |

See [RUNBOOK.md](RUNBOOK.md) for the procedure.
