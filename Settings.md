**Authors:**   

 Csrthom044 - Rachel Thomas - [rthom044@odu.edu](mailto:rthom044@odu.edu)    
 RetroNuva10 - Benjamin Keckley - [bkeck003@odu.edu](mailto:bkeck003@odu.edu)  

---

# Managing Settings

This page outlines the user workflows for enabling or disabling localized audio elements.

## 1. Accessing User Settings
Users can configure their runtime client profile by interacting with the dashboard layout.

### User View Actions
1. **Locate Navigation UI:** Navigate to the top-right user interaction hub on the primary dashboard interface.
2. **Open Configuration Panel:** Click on the profile icon or gear element.
3. **Select Options:** Click **Settings** from the routing menu drop-down list to expose user preferences.

## 2. Audio Control Configurations
The KIP application provides real-time sound feedback options during active gameplay and question review steps.

### Enabling Sound Effects
* **Task Command:** Toggle the **Sound Effects** slider element to the **ON** configuration position.

### Disabling Sound Effects
* **Task Command:** Toggle the **Sound Effects** slider element to the **OFF** configuration position.
* **Expected Result:** Audio execution loops are muted across all system components, suppressing game engine soundtracks and system notifications.

## 3. Data Persistence Mechanisms
User layout and audio state changes are maintained immediately upon interaction.

* **Client Storage Lifecycle:** Setting variables are recorded using the Angular local state management interface or `localStorage` variables inside the client framework browser sandbox.
* **Session Restoration:** When a returning user authenticates or boots the interface layout, the system parses local storage state keys to apply user audio preferences without repeating manual steps.


