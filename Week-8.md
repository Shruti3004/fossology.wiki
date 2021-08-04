# Week 8 Report

* Added the create new license page for candidate.
    * Added the endpoint and route for createCandidateLicense in constant folder.
    * Created the function for it in services and api.
    * Shifted the listing of license page in organize/license folder.
* Fixed the groups error which leads to logout the user again and again.
* Added the upload server page and the required state variables for it.
*Currently, upload from server api is unavailable.*
* Code is getting broken if no upload is selected to delete. Added the error checks in deleteUploads.
* Fixed the analysis options in vcs. Added the defaultAgentsList function instead of hard coded analysis options.
* Fixed the user experience for uploads page since uploads page are longer than one page so on clicking the upload button user have to manually scroll to see the snackbar that whether the file is uploaded or not and for the first time user it may be bit confusing.
* Created the separate repository for [fossology rest apis](https://github.com/Shruti3004/FOSSology-REST-API).
* Added the open pull requests of rest api in the new repository. Added prs are: [#2064](https://github.com/fossology/fossology/pull/2064) and [#2038](https://github.com/fossology/fossology/pull/2038)
* Opened the issues for required rest apis.
    * Pagination feature request in the Search api.
    * Single request for the upload and analysis.
    * Edit request for the Uploads.
    * Upload from URL api has missing dependencies.
    * Jobs api is not giving complete data.

### Screenshots
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/126429220-ea86ad7e-df61-4775-aa42-c55b21aeb6b4.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/126443158-120ba668-10ea-4476-b03b-1090389e3580.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/126432699-978e92d0-9d4a-4b20-a306-f05f147fc399.png">
</p>
<p align="center">
   <img src="https://user-images.githubusercontent.com/56133783/127238707-3df081bc-aa68-4107-95e8-c6db0b7b81d9.png">
</p>

### Contributions

* [feat(license): added the candidate new license page](https://github.com/fossology/FOSSologyUI/pull/120/commits/7478f68434eac3639f0acec28ee422020781aae9)
* [fix(ui): fixed the ui changes in create candidate license page](https://github.com/fossology/FOSSologyUI/pull/120/commits/2fc264eb9a6929c454af03c03ea97b05d496316a)
* [fix(groups): fixed the logout error](https://github.com/fossology/FOSSologyUI/pull/120/commits/006c011f8d45f91007f26c78a1916d732cd4664f)
* [feat(upload-server): added the upload server page](https://github.com/fossology/FOSSologyUI/pull/121)
* [feat(refactor): refactored the codebase](https://github.com/fossology/FOSSologyUI/pull/123)
* [fix(errors): Added the error checks in deleteUploads](https://github.com/fossology/FOSSologyUI/pull/126)
* [fix(vcs): fixed the analysis of scanData](https://github.com/fossology/FOSSologyUI/pull/127)
* [fix(ux): fixed the ux of upload pages](https://github.com/fossology/FOSSologyUI/pull/132)
* [REST API: Pagination feature in the Search request](https://github.com/Shruti3004/FOSSology-REST-API/issues/1)
* [REST API: Created the single request for the upload and analysis](https://github.com/Shruti3004/FOSSology-REST-API/issues/2)
* [REST API: Edit request for the Uploads](https://github.com/Shruti3004/FOSSology-REST-API/issues/3)
* [REST API: Upload from URL](https://github.com/Shruti3004/FOSSology-REST-API/issues/4)
* [REST API: jobs api is not giving complete data](https://github.com/Shruti3004/FOSSology-REST-API/issues/5)