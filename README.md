# Gear Check

**Easy to request. Simple to manage. Always in sight.**

Hi, I'm Tonieka, a ServiceNow CSA. I built Gear Check as a portfolio project while studying for my CAD exam. It's a scoped app (`x_2225490_gear_c_0`) for handing out company gear like laptops, headsets, badges and monitors, and getting it back. Employees ask for gear in a portal, managers approve what costs more, and the gear team issues it, checks it back in and sees what's overdue.

> I built this on my Personal Developer Instance. All the people, gear and data in it are made up. The idea was inspired by SEAM from SOFtact Solutions' spotlight deck.

🎮 **[Try the live demo](https://teedotlloyd-beep.github.io/gear-check/demo/)** · 📺 [Walkthrough video](https://teedotlloyd-beep.github.io/gear-check/demo/gear-check-walkthrough.mp4) · [Demo script](docs/DEMO.md) · [Every challenge I hit](docs/CHALLENGES.md)

![The Gear Check portal as Marcus, a manager](screenshots/portal-marcus-home.png)

## The problem

Gear gets handed out, and then nobody knows who has what.

- **No front door.** People ask in emails, chats or the hallway.
- **Everything waits on a person.** A $25 badge sits in the same line as a $1,475 laptop.
- **No record.** When someone leaves, nobody is sure what they still have.
- **Nobody checks back.** Due dates pass and no one notices.

## My solution

| Step | What happens |
|---|---|
| **Request** | An employee fills out **Request gear** in the portal: what, how many, why and the estimated cost |
| **Approve** | $200 or less is approved automatically. Over $200 goes to the requester's manager |
| **Issue** | The gear team picks an in-stock item and clicks **Issue gear**. It's assigned to the person and due back in 30 days |
| **Remind** | A daily flow creates a reminder email for anyone holding overdue gear |
| **Return** | One click on **Check in** puts the item back in stock and closes the request |

> This is a portfolio project, so I haven't measured results with real users.

## The portal

Everything happens in one branded portal (`/gearcheck`), and people only see what their role allows.

**Home page**
- **Request gear** opens the form and brings you back home when you submit.
- **My requests** and **My gear** show your own requests and what's checked out to you, with a red label when something is overdue.
- **Needs my approval** shows up only when a request is waiting on you.
- **Gear desk** shows up only for people with the manager role.

**Gear desk page**
- **Ready to issue** lists approved requests, with a matching in-stock item already picked.
- **Issued**, **Overdue** and **In stock** show where everything is.
- **Dashboard** charts gear and requests by state.

| | |
|---|---|
| ![Elena's home page](screenshots/portal-elena-home.png) **An employee's home page** | ![Request form](screenshots/portal-request-form.png) **Request gear form** |
| ![Ready to issue](screenshots/portal-gear-desk-ready.png) **Gear desk: ready to issue** | ![Dashboard](screenshots/portal-gear-desk-dashboard.png) **Gear desk: dashboard** |
| ![All requests list](screenshots/app-all-requests.png) **All requests in the app** | <img src="screenshots/portal-elena-phone.png" alt="The portal on a phone" width="260"> **On a phone** |

## Roles

| Role | What they can do |
|---|---|
| `user` | Request gear, and see only their own requests and the gear assigned to them |
| `manager` | See all requests and gear, issue and check in, and use the manager menus and Gear desk |

My test users are **Elena Employee** (user), **Marcus Manager** (Elena's manager) and **Gina Gear** (manager role through the Gear Managers group).

## Tables

| Table | What it holds |
|---|---|
| **Gear** | Name, tag, category, cost, state (In stock, Issued, Retired), assigned to, issued on, due back |
| **Gear request** (GRQ) | Requester, category, quantity, reason, estimated cost, state, approver and the gear that was issued |

## How I built it

| Area | What I used |
|---|---|
| Request form | A record producer that sends people back to the portal home page |
| Approvals | Flow Designer: **Gear request approval** |
| Reminders | Flow Designer: **Overdue gear reminder**, runs daily at 08:00 |
| Issue and return | Two server-side UI Actions on the request form, with the same rules on the Gear desk page |
| Portal | Service Portal with my own theme, two pages and two custom widgets: **Gear Check Home** and **Gear Check Desk** |
| Security | Two roles and own-record read ACLs. The widgets use `GlideRecordSecure`, and the Gear desk checks the role on the server, so a direct link doesn't get you in |
| Phone and tablet | My own media queries. I checked the home page at desktop, tablet and phone sizes |
| Reporting | Platform Analytics dashboard, plus charts on the Gear desk page |
| Knowledge | A Gear Check knowledge base with a how-to article |
| Testing | 4 ATF tests, plus testing by hand as each user |

## Testing

| ATF test | What it checks |
|---|---|
| Elena sees only her own requests | A user can read only the requests they made |
| Managers see all requests | A manager can read every request |
| Requests under 200 are auto-approved | A $150 request is Approved with no approver |
| Requests over 200 go to the manager | A $400 request is Pending approval, and the approver is the requester's manager |

All four pass. I tested approve and reject, Issue Gear, Check In and the portal by hand, by impersonating each user.

## Challenges

I kept a log of every problem I ran into: [docs/CHALLENGES.md](docs/CHALLENGES.md). These taught me the most:

| What happened | What I learned |
|---|---|
| My "under 200" test passed for the wrong reason. The test step saved the cost as $0, and $0 is auto-approved too | Test the inputs as well as the result. A green check can hide bad test data |
| Elena's My gear list was empty, even though a laptop was assigned to Elena | Test as the real user, not only as admin. ACLs decide what a page can show |
| My new ACL still didn't work, because its condition saved differently from what I picked | After saving an ACL, check its condition in the list |
| Gina had no way to issue gear from the portal | Walk through the app as every role, not just the requester |

## What it can't do yet

- The $200 limit is set inside the flow. There's an `approval_limit` property, but the flow doesn't read it yet.
- If someone has no manager, there's no backup approver.
- It's one item per request. Quantity is recorded, but only one item is issued.
- Knowledge "Can Contribute" uses the default setting, which is broader than a real company would want.
- Reminders go out once a day for each overdue item, and they don't escalate to the manager.

## What's next

- ATF tests for approve and reject, Issue Gear and Check In
- Escalate long-overdue gear to the manager
- Read the approval limit from the property
- A workspace view for managers

## Want to install it?

1. In Studio, choose **Import From Source Control** and point it at this repo.
2. Create an employee, a manager and a gear team member. Set the employee's **Manager**, and give each person the user or manager role.
3. Add some gear records. My sample gear doesn't come with source control.
4. Create a Gear Check knowledge base with a how-to article, and link it to the portal. The **How it works** link points to `KB0010012` in the Gear Check Home widget, so change that to your article's number.
5. Make sure both flows are active.

## What's in this repo

| Folder | What it holds |
|---|---|
| `a4b21d00.../` | The app itself, saved by ServiceNow. Please don't edit these files by hand |
| [`docs/`](docs/) | My challenges log and demo script |
| [`demo/`](demo/) | The browser demo and the walkthrough video |
| [`screenshots/`](screenshots/) | The real app on my PDI |

## Live demo

🎮 **Try it:** [Gear Check demo](https://teedotlloyd-beep.github.io/gear-check/demo/)

My PDI goes to sleep when nobody's using it, so I made a copy of the portal that runs in your browser with sample data. Switch between Elena, Marcus and Gina, and follow five guided steps from request to return. Nothing you type is sent anywhere.

📺 **Watch it:** [the walkthrough video](https://teedotlloyd-beep.github.io/gear-check/demo/gear-check-walkthrough.mp4) (under a minute and a half, with captions and music, recorded on the demo)

---

Built by Tonieka Lloyd · ServiceNow CSA · CAD candidate
