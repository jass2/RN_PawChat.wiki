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



