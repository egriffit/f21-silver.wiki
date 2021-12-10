Author: Jacob Conner
# Create Source
In order to add a new source to the Expert Advice form, the Add Source button must be clicked on the Advice form to display the Create Source form. The Create Source button is shown to the right of the Source field in the figure below. 
![Advice Form](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/Advice%20Form.png)
The source form consists of a drop down to specify the type of source we are adding. Sources can be either articles, books or websites. Then a series of input fields are shown below including, the title (for a book, chapter or webpage), the year, authors, journal, volume, issue, book title, publisher, publisher location, editors and webpage. The Create Source form is shown below. 
![Source Form](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/Source%20Form.png)
At a minimum, a source requires a source type, a title or a book title. If a source type and title or book title is not filled out when the submit button is pushed, then an error message will be displayed. 
[https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/source%20form%20empty.png](Empty Source Form)
If a source already exists in the API, then an error message will be displayed advising the source already exists when the submit button is pushed. 
![Source exists](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/source%20form%20exists.png)
if the source type, title or book title fields are filled out and the source does not exist in the API then the source will be successfully added to the Advice API. 
![Source Success](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/source%20form%20success.png)