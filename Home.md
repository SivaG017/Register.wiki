### Windows registry
## What's windows registry?
* 	The Registry is a database used to store information and settings for all the hardware, software, users, and preferences of the PC. 
* 	Whenever a user makes changes to a Control Panel setting, or File Associations, System Policies, or installed software, the changes are reflected and stored in the Registry.
* 	For example, when a program is installed, a new subkey containing settings such as a program's location, its version, and how to start the program, are all added to the Windows Registry.
 
## Registry root keys or categories
When first opening the Windows Registry Editor, it displays root keys that contain all registry values. Some versions of Windows have as many as seven top-level categories, while Windows 10 has five. that's

 
•  HKEY_CLASSES_ROOT
- stores file associations, which links file extensions to default programs and OLE information (Object Linking and Embedding as a method of sharing information between two or more applications in Windows and the Apple operating system)

•  HKEY_CURRENT_USER
- Contains user who is currently logged in to windows and their settings.
- stores user-level preferences selected using the Control Panel
- stores user-level network and printer settings

•  HKEY_LOCAL_MACHINE
- Contains computer-specific information about the hardware installed, software settings, and other information.
- stores system and application settings that apply to all users
- stores system-level network and printer settings

•  HKEY_USERS
- Contains information about all the users who log on to the computer, including both generic and user-specific information.

•  HKEY_CURRENT_CONFIG
- The details about the current configuration of hardware attached to the computer.
- stores differences between the standard configuration and the current hardware configuration

Let start Program. Open visual studio at administrator, and this is for desktop application to read and write registry 

Create register key

           ` // Create a new key under HKEY_CURRENT_USER\Software as ForDesktop`
            `RegistryKey key = Registry.CurrentUser.OpenSubKey("Software", true);`
            `// Add one more sub key`
            `RegistryKey newkey = key.CreateSubKey("ForDesktop");`
           `// Set value of sub key`
          `newkey.SetValue(txtTag.Text.ToString(), txtValue.Text.ToString());`

Get Register Key

         `//Set path value of key`
             `RegistryKey pRegKey = Registry.CurrentUser.OpenSubKey(@"Software\ForDesktop", false);`
	`//display all records of that key folder `
              `for (int i=0;i< pRegKey.ValueCount; i++)`
                `{`
                    `Console.WriteLine("" + pRegKey.GetValueNames()[i]+"--"+ pRegKey.GetValue(pRegKey.GetValueNames()[i]));`
                `}`
 
  
 
 
 
 
 


