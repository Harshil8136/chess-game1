# @oltrem/users

The people of a client Worker: the directory with each person's profile, switching an account off
and on, blocking sign-in and ending sessions under the permission model's standing rules, sign-in
history, saved views and notifications. An account is the IAM module's principal row; this module
adds what a person is called and how they read the portal. Invitations, groups and API keys'
service accounts are `@oltrem/iam`'s.

## Contents

| Part | Sections |
|---|---|
| [using-it](docs/using-it.md) | Using it; capabilities; the profile; the switch, blocks and sessions; sign-ins and downloads; notifications; personal data; the routes |
| [tables](docs/tables.md) | Tables; errors; not built yet; tests |

**Home figures (round 17 v2).** `home:` is `team` (people with an account; left out of Home while one person is alone). `prefs` gained `tiles`: up to four `module.figure` ids Home shows first, kept with the person's other choices.
