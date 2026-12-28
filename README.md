# E & C

A shared planner for two people.

Live app: https://greatness-hub-ops.github.io/e-and-c/

* Look back questions, who we are in four areas, daily and monthly standards, a wedding budget and savings table, dreams, and a private space each.
* Sign in with any Google account. The first two accounts to sign in become the people of the space; after that it is closed unless one of them opens another place under Setup.
* Starter content (questions, budget estimates, first standards and target dates) is in `index.html` and loads itself into a new space once. Answers, goals and amounts are kept in Firestore (`enc/main`, `encMembers/main`, `encPrivate/<uid>`), not in this repository.
* To change the logo, replace `icon-192.png` and `icon-512.png` with square images of the same names.
