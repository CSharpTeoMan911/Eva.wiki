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

### &nbsp;&nbsp; Installing the [*Microsoft.Windows.SDK.Contracts*](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts/10.0.25145-preview) package

<br>
<br>

#### &nbsp;&nbsp; NuGet Package Manager Installation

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

<br>
<br>

#### Go to this [link](https://www.thomasclaudiushuber.com/2019/04/26/calling-windows-10-apis-from-your-wpf-application/) and follow the steps

<br>
<br>
<br>
<br>

## &nbsp;&nbsp; Adding the in-proc (offline) native C# speech recognition library (Windows only)

<br>
<br>

&nbsp;&nbsp; Right click on the *References* section in the *Solution Explorer* and select <br>
&nbsp;&nbsp; *Add Reference*. After this, select *Assemblies* and type *System.Speech* in <br>
&nbsp;&nbsp; the search textbox. Select the *System.Speech* dll and then press ok. <br>

<br>
<br>


![2022-06-24 (19)](https://user-images.githubusercontent.com/87245086/175556327-84164e0d-61d4-4c54-98c6-374a23251e3b.png)

<br>
<br>

![2022-06-24 (20)](https://user-images.githubusercontent.com/87245086/175556340-8dd02e50-fba4-461b-b347-cefb946bcbf6.png)

<br>
<br>

![2022-06-24 (21)](https://user-images.githubusercontent.com/87245086/175556347-67ee8c8a-72f8-428a-bccd-c12d7e3df896.png)

<br>
<br>


![2022-06-24 (22)](https://user-images.githubusercontent.com/87245086/175556383-47bba173-1839-4da3-8c80-03ef7490f645.png)


<br>
<br>

![2022-06-24 (23)](https://user-images.githubusercontent.com/87245086/175556394-c16ca8a7-6793-46e1-ae71-3603dbb3e7c2.png)


<br>
<br>

![2022-06-24 (24)](https://user-images.githubusercontent.com/87245086/175556410-8edb19bf-34cd-4836-a9e7-0a818a34bb4e.png)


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

#### &nbsp;&nbsp; [Viusal Studio 2015-2019](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects)

#### &nbsp;&nbsp; [Viusal Studio 2015-2019](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects)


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

<br>
<br>
<br>
<br>

![Eva_Capture450735734](https://user-images.githubusercontent.com/87245086/203410030-363c1735-9068-4891-9777-4115de29900d.jpg)
![Eva_Capture1153563928](https://user-images.githubusercontent.com/87245086/203409265-cf967289-dc86-4626-8e19-324be46009c1.jpg)
![Eva_Capture192825185](https://user-images.githubusercontent.com/87245086/203409540-f4f10909-5e51-4753-a7f2-dd99b8c67a82.jpg)


<br>
<br>

### &nbsp;&nbsp; Download the above shown sound files from the repository's main page and add them in the Debug or Release folders respectively.

<br>
<br>
<br>
<br>

