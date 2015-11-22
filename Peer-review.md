###Peer review - 5 points

https://github.com/vladislavivanistsev/SuperCap    
                 
## Code review
Pull the code from the source code repository, build it and analyze the source code. List found bugs, design issues, antipatterns, inefficient code, etc.                 

### Code design, patterns and efficiency
Code is well written and structured following the conventions of modern web design. We would however like to give some suggestions about code separation and efficiency.

* The content in main.html could be separated into different html files: sidemenu.html, main.html, modal.html. This would reduce the size of main.html drastically.
* /js/controllers/models.js contains defineRepresentation function/constructor, which is written twice. It should be possible to add it into a single function. Something like this(not tested):

function newFunction(obj) {
  var all = this.getAllAtoms();
  var hetatm = this.removeSolvents(this.getHetatms(all));
  ...
}

anion.defineRepresentation = function () {newFunction(this)};
cation.defineRepresentation = function () {newFunction(this)};

This way you might have to return the object in the newFunction().
It would cut the length of your code in half.

### UI, bugs
UI is easy to learn and follow. "How to use this app" modal definitely is a big plus.
* For clarity, Anion and Cation labels should be added on top of the dropdown boxes, respectively. And models beneath them. Or double the amount of labels(add labels above dropdown boxes as well).
* Right/left sides of the slider are not aligned with sliders.
      [ E   --slider--  *value* ]
The left side(E) and right side *value* of the slider are not aligned with slider bars. Sliders have too big caps between each other while leaving the caps between both sides smaller than those between the sliders.
* .white-background in styles.css is never used.

## Installation test 
From the source code, get the application up and running in your environment. Describe the problems you faced and propose solutions to ease the installation.        

### Problems and solutions                                               
* Deployment wiki (https://github.com/vladislavivanistsev/SuperCap/wiki/_Deployment) has specific instructions how to install the application.               
* Deployment instructions are based on using a Netbeans IDE with HTML5 support, but that is not necessarily needed to deploy the application. It would be good to also have simpler instructions, for example:
    1. Clone the repository.
    2. Install NodeJS.
    3. Download dependencies (open a new command prompt, navigate to the project folder using cd     C:\absolute\path\to\project\supercap and type "npm install" and wait for dependencies to be downloaded)
    4. Run the application (in the project folder run "node server.js").                           
    5. The application is now running on localhost:3000.                                       
* It should not be written, that the project is one IDE specific (needs one specific IDE), if there is no clear  (written) reason why it should. But using one IDE as an example makes installation process cleared for those who are new to software development.
                       

## Acceptance test - requirements are tested via live server
### FR 1:
This functional requirement is completed. I like the idea that the introductory text opens in an overlay, and that it is divided into a block that gives a fast and clear overview of the application in the form of questions and a block that contains more specific information, in case reader should be interested in that. 
 
### FR 2:
i) User can enter CAS number to input. I tried to insert the following CAS values in the format presented in wikipedia (https://en.wikipedia.org/wiki/List_of_CAS_numbers_by_chemical_compound) to https://peaceful-scrubland-7377.herokuapp.com/#/ and https://supercap.herokuapp.com/#/:

12042-68-1

18624-44-7

1312-45-4             

7782-42-5

but the application didn't do anything. It is said that the anion and the cation should be chosen automatically by the system when the user has entered a CAS number into a CAS number text box, but after entering the CAS number, no automatic choosing took place. I presume it's still work in progress or it expects the CAS number is some other format. If the latter holds true, maybe it would be a good idea to specify the expected format in the placeholder? 

ii) There is no clear understanding if the CAS number is valid, so it is difficult to test if the number is correct and exists in database. How would user know if the CAS number is in the database?                                                                   

iii) Has this requirement changed? Currently the system supports the selection of anion and cation from the dropdown list, but not the type-in with autocomplete.

iv) works nicely

### FR 3:
This requirement seems to be 100% completed. Also, rotating and zooming-in are functional. These are great features, very nice job. If you have time, I would recommend imposing a lower and upper limit to zoom-in and zoom-out, because currently it disappears to nothing, if I zoom-in and out too much.

### FR 4:
i) done

ii) I guess it does work, because, for example there isn't data about 'FEP - gold - BMIm', but it still draws a graph based on some values. 

iii) 5-minutes mock works. You say the mock will be replaced with actual functionality. Does it mean that it will show the seconds or minutes that have passed till the calculation process started? Is the application usable while the calculation takes place?

iv) done

v) seems to be fully functional

vi) done

vii) done. The sliders are not in parallel with their corresponding values and names and they “slide over” the sliding area (in Firefox), but that's a minor GUI issue to be resolved at the end.
[Slider image](https://docs.google.com/document/d/1Wm9h-kOEKAV2o7am4joegbgFwv_Xb3g4BjW4maR3Ypg/edit)

viii) works really nicely. I'm not sure if this situation can happen, but if there are parameters that don't affect the graph, then maybe you can disable them. It's just a suggestion, though. 

ix) done

### FR 5:
Currently nothing happens when I click on the Export button while I have at least one input set present. I'm sure it's work in progress. 

### FR 6:
After choosing the suitable anion, cation, CAS and electrode, I was able to click on the Print button which launched pop-up for printing. Unfortunately I was not able to print the page since there was no printer. Though live server did not provide the functionality of downloading the generated pdf file (which is printer friendly format) in printing pop-up, the locally installed application did. 

All-in-all your team seems to be doing really well. You have stuck to the functional requirements, in the sense that there are no additional features in the application that have not been described in the functional requirements. The subject matters seems to be of value to its target group, it looks like you have put in a lot of effort to the project and there's no doubt that you as a highly motivated team will fix the small issues related to Export and CAS values by deadline. 


 



          

                                                          
