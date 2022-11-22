
### Natural Language Processing
____________________________________

<br>

Eva uses natural language processing in two ways, and these are speech recognition and contextual command and content extraction. Both the SAPI and the Online Speech Recognition engines use natural language processing in order to extract the words from any audio medium, and these are built into both of the engines. 

<br>

The contextual command and content extraction natural language processing engine is built into the application in order for Eva to understand the commands given by the user and their content. The application's natural language processing engine is doing this by following some steps. First it is doing some tokenization in order to understand what process it has to execute and what extra parameters must be extracted from the input, in order to satify the process. This is done by analysing the input and by searching for some keywords that have to be at a certain index within the sentence. For example, if the command given is "open chrome", because the word open is the first word, the natural language processing engine categorised the command as a process in which a certain application is opened. If the command given is "search leopard 1 tank blueprint on google", because the first word is search, the tokenisation is pointing to the parameter related to web search. If the tokenization did not match the sentence with any parameter, than no process will be executed. 

<br>

A second tokenisation is performed, after the process type had been identified. When the process type had been identified, accordingly with the process type patern, if any secondary parameters are required by the process type, these will be extracted accordingly. For example, if the command "search black shoes of amazon" had been entered, the patern of this command is "search [ CONTENT ] on [ WEB APPLICATION ]". This means that the natural language processing engine has to search for a web application and for the content to be searched on that web application. Then accordingly to the process patern, the natural language processing engine knows that the web application keyword is between the words "search" and "on", and it knows that the content to be searched on the web application is every word after the word "on".

<br>


![Eva current definitive NLP Model](https://user-images.githubusercontent.com/87245086/201433713-d06bc37a-69a2-4f7c-b8f6-838bd5bce1f0.png)


<br>

#### Natural Language Processing Engine Time Complexities
__________________________________________________________

<br>

![Natural Language Processing Time Complexities](https://user-images.githubusercontent.com/87245086/201435692-28cf26df-b884-42c2-9f88-e07ab35d011b.png)

<br>

The time complexity of the natural language processing engine is in O(n) in the worst case scenario and O(n - ( n - ci )) in the best case scenario, where "ci" stands for current index where the engine could not match the input with any patern related to any process.

<br>
<br>
<br>
