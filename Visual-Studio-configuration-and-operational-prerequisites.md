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

#### &nbsp;&nbsp; Installing the [*Microsoft.Windows.SDK.Contracts*](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts/10.0.25145-preview) package
<br>

#### &nbsp;&nbsp; NuGet Package Manager Installation Method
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

#### &nbsp;&nbsp; Visual Studio CLI Package Manager Installation Method
_________________________________________________________________________
<br>

&nbsp;&nbsp; Open the built-in package manager console and type the command:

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

## &nbsp;&nbsp; Migrating the *Microsoft.Windows.SDK.Contracts* package from package-config to package-reference 

#### &nbsp;&nbsp; Go to this [link](https://www.thomasclaudiushuber.com/2019/04/26/calling-windows-10-apis-from-your-wpf-application/) and follow the steps in order to incorporate the SDK as a library in the project.


<br>
<br>
<br>
<br>
<br>

## &nbsp;&nbsp; Adding the in-proc (offline) speech recognition library

<br>
<br>

&nbsp;&nbsp;Go to the [Python official website](https://www.python.org/downloads/), download python and create a virtual environment where the Eva executable is located, by entering the command:<br>
&nbsp;&nbsp;***python -m venv [ PATH TO EVA EXECUTABLE ]***
<br/>
&nbsp;&nbsp;Alternatively, you can copy and paste the python installation contents into the directory where the Eva executable is located to create an
<br> 
&nbsp;&nbsp;OS independent and machine independent ***Python*** environment.

#### Example: ![Create venv](https://github.com/CSharpTeoMan911/Eva/assets/87245086/6e3a49ec-bf9a-4a49-85d1-352ff99ed5be)

<br>
<br>

In order to ensure that pip is enabled in the virtual environment enter the command:<br>***[ PATH TO EVA EXECUTABLE ]\python.exe -m ensurepip***

#### Example: ![Ensure pip](https://github.com/CSharpTeoMan911/Eva/assets/87245086/0c0e1fcc-6a47-49af-89a6-020290716556) 

<br>
<br>

Afterwards, move the ***python.exe*** executable file from the ***Scripts*** directory, to where the ***Eva.exe*** application executable is located.

![Eva_Capture741208606](https://github.com/CSharpTeoMan911/Eva/assets/87245086/e1efc1fc-6ed3-42e2-bd95-c7a948d6d7cb)

<br>
<br>

&nbsp;&nbsp;Go to the ***Debug*** or ***Release*** folder, where ***Eva*** executable is located and copy the ***main.py*** file there.<br>
&nbsp;&nbsp;The ***main.py*** file is located in the ***Eva 5.0*** directory, the directory where the application's solution is located. <br> 

<br>

![Eva_Capture592554815](https://github.com/CSharpTeoMan911/Eva/assets/87245086/0c92c8f3-7092-4673-b8bd-4a6a4e5460d6)

<br>

![Eva_Capture1258316176](https://github.com/CSharpTeoMan911/Eva/assets/87245086/c179d4e8-f0a7-449e-a7b0-4ce0bc621bdf)

<br> 
<br>
<br>

&nbsp;&nbsp;Install **Vosk** and **Pyaudio** in the Python virtual environment where the Eva executable is located, by opening CMD or PowerShell and typing:

<br> 
<br>

&nbsp;&nbsp; ***[ PATH TO EVA EXECUTABLE ] \python.exe -m pip install vosk***<br>
&nbsp;&nbsp; ***[ PATH TO EVA EXECUTABLE ] \python.exe -m pip install pyaudio*** 

<br> 
<br>

&nbsp;&nbsp;Example: 

<br>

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

### &nbsp;&nbsp; Installing the Vosk speech recognition engine model

&nbsp;&nbsp;Once the library is installed, go to the [Vosk](https://alphacephei.com/vosk/models) official website and download the ***[vosk-model-small-en-us-0.15](https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip)*** speech recognition engine model and add it where the Eva &nbsp;&nbsp;executable file is located.

<br>

![Eva_Capture1311663163](https://github.com/CSharpTeoMan911/Eva/assets/87245086/19ee7e21-30f7-4f9e-9951-7798eb13377e)

<br>

![Eva_Capture1175456382](https://github.com/CSharpTeoMan911/Eva/assets/87245086/e693074f-5b2c-41e2-b8ba-ddc7b7fbd905)

<br>
<br>
<br>

## &nbsp;&nbsp; Adding the sound resources for the application
_______________________________


<br>

&nbsp;&nbsp;Go to the [Releases](https://github.com/CSharpTeoMan911/Eva/releases) page and download the ***Sounds.zip*** file. Extract the zip file and move the ***Sounds*** directory in the directory where the ***Eva*** executable is located.

<br>

![Eva_Capture281529047](https://github.com/CSharpTeoMan911/Eva/assets/87245086/8c1ff48a-9ec6-4e3f-91e8-668f8eb10acc)

<br>

![Eva_Capture335191320](https://github.com/CSharpTeoMan911/Eva/assets/87245086/01d6f52e-1128-4112-8107-86a95ab0228c)

<br>

![Eva_Capture970380513](https://github.com/CSharpTeoMan911/Eva/assets/87245086/80b609cb-6dbd-4915-b0a6-c0a61fa76c60)

<br>

![Eva_Capture1674926438](https://github.com/CSharpTeoMan911/Eva/assets/87245086/054e4c22-07a1-4e65-a322-07ef90fda114)

<br>
 
![Eva_Capture1821748297](https://github.com/CSharpTeoMan911/Eva/assets/87245086/252945f1-42f7-4625-a44f-72d84db68293)

<br>
<br>
<br>

## &nbsp;&nbsp; Adding the image resources for the application
_______________________________


<br>

&nbsp;&nbsp;Go to the [Releases](https://github.com/CSharpTeoMan911/Eva/releases) page and download the ***Images.zip*** file. Extract the zip file and move the ***Images*** directory in the directory where the ***Eva*** executable is located.

<br>

![Eva_Capture447475209](https://github.com/CSharpTeoMan911/Eva/assets/87245086/192f4a05-163d-4095-a2f5-def8ff8b34ae)

<br>

![Eva_Capture273583526](https://github.com/CSharpTeoMan911/Eva/assets/87245086/5ccaf68d-1f1f-4ef8-ae0d-44858c9ac59d)

<br>

![Eva_Capture1101880893](https://github.com/CSharpTeoMan911/Eva/assets/87245086/4226f0c4-f9f5-43f9-a5a4-a45092055d41)

<br>

![Eva_Capture2101393811](https://github.com/CSharpTeoMan911/Eva/assets/87245086/d0e79449-b8fd-4635-bb12-d7c571bee6e8)

<br>
 
![Eva_Capture693063564](https://github.com/CSharpTeoMan911/Eva/assets/87245086/082ba220-5586-4b28-959b-16e60b23184d)

<br>
<br>
<br>



##  &nbsp;&nbsp; Adding installer projects to Visual Studio
_______________________________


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

