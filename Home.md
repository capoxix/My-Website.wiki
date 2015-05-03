Using Google Translate to Translate your Website
=======================
by Garbo Cheng

##Adding Website for Translation

First visit this page https://translate.google.com/, the following should appear:

![google translate page](https://github.com/capoxix/My-Website/blob/master/images/Google-Translate.png "Google Translate Page")

On the page shown above, Click on "Website Translator".

If you have never added a website to be translated then the link sends you to a page that looks like the one below.

![fist time adding website for google translation](https://github.com/capoxix/My-Website/blob/master/images/First-Time-Add-Website.png "First Time Adding Website for Google Translation")

###Steps to Add Website for Translation
-----
####Step 1 - Inserting URL of Website to Translate
Click on "Add to your website now", to add website to be translated.

This sends you to the following link http://translate.google.com/manager/website/add?hl=en which should look like the page below:

![add website for google translation](https://github.com/capoxix/My-Website/blob/master/images/Add-Website.png "Add Website for Google Translation")

Enter your page URL and the original language of your website and click next.

####Step 2 - Settings for Google Translation on Website

Then on the following page, which looks like the page below simply choose the settings you want and click on "Get Code".

![add website's settings for google translation](https://github.com/capoxix/My-Website/blob/master/images/Add-Website-Settings.png "Add Website Settings for Google Translation")

The settings can be changed at a later time if necessary. Simply go to http://translate.google.com/manager/website/settings to modify the settings. If you change the settings, remember to replace the old code with the new code given in the head and where you placed your google translate plugin.

###Step 3 - Getting Code Snippets
After you click "Get Code", you should be sent to a page that looks like the one below.

![code snippets to add to your website](https://github.com/capoxix/My-Website/blob/master/images/Add-Website-Code.png "Code Snippets to Add to your Website")

####Step 4 - Inserting Code Snippets into your Website
Simply put the code snippets in your html code. The meta should be placed in the head section before the closing of the head section. The snippet to display the Website Translator plugin on your page can go anywhere you'd like it to.

A sample code is shown below.

```html
<!DOCTYPE html>
<html>
<head>
	<meta name="google-translate-customization" content="6d6d6b527e5d42f4-4557ffbada888412-g9d83c0ffc6d7f6f6-2d"></meta>

<title>Page Title</title>
</head>
<body>
<div id="google_translate_element"></div><script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({pageLanguage: 'en', layout: google.translate.TranslateElement.InlineLayout.SIMPLE}, 'google_translate_element');
}
</script><script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

<h1>Google Translator Demo</h1>
<p>This a page used to demo the google translator plugin!</p>
</body>
</html>
```
The code above would look like the following:

![simple demo](https://github.com/capoxix/My-Website/blob/master/images/Simple-Demo.png "Simple Demo")

##Adding More Websites for Translations
-----
If this is not your first time adding a website, then if you click on "Website Translator", it should send you to a page that looks like the following

![adding more websites](https://github.com/capoxix/My-Website/blob/master/images/After-First-Time.png "Adding More Websites")

To add your new website for google translation simply click on the "Add new website" and repeat Step 1-4.

###Website Sections to not Translate
-----
It is possible that you do not want your entire website to be translated. For the particular section you don't want Google Translate to translate, just add class=notranslate to the HTML element. To demonstrate this, I have added the code below to the code show in step 4.

```html
<div class="notranslate" style="background-color: yellow; color: blue; width: 350px";>
<p> Section that I don't want google to translate </p>
<p> Esta es la parte que no quiero que google traduzca </p>
 </div>
```
After adding the code shown above, we translate the page to Chinese[traditional]. The picture below shows you the section that we do not want Google Translate to translate.

![simple no translate demo](https://github.com/capoxix/My-Website/blob/master/images/Simple-Notranslate-Demo.png "Simple No Translate Demo")


###Easy Quick Changes to Modify the Style of the Google Translator Plugin 
-----
If you chose the inline style for the Google Translator Plugin, you would receive the code below.
```html
<div id="google_translate_element"></div><script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({pageLanguage: 'en', layout: google.translate.TranslateElement.InlineLayout.HORIZONTAL}, 'google_translate_element');
}
</script><script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```
Usually, to change the looks of this you might have to go to settings to get new code. However, there is a quicker way to do this. You can simply modify the section inside the googleTranslateElementInit() function that says  "InlineLayout.____" to the inline style you want.

The following table shows the inline styles:

| Horizontal      | Vertical           | Dropdown  |
| ------------- |:-------------:| -----:|
| ![Inline Horizontal](https://github.com/capoxix/My-Website/blob/master/images/Inline-Horizontal.png "Inline Horizontal")     |  ![Inline Vertical](https://github.com/capoxix/My-Website/blob/master/images/Inline-Vertical.png "Inline Vertical")   |  ![Inline Dropdown](https://github.com/capoxix/My-Website/blob/master/images/Inline-Dropdown.png "Inline Dropdown") |


To get the horizontal style simply change that statement to be "InlineLayout.HORIZONTAL", the code would look like the one below.
```html
<div id="google_translate_element"></div><script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({pageLanguage: 'en', layout: google.translate.TranslateElement.InlineLayout.HORIZONTAL}, 'google_translate_element');
}
</script><script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```
To get the vertical style simply change that statement to be "InlineLayout.VERTICAL", the code would look like the one below.
```html
<div id="google_translate_element"></div><script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({pageLanguage: 'en', layout: google.translate.TranslateElement.InlineLayout.VERTICAL}, 'google_translate_element');
}
</script><script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```
To get the dropbox style simply change that statement to be "InlineLayout.SIMPLE", the code would look like the one below.
```html
<div id="google_translate_element"></div><script type="text/javascript">
function googleTranslateElementInit() {
  new google.translate.TranslateElement({pageLanguage: 'en', layout: google.translate.TranslateElement.InlineLayout.SIMPLE}, 'google_translate_element');
}
</script><script type="text/javascript" src="//translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>
```
##References
https://translate.google.com/manager/website/
https://support.google.com/translate/answer/2641276?hl=en
https://support.google.com/translate/answer/2534601?hl=en&ref_topic=2534534





