# Week 4 Report

* Added the separate button widget related to our theme and replaced the react-bootstrap button with our custom component.
* Fix the login button style.
* Added the InputContainer in the widget for all the types which can be reusable by all the components.
* Added the search page.
* Added the Upload File page for which created the reusable components of `IgnoreScm`, `AccessLevel`, `Optional Analysis` and `Upload Reuse` which can be reused by the other uploads page of server, vcs and url.
* On creating the upload, we are simultaneously doing three processes, creating the upload and checking that it got unpacked or not, and scheduling the analysis.
* Created the custom component for Alert and Tooltip.
* Replaced the login alert with the custom component.
* Added the prototype for the browse page.

### Detailed Explanation
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123315540-76f48f80-d549-11eb-89fb-b9de19681913.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123590391-31b1b580-d808-11eb-87c9-89a78101cea3.png"/>
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123590396-337b7900-d808-11eb-9603-1c9dfa5e933b.png"/>
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123789262-9cdbb480-d8fa-11eb-86c8-7239d67a139c.png"/>
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123789269-9ea57800-d8fa-11eb-8467-e37771df51e8.png"/>
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123789272-9fd6a500-d8fa-11eb-983a-8866db231943.png"/>
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/123719231-a5060680-d89e-11eb-9d1f-192c4f378467.png"/>
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/124053248-82f6ba80-da3d-11eb-96fc-dfbf50953dc6.png"/>
</p>

#### Contributions

* [feat(widget): added the Button widget and fixed the login button](https://github.com/fossology/FOSSologyUI/pull/33)
* [feat(search): added the search page](https://github.com/fossology/FOSSologyUI/pull/34)
* [feat(upload): added the upload file page](https://github.com/fossology/FOSSologyUI/pull/46)
* [feat(analysis): added the analysis request](https://github.com/fossology/FOSSologyUI/pull/46)
* [Widgets for the helper messages to improve the UX](https://github.com/fossology/FOSSologyUI/issues/44)
* [feat(ui): added the custom component for alert and tooltip](https://github.com/fossology/FOSSologyUI/pull/47)
* [feat(browse): Added the prototype for the uploads page](https://github.com/fossology/FOSSologyUI/pull/53)