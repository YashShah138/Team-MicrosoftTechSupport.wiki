# PBL Review [Video Link](https://youtu.be/ASsK6VMMhAA)
# [Deployed Site](http://teammicrosofttechsupport.com/) http://teammicrosofttechsupport.com/

***


## Website Theme
* Site based around beaches/surfing
* SCSS theme extended from base to include ocean background with blue, black, and white colors for text
* Each page has something to do with beaches or activities at the beach: beach info, beach themed games, survey to find suitable beaches, map with beaches labeled, and beach review page
<img width="400" alt="Screen Shot 2022-02-27 at 4 10 38 PM" src="https://user-images.githubusercontent.com/89219514/155906074-814e9987-96a2-4633-99e9-ed5d67712ebf.png"> 
<img width="400" alt="Screen Shot 2022-02-27 at 4 11 24 PM" src="https://user-images.githubusercontent.com/89219514/155906112-2f1483ee-b686-4818-be21-abc5b43505da.png">
<img width="400" alt="Screen Shot 2022-02-27 at 4 13 21 PM" src="https://user-images.githubusercontent.com/89219514/155906192-9a3f27b4-968a-40f1-ab01-c7d288c609fb.png">

***

## Sassy/Bootstrap

We used scss to extend this background color to all pages

![image](https://user-images.githubusercontent.com/43688346/156104847-2609447f-8c85-4fe8-8fa4-452cf2adcf54.png)

![image](https://user-images.githubusercontent.com/43688346/156104860-cb2f1b64-2375-4bd6-a2cf-d3d99b548b5a.png)

![image](https://user-images.githubusercontent.com/43688346/156104880-e1fe940b-673b-44b9-a97a-b1c0d91d6e4a.png)

### Commits:
* [Creating CSS using sassy CSS bootstrap](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/8e548dcd9da52630c4fc5af7f4e19fba9737ba23#diff-6a447ed51bfc5f30079c381810b36066950762753e74b829e92a939ea1bc9b3d)
<img width="500" alt="Screen Shot 2022-02-27 at 4 16 09 PM" src="https://user-images.githubusercontent.com/89219514/155906281-72358e72-757a-4f3e-aafb-749aaf75b407.png">
<img width="600" alt="Screen Shot 2022-02-27 at 4 17 11 PM" src="https://user-images.githubusercontent.com/89219514/155906321-a890f7cd-34f6-4242-8ba5-ec3084ce97d9.png"> <img width="223" alt="Screen Shot 2022-02-27 at 4 18 34 PM" src="https://user-images.githubusercontent.com/89219514/155906373-0cffa8ab-86d5-4ccb-bb15-a7a5d806a5cb.png">

***

## Blueprint Demonstration
* Created Blueprint structures to organize our roots and urls
* Different python files for beach pages, game pages, and about pages
* registered blueprint and imported to main.py for urls to work
### Commits:
* [about pages and games organized with BP](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/6c4b4ec1185856633c31cc89835ea0dd049e96ba)
* [beach pages organized into BP](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/dc81af871dcee0e3055eb8234b36ddb92351db8e)
* [navbar fix for BP update](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/e5cfa1e031611131a9cc373eadf869499732eb21)
<img width="193" alt="Screen Shot 2022-02-27 at 4 31 54 PM" src="https://user-images.githubusercontent.com/89219514/155906883-c7a27f0a-0a91-45c1-b58f-f0e3ca024530.png">
<img width="385" alt="Screen Shot 2022-02-27 at 4 32 12 PM" src="https://user-images.githubusercontent.com/89219514/155906896-b0b3132a-c71f-4b3e-9516-27f5e3171c08.png">
<img width="633" alt="Screen Shot 2022-02-27 at 4 32 28 PM" src="https://user-images.githubusercontent.com/89219514/155906909-90d7e916-1083-4b62-ac57-9f76353e5976.png">

***

## CRUD Async Operation (Demonstrated in [Runtime Video](https://github.com/YashShah138/Team-MicrosoftTechSupport/wiki/PBL-FINAL-OVERVIEW/_edit#pbl-review-video-link-not-linked-yet-still-need-to-make-video))
* Uses the Javascript FETCH API to ask (request) an output (response) when calling the database to display data
* Fetch occurs asynchronously which doesn't require a page reload to update
* can happen in the background while other processes are running
* Fetch code will run when some "promise", usually when obtaining some returned piece of data, is satisfied
### Async Code Commit:
* [added new async py files](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/77642717993a5ac8cb599736efd9c5d4f9a4ebdd)
* [changed main.py and model py files for async](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/fc788ec5546560ad380e9354f3e185351f3e3575)
* [added navbar async link and updated db](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/3ce56987b4a45416d3830c4cc515b5c0bcb70932)
* [fixed create feature for async](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/1f3cdeeed464387481fc704a12120593281e733b)

***

## PBL Features + Commits and Algorithms
### Features and Commits:
* [Custom Website Search Bar](https://github.com/YashShah138/Team-MicrosoftTechSupport/issues/55)
* [Interactive Homepage Map](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/2bb4be567045b392dbd776ad220bd2717bc31d70#diff-8f553c7c3268349d99165e9e345506899460498c1b48f1205368cabd068f800e)
----------------
* [Beach Information Pages (Del Mar Beach Example)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/templates/assignments/Beaches/DelMarBeach.html)
> * [Tidal API Integrated in Each Beach Page](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/56951014e7a50b32ec7e6b1caf3256eb110d4f44)
> * [API Error Message for Debugging](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/03d2dd1c5afb61b9990af5d0152baa546530c407)
----------------
* [Beach Word Scramble Game](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/05e8716818d0378055c603afb6f1b66d0e156c1a)
----------------
* [Beach Finder Survey](https://github.com/YashShah138/Team-MicrosoftTechSupport/commits/main/templates/assignments/Survey.html)
> * [Initial Commit](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/07bfdb5d08e160b82f20f6fae1ea680ba7033e89)
> * [Survey Backend](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/bea38c02b4e7f1cc577109447ac2a386f717bfc6)
> * [Added Points System](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/6f620a3556c9c2431cda7b6748fbda6e70057e4f)
> * [Bug Fixes](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/33353f502326be65b961be12fb828d8ad012cfce)
----------------
* [Beach Themed Wordle Game](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/templates/assignments/wordle.html)
> * [Initial Commit](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/dd4009c4ac98f5ce082855252f4d692fa4e74ce5)
> * [JS HTML Backend Frontend](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/6f753ee5cd927348b6b1328eb95a22814bbde9f3)
----------------
* [Beach Reviews Page (using database and async)](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/crudy/templates/crud/crud_async.html)
> * [aysnc integration](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/77642717993a5ac8cb599736efd9c5d4f9a4ebdd)
> * [bug fixes](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/fc788ec5546560ad380e9354f3e185351f3e3575)
> * [added navbar async link and updated db](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/3ce56987b4a45416d3830c4cc515b5c0bcb70932)
> * [fixed create feature for async](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/1f3cdeeed464387481fc704a12120593281e733b)
----------------
* [Beach Memory Game](https://github.com/YashShah138/Team-MicrosoftTechSupport/blob/main/templates/assignments/Beaches/jaypbl.html)
> * [initial commit](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/478bf5cfed9f2607002c473c7ef95d84cb62dda0)
> * [progress commit](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/7c55622094bb8e344e4835a4b492e050e016786c)
> * [Shuffling Function](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/63543508981e8ec50f3e50f0968273dfcb50dfe7)
> * [Added Iteration and Lists](https://github.com/YashShah138/Team-MicrosoftTechSupport/commit/11d02e34b791733eb855701545bf4bd95316a038)
----------------