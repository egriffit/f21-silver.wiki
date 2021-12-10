Author: Jacob Conner
# Create Advice 
The expert advice form is used to create advice and provide a supporting source that is then stored and retrieved through the [Expert Advice API](3.145.42.35:7000/api-docs/). The advice form is shown below. 
![Advice Form](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/Advice%20Form.png)
This form consists of a dropdown to select the type of advice, which can be either advice related to "Gaining Strength", "Building Muscle", "Losing weight" or "Safety" information. The actual advice is provided through the advice text box and then lastly all advice must have a source which is selected through an autocomplete text field as shown in the figure below. 
![Advice Form Dropdown](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/Advice%20Form%20Source%20Dropdown.png)
The advice type, advice and source id fields must be filled out or the advice form will not add the advice to the Advice API and an error will be displayed as shown below. 
![Advice Form Error](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/Advice%20Form%20Fail.png)
If the advice already exists in the database, the form will provide an error message advising the advice cannot be added since it already exists. 
![Advice Already Exists](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/advice%20already%20exists.png)
If the advice does not exist and the advice type, advice and source id fields are filled then a success message is displayed below the form as shown in the figure below. 
![Advice Form Success](https://github.com/egriffit/f21-silver/blob/main/documentation/images/expertform/Advice%20Form%20Success.png)