# Week 7 Report

* Blank screen is coming on [https://fossology.github.io/FOSSologyUI/](https://fossology.github.io/FOSSologyUI/), added the public url to the `deploy.yml`.
* Created the `.env` file from `.env.sample` for the deployment.
* Added the route basename so that later it can also serve on `localhost/react`.
* Added the auth variables needed for login mechanism in env.
* Fixed the invalid errors in all the pages, due to airbnb style we have converted the error message to new Error class and which was giving invalid errors on the bad requests.
* Added the active class to nav-items and changed the dropdown item colour to the theme primary colour instead of bootstrap primary colour.
    * Added the secondary colour to the theme.js for the darker shade of active element.
    * Added the styling in the globalStyle.js for the hover, focus and dropdown.
    * Added the location for the paths in header component.
* Added the `import-parse` property in .eslintrc to resolve the parsing errors.
* Fixed the groups api function by removing credentials which is defined in sendRequest.
* Vcs page was getting broken on making the request.  Closes [#111](https://github.com/fossology/FOSSologyUI/issues/111).
    * Changed the promise rejection parameter.
    * Changd the retries left property in sendrequest.
    * Returned the function if retries are greater than 0.
* Added the React helmet dependency which also has MIT license.
* Created the helper component for the customize title on all the pages.
* Updated all the titles of pages.
* Fixed the names of api and services functions.

### Screenshots
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/125724587-399716ea-2d6a-4448-b2c9-a2656631358c.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/126125540-fd1b0ec2-f2af-487f-82f1-e8c8bf00266b.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/126125546-689e72c1-7823-47a5-9eb7-97a91f7f7994.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/127323097-209ffcb7-1286-48aa-ac2a-cb4f6666bc77.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/127323423-64742b39-7052-4ffc-ac96-6428b0a89605.png">
    <img src="https://user-images.githubusercontent.com/56133783/127323428-94d3b557-cc1a-4525-a4a7-6e7d45ec2461.png">
    <img src="https://user-images.githubusercontent.com/56133783/127323553-97ef4c6c-5216-49a6-b8e9-74c89f4dc33c.png">
    <img src="https://user-images.githubusercontent.com/56133783/127324394-43d8f91a-8231-4689-a3e1-dbebeb717e0a.png">
    <img src="https://user-images.githubusercontent.com/56133783/127324399-9ff9a16e-3ad4-4fd2-95d5-e484679ea583.png">
    <img src="https://user-images.githubusercontent.com/56133783/127324402-abced1e4-deee-49c1-b636-4a6b60a673b9.png">
    <img src="https://user-images.githubusercontent.com/56133783/127324450-08e7846d-73ad-4303-963d-8175550c3f93.png">
</p>

### Contributions

* [fix(gh-pages): added the public url](https://github.com/fossology/FOSSologyUI/pull/102/commits/497e59c189d6d20722ffa9baecbb547994b3a1fb)
* [feat(env): added the env variables for gh-pages](https://github.com/fossology/FOSSologyUI/pull/102/commits/767da3b32950cf45284fdc243ac8bfd2d7f4f35b)
* [fix(base-directory): fixed the base directory of all the pages](https://github.com/fossology/FOSSologyUI/pull/102/commits/421b122457e4630159ff5102f1f6b29bee2fd3cd)
* [feat(env): added the auth variables in env](https://github.com/fossology/FOSSologyUI/pull/106)
* [fix(errors): fixed the invalid errors](https://github.com/fossology/FOSSologyUI/pull/110)
* [feat(active-navbar): added the active class to nav items](https://github.com/fossology/FOSSologyUI/pull/114/commits/d76e86c60df684765c22d3f82e363b9c6f5f2657)
* [fix(test): update snapshot to for active nav item](https://github.com/fossology/FOSSologyUI/pull/114/commits/314b8eb03e509f78db8e667138d3dbe6ea9e157c)
* [feat(navbar): added hover and active styling](https://github.com/fossology/FOSSologyUI/pull/114/commits/8e0ec6171782c1b8f6cf11c6b299bdfd4685b6d7)
* [fix(groups): fixed the groups api function](https://github.com/fossology/FOSSologyUI/pull/114/commits/328318c38d2f090d15660fe75b2f4d71bdc195ee)
* [feat(react-helmet): added the react helmet dependency](https://github.com/fossology/FOSSologyUI/pull/118/commits/64ffcf1e5762fd45196563d4e28e3f52eaddc7f9)
* [feat(component): added the Title component](https://github.com/fossology/FOSSologyUI/pull/118/commits/cd0eb7a65ec9552e905ffa7283c730e4979414ec)
* [feat(title): Added the customize title to every page](https://github.com/fossology/FOSSologyUI/pull/118/commits/798474e35601f594fa4fdf23b909811d600c323b)
* [feat(title): added the title for create license](https://github.com/fossology/FOSSologyUI/pull/118/commits/feec5732160e4da642c8196706d77236d2915976)
* [fix(api): sanitize the names of api functions](https://github.com/fossology/FOSSologyUI/pull/119)