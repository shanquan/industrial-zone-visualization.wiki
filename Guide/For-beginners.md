# For beginners

[From Vue official guide](https://vuejs.org/v2/guide/index.html)
> The official guide assumes intermediate level knowledge of HTML, CSS, and JavaScript. If you are totally new to frontend development, it might not be the best idea to jump right into a framework as your first step - grasp the basics then come back! Prior experience with other frameworks helps, but is not required.

## Learning Resources
- ### Basic HTML, CSS, and JavaScript
  - [HTML,CSS,JS](https://www.w3schools.com/)
  - [HTML,CSS,JS (Chinese)](https://www.runoob.com/)
- ### Vue/Vue Router/Vuex/ElementUI/Axios/chartjs
  - [Official](https://cn.vuejs.org/)
  - [ElementUI](https://element.eleme.cn/#/zh-CN)
  - [axios](https://github.com/axios/axios)
  - [chartjs](https://www.chartjs.org/)
  - [vue-chartjs](https://vue-chartjs.org/)
- ### Cordova
  - [Apache Cordova](https://cordova.apache.org/)

## Add One Page
1. Firstly add the page information in `router.js`,create your Companent.vue in `views` directory, just like normal vue project
2. Secondly add menu config in `mobileList` or `menuList` of file `main.js`.It's designed that `mobileList` contains all the mobile pages, `menuList` contains all the web pages, Adding page config in both of them will make the page available for both mobile and web platform.
3. Notice that the `hybridPda` project use `cordova-plugin-nativeview` to load native android activities.
  
## Tasks
- Add one page for both web and mobile, just like page stockAdust
- Add some logic and api for the page(requirements will be ready soon).
- Add a table for page mainBoms, fetch data for it.
- build a cordova app(challenging task)

## Todo
- `.http` definition optimization and supplement
- Rest Client plugin project development for api tests and export to swagger yaml