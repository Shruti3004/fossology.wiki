# Week 9 Report

* No fallback condition is there if no upload is selected in move or copy.
    * Added the condition for move upload and copy upload.
    * Added the spinner in buttons.
* Added the browsing of uploads with folders. Closes [#131](https://github.com/fossology/FOSSologyUI/issues/131).
* Added the pagination in search page. Since new api exposed the pages and limit param so that was updated in search page.
* Added the pages for browseUploads:
    * Software Heritage
    * License Browser
    * File Browser
    * Copyright
    * ECC
* Added the browse Uploads separate header.
* The ui is shifting down whenever the snackbar is appearing which leads to bad user experience.
    * Added the styling for keeping the snackbar fixed.
    * Fixed all the pages.
    * Shifted snackbar code inside main container to remove the flicker effect.
* Added pagination in `/search` request. Closes [#1](https://github.com/Shruti3004/FOSSology-REST-API/issues/1).
    * Added the page and limit as header in `searchController.php`
    * Updated the maxperpage in `search-helper.php`
    * Returned the total number of pages in search result.
    * Updated the `openapi.yaml` with the mentioned changes.
* Fixed the version in `openapi.yaml` closes [#10](https://github.com/Shruti3004/FOSSology-REST-API/pull/11).

### Screenshots
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/128187564-1c29e313-2c1c-41a0-a4f1-8bdc73341a26.png">
</p>

![Screenshot from 2021-08-06 15-07-44](https://user-images.githubusercontent.com/56133783/128491058-506ad676-2f77-416e-998a-d4c60bf29433.png)

![Screenshot from 2021-08-06 15-07-35](https://user-images.githubusercontent.com/56133783/128491067-9e36f5bb-4762-4944-9929-0a4c64e18563.png)

![Screenshot from 2021-08-06 15-07-31](https://user-images.githubusercontent.com/56133783/128491069-8a8a5016-35d5-486a-abda-69acf2868b9a.png)

![Screenshot from 2021-08-06 15-07-28](https://user-images.githubusercontent.com/56133783/128491072-3227385b-efec-4eef-bdf8-15bc67993241.png)

![Screenshot from 2021-08-06 15-07-24](https://user-images.githubusercontent.com/56133783/128491074-f77ae03e-a042-43bf-acb7-daaa3018e5dc.png)

![Screenshot from 2021-08-06 23-13-34](https://user-images.githubusercontent.com/56133783/128551720-89d3398b-c1c6-4030-87d0-5db6666faf26.png)

![Screenshot from 2021-08-06 23-12-18](https://user-images.githubusercontent.com/56133783/128551727-abb7ac31-0604-4156-b768-2bb804e784f8.png)

![Screenshot from 2021-07-29 16-34-22](https://user-images.githubusercontent.com/56133783/127481398-64cc9e36-fc34-409b-8e23-67c9de66d12f.png)

![Screenshot from 2021-07-29 16-35-42](https://user-images.githubusercontent.com/56133783/127481592-2b7c3908-b21d-48c3-b4de-a222bb6f06dd.png)

![Screenshot from 2021-07-29 16-35-29](https://user-images.githubusercontent.com/56133783/127481598-99496b13-a769-442a-95d4-7bb8460e3ec5.png)


### Contributions

* [fix(uplods-move-copy): added the fallback condition](https://github.com/fossology/FOSSologyUI/pull/133)
* [feat(browse): added the browsing of uploads with folders](https://github.com/fossology/FOSSologyUI/pull/136/commits/9136e849cc07357d450ed57fb19a640b629668ab)
* [fix(browse): fixed the ui and recursive call](https://github.com/fossology/FOSSologyUI/pull/136/commits/1a1b96e202c35037b1d479c875677ecae90c2ebe)
* [feat(search): added the pagination in search page](https://github.com/fossology/FOSSologyUI/pull/137)
* [feat(browseUploads): added the header and pages](https://github.com/fossology/FOSSologyUI/pull/139/commits/09881cedffd835335692a1c2b392c9eda6bb97f9)
* [feat(header): added header for browse uploads](https://github.com/fossology/FOSSologyUI/pull/139/commits/24e76019c8e156850a61e019ac2ef5f191319a6f)
* [fix(style): fixed the styling of header](https://github.com/fossology/FOSSologyUI/pull/139/commits/2e6a49456e57420e4e23a016f58d5d0755c41adf)
* [fix(ui): fixed the snackbar now ui not shifting](https://github.com/fossology/FOSSologyUI/pull/144)
* [feat(rest): added the pagination in search request](https://github.com/Shruti3004/FOSSology-REST-API/pull/9)
* [fix(version): fixed the version in openapi.yaml](https://github.com/Shruti3004/FOSSology-REST-API/pull/11)