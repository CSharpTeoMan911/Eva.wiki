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

#### Installing the [*Microsoft.Windows.SDK.Contracts*](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts/10.0.25145-preview) package
<br>

Right click on the *References* section in the *Solution Explorer* and select *Manage NuGet Packages*. After the *NuGet Pakage Manager* is open, write in the *Browse* section *Microsoft.Windows.SDK.Contracts* and select the package. After this, click install.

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

#### Visual Studio CLI Package Manager Installation Method
_________________________________________________________________________
<br>

Open the built-in package manager console and type the command:

##### [ &nbsp; COMMAND : &nbsp; ] &nbsp;&nbsp;&nbsp; Install-Package Microsoft.Windows.SDK.Contracts -Version 10.0.25145-preview   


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

## Migrating the *Microsoft.Windows.SDK.Contracts* package from package-config to package-reference 

#### Go to this [link](https://www.thomasclaudiushuber.com/2019/04/26/calling-windows-10-apis-from-your-wpf-application/) and follow the steps in order to incorporate the SDK as a library in the project.


<br>
<br>
<br>
<br>
<br>

## Adding the Python dependencies to Eva

<br>
<br>

Go to the **Eva Releases** page and download the **python 3.12** zip file. 

![Eva_Capture2104888635](https://github.com/user-attachments/assets/31b0f0b8-729a-479a-bf0e-bfa6fe64747d)

Afterwards, decompress the directory and move/copy the contents of the directory in the directory where the Eva executable is located (Debug folder / Release folder).

![Eva 1](https://github.com/user-attachments/assets/72e92c53-2183-4a40-a257-a7aff7df16dd)


<br> 
<br> 
<br> 
<br>
<br>
<br>

### Installing the Vosk speech recognition engine model

Once the library is installed, go to the [Acephei](https://alphacephei.com/vosk/models) official models repository and download the ***vosk-model-en-us-daanzu-20200905*** speech recognition engine model and create two copies, named **model 1** and **model 2**. Afterwards add them inside the directory where the Eva executable file is located (Debug folder / Release folder).

<br>

![Eva_Capture1786202528](https://github.com/user-attachments/assets/dd2876d0-0e29-42e2-b747-fc9dfb422b57)

<br>

![Eva_Capture956076633](https://github.com/user-attachments/assets/d1ae3935-1de0-46d4-a53d-df7780ac8cfc)

<br>

Afterwards, download the configuration files **mfcc.conf** and **model.conf** from the Releases page on the Eva repository.

<br>
<br>

![Eva 1](https://github.com/user-attachments/assets/9e798f85-7f56-4c05-a66f-c546edfe35db)

<br>
<br>

![Eva_Capture387719035](https://github.com/CSharpTeoMan911/Eva/assets/87245086/26f50947-b62e-4106-b1c9-f80f3cea9f31)

<br>
<br>

Then replace the **mfcc.conf** and **model.conf** files from the speech recognition model folder with the ones downloaded from the **Release** page.

<br>
<br>

![Eva_Capture695964151](https://github.com/CSharpTeoMan911/Eva/assets/87245086/d79281f2-ea8c-4f04-86fc-8f5bd2be3283)

<br>
<br>

![Eva_Capture1551474641](https://github.com/CSharpTeoMan911/Eva/assets/87245086/13039c64-eebf-4b71-96ff-e65a54f7459a)


<br>
<br>

![Eva_Capture583740975](https://github.com/CSharpTeoMan911/Eva/assets/87245086/23bf31c3-ec38-44dd-902b-19f47d55b2ee)


<br>
<br>

Afterwards, download the **main.py** file from the Releases page on the Eva repository, and move it inside the directory where the Eva executable is located (Debug folder / Release folder).

<br>
<br>

![Eva_Capture2000817558](https://github.com/user-attachments/assets/5607ebdb-2f62-44ff-9126-293eeb245b84)

<br>
<br>

![Eva 2](https://github.com/user-attachments/assets/fc36b582-7c3d-44ce-8de7-7d96cf3b6848)

<br>
<br>
<br>
<br>

##  Adding the sound resources for the application
_______________________________


<br>

Go to the [Releases](https://github.com/CSharpTeoMan911/Eva/releases) page and download the ***Sounds.zip*** file. Extract the zip file and move the ***Sounds*** directory in the directory where the ***Eva*** executable is located (Debug folder / Release folder).

<br>

![Eva_Capture1782268941](https://github.com/user-attachments/assets/10c87d40-27a5-442b-b730-a142836b887a)

<br>

![Screenshot 2024-11-20 121040](https://github.com/user-attachments/assets/ba367bad-b5f5-429b-bd73-225edee833d2)

<br>
<br>
<br>


##  Adding installer projects to Visual Studio
_______________________________

The Visual Studio Installer Projects extension must be installed in order to create installers that allow users to download and install the project on any computer.

<br>
<br>
<br>

### Extension Download Links
________________________________________

#### [Viusal Studio 2017-2019](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects)

#### [Viusal Studio 2022](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects)

<br>
<br>
<br>

### Installer Projects Tutorial
_______________________________

#### [Viusal Studio Installer Projects Tutorial](https://youtu.be/fehVTLNQorQ)


<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

