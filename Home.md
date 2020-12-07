# Technical Requirements Document

FX Text Analyzer

Professor Dhrgam Al Kafaf (client)

Student Mike Hodges(programmer)

December 8, 2020

***
## Project Name:

Final Project | Word Occurrences

## Key Stake Holder:

Professor Dhrgam Al Kafaf (client)

Student Mike Hodges(programmer)

## Timeline:
Two Months 
## GitHub:
https://github.com/lbulletproof/FX_Text_Analyzer
## Java Docs:
https://lbulletproof.github.io/TextAnalyzer/
## Wiki:
https://github.com/lbulletproof/TextAnalyzer/wiki
## Project Description:
A "word occurrences" application with a GUI that has some basic interactivity with the user. The project has used GUI guidelines and practices so that the GUI is clean and usable. A database has been created to store the words to use in an SQL query temporarily. The query results are used to create a word and word count list. The word frequencies of all words in the file are sorted by the most frequently used words. The output is sets of pairs, each pair containing a word and how many times it occurred in the file. A graph is used to display the results. Testing has been performed on the "word occurrences" applications in the form of Unit testing on the word occurrences class.  
The developer has gone beyond the client's expectations in several areas. The user can count the word occurrence of any web document. The user can select any portion of the chosen document to count. The Application is well documented, including a Wiki page and the required java docs and git hub repository.  And lastly, the word occurrences are displayed in a chart.
## SDLC Model Used:
Big Bang Model
## Features:
* 	Console application to be run in eclipse.
* 	The Application allows users to select any URL to count word occurrence.
* 	The Application allows users to select the section of the webpage to count.
* 	The Application supports JDBC. 
* 	The word frequencies are then able to be displayed in a chart.
* 	Junit Test.  
* 	Published Java Docs
* 	Wiki Page

## Technology used: 
*	Eclipse IDE
*	Java
*	JavaFX FXML
*	JavaFX.  WebView
*	JavaFX   BarChart
*	Java Junit
*	MySQL
*	MySQL Workbench
*	Git Hub
*	Wiki
*	Java Docs


## Process:

1.)	Bufferedreader to convert the website to a string

2.)	Remove all data before the h1 tag and after the final `</p>` tag in the string

3.)	Convert string to list

4.)	Remove any HTML tags, whitespace character, non-word character from string

5.)	Add data to the database.

6.)	Use SQL to count word occurrence and to convert hash map. 

7.)	Display words and occurrences in a graph.

8.)	Extensive JUnit tests. 

## Program output:
The entry point for the Application prompts users for a URL to be used to count the words. The user is provided a prompt to select the word to be counted from the web page. Once the words are selected, the Select Text Button appears, and the user is then prompted to click it. The user reviews the selection and can then proceed to Graph Data to view the chart or start over by selecting the Select URL button. The words selected are counted and graphed. The user has the option of viewing content-sensitive help at any point or hiding it. Finally, there is a simple About Page.

## Database:
SQL Stored Procedures:

CREATE DEFINER=`root`@`localhost` PROCEDURE `deleteAllWord`()
BEGIN
SET SQL_SAFE_UPDATES = 0;
DELETE FROM word ;
SET SQL_SAFE_UPDATES = 1;
END

CREATE DEFINER=`root`@`localhost` PROCEDURE `insert word`(IN word varchar(40))
BEGIN
INSERT INTO word (`word`) VALUES (word);
END

CREATE DEFINER=`root`@`localhost` PROCEDURE `wordCount`()
BEGIN
select word, count(word) as cnt from word group by word order by cnt desc limit 20; 
END
 

## Testing:
Junit Test  

@DisplayName - is used to declare a custom display name for the annotated test class or test method. (JUnit 5, n.d.)

@RepeatedTest is used to signal that the annotated method is a test template method that should be repeated a specified number of times with a configurable display name. (JUnit 5, n.d.)

@ParameterizedTest is used to signal that the annotated method is a parameterized test method. (JUnit 5, n.d.)

@ValueSource is an Arguments Source which provides access to an array of literal values of primitive types. (JUnit 5, n.d.)

## Juint output:
I did a lot of repetitive tests. During my research, I found many exciting JUnit tests. I look forward to adding JUnit testing to my projects as I move ahead. I have one function that covert and counts word occurrences from HTML to a hash map of value pairs. The key is the word, and the value is how many times the terms occurred. I ran many tests on this method in a short time. One of the best features of the JUnit test is that it is fast.


  
References

JUnit 5. (n.d.). Retrieved from https://junit.org/junit5/docs/5.0.1/api/org/junit/jupiter/api/RepeatedTest.html



