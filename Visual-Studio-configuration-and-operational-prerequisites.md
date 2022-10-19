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

##  &nbsp;&nbsp; Adding the sound effects to the specific build chosen

<br>
<br>

![2022-10-19 (1)](https://user-images.githubusercontent.com/87245086/196771048-bf83ab19-562b-42dc-91fa-e03635d09ec5.png)
![2022-10-19](https://user-images.githubusercontent.com/87245086/196771129-1ff19ae0-643c-4a34-a52c-7973c7e6bff0.png)

![2022-10-19 (2)](https://user-images.githubusercontent.com/87245086/196771069-657a2a8f-0f25-4f72-8f9d-0144876e962e.png)

![2022-10-19 (3)](https://user-images.githubusercontent.com/87245086/196771087-0e9080c5-437e-4f38-b084-211a6899541d.png)

![2022-10-19 (4)](https://user-images.githubusercontent.com/87245086/196771108-22366f1e-d89a-44d8-aa8e-13339e1aa538.png)
![2022-10-19 (5)](https://user-images.githubusercontent.com/87245086/196771114-e74677c3-fcb7-46e1-8448-c00b6db900cf.png)
![2022-10-19 (6)](https://user-images.githubusercontent.com/87245086/196771121-829dc1d5-812c-4849-b621-ad3caac8530f.png)

<br>
<br>

&nbsp;&nbsp; This must be done in order for the application to play the sound effects related to the operation 

<br>
<br>
<br>
<br>

