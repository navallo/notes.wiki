### LOG
1. Same as before, when installing Ubuntu16 (legacy, open intel graphic card) cannot see the install menu.  
2. Accidentally pushed `e / F1 / 1`, get into a **help** mode, F6 can add **nomodeset**, and successfully install Ubuntu.  
3. While the first restart, the computer froze at the Ubuntu logo, forced turn off.  
4. Next launch got into grub rescue....and managed to get through this
5. Two symptoms point out the trouble of Graphic card, **loop at the login** screen and screen react slowly. Try **uninstall and reinstall Nvidia driver** many times, didn't work.
6. remove the **nomodeset** at launch (by press e) works, can get into the system now.
7. tried boot-repair, it is working but **removed my windows booter, now I have to boot from grub to windows**.
8. tried to change PRIME profile into **intel**, after logout, the computer froze. After restart, can not get into the system (even didn't see login screen), by **adding nomodeset**, I can get into system, can by `sudo prime-select nvidia/intel` I changed the system back to Nvidia mode