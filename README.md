# Ex09 Event Registration Web Application
## Date: 11-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
login page html:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-page" ><img class="image" src="img/image-1.png" />
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper" >cancel</div>
<div class="text-wrapper-2" >LOGIN</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >Username:</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >Password:</div>
<div class="rectangle-5" ></div></div>
</body>
</html>
```
LOGIN PAGE CSS:
```
.login-page {
  overflow: hidden;
  background-image: url(./img/login-page.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.login-page .image {
  position: absolute;
  top: 86px;
  left: 0;
  width: 402px;
  height: 87px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login-page .rectangle {
  position: absolute;
  top: 263px;
  left: 480px;
  width: 355px;
  height: 60px;
}

.login-page .div {
  position: absolute;
  top: 629px;
  left: 231px;
  width: 143px;
  height: 78px;
  background-color: #faff00;
}

.login-page .rectangle-2 {
  position: absolute;
  top: 663px;
  left: 48px;
  width: 144px;
  height: 35px;
  background-color: #fa0000;
}

.login-page .text-wrapper {
  position: absolute;
  top: 659px;
  left: 64px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .text-wrapper-2 {
  position: absolute;
  top: 646px;
  left: 247px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #f02000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .rectangle-3 {
  position: absolute;
  top: 221px;
  left: 23px;
  width: 351px;
  height: 377px;
  background-color: #ffffff;
}

.login-page .text-wrapper-3 {
  position: absolute;
  top: 228px;
  left: 28px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1e1e1e;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .rectangle-4 {
  position: absolute;
  top: 286px;
  left: 38px;
  width: 320px;
  height: 55px;
  background-color: #57bfc9;
}

.login-page .text-wrapper-4 {
  position: absolute;
  top: 366px;
  left: 28px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1e1e1e;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .rectangle-5 {
  position: absolute;
  top: 463px;
  left: 40px;
  width: 317px;
  height: 61px;
  background-color: #00e7fcd1;
}

```
EVENTS PAGE HTML:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="EVENTS-PAGE" ><div class="text-wrapper" >AURORA NIGHT EVENTS:</div>
<p class="music-performance" >Music Performance<br/><br/>Classical Dance<br/><br/>Singing performance<br/><br/>Boys &amp; Girls Group Dance<br/><br/>DJ Night</p></div>
</body>
</html>
```
EVENTS PAGE CSS:
```
.EVENTS-PAGE {
  background-image: url(./img/EVENTS-PAGE.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
  gap: 23px;
}

.EVENTS-PAGE .text-wrapper {
  margin-left: 19px;
  width: 333px;
  height: 29px;
  margin-top: 21px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #1e1e1e;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.EVENTS-PAGE .music-performance {
  margin-left: 22px;
  width: 330px;
  height: 475px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

```
REGISTER PAGE HTML:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="REGISTER-PAGE" ><div class="text-wrapper" >Event Reg Form:</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >AGE</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >REGISTER NUMBER</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >DEPARTMENT</div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-5" >REGISTER</div>
<div class="text-wrapper-6" >FULL NAME</div>
<div class="text-wrapper-7" >GENDER</div>
<div class="text-wrapper-8" >MOBILE NUMBER</div>
<div class="text-wrapper-9" >EMAIL ID</div></div>
</body>
</html>
```
REGISTER PAGE CSS:
```
.REGISTER-PAGE {
  background-image: url(./img/REGISTER-PAGE.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.REGISTER-PAGE .text-wrapper {
  position: absolute;
  top: 63px;
  left: 49px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .rectangle {
  position: absolute;
  top: 167px;
  left: 39px;
  width: 311px;
  height: 43px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .div {
  position: absolute;
  top: 249px;
  left: 39px;
  width: 311px;
  height: 46px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .rectangle-2 {
  position: absolute;
  top: 334px;
  left: 39px;
  width: 311px;
  height: 48px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .text-wrapper-2 {
  position: absolute;
  top: 339px;
  left: 49px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .rectangle-3 {
  position: absolute;
  top: 414px;
  left: 39px;
  width: 311px;
  height: 46px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .text-wrapper-3 {
  position: absolute;
  top: 424px;
  left: 39px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .rectangle-4 {
  position: absolute;
  top: 492px;
  left: 39px;
  width: 311px;
  height: 46px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .text-wrapper-4 {
  position: absolute;
  top: 499px;
  left: 45px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .rectangle-5 {
  position: absolute;
  top: 570px;
  left: 39px;
  width: 311px;
  height: 49px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .rectangle-6 {
  position: absolute;
  top: 658px;
  left: 39px;
  width: 311px;
  height: 48px;
  background-color: #d9d9d9;
}

.REGISTER-PAGE .rectangle-7 {
  position: absolute;
  top: 775px;
  left: 111px;
  width: 177px;
  height: 67px;
  background-color: #fa0000;
}

.REGISTER-PAGE .text-wrapper-5 {
  position: absolute;
  top: 794px;
  left: 137px;
  width: 125px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .text-wrapper-6 {
  position: absolute;
  top: 174px;
  left: 49px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .text-wrapper-7 {
  position: absolute;
  top: 254px;
  left: 45px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .text-wrapper-8 {
  position: absolute;
  top: 580px;
  left: 39px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.REGISTER-PAGE .text-wrapper-9 {
  position: absolute;
  top: 670px;
  left: 45px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}


```
CONTACT PAGE HTML:
```


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="CONTACT-PAGE" ><img class="image" src="img/image-2.png" />
<div class="text-wrapper" >THANK YOU</div>
<p class="WE-ARE-EAGERLY" >WE ARE EAGERLY<br/>WAITING FOR YOUR<br/>PARTICIPATION IN <br/>EVENTS.</p>
<div class="rectangle" ></div>
<p class="FOR-ANY-DETAILS" >FOR ANY DETAILS:<br/><br/>CONTACT US: 9595959850<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 9696969696</p></div>
</body>
</html>


```
CONTACT PAGE CSS:
```
.CONTACT-PAGE {
  background-image: url(./img/CONTACT-PAGE.png);
  background-size: cover;
  background-position: 50% 50%;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.CONTACT-PAGE .image {
  position: absolute;
  top: 22px;
  left: 0;
  width: 402px;
  height: 83px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.CONTACT-PAGE .text-wrapper {
  position: absolute;
  top: 167px;
  left: 13px;
  width: 189px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.CONTACT-PAGE .WE-ARE-EAGERLY {
  position: absolute;
  top: 267px;
  left: 62px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.CONTACT-PAGE .rectangle {
  position: absolute;
  top: 612px;
  left: 36px;
  width: 332px;
  height: 177px;
  background-color: #d9d9d9;
}

.CONTACT-PAGE .FOR-ANY-DETAILS {
  position: absolute;
  top: 641px;
  left: 62px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}


```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/04439138-9731-495d-be75-59afc5073ed2" />
<br><br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6c147516-cccf-4a1e-aac4-6268f1295973" />
<br><br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d07fec20-fd01-4d37-ae22-0320e4a191fa" />
<br><br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a28f5f3a-ee01-4c92-b5b4-b3221c0c9e68" />
<br><br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d228363c-3e0c-49d8-9a9b-63e481ea6cda" />
<br><br>





## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
