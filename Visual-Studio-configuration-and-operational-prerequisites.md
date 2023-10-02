<br>
<br>

## Operational prerequisites
<br>

* &nbsp;&nbsp; .NET version 4.6 or higher
* &nbsp;&nbsp; Windows 10/11
* &nbsp;&nbsp; Visual Studio 2019/2022


<br>
<br>

## Installing and setting up the online speech recognition package

<br>
<br>

#### &nbsp;&nbsp; Installing the [*Microsoft.Windows.SDK.Contracts*](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts/10.0.25145-preview) package

<br>
<br>

#### &nbsp;&nbsp; NuGet Package Manager Installation
_____________________________________________________

<br>
<br>

&nbsp;&nbsp; Right click on the *References* section in the *Solution Explorer* and select <br>
&nbsp;&nbsp; *Manage NuGet Packages*. After the *NuGet Pakage Manager* is open, write in the <br>
&nbsp;&nbsp; *Browse* section *Microsoft.Windows.SDK.Contracts* and select the package. After <br>
&nbsp;&nbsp; this, click install.

<br>
<br>
<br>
<br>

![2022-06-24 (6)](https://user-images.githubusercontent.com/87245086/175549245-59fd1d80-8137-4882-925a-615c42ae6c66.png)

<br>
<br>

![2022-06-24 (7)](https://user-images.githubusercontent.com/87245086/175549285-b4aebae1-7dfe-43af-9383-ea65669823c0.png)

<br>
<br>

![2022-06-24 (8)](https://user-images.githubusercontent.com/87245086/175549297-40172da9-8112-4c78-92b8-94d1be3d91d8.png)


<br>
<br>


![2022-06-24 (9)](https://user-images.githubusercontent.com/87245086/175549309-08996426-7a2b-46ef-92a0-312b5f36dbb7.png)


<br>
<br>


![2022-06-24 (10)](https://user-images.githubusercontent.com/87245086/175549315-924c7c4c-a1bd-436e-bccd-eb0801ba3621.png)


<br>
<br>

![2022-06-24 (11)](https://user-images.githubusercontent.com/87245086/175549508-d6f17806-e3d0-47e3-ad59-a7aec1c61fa3.png)


<br>
<br>

![2022-06-24 (12)](https://user-images.githubusercontent.com/87245086/175549522-9c9bc9b0-75bd-4958-9f98-887e3874b899.png)


<br>
<br>
<br>
<br>
<br>
<br>

#### &nbsp;&nbsp; Visual Studio Package Manager Installation
_________________________________________________________________________

<br>
<br>

&nbsp;&nbsp; Open the built-in package manager console and type the command:

<br>
<br>

##### &nbsp;&nbsp; [ &nbsp; COMMAND : &nbsp; ] &nbsp;&nbsp;&nbsp; Install-Package Microsoft.Windows.SDK.Contracts -Version 10.0.25145-preview   


<br>
<br>
<br>
<br>

![2022-06-24 (13)](https://user-images.githubusercontent.com/87245086/175551422-5ccb6261-d9fe-44f4-a9ed-878ed93a2190.png)

<br>
<br>

![2022-06-24 (14)](https://user-images.githubusercontent.com/87245086/175551444-776f2f36-7349-46c3-9e64-b30c5dc2dca4.png)


<br>
<br>

![2022-06-24 (15)](https://user-images.githubusercontent.com/87245086/175551453-f6adcfa4-c1f3-4989-83ba-e7d8b61761c5.png)


<br>
<br>

![2022-06-24 (16)](https://user-images.githubusercontent.com/87245086/175551466-07cb19ef-e07d-47b0-ad26-3b00663082fd.png)


<br>
<br>

![2022-06-24 (17)](https://user-images.githubusercontent.com/87245086/175551479-37975ef2-6e68-4f62-a212-59de88ac0cda.png)


<br>
<br>
<br>
<br>
<br>
<br>

#### &nbsp;&nbsp; Migrating the *Microsoft.Windows.SDK.Contracts* package from package-config to package-reference 
____________________________________________________________________________________________________________________________

#### &nbsp;&nbsp; Go to this [link](https://www.thomasclaudiushuber.com/2019/04/26/calling-windows-10-apis-from-your-wpf-application/) and follow the steps

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## &nbsp;&nbsp; Adding the in-proc (offline) speech recognition library

<br>
<br>

&nbsp;&nbsp;Go to the [Python official website](https://www.python.org/downloads/), download python and create a virtual environment where the Eva executable is located, by entering the command: <br>&nbsp;&nbsp; ***python -m venv [ PATH TO EVA EXECUTABLE ]*** <br>
&nbsp;&nbsp; 
<br>
Example: ![Create venv](https://github.com/CSharpTeoMan911/Eva/assets/87245086/6e3a49ec-bf9a-4a49-85d1-352ff99ed5be)

<br>

In order to ensure that pip is enabled in the virtual environment enter the command:<br>***[ PATH TO EVA EXECUTABLE ]\python.exe -m ensurepip***
<br>
<br>
Example: ![Ensure pip](https://github.com/CSharpTeoMan911/Eva/assets/87245086/0c0e1fcc-6a47-49af-89a6-020290716556) 

<br>

Afterwards, move the ***python.exe*** executable file from the ***Scripts*** directory, to where the ***Eva.exe*** executable is application is located.

![Eva_Capture741208606](https://github.com/CSharpTeoMan911/Eva/assets/87245086/e1efc1fc-6ed3-42e2-bd95-c7a948d6d7cb)

<br>
<br>

&nbsp;&nbsp; Go to the Debug or Release folder, where Eva executable is located and copy the main.py file there.<br>
&nbsp;&nbsp; The main.py file is located in the ***Eva 5.0*** directory, the directory where the application's solution is located. <br> 

<br>

![Eva_Capture592554815](https://github.com/CSharpTeoMan911/Eva/assets/87245086/0c92c8f3-7092-4673-b8bd-4a6a4e5460d6)

<br>

![Eva_Capture1258316176](https://github.com/CSharpTeoMan911/Eva/assets/87245086/c179d4e8-f0a7-449e-a7b0-4ce0bc621bdf)

 

<br> <br><br>

&nbsp;&nbsp; Install **Vosk** and **Pyaudio** in the Python virtual environment where the Eva executable is located, by opening CMD or PowerShell and typing:<br> <br>
&nbsp;&nbsp; ***[ PATH TO EVA EXECUTABLE ] \python.exe -m pip install vosk***<br>
&nbsp;&nbsp; ***[ PATH TO EVA EXECUTABLE ] \python.exe -m pip install pyaudio*** <br> <br>
&nbsp;&nbsp;  Example: <br>

![Pip install pyaudio](https://user-images.githubusercontent.com/87245086/234724400-ae916a9e-7fa6-4584-af70-e409be388da3.png)
![Pip install vosk command](https://user-images.githubusercontent.com/87245086/234724431-ff231c98-8b08-4aae-93b6-44fc57a8876c.png)



<br>

![Eva_Capture1484039820](https://user-images.githubusercontent.com/87245086/213883211-3a0cec6a-9f00-4c71-9be9-070b84405862.jpg)

<br>

![Eva_Capture353042219](https://user-images.githubusercontent.com/87245086/213883212-ab28f08a-faa3-4bc3-bb09-571fd0782b6b.jpg)

<br>

![Eva_Capture859283201](https://user-images.githubusercontent.com/87245086/213883240-e690df51-5aef-4872-bf2f-76df084fed26.jpg)

<br>

![Eva_Capture292501729](https://user-images.githubusercontent.com/87245086/213883253-db2d373d-3a67-41b6-90f1-2c70af91447d.jpg)

<br>

![Eva_Capture1814050101](https://user-images.githubusercontent.com/87245086/213883285-4daa6ce3-4f45-4f1f-8db0-a35560290032.jpg)

<br>

![Eva_Capture1649980980](https://user-images.githubusercontent.com/87245086/234725795-cfa00600-cbda-4c33-8e61-068499de413d.jpg)

<br>

![Eva_Capture1682867536](https://user-images.githubusercontent.com/87245086/234725826-3f2f4fd3-e22e-4717-a90c-07ae24fcee5e.jpg)

<br>
<br>

&nbsp;&nbsp; If you have issues installing **Vosk** or **Pyaudio** in this directory it may be caused by the fact that you already have a <br>
&nbsp;&nbsp; python virtual environment in your OS environment path variables. The solution is to download **Vosk** or **Pyaudio** in your <br>
&nbsp;&nbsp; main python environment, delete the current python environment in the Eva directory, copy the main python environment <br> 
&nbsp;&nbsp; in the Eva's directory and uninstall the unnecessary libraries. To do this, in the copied environment enter: <br>  <br>
&nbsp;&nbsp; *[ PATH TO EVA DIRECTORY ]\python.exe -m pip uninstall unwanted_package.* <br> <br> <br> <br>


<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>



##  &nbsp;&nbsp; Adding installer projects to Visual Studio

<br>
<br>

&nbsp;&nbsp; The Visual Studio Installer Projects extension must be installed in order to create installers that allow users to download and install the project on any computer.

<br>
<br>

 &nbsp;&nbsp; Extension Download Links
________________________________________

#### &nbsp;&nbsp; [Viusal Studio 2017-2019](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects)

#### &nbsp;&nbsp; [Viusal Studio 2022](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects)


<br>
<br>
<br>
<br>

&nbsp;&nbsp; Installer Projects Tutorial
_______________________________

#### &nbsp;&nbsp; [Viusal Studio Installer Projects Tutorial](https://youtu.be/fehVTLNQorQ)


<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


##  &nbsp;&nbsp; Adding the sound effects to the specific build chosen

<br>
<br>

![Eva_Capture2119493053](https://user-images.githubusercontent.com/87245086/203409186-20a9c713-ecea-483c-af3d-8bc2d57f9dbe.jpg)
![Eva_Capture910722922](https://user-images.githubusercontent.com/87245086/203409201-c6dac3ae-fced-4259-a6ac-adb557bded94.jpg)
![Eva_Capture740326901](https://user-images.githubusercontent.com/87245086/203409211-0f3f3c3a-19b8-4903-b65a-26a6ae3e8fdd.jpg)
![Eva_Capture497670840](https://user-images.githubusercontent.com/87245086/203409218-f3505ee4-2a4d-4fc4-8c1c-a7e15928f750.jpg)

<br>
<br>
<br>
<br>

![Eva_Capture450735734](https://user-images.githubusercontent.com/87245086/203409948-7f405f87-5386-4f93-a5c8-716b2eca902c.jpg)
![Eva_Capture1661445705](https://user-images.githubusercontent.com/87245086/203409765-5924ea0d-2d5a-4dfd-9bfa-192864e98415.jpg)
![Eva_Capture666534759](https://user-images.githubusercontent.com/87245086/203409257-e7f54861-819b-467e-9558-db9e8dc39337.jpg)
![Eva_Capture1336513618](https://user-images.githubusercontent.com/87245086/234726423-2f429178-dcbd-4396-80d2-ca1e8e4235ac.jpg)
![Eva_Capture792862475](https://user-images.githubusercontent.com/87245086/234726437-4efce922-344b-455c-8b85-06b21e38c587.jpg)
![Eva_Capture1445286177](https://user-images.githubusercontent.com/87245086/234726447-c980e30c-2c8a-48d7-b065-7c3165ce97e9.jpg)

<br>
<br>

#### Download the above shown sound files from the repository's main page and add them in the Debug or Release folders respectively.

<br>
<br>
<br>
<br>

