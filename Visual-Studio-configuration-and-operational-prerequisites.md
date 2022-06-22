# Visual Studio configuration and operational prerequisites

<br>
<br>
<br>
<br>

## &nbsp; &nbsp; Operational prerequisites

<br>
<br>

&nbsp; &nbsp; In order to make Eva operational in Visual Studio 2019/2022 you need to follow the <br> &nbsp; &nbsp; below mentioned steps:

<br>
<br>
<br>

### Step 1: Install the [*Microsoft.Windows.SDK.Contracts*](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts) package in the Visual Studio project.

<br>
<br>

&nbsp; &nbsp; The installation of the *Microsoft.Windows.SDK.Contracts* package is done to import Universal Windows Platforms libraries <br> 
&nbsp; &nbsp; into the Eva application project. The Eva application is done in the [*WPF(Windows Presentation Foundation) framework*](https://docs.microsoft.com/en-us/dotnet/desktop/wpf/overview/?view=netdesktop-6.0). The <br>
&nbsp; &nbsp; following architecture was chosen because, UWP cannot interact with the operating system directly because it is using <br>
&nbsp; &nbsp; sandboxing, but it has a library that is interacting with the Windows 10 / 11 operating systems online-speech-recognition <br>
&nbsp; &nbsp; engine.

<br>
<br>

&nbsp; &nbsp; In order to install the the *Microsoft.Windows.SDK.Contracts* package through the built-in package-manager of the IDE, <br>
&nbsp; &nbsp; open the package-manager console and type the command -> &nbsp; &nbsp; &nbsp; &nbsp;  *Install-Package Microsoft.Windows.SDK.Contracts*

<br>
<br>

![2022-06-22 (3)](https://user-images.githubusercontent.com/87245086/175073228-e6d4b686-f38a-4f5e-8f1b-919f4427a6fc.png)

<br>
<br>


![2022-06-22 (4)](https://user-images.githubusercontent.com/87245086/175073334-7d6104df-a918-44e6-80a2-922fa86c7260.png)


<br>
<br>
<br>
<br>


&nbsp; &nbsp; In order to install the the *Microsoft.Windows.SDK.Contracts* package through the built-in package-manager of the IDE with GUI, <br>
&nbsp; &nbsp; *NuGet Package Manager*, right click on the *References* section of the solution and select *Manage NuGet Packages*.

<br>
<br>

![2022-06-22 (5)](https://user-images.githubusercontent.com/87245086/175074456-34b16963-365f-42c2-95a2-ec9061620191.png)

<br>
<br>

![2022-06-22 (6)](https://user-images.githubusercontent.com/87245086/175074498-05a062bf-23e1-4d99-8029-1130fc1948e3.png)

<br>
<br>

![2022-06-22 (7)](https://user-images.githubusercontent.com/87245086/175074518-f1aa6036-7563-4219-ae30-17b7aace9af0.png)


<br>
<br>

&nbsp; &nbsp; Then press the *Browse* section and type in the search bar *Microsoft.Windows.SDK.Contracts*. After this, <br>
&nbsp; &nbsp; click on result for *Microsoft.Windows.SDK.Contracts* and then select install from the right sub-menu.

<br>
<br>


![2022-06-22 (8)](https://user-images.githubusercontent.com/87245086/175075356-8ec09803-19e2-42af-bf28-5dc6e75dfa66.png)

<br>
<br>


![2022-06-22 (9)](https://user-images.githubusercontent.com/87245086/175075392-74359309-2888-470f-b565-cba40c22228c.png)



<br>
<br>
<br>
<br>
<br>
<br>

### Step 2: Migrate the *Microsoft.Windows.SDK.Contracts* [*package-configuration to the project's package-reference*](https://www.thomasclaudiushuber.com/2019/04/26/calling-windows-10-apis-from-your-wpf-application/)

&nbsp; &nbsp; Follow all the steps in the link and migrate all-the packages that will be displayed to the package-reference. 

<br>
<br>
<br>

### Step 3: Add the native Windows only C# library [*System.Speech*](https://docs.microsoft.com/en-us/dotnet/api/system.speech.recognition.speechrecognitionengine?view=netframework-4.8) to *References*

<br>
<br>

&nbsp; &nbsp; This library is used by the application's wake word speech recognition engine. 

<br>
<br>

&nbsp; &nbsp; In order to add it, go to the *References* section of the solution menu, right click and select <br>
&nbsp; &nbsp; add reference. The reference manager window will open and then select the *Assemblies* section. <br>
&nbsp; &nbsp; After this, type in the search box, *System.Speech*. Press the checkbox next to the assembly and <br>
&nbsp; &nbsp; then press *ok*.

<br>
<br>

![2022-06-22 (10)](https://user-images.githubusercontent.com/87245086/175082584-5d0bf93a-fca1-4633-9d63-09bc8a9fab07.png)

<br>
<br>

![2022-06-22 (11)](https://user-images.githubusercontent.com/87245086/175082626-6a827e6b-0eba-43fd-8b69-f348e775795a.png)


<br>
<br>

![2022-06-22 (12)](https://user-images.githubusercontent.com/87245086/175082639-994aa174-5e00-405e-8cf5-2a399026b8c5.png)

<br>
<br>

![2022-06-22 (13)](https://user-images.githubusercontent.com/87245086/175082668-5c025f1b-5f89-4188-b9d9-4116b4258206.png)


<br>
<br>

![2022-06-22 (14)](https://user-images.githubusercontent.com/87245086/175082688-7ac2b7e6-26d5-44f2-9ca4-b127de892e46.png)


<br>
<br>

![2022-06-22 (17)](https://user-images.githubusercontent.com/87245086/175082899-7125e79a-42bd-4f30-971b-3a1da386d1e5.png)

<br>
<br>

![2022-06-22 (18)](https://user-images.githubusercontent.com/87245086/175082918-c4d73a72-4bc9-44b2-a0d4-82d9c5175402.png)


<br>
<br>


![2022-06-22 (19)](https://user-images.githubusercontent.com/87245086/175082949-9dd8cf07-857a-4048-9f44-cb93fe926dbc.png)

<br>
<br>


### Step 4: Install the [*Newtonsoft.Json*](https://www.nuget.org/packages/Newtonsoft.Json) package in the Visual Studio project.

&nbsp; &nbsp; Follow the procedures mentioned in *Step 1* to install this package.


<br>
<br>
<br>
<br>
<br>
<br>


## &nbsp; &nbsp; [ ! ! ! NOTE ! ! ! ] 

<br>
<br>

&nbsp; &nbsp; You must have the .NET version of the compiler within your PC's OS or/and IDE at <br>
&nbsp; &nbsp; the minimum version v4.8.





