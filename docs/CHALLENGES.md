# Every challenge I hit

I kept track of the problems I ran into while building Gear Check: what happened, what caused it, how I fixed it, and what it taught me for the CAD. The most useful one is #3, an automated test that passed for the wrong reason.

## Flows

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 1 | The approval flow couldn't use the `approval_limit` property | Flow Designer couldn't read the system property | Set the 200 limit directly in the flow. The property stays, but the flow doesn't use it | A setting only helps if the logic reads it. A flow action script is the planned way to read this one | Open (known limit) |
| 2 | The overdue reminder flow said Complete, but that didn't prove it wrote a reminder | Complete only means the flow finished | Checked `sys_email.list` for Elena's address: one email per daily run, December 18 to 23, with the right laptop and due date | Check what a flow produced, not just its state. These emails are send-ready (created, not delivered), and Elena's address is fictional | Fixed (verified) |

## Automated testing (ATF)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 3 | The "under 200" test passed for the wrong reason | The Record Insert step was set to $150 but saved the cost as $0, and $0 is also auto-approved. Real requests saved their cost correctly | Turned off that step. A Run Server Side Script step now creates the request with `setValue('estimated_cost', 'USD;150')` and checks the cost, state and approver | Test the inputs as well as the result. A green check can hide bad test data | Fixed (cost 150, Approved, no approver) |
| 4 | The "over 200" test failed | Same $0 cost, so the request never went over the limit | Same script pattern with a $400 request | When a test fails, check its data before changing the app | Fixed (cost 400, Pending approval, Marcus Manager) |
| 5 | The first version of the new test script stopped with an error | `setDisplayValue()` on a GlideRecord is blocked in a scoped app | Used `setValue('category', 'headset')` with the stored value | Scoped apps allow fewer script methods than global ones. Choice fields store a value that can differ from the label | Fixed |
| 6 | The test could check the request before the flow had finished with it | The script and the flow run separately | The script checks every half second, for up to 15 seconds, until the state changes | Give a background flow time to finish before checking its result | Fixed |

## Service Portal

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 7 | Changing the Stock theme could have changed other portals | Other portals can use the same theme | Built a separate Gear Check theme with the Stock Header and the Poppins font | Leave shared records alone and make your own | Fixed |
| 8 | The font form had no Source or CSS file URL field | It was the Style Sheet form, not the CSS Include form | Opened `sp_css_include.list` and clicked New | Typing a table name plus `.list` in the navigator opens that table's list. Read the form title before filling it in | Fixed |
| 9 | Elena's My gear list was empty, even though a laptop was assigned to Elena | The Gear table had no read rule for employees, only for managers | Added a read ACL for the user role, limited to gear where Assigned to is the current user | Test as the real user, not only as admin. ACLs decide what a page can show | Fixed |
| 10 | My gear was still empty after the new ACL | The condition had saved as "Assigned to does not contain (blank)" instead of "is (dynamic) Me" | Set the operator to is (dynamic) first, then the value to Me, and compared it with the working Gear request ACL | After saving an ACL, check its Condition in the list | Fixed |
| 11 | After submitting a request, people landed on the general catalog page | The record producer's default redirect. Setting the portal's Catalog home page didn't change it | Added `producer.portal_redirect = 'gearcheck?id=gear_home';` to the Request Gear script | A record producer's script can choose where the portal goes after submit | Fixed |
| 12 | Approvers couldn't tell requests apart, and the $400 headset was approved in a test meant for the $1,475 laptop | The standard approvals page shows only the request number and quantity | Added a Needs my approval box to the home page with who is asking, why and the cost | Give approvers the details they need to decide | Partly fixed (Review still opens the standard page) |
| 13 | The first layout left one tile alone on a tablet row and made the phone page very long | The first version wasn't laid out for smaller screens | Added media queries to the widget's CSS | Check desktop, tablet and phone sizes before calling a page done | Fixed (checked live at 768 and 375 px) |
| 14 | The how-to article had an access or search problem in the regular portal | Not confirmed | Linked the Gear Check knowledge base to the Gear Check portal, where Elena can open the article | A portal keeps its own list of knowledge bases | Partly fixed (regular portal left as is) |
| 15 | Gina, a gear manager, had no way to reach the issuing list from the portal | The home page was designed around each person's own requests and gear | Added a Gear desk box, shown only to the manager role. It first opened the standard ServiceNow list, so I built a branded Gear desk page for issuing and checking in gear | Walk through the app as every role, not just the requester | Fixed (tested as Gina: BD-001 issued and checked back in) |
| 16 | I first created Gear Desk as a whole new portal instead of a page | The portal and page forms are easy to mix up | Deleted the extra portal, then created the page with the ID `gear_desk` | A portal has a URL suffix and holds many pages. A page has an ID | Fixed |

## Live demo

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 17 | People trying the demo couldn't tell that Gina had to open Gear desk to issue gear | Only the Show me button took them there | Each step now says exactly what to click and outlines the right button in orange | Good instructions name the next click | Fixed |
