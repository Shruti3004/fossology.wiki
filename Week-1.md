# Week 1 Report

* Created wireframes of different colour schemes.
* Had discussions on wireframes.
* Finalized the wireframes.
* Decided the libraries to be used.
* Finalized the architecture of the codebase.
* Created a pull request for the basic folder structure.

# Folder Structure
|-- public <br>
|-- src  
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- api //  lists all the API functions <br>
        |-- plugins.js<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- assets // contains all static assets like images<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- [+] images<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- [+] fonts<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- components // shared elements that can be used by all the pages<br>
         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- Header<br>
         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- Footer<br>
         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- [+]<br>
         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- Widgets<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- [+] Buttons<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- [+] tests<br>
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- index.js<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- constants // list of all the constants like endpoints<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- endpoints.js<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- pages // the actual pages to be displayed<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- services // defines all the API services<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- styles // all the CSS styling files<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- App.js<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-- index.js // entrypoint<br>
|-- package.json
