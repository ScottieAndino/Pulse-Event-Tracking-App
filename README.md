# Pulse-Event-Tracking-App

Author: Scottie
Artifact: Scottie_Option2_Event_Tracking_App_Pulse.zip (complete Android Studio project, Java)
Optional: Scottie_Option2_Event_Tracking_App_Pulse_Launch_Plan.docx

Pulse is an Android app that keeps track of upcoming events and texts the user a reminder when an event is less than a day away. It was built over the course of CS 360. The UI was designed in Project Two, and Project Three connected it to a working SQLite database, real logins, and SMS alerts.

Requirements, goals, and user needs

The goal was a simple event tracker for busy people, like students and working adults, who have a lot going on and don't want to miss anything. The requirements were a secure login where new users can create an account, a persistent database that stores each user's events, a grid that shows those events and lets the user add, edit, and delete them, and text message alerts that the user can turn on or off. The main user need was peace of mind: one quick place to see what's coming up, plus a heads up before it happens, without giving up privacy. Everything is stored on the phone, and the app works fully even if the user says no to texting.

Screens, features, and user-centered design

Pulse has five screens:

Login: log in with a username and password, shown as dots while typing.
Sign up: a separate screen with a live checklist that turns green as each username and password rule is met. It also blocks duplicate usernames.
Events grid: column headers for Event, Date, and Time, events sorted soonest first, a "Today" tag, a delete button on every row, and tap any row to edit it.
Add and Edit Event: date and time pickers so nobody has to type a date format.
Text Reminders: explains why Pulse wants texting before asking for the permission.

The designs keep users in mind by grouping related items together, keeping the focus order in the same order as the task, using touch targets of at least 48dp, adding screen reader descriptions to icon buttons, and using one theme so every screen feels like the same app. I think the designs worked because they plan for the moments people don't think about until they hit them, like an empty list, a mistyped password, or a denied permission. Each of those has a friendly message instead of a dead end.

Approach to coding

I built the app in layers:

Database: PulseDatabaseHelper creates the users and events tables.
Data classes: UserRepository and EventRepository hold all the SQL, so the screens never write queries themselves.
Screens: the activities sit on top of those classes.
Helpers: small focused classes for password hashing, the sign up rules, and SMS.

I kept every class short, used names that describe what things do, and commented every class and method. I also used parameterized queries to prevent SQL injection and salted password hashes instead of storing plain passwords. In the future I'll use the same strategy of separating data from screens and building one layer at a time, because it made bugs easy to find and makes it simple to swap pieces later, like replacing texts with notifications for a Play Store release.

Testing

I tested in the Android Emulator after every step: creating accounts, trying wrong passwords and duplicate usernames, adding, editing, and deleting events, closing and reopening the app to confirm the data persisted, and checking both answers to the SMS permission. I also added unit tests for the sign up rules. Testing mattered because it caught problems the code looked fine for. Setting an event 24 hours and 1 minute away showed that reminders only went out while the app was open. Testing the test text showed the app was claiming "sent" before Android had confirmed it. Both led to real fixes.

Where I had to innovate

The biggest challenge was making reminders work like a real user would expect. I fixed it with a ReminderScheduler that sets an alarm for the exact moment the next event hits the 24 hour mark, plus a ReminderReceiver that sends the text even when Pulse is closed and then schedules the next one. I also added an SmsSentReceiver, so the app reports whether a text actually went out instead of assuming it did. Another challenge came from Google Play's policy that only default texting apps can use the SMS permission. I worked around it in my launch plan by planning to switch to notifications for a store release.

Strongest component

The part I'm proudest of is the database and login system. It has salted PBKDF2 password hashing, case insensitive unique usernames, foreign keys that delete a user's events along with their account, and the separate sign up screen with live requirement checks that I added after my Project Two feedback. It shows that I can design secure, persistent data storage and connect it to a clean, user friendly interface.
