* Some files are very well commented (like MatchMakingActivity), others not so much (i.e. TempLoginActivity), make sure to at least have basic documentation (i.e. for functions). Otherwise it's good

* Databases could be singletons (one for each type of database that you have, image and real time database). Put most files at the root in separate folders to increase readability.

* Good folder names, one small improvement could be to have less files at the root of the project (src/Main/.../sdp2022), put them in different forlders. Make sure to remove files with only comments if they're not needed (such as OfflineUserTests) and if a chunk of code is commented (like in AccountSettingsActivityLoggedInTest or AccountSettingsActivity) explain why or remove it as well