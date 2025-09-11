# API Classification

The customisable commands are classified into 3 categories: Commands that open applications, commands that close applications, and commands that search content on web applications.

![Command categories](https://github.com/CSharpTeoMan911/Eva/assets/87245086/30702e90-4a5e-4323-92e3-be02a5f50291)


# Commands that open applications

The commands that open applications are further sub-divided into 3 categories, and these are:
* **PRC** is the processes category which contains commands that are executing processes directly, without using intermediaries. For example if you type into Command Prompt ```www.google.com```, Command Prompt will open this website using your default web browser. Another example is if you type the path to an executable in command prompt, Command Prompt will open the application at the specified path directly.

* **CMD** is the processes category which contains commands that are literal command prompt commands. For example, the command ```start "" chrome``` will start the Chrome browser.

* **URI** is the processes category which contains commands that are calling specific functions of the **Windows 10/11 API**, that can open certain pages, such as the settings page. For example the ```ms-settings:privacy-feedback``` **URI** will open the settings menu at the **Diagnostic and Feedback** page using the **Windows 10/11 API URI Schema**. For more details the **Windows 10/11 API URI Schema** visit https://learn.microsoft.com/en-us/windows/uwp/app-resources/uri-schemes and https://learn.microsoft.com/en-us/windows/uwp/launch-resume/launch-settings-app.

## Adding commands that open applications

<img width="650" alt="Open Apps" src="https://github.com/user-attachments/assets/4131d3db-5c49-452b-b17c-91bc858ee391" />

<br/>

To add a command select the **Set commands** option from the settings menu and then, select the **Add command** option from the command management menu.

<br/>

![Open apps](https://github.com/CSharpTeoMan911/Eva/assets/87245086/80c0d874-855a-4ab5-ac8d-e3c93acc13ba)

<br/>

Then in the command addition sub-menu add the command, the content to be executed, and select the command type. The command is the command that you give to Eva, for example, ```open chrome``` where ```chrome = [ COMMAND ]```. The content of the command is either the path to the executable, or the website, or any process to be started associated with the command, for example if the **command** is **google** and the content is ```www.google.com```, when the command ```open google``` is given, the process associated with the command which in this case is ```www.google.com``` will be started. To test the command, simply say ```'Listen'``` followed by the chosen command then look up the result in the textbox next to **'Test the command'** label, to see if the set command is recognised. Depending on the pronunciation and accent, the recogniser may recognise ```'star coder'``` as ```'start coder'```, so with this feature you can tweak your commands to suit your accent and pronunciation.

# Commands that close applications

The commands that close applications are using the **process name** of an executable to locate and terminate all processes that use the specified process name. The process name of any app can be found by accessing the **Properties** menu of a process either within **Task Manager** or either within the **Task Bar**, by right-clicking on the process and opening its respective **Properties** menu.

![Eva_Capture1828982043](https://github.com/CSharpTeoMan911/Eva/assets/87245086/bd606886-2a78-4016-8886-bd8877131b0f)

![Eva_Capture1800014314](https://github.com/CSharpTeoMan911/Eva/assets/87245086/b7358ade-1453-42a5-a475-c50c99d75cc9)

![Eva_Capture34658396](https://github.com/CSharpTeoMan911/Eva/assets/87245086/4bc143db-9961-46d6-8529-4868a548c1ff)

![Eva_Capture1532099784](https://github.com/CSharpTeoMan911/Eva/assets/87245086/9274e7b0-6de0-4e61-8bf4-9a7d69e71143)

![Eva_Capture1435233563](https://github.com/CSharpTeoMan911/Eva/assets/87245086/5daadb2a-ce2d-4271-896c-c41600d8aa4d)

## Adding commands that close applications

<img width="650" alt="Close Apps" src="https://github.com/user-attachments/assets/49fb413c-e268-467b-b013-36192b02da05" />

<br/>

To add a command select the **Set commands** option from the settings menu and then, select the **Add command** option from the command management menu.

<br/>

![Close apps](https://github.com/CSharpTeoMan911/Eva/assets/87245086/804b99ee-9b42-45ed-9913-47f2bfcd4b36)

<br/>

Then in the command addition sub-menu add the command and the content to be executed. The command is the command that you give to Eva, for example, ```close chrome``` where ```chrome = [ COMMAND ]```. The content of the command is the process name, for example if the **command** is ```chrome``` and the content is the process name ```chrome```, when the command ```close chrome``` is given, the process associated with the command will be terminated. To test the command, simply say ```'Listen'``` followed by the chosen command then look up the result in the textbox next to **'Test the command'** label, to see if the set command is recognised. Depending on the pronunciation and accent, the recogniser may recognise ```'star coder'``` as ```'start coder'```, so with this feature you can tweak your commands to suit your accent and pronunciation.



# Commands that search content on web applications

The commands that search content on web applications are using the **URL query** format to search the desired content. To get the query necessary to search content on web applications, you need to go to the page where the content is searched, search the desired content, analyse the **URL**, and extract only the necessary portion of the query related by using logic and reasoning trough testing. For example, if you search **Ebay** on google, the resulting **URL** will be ```https://www.google.com/search?q=ebay&sca_esv=b3f599f2fec3adbb&sca_upv=1&sxsrf=ADLYWILGqc77ubvrpLxRSsJ```
<br/>
<br/>
To extract the portion of the **URL** necessary for web search we must look for the keyword **ebay**, which can be found in this portion of the **URL** ```https://www.google.com/search?q=ebay```, resulting in the fact that to search content on **Google**, the necessary **URL** query is ```https://www.google.com/search?q=```, because ```https://www.google.com/search?q=[CONTENT]``` will search the specified ```[CONTENT]``` on **Google**.

## Adding commands that search content on web applications

<img width="650" alt="Search On Apps" src="https://github.com/user-attachments/assets/79581145-6ef8-4da9-a013-5a323de58b72" />

<br/>

To add a command select the **Set commands** option from the settings menu and then, select the **Add command** option from the command management menu.

<br/>

![Web app](https://github.com/CSharpTeoMan911/Eva/assets/87245086/68f6da7b-c8d4-4104-90a0-d3ffb2452d59)

<br/>

Then in the command addition sub-menu add the command and the content to be executed. The command is the command that you give to Eva, for example, ```'search robots on google'``` where ```google = [ COMMAND ]``` and ```robots = [CONTENT]```. The content of the command is the web app query, for example if the **command** is ```google``` and the content is the web app query ```https://www.google.com/search?q=```, when the command ```'search robots on google'``` is given, the **content** that is ```robots``` will be searched by appending the content to the search query and navigating to the resulting URL, resulting in the format ```https://www.google.com/search?q=[CONTENT]```, which in this case will result in the final **URL** ```https://www.google.com/search?q=robots```. To test the command, simply say ```'Listen'``` followed by the chosen command then look up the result in the textbox next to ```'Test the command'``` label, to see if the set command is recognised. Depending on the pronunciation and accent, the recogniser may recognise ```'star coder'``` as ```'start coder'```, so with this feature you can tweak your commands to suit your accent and pronunciation.
