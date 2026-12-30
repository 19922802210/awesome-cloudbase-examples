[中文](./README.md) | English

# Hands-On Introduction to CloudBase #
If you want to build a complete project quickly and for free, mini program CloudBase may be the best choice. Mini program CloudBase mainly uses front-end development knowledge.

## Register a WeChat Mini Program ##
Registering a mini program is very easy: open the mini program registration page, fill in your personal information as required, verify your email address and phone number, and scan the QR code to link your WeChat account. It takes only about 3 minutes.

**Registration page:** [Mini program registration page](https://mp.weixin.qq.com/wxopen/waregister?action=step1)

>When registering a mini program, you can't use an email address that has already been used to register a WeChat Official Account or a WeChat Open Platform account; that is, you need to use a different email address.

After you register successfully, you are automatically logged in to the mini program's admin console. If you accidentally close the admin page, you can also log in from the mini program admin login page.

**Admin console:** [Mini program admin login page](https://mp.weixin.qq.com/cgi-bin/home?t=home/index&lang=zh_CN)

>Mini programs and WeChat Official Accounts use the same login page, which redirects you based on the email address you registered with.

After entering the mini program's admin console, click **开发** ("Development") in the left menu to open the settings page, then click **开发设置** ("Development Settings"). Under 开发者ID ("Developer ID"), you can see the **AppID(小程序ID)** ("AppID (Mini Program ID)"), which we'll need in a moment.

>Note that the mini program ID (AppID) is not the email address or user name you registered with; you need to look it up in the admin console.

## Essential Tools and CloudBase Documentation ##
Download the version for your computer's operating system, and be sure to choose the stable version (Stable Build) of DevTools.

**DevTools:** [Mini program DevTools download link](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)

As with learning any kind of programming, the official technical documentation is the reference most worth reading. For now, just **spend about five minutes** getting a rough idea of how the documentation is organized; it's not too late to read it **after you finish our tutorial steps**.

**Technical documentation:** [CloudBase official documentation](https://developers.weixin.qq.com/miniprogram/dev/wxcloud/basis/getting-started.html)

Because mini program CloudBase keeps adding features and is updated very frequently, make sure your DevTools is the latest version (otherwise you'll get lots of strange errors). For example, if you downloaded it before, update it to the latest version first.

## Try the CloudBase Template Mini Program ##
After installing DevTools, scan the QR code with WeChat to log in to DevTools, then use DevTools to create a new mini program project:

-  **项目名称 ("Project Name"):** Fill in anything you like;
目录 ("Directory"): You can first create an empty folder on your computer and then select it;

- **AppID:** The AppID(小程序ID) ("AppID (Mini Program ID)") we found earlier (you can also select the AppID from the drop-down list)

- **开发模式** ("Development Mode") is 小程序 ("Mini Program") (the default),

- For **后端服务** ("Backend Service"), choose 小程序·云开发 ("Mini Program · CloudBase")

- After you click **新建** ("New") to confirm, you can see the **云开发QuickStart** ("CloudBase QuickStart") mini program in the DevTools simulator and its source code in the editor.


Next, click the 预览 ("Preview") icon in the DevTools toolbar. A QR code pops up; scan it with WeChat to see the mini program on your phone.

>If you didn't log in to DevTools with WeChat, or your WeChat account is not a developer of this mini program, you can't preview it.

Use the mini program on your phone (or in the simulator): tap every button in it and see what happens. You'll find that many places show “调用失败” ("Call failed") and similar messages. This is perfectly normal; next, we'll go through a series of steps to get the mini program working without errors.

## Activate the CloudBase Service ##
Click the “**云开发**” ("CloudBase") icon in WeChat DevTools and click “**开通**” ("Activate") in the pop-up. After you agree to the terms, the **创建环境** ("Create Environment") dialog appears. It asks you to enter the **环境名称** ("Environment Name") and **环境ID** ("Environment ID"), along with the current basic environment quota for CloudBase (the basic quota is free and is plenty for your needs).

After filling in the dialog as prompted, click 创建 ("Create") to initialize the environment. When the environment has been initialized, the CloudBase console opens automatically, and your CloudBase service is activated. Spend **about two minutes** getting familiar with the CloudBase console interface.
![CloudBase console interface](https://hackwork-1251009918.cos.ap-shanghai.myqcloud.com/posts/tcb/WechatIMG87.png)

### Find the CloudBase Environment ID ###

Click the **设置** ("Settings") icon in the CloudBase console window, and find the **环境名称** ("Environment Name") and **环境ID** ("Environment ID") on the **环境变量** ("Environment Variables") tab.

After the CloudBase service is activated, you can see your environment name in the cloudfunctions folder name in the mini program source code. If the cloudfunctions folder name shows “**未指定环境**” ("No environment specified") instead of the environment name, right-click the folder, choose “**更多设置**” ("More Settings"), then click the small “**设置**” ("Settings") icon, select the environment and confirm.

### Specify the Mini Program's CloudBase Environment ###

In DevTools, open app.js in the source code folder **miniprogram** and find the following code:
```javascript
wx.cloud.init({
  // 此处请填入环境 ID, 环境 ID 可打开云控制台查看
  env: 'my-env-id',
  traceUser: true,
})
在env: 'my-env-id'处改成你的环境ID，如env: 'your-env-id'
```

## Download Nodejs ##
**NodeJS** is a runtime environment for running JavaScript on the server, and the server environment that CloudBase uses is NodeJS. **npm** is the Node package manager; with npm, we can easily install the dependency packages that CloudBase needs.

**Download link:** [Nodejs download link](http://nodejs.cn/download/)

Download the NodeJS installer for your computer's operating system and install it (***don't change the installation directory during installation; ignore everything else and just click next to install***). Open your computer's terminal (**cmd Command Prompt** on Windows, **Terminal** on Mac), then type the code below line by line, pressing Enter to run each line:
```shell
node --version
npm --version
```
If it shows v10.15.0 and 6.10.0 (your version numbers may differ), your Nodejs environment has been installed successfully.

>Be careful when learning to program: don't get a single letter, word or punctuation mark wrong. Note that when typing the commands above, there is a space after node and npm.

### Deploy and Upload Cloud Functions ###
The **cloudfuntions** folder icon has a little cloud on it, which means this is the **cloud function root directory**. Expand cloudfunctions and you can see folders such as login and openapi inside; these are the **cloud function directories**.

Right-click one of the cloud function directories, for example login, and choose **在终端中打开** ("Open in Terminal") from the context menu. When the terminal opens, type the following code and press Enter to run it:
```shell
npm install
```
>If you see “npm不是内部或外部命令” ("npm is not recognized as an internal or external command"), close the terminal started by WeChat DevTools and open a new terminal window instead. In it, enter `cd /D 你的云函数目录` (cd /D + your cloud function directory) to go to the cloud function directory, for example `cd /D C:\download\tcb-project\cloudfunctions\login` to go to the login cloud function directory, and then run the `npm install` command.

This downloads the cloud function's dependency modules. When the download finishes, right-click the login cloud function directory again and click “**创建并部署：所有文件**” ("Create and Deploy: All Files"). This uploads the local cloud function to the cloud; after the upload succeeds, the login cloud function directory icon turns into a little cloud.

Click the “**云开发**” ("CloudBase") icon in the DevTools toolbar to open the **CloudBase console**. In the CloudBase console, click the **云函数** ("Cloud Functions") icon, and you can see the “login” cloud function we uploaded in the cloud function list.

Next, follow the same process to deploy and upload **all the other cloud functions** (such as openapi), that is:

- Right-click the cloud function directory, choose 在终端中打开 ("Open in Terminal"), and enter the `npm install` command to download the dependency files;
- Then right-click the cloud function directory again and click “**创建并部署：所有文件**” ("Create and Deploy: All Files")

## Preview and Try the Mini Program ##
Once all the cloud functions have been deployed and uploaded, we can try the mini program again in the simulator and on the phone (you need to click the 预览 ("Preview") icon again and scan the QR code).

### Tap to Get the openid ###

The openid is the unique identifier of a mini program user; that is, every mini program user has a unique openid. Tap “点击获取openid” ("Tap to get openid"). If the 用户管理指引 ("User Management Guide") page shows “用户id获取成功” ("User ID obtained successfully") and a string of letters and numbers, your login cloud function has been deployed and uploaded successfully. **If getting the openid fails, you need to fix the deployment and upload of the login cloud function before you can continue with the steps below**.

### Upload an Image ###

In the simulator or on your phone, tap the 上传图片 ("Upload Image") button of the **云开发QuickStart** ("CloudBase QuickStart") mini program, then choose an image and open it. If the 文件存储指引 ("File Storage Guide") page shows that the upload succeeded, along with the file path and a thumbnail of the image, your image has been uploaded to the CloudBase server.

Click the **存储** ("Storage") icon in the CloudBase console to go to the storage management page and see the image you uploaded. Click the image name to see some information about it, such as the file size, format, the uploader's OpenID, and the **存储位置** ("Storage Location"), **下载地址** ("Download URL") and **File ID**. Copy the **下载地址** ("Download URL") link, z paste the address into your browser, and you can see the image.

>Note that because the QuickStart mini program names every image uploaded with the “上传图片” ("Upload Image") button **my-image**, images of the same format overwrite each other. That is, no matter how many images of the same format you upload, you will only see the most recently updated one in the backend. Later we'll show you how to modify the code so that images are not overwritten.

>**Small task:** On the **storage management page**, create a new folder (that is, a new second-level directory), named for example “tcb”, and upload an image to that folder. Then click the name to view the image's storage location, download URL and FileID, and see how they differ from those of an image without a second-level directory.

### Try Cloud Call ###

Click the **预览** ("Preview") icon in DevTools again, then scan the QR code with WeChat on your phone. **On your phone**, tap 云调用 ("Cloud Call") in 云开发QuickStart ("CloudBase QuickStart"), and you can send **template messages** and **get the mini program code**.

>Template messages can only be previewed and tested in WeChat on your phone; you can't send template messages from WeChat DevTools

Tap **发送模板消息** ("Send Template Message"), and your WeChat will receive a service notification: a **购买成功** ("Purchase Successful") notification sent by your mini program. This is a WeChat template message. Many WeChat Official Accounts and mini programs have this kind of feature, and with mini program CloudBase we can also easily customize our own service notifications (we'll show you how later).

Tap **获取小程序码** ("Get Mini Program Code"). If it shows 调用失败 ("Call failed"), your **openapi cloud function** was not deployed successfully, and you need to deploy it successfully first. If the call succeeds, you get your mini program code, which is also saved to CloudBase storage.

## Create a New Cloud Function ##
Right-click the cloudfunctions cloud function root directory, choose **新建Node.js云函数** ("New Node.js Cloud Function") in the pop-up menu, then enter **sum** and press Enter to confirm. WeChat DevTools creates the **sum cloud function directory** locally (on your computer) and also creates the corresponding cloud function in the online environment.

Open **index.js** in the **sum cloud function directory** and add `sum:event.a+event.b`, to the return function, as shown below.
```javascript
  return {
    sum:event.a+event.b,
    event,
    openid: wxContext.OPENID,
    appid: wxContext.APPID,
    unionid: wxContext.UNIONID,
  }
 ``` 
>After adding it, remember to **save the code**. If a file change hasn't been saved, a small green dot appears on its tab. You can save with the keyboard shortcut Ctrl and S (pressed together) (Command and S on a Mac).

Following the method above for deploying and uploading cloud functions, right-click the sum cloud function directory, choose **在终端中打开** ("Open in Terminal"), and then enter the following code in the terminal that opens to download the dependencies (**this step isn't actually necessary, because the dependencies are already deployed in the cloud; it's only here to help you understand the process better**):
```shell
npm install
```
As before, after the dependencies are downloaded, right-click and choose “**创建并部署：所有文件**” ("Create and Deploy: All Files"). After uploading, in the simulator, tap **快速新建云函数** ("Quickly create a cloud function") in the 云开发QuickStart ("CloudBase QuickStart") mini program to go to the **云函数指引** ("Cloud Function Guide") page, and tap **测试云函数** ("Test Cloud Function") to output the result. If you see `“sum”:3` in the output, your sum function was called successfully.

>The displayed call result is much more complex than the expected output because the return function returns a lot of data, but as long as you see `“sum”:3`, the call succeeded.

## Operate the Database from the Frontend ##
Click the 云开发 ("CloudBase") icon in WeChat DevTools to open the CloudBase console, click the 数据库 ("Database") icon to go to the database management page, and click the + icon to the right of 集合名称 ("Collection Name") to create a data collection.

### Understanding the Cloud Database by Mapping It to Excel and MySQL ###

We can understand the CloudBase database by comparing it with Excel and MySQL (it's fine if you've never used MySQL before; just look at how it maps to Excel).

 Cloud database	| MySQL database	|Excel file
-|-|-
 database | database	|workbook
 collection	|table	|worksheet
 field	|column	 |each column of the data sheet
record/doc	|row	 |each row of the data sheet except the first row

### Create a books Collection ###

For example, let's now create a books collection (equivalent to creating an Excel sheet) to store information about the books in a library, such as this book:

Attribute | Value| Object
-|-|-
Book title (title)	|JavaScript: The Definitive Guide (6th Edition)|
Author (author) |	Flanagan (David Flanagan)| 
Standard book number (isbn)|	9787111376613 |
Publication info (publishInfo)	|Publisher (press)	|China Machine Press
Publication info (publishInfo)	 |Publication year (year)	|2012
Then select the collection and add a record to it (similar to filling in the first row of an Excel sheet, which holds the fields, and one row with the information about the book), adding these fields one after another:

- Field name: title, type: string, value: JavaScript: The Definitive Guide (6th Edition)
- Field name: author, type: string, value: Flanagan (David Flanagan)
- Field name: isbn, type: number, value: 9787111376613
- Field name: publishInfo, type: object
Then, under publishInfo (at the second level), add the field press, type string, value: China Machine Press; and year, type number, value: 2012
After you confirm, you can see the record on the database management page.

>Some people may be unfamiliar with data types. You can read the technical documentation, the official documentation on data types, or roughly think of data types as the data types of Excel cells.

In the DevTools editor, expand the **miniprogram** folder and open the **databaseGuide.js** file in **databaseGuide** under the **pages** file. Find `onAdd: function (){}`, `onQuery: function (){}`, `onCounterInc: function (){}`, `onCounterDec: function (){}` and `onRemove: function (){}`, select each of the green code blocks, and press the shortcut keys Ctrl and / together (Command and / on a Mac) to uncomment the code in bulk.

>`//` is the single-line comment of JavaScript, the front-end programming language. Code on a line with `// ` will not run; we use the shortcut to uncomment this code in bulk so that the whole block takes effect. The code is shown in green because of the syntax highlighting that WeChat DevTools applies to make the code clearer for us.

### Page Logic for Operating the Database from the Frontend ###
The functions above operate the database from the mini program's front-end page. In the DevTools simulator, tap 前端操作数据库 ("Operate the database from the frontend") in 云开发QuickStart ("CloudBase QuickStart"),

- In step 1 (marked on the 数据库指引 ("Database Guide") page), we get the user's openid; in other words, without the openid, you can't operate the database from the mini program's frontend
- In step 2, we need to create a counters collection on the database management page of the CloudBase console (no need to add data);
- In step 3, tap the “新增记录” ("Add Record") button on the page (the button is between items 4 and 5 on this page and isn't very noticeable). This calls the `onAdd` method and adds a record to the counters collection (wasn't adding records by hand earlier a lot of work?). We can go to the database management page of the CloudBase console to check whether the **counters** collection now has a record. Tap the 新增记录 ("Add Record") button a few more times and see what changes in the database. In other words, the mini program's front-end page added records to the database through the `onAdd` method.
- In step 4, tap the 查询记录 ("Query Records") button. This calls the `onQuery` method, and you can get the data we stored in the database in step 3 in the mini program
- In step 5, tap the counter buttons `+` and `-` to update the value of count. Tapping the + button calls the `onCounterInc` method, and tapping - calls the `onCounterDec` method. For example, tap the plus button until it reaches 7, then go to the database management page and look at the newest record (that is, the last one): its count has been updated from 1 to 7 (click the refresh button first). Then tap the - button until it reaches 5 and go back to the database management page to see what changes changes (click the refresh button first)
- In step 6, tap the 删除记录 ("Delete Record") button. This calls the `onRemove` method and deletes the newest record in the database (that is, the record from step 5).
Through this hands-on practice, we learned that `onAdd`, `onQuery`, `onCounterInc`, `onCounterDec` and `onRemove` in the **databaseGuide.js** file let the mini program's front-end page operate the database.

You can understand these functions by reading the **databaseGuide.js** file together with the database section of the CloudBase technical documentation.

- `onAdd`: adding a record to a collection with [Collection.add](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.add.html)
- `onQuery`: getting the collection data filtered by the query conditions with [Query.get](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.get.html)
- `onCounterInc`, `onCounterDec`: updating a collection record with [Document.update](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/document/Document.update.html)
- `onRemove`: deleting a collection record with [Document.remove](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/document/Document.remove.html)

>Understanding the logic of functions **by consulting the technical documentation** alongside hands-on examples is a very important way to learn programming. Every programming language involves a great many functions, modules, libraries and so on, more than any textbook or technical blog post can cover. Technical documentation is like a dictionary of these functions, and reading it often helps us advance our technical skills.

<br>
<br>

# CloudBase and AI #
Without knowing any back-end code, you can use CloudBase and Tencent's AI services for image recognition, face recognition, gesture recognition, speech recognition and more. Below, we'll use the face feature analysis and detection extension to implement face feature analysis (attractiveness score, age, gender, etc.), use cloud functions to add filters to photos, and use cloud storage and the database to generate an album.

## Install Git ##
**Download link:** [Git download link](https://git-scm.com/downloads)

Download the Git installer for your computer's operating system and install it (**don't change the installation directory during installation; ignore everything else and just click next to install**). Open your computer's terminal (**cmd Command Prompt** on Windows, **Terminal** on Mac), then type the code below line by line, pressing Enter to run each line:
```shell
git --version
```
If it shows something like git version 2.20.1 (your version may differ, which is fine), Git is installed.

## Activate and Deploy AI ##
### Log In to the Tencent Cloud Console ###

First, log in to the [Tencent Cloud console](https://cloud.tencent.com/login) with your mini program account: under **其他登录方式** ("Other login methods"), choose **微信公众号** ("WeChat Official Account"), then click **前往公众号授权** ("Go to Official Account authorization") and scan the QR code with your phone. An account selection page opens; select your mini program account and confirm.

**Tencent Cloud console:** [Tencent Cloud console](https://cloud.tencent.com/login)

>Mini programs, mini games, WeChat Official Accounts and so on all share the same account system, which is why you go to Official Account authorization here. Don't let the term "Official Account authorization" mislead you.

### Activate AI Face Feature Detection and Analysis ###

On your first visit, [activate the Tencent Cloud face detection service](https://console.cloud.tencent.com/aiface). After activation, you can view the usage overview of the Tencent Cloud face detection service.

## Download the Task Source Code ##
Create a new folder on your computer, for example AICamera, then open the terminal command line (**cmd Command Prompt** on Windows, **Terminal** on Mac) and first cd into that folder,

**Mac** For example, if you put the AICamera folder in your Mac's Downloads (downloads) folder, enter the command and then press Enter:
```shell
cd downloads/AICamera
```
**Windows** First find the path of the AICamera folder, for example C:\download\AICamera, then enter the command and press Enter:
```shell
cd /d C:\download\AICamera
```
>Usually the cd command is enough to change the path, but on some Windows computers the cd command alone can't switch to it, so you can use the `cd  /d ` command above. cd is short for change directory; here, `cd+空格+文件夹的路径` (cd + space + folder path) means entering that folder. Of course, you can also type cd and a space and then drag the folder into the terminal window with the mouse.

Then enter the following `git clone` command and press Enter to run it. This downloads the source code of the open-source project on Github into the AICamera folder:
```shell
git clone https://github.com/TencentCloudBase/tcb-Demo-AICamera.git
```
Open the **AICamera** folder you created earlier, and you can see the **tcb-Demo-AICamera** folder downloaded with Git. Inside that folder there are two folders: **init** (containing the project's complete code) and **intact** (the hands-on code for this event)

## Import the AI Project ##
In the DevTools toolbar, click **项目** ("Project") - **导入项目** ("Import Project"). The **项目名称** ("Project Name") can be anything, for example “AI Face Recognition”, and the project path is the **intact folder** inside tcb-Demo-AICamera in the AICamera folder you created earlier

>The init folder contains the complete code of this AI project. Once you complete the tasks in the “**Import the AI Project**” part, you can preview this mini program on your phone and have fun with it. However, please import the intact folder first; later we'll explain how the core functions are written.

### Create the Cloud Function Path ###

Open project.config.json with DevTools. This file is the configuration file of the current mini program project, and in it we can find the following code:
```javascript
//指定小程序源码的目录(需为相对路径)
"miniprogramRoot": "client/",
//指定存放云函数的目录（需为相对路径）
"cloudfunctionRoot": "cloud/functions/",
//看下配置的appid是不是你自己的，不是就需要修改一下哦
"appid": "your-appid",
```
You can see that the **miniprogramRoot** setting specifies **client** as the directory of the mini program source code, while the source code of our earlier 云开发QuickStart ("CloudBase QuickStart") mini program was in the miniprogram folder. So where the source code is located is controlled by the **miniprogramRoot setting**.

![Going through the AI project source code alongside the simulator](https://hackwork-1251009918.cos.ap-shanghai.myqcloud.com/posts/tcb/WechatIMG86.png)

In the **cloudfunctionRoot** setting, we can see that the cloud function directory is set to cloud/functions. The **cloud** folder in the root directory of the current mini program (that is, this mini program) contains the **functions** folder, which has a special small icon.

The **functions** folder contains the **tcbService-ai-detectFace** cloud function. Right-click the function directory to deploy the function to the cloud; when deploying, you can choose to deploy in the cloud and install dependencies, which automatically installs all the dependencies the function needs. Alternatively, if node_modules already exists locally and the dependencies have been installed, you can choose to fully deploy all files and use the locally installed dependencies.

If you can't find the **tcbService-ai-detectFace** cloud function in the **functions** folder, you can get it [here](./tcbService-ai-detectFace.zip).

### Change the Environment ID ###

Remember how to find your environment ID? Open app.js in the client folder, find the following code, and fill in your own environment ID.
```javascript
wx.cloud.init({
  traceUser: true,
  envId: "your-env-id"
});
```
### Add the pictures Collection ###

The AI mini program uses the database. Open the CloudBase console, create a new pictures collection on the database management page, and then **set the permissions of the pictures collection to 所有用户可读，仅创建者可读写 ("All users can read; only the creator can read and write")**.

## Understand the Mini Program's Page Logic ##
When we want to study a mini program's source code, we should first sort out its page logic, mainly the main functions of the pages in the client folder:

### index Page ###

This is the home page of the mini program. Open pages/index/index.wxml in the DevTools editor (**also pay attention to how the page looks in the simulator, and compare the two as you learn**), and you can see the login button, which gets the user's information. After a successful login, two buttons appear, 开始 ("Start") and 相册 ("Album"). Tapping 开始 ("Start") runs the start function and goes to the detect page; tapping 相册 ("Album") runs the history function and goes to the **history page**.

### detect Page ###

This is the face detection and analysis page (also a core feature page). Open pages/detect/index.wxml and you can see three buttons. When you tap a button, the function in its bindtap runs; we can find all of these functions in the pages/detect/index.js file.

- **上传人脸 ("Upload Face"):** Tapping the button runs the handleUploadTap function, which calls the uploadImage image upload function module;
- **开始识别 ("Start Recognition"):** Tapping the button runs the handleRecognizeTap function, which calls the tcbService-ai-detectFace face detection and analysis cloud function;
- **添加滤镜 ("Add Filter"):** Tapping the button runs the handleFilterTap function, which not only gets the photo data of the detect page but also goes to the filter page

### filter Page ###

This is the page for adding filters to photos (also a core feature page). Open pages/filter/index.wxml and you can see 4 buttons. Again, tapping a button runs the function in its bindtap, and these functions can also be found in the pages/filter/index.js file.

- **还原 ("Restore"):** Tapping the button runs the handleOriginTap function, which loads the original photo, so the photo is restored;
- **怀旧 ("Vintage"):** Tapping the button runs the handleOldTap function, which processes the photo's pixels to give it a vintage effect;
- **毛玻璃 ("Frosted Glass"):** Tapping the button runs the handleSmoothTap function, which processes the photo with Canvas;
- **裁剪 ("Crop"):** Tapping the button runs the handleClipTap function, which smart-crops the photo and goes to the **clip page** after a successful crop;
### clip Page ###

This page mainly displays the page after cropping and saves the cropped photo to the cloud. Open pages/clip/index.wxml and you can see a **保存云端** ("Save to Cloud") button. Tapping it runs the handleSaveTap function, which adds the FileID of the stored photo and the creation time to the **pictures** collection.

### history Page ###

This page mainly gets the photos in the **pictures** collection.

## The Cloud Function for Uploading Images ##
Open the pages/detect/index.js file in the DevTools editor. Line 2 contains this code:
```javascript
import { uploadImage } from "../../utils/index";
```
That is, it imports from **client/utils/index/index.js**: some shared code, uploadImage for uploading images, has been extracted into a separate js file as a module, and pages/detect/index.js imports this module. This is what we often call modularization.

>If you don't know much about JavaScript and the explanation of the code leaves you confused, that's fine. You don't need to understand much; you only need to understand the logic of importing modules and functions like this, and what the uploadImage module does.

Open **client/utils/index.js** in WeChat DevTools and copy and paste the code below at line 11. Once it's added, the 上传人脸 ("Upload Face") button works: tap 上传人脸 ("Upload Face"), choose a photo, and the photo is uploaded to cloud storage.
```javascript
wx.cloud.uploadFile({
    cloudPath,
    filePath: fileName,
    success: res => {
      resolve(res);
    },
    fail: () => {
      wx.hideLoading();
      reject();
    }
});
```
This code mainly uses wx.cloud.uploadFile to upload a local resource to **cloud storage** space. You can study it alongside the technical documentation of this function to understand it in depth.

**Technical documentation:** [wx.cloud.uploadFile function](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/storage/uploadFile/client.uploadFile.html)

## Call the AI Analysis and Face Detection Cloud Function ##
Open **pages/detect/index.js** in WeChat DevTools and copy and paste the code below at line 100, that is, inside the try{} of the callFunction() function:
```javascript
let { result } = await wx.cloud.callFunction({
    name: "tcbService-ai-detectFace",
    data: {
      FileID: this.data.fileID
    }
});
wx.hideLoading();

if (!result.code && result.data) {
this.setData(
    {
    faceRects: this.getFaceRects(result.data)
    },
    () => {
    this.triggerEvent("finish", result.data);
    }
);
} else {
throw result;
}
```
This function mainly calls the tcbService-ai-detectFace cloud function. You can also study it alongside the technical documentation on calling cloud functions from a mini program.

**Technical documentation:** [Calling a cloud function with wx.cloud.callFunction](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/functions/Cloud.callFunction.html)

## Filter Processing ##
### Vintage-Style Filter ###

Open **pages/filter/index.js** in WeChat DevTools and paste the code below at line 111, that is, inside the handleOldTap function:
```javascript
for (let i = 0; i < data.length; i += 4) {
    let r = originImageData.data[i];
    let g = originImageData.data[i + 1];
    let b = originImageData.data[i + 2];
    data[i] = 0.393 * r + 0.769 * g + 0.189 * b;
    data[i + 1] = 0.349 * r + 0.686 * g + 0.168 * b;
    data[i + 2] = 0.272 * r + 0.534 * g + 0.131 * b;
    data[i + 3] = originImageData.data[i + 3];
}
```
The overall logic of the vintage-style code is as follows: first, the wx.canvasGetImageData function gets the image's pixel data, which is a one-dimensional array in which every four items represent the rgba of one pixel; then the RGB values of each pixel are separated out, new RGB values are calculated with the formulas below, and these become the RGB values of the current pixel (these formulas are a fairly standard vintage-style algorithm)
```javascript
R = 0.393 * r + 0.769 * g + 0.189 * b;
G = 0.349 * r + 0.686 * g + 0.168 * b;
B = 0.272 * r + 0.534 * g + 0.131 * b;
```
### Frosted Glass Filter for Images ###

On line 3 of **pages/filter/index.js**, we can see this line of code:
```javascript
import { smoothX, smoothY, kernel } from "./util";
```
As with the earlier import, this imports functions such as smoothX, smoothY, kernel from **pages/filter/util.js**. Open **pages/filter/util.js** with DevTools and paste the code below at line 52, that is, inside the SmoothY function:
```javascript
let totalLength = data.length;
let radius = kernel.length >> 1;
let channels = [0, 0, 0, 0];
let weight = 0;
for (let index = 0; index < kernel.length; index++) {
  let cur = pointIndex - (radius - index) * width * channels.length;
  if (cur < 0) {
    continue;
  } else if (cur > totalLength) {
    break;
  } else {
    channels.forEach((channel, channelIndex) => {
      channels[channelIndex] += data[cur + channelIndex] * kernel[index];
    });
    weight += kernel[index];
  }
}
return channels.map(channel => {
  return channel / weight;
});
```
This code applies a vertical Gaussian blur to the image. For the Gaussian blur algorithm, see [this Zhihu answer about the Gaussian blur algorithm](https://www.zhihu.com/question/54918332/answer/141738672).

Then paste the code below into the handleSmoothTap function of **pages/filter/index.js** (that is, at the corresponding comment, which is marked do something):
```javascript
// 通过 smoothX 函数对原有像素进行横向扫描，存储处理后像素于 smoothData
for (let x = 0; x < width; x++) {
    for (let y = 0; y < height; y++) {
      let pointIndex = (x + y * width) * 4;
      let chanels = smoothX(
        pointIndex,
        gKernel,
        y * width * 4,
        ((1 + y) * width - 1) * 4,
        originImageData.data
      );
      chanels.forEach((chanel, index) => {
        smoothData[pointIndex + index] = chanel;
      });
    }
}

// 对纵向像素进行处理，并实现 smoothY 函数
for (let x = 0; x < width; x++) {
    for (let y = 0; y < height; y++) {
      let pointIndex = (x + y * width) * 4;
      let chanels = smoothY(pointIndex, gKernel, width, smoothData);
      chanels.forEach((chanel, index) => {
        smoothData[pointIndex + index] = chanel;
      });
    }
}

// 将平滑后的人脸像素输出到画布
wx.canvasPutImageData({
    canvasId: "canvas",
    x: 0,
    y: 0,
    width: width,
    height: height,
    data: smoothData,
    success: data => {
      resultImageData = { width, height, data: smoothData };
    },
    fail: e => {
      console.log(e);
    },
    complete: () => {
      // 绘制完成
      this.pending(false);
    }
});
```
Besides processing the image's pixels horizontally and vertically with the Gaussian blur algorithm, the code uses the wx.canvasPutImageData function to output the smoothed face pixels to the canvas. We can check the technical documentation for more details and the detailed usage of this function.

**Technical documentation:** [wx.canvasPutImageData function](https://developers.weixin.qq.com/miniprogram/dev/api/canvas/wx.canvasPutImageData.html)

## Save the Image ##
Open **pages/clip/index.js** in WeChat DevTools and paste the code below at line 155:
```javascript
let { fileID } = await uploadImage(tempFilePath);
let db = wx.cloud.database();
let collection = db.collection("pictures");
if (!collection) {
  throw {
    message: "需创建集合 pictures"
  };
}
await collection.add({
  data: {
    origin: this.data.fileID,
    output: fileID,
    createdTime: new Date().getTime()
  }
});
```
This code saves the photo's fileID and creation time to the pictures collection. It mainly uses what we learned about adding records to a specified combination in the cloud database.

**Technical documentation:** [Collection.add](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.add.html)

## Get the Image List ##
Open **pages/history/index.js** in WeChat DevTools and paste the code below at line 19.
```javascript
let { data } = await collection
    .orderBy("createdTime", "desc")
    .limit(20)
    .get();
    this.setData({
    list: data.reduce((list, { origin, output }) => {
        list.push(origin);
        list.push(output);
        return list;
    }, [])
});
```
This code sorts the photos by creation time in descending order and takes the first 20. It uses what we learned about sorting and filtering in the cloud database.

**Sorting in the cloud database:** [Collection.orderBy / Query.orderBy](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.orderBy.html)

**Filtering in the cloud database:** [Collection.get / Query.get](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/database/collection/Collection.get.html)
