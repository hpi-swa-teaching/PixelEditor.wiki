# Setup Guide

## Download

1. Download and extract the newest squeak image
2. On Windows, run the `squeak.bat` file in the extracted image directory
3. You may have to allow squeak to run as it could be blocked by default

## Setup

4. Complete the setup-wizard by clicking `Configure` in the welcome overlay

## Git

5. Run the Git Browser (either the 'for experts' or the normal version from the `App` menu
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/4ed1bce1-4816-46ae-9e20-acd90c1a04be)

6. The browser might prompt you to create a local project. Select `No (n)`
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/f38ee538-1d2e-4ace-b2a8-4b690dcbbea5)

7. Right-Click the `Projects`-Section and select `Clone Project`
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/0624d352-e352-407b-a4f7-715788aea0b3)

8. Enter the https url for the PixelEditor repository [https://github.com/hpi-swa-teaching/PixelEditor.git](https://github.com/hpi-swa-teaching/PixelEditor.git) click `Accept`
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/b19b5c03-ad84-46d3-a9f9-dafd18905475)

9. Select a directory for the git project. This is not the same as your squeak image. You can choose to add it into the image directory but it is adviced to create a extra folder for it

10. Enter your first and last name. This will be used for future commit messages
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/67558617-f2c6-4b98-90b8-f2ddc19cc9ac)

11. Enter a email address. This too will be added to your commit messages and will be public!
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/12ff404d-0c88-43e0-b4b9-a8b168da16bc)

12. Enter a name for the project. It is adviced to use the same name as the repository. In this cas `PixelEditor`
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/5d59ec12-fb81-45c0-85f2-eaef4d6f4102)

13. The project is loaded (`main` branch)
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/4d1f9d72-c511-4c1f-a3f6-e5cb00a99197)

## Optional: Push Commits

14. You can already view and edit local commits but pushing is not possible. Set it up by clicking `Push` in the Git browser UI

15. Enter your github username. Double check that you have all required permissions for the repository including write permissions. **Do not put in your password in the next dialoug box!**
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/790bdec7-51c4-4309-8a6a-5fbdeb73b6cd)

16. Head over to [Github](https://github.com) and click on your profile picture in the top right. Click on `Settings`
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/e5f6f06a-df46-446d-b62b-c76cef7fb956)

17. Scroll down and select `Developer settings` in the sidebar
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/64eeb059-28dd-4b6a-9a61-d3813550fa1e)

18. Select `Token (classic)` from the `Personal access tokens` entry.
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/9f002672-386e-431b-93d4-dd2d8f42b40e)

19. Select `Token (Classic)` from the `Generate new token` button in the top right
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/5bea75cb-4cb7-422b-b6db-b91e666cb4e4)

20. Enter a token note and a expiration date. Allow at minimum the `write:packages` and `read:packages` permissions
![image](https://github.com/hpi-swa-teaching/PixelEditor/assets/131776204/0d00f1e4-60f9-43df-9e7f-5150048a4c26)

21. Click `Generate` and note your acess token from the next screen.

22. Return to Squeak and enter the token into the password input. After submitting Squeak will try to push your commits.

*Maybe Squeak will run into an error. In that case switch the app from `Git Browser` to `Git for experts` or try the command line version when prompted.*


 

