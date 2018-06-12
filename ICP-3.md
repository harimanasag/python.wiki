### Name: Hari Manasa Ganganagunta
### Student ID: 16258790
### Class ID: 6


***


Source code link : https://github.com/harimanasag/python/tree/master/ICP3/source

**Objective 1**                                                                        
Write a Python program to get the sentence from the user and then count the frequency of each word in it using dictionary. The words as keys should be in sorted manner in dictionary. Display it.

**Features**                                                                  
The program has a string as input and words are stores in dictionary format and the frequency of words are calculated.

**Code along with the output**
![](https://github.com/harimanasag/python/blob/master/ICP3/documentation/program1a.JPG)

**Objective 2**                                                                        
Use sets to count the number of vowels in a string (vowels in English are a, e, i, o, u)

**Features**                                                                  
The program has a string as input and a function to count vowels and a variable set as ("aeiouAEIOU").

**Code along with the output**
![](https://github.com/harimanasag/python/blob/master/ICP3/documentation/program1b.JPG)

**Objective 3**                                                                              
Write a simple  program  that parse a Wiki  page mentioned  below  and follow  the instructions: https://en.wikipedia.org/wiki/List_of_state_and_union_territory_capitals_in_India                                         
Print out the title of the page.                                                                
Find all the links in the page (‘a’ tag).                                                               
Find All td and th print them out

**Features**
Importing libraries, A variable to put link, Parse the source  code  using the Beautiful  Soup  library  and save the parsed code  in a variable and perform respective objectives.

**Installation of requests and bs4:**
File -> settings -> Project Interpreter -> click on + sign below the settings symbol as shown below.

![](https://github.com/harimanasag/python/blob/master/ICP3/documentation/settings.JPG)

Search for bs4 and requests individually and click on install package.                                     

![](https://github.com/harimanasag/python/blob/master/ICP3/documentation/requests.JPG)

![](https://github.com/harimanasag/python/blob/master/ICP3/documentation/bs4.JPG)

**Print out the title of the page**                                                            
In program, we used soup variable to parse the BeautifulSoup. To print the title of the page predefined methods are used which is **soup.title.string**

![](https://github.com/harimanasag/python/blob/master/ICP3/documentation/program2%20title.JPG)



