PawChat Fall 2021 Log

09/04/21 

Init for React Native on android device. Can debug react javascript code from any android device on current LAN. 

The next course of action will be porting current android code into react native. Starting with Firebase configurations

[up and running](https://imgur.com/a/KjuYgbc)

commits: cf12cbeb525e6587857915d56dadd2c32615b766


09/07/21

Took init React Native code & begun re-implemented old project. I began added the RN project to my firebase project & implemented GoogleSignIn. Ran into multiple errors with sending events via authorization & could not resolve them by the end of my work session.

commits: none

09/08/21

After HOURS of fighting with GoogleSignIn's DEVELOPER_ERROR authentication error, I have correctly authenticated with GoogleAuth. This method of authentication with React Native was much different than the standard Android implementation. It required a specific and unique SHA-1 key that resided inside of the project files whereas every command I was previously using was utilizing an machine-specific key that wasn't recognized by firestore. The thread that solved my issue: https://stackoverflow.com/a/67968820/15716586

commits: https://github.com/jass2/RN_PawChat/commit/1cd7d5c7a05a1f8a5da355d8f78a7c47faf438a3

09/14/21

With the authentication completed, I began work on a fluid login/logout sequence with formatting login page, authenticated landing page, and logout button that returns to the login page. Current documentation in React Native for GoogleSignIn around this lifecycle sequence is split in syntax between pre-React 16.8 and post-React 16.8. The big push by React is to leave the realm of Class-based components and enter functional-based declarations of components as of mid-2019. However, this change has taken a lot of time for libraries to update their documentation & implementations for React Native. 

In the case of GoogleSignIn, the official React Native docs for GoogleFirestore, and the docs for GoogleSignIn, use two different declarations of react components, increasing the learning curve. My project will use the latest functional-based component system, but the headaches are present when sifting through react code pre-16.8.

commit: https://github.com/jass2/RN_PawChat/commit/d1844e6c91f19cf27aada430276c7772d1c01d40 


09/24/21

The last week I've been driving myself up a wall using around this [firebase/unavailable] error found here: https://github.com/invertase/react-native-firebase/issues/1441 . This error is incredibly broad and is a general catch-all from anything to billing, firebase misconfiguration, SHA key mismatches, incorrect token management, and incompatible android SDK versions with react-native. After probably 20 hours of fighting this bug, re-implementing my project, trying different devices, I believe the root cause is tied to my billing account for this project in the UMBC Google API console. At some point since the Fall of 2019, the permissions allowed to students were greatly reduced & I believe I must migrate my project to a personal email. I remember when we were getting started in 628, we all tried to create our own firebase project to no avail. I had my pre-existing project from my original implementation in CMSC 447, but the credit card linked to the account has since expired & I no longer have permission to assign billing accounts to my project. 

This has been an incredibly frustrating few days and I'm attempting to reconfigure my cloud shell first thing tomorrow so that these issues don't happen again. 

09/24 (later in the day)

Firebase/unavailable solved by de-versioning from google-services 4.3.10 to 4.3.3. GET Queries now persist to the same firestore database as previous applications.

commit link: https://github.com/jass2/RN_PawChat/commit/f2eeb2539b5e61bad410fe4b78df5ebc4e1fb0ec


10/03 & 10/04

Created the main user flow with newly successful queries. Display paged posts in a card displaying date and poster. Created form for form post. Just came short of having post succeed, getting a weird render bug for the button's color when click is tied to button

commit link: https://github.com/jass2/RN_PawChat/commit/2aae1134406237bb6b3fc46ccda60aa637d8ed18 
https://github.com/jass2/RN_PawChat/commit/788ffc02be769c0a22023a6dab526ec042cad5a0


10/10 & 10/11

Updated final login flow with appropriate sign in and sign out. Removed placeholder items, changed data models to use Firebase Timestamp objects. Fixed the glaring render bug on a post. Posts can now be made and read. Added App bar for future navigation. Reached out to DoIT Data contract for access to course offering data keeping in mind future features. 


commit link: https://github.com/jass2/RN_PawChat/commit/3fe4e45e1a1a0eb7c55d22c75a63bcec8686fcf5


10/13

Completed responsible querying for updating the main list of posts. Page queries are of size 15, scrolling down loads the next 15. scrolling up to the top refreshes the current. Making a new post updates the homepage onBack() navigation from post event

commit link: https://github.com/jass2/RN_PawChat/commit/517342b2a6ad06870845fb389a2df46d8fe31cde


10/14

Implemented methods to serialize objects. Added "view post" view to expand comments under a post. Enabled commenting under a post

commit link: 
https://github.com/jass2/RN_PawChat/commit/047a4c429adac15c894cdb44d488710ee2984086