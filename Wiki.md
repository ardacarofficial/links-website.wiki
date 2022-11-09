On this page you will be able to learn from scratch how to customize the entire design of the project.

## Change profile photo

We have 2 ways to change profile photo. 

* Upload logo.png to img folder
* Changing the src path of the image from HTML tags

### Upload logo.png to img folder

First, name your profile photo logo.png. Then open the files of the project and enter the img folder. Finally, drag your profile photo into the img folder. Press yes when it asks if you want to replace this existing file.

### Changing the src path of the image from HTML tags

First, upload your profile photo to any image upload site, if you have any image link you don't need it. Then open the project files and click edit index.html. The code in the 27th line of the codes you come across is as follows. If this code is not found on line 27, search for this code in index.html.

```html
<img src="img/logo.png" alt="Title Logo">
```

Then delete the img/logo.png text in the src section and paste the image link.

## Change the title and description

First open the project files and click edit index.html. Then, if the codes on line 30 and line 33 are as follows, delete the sample texts and write your own. If these codes are not in those lines, you can search for these codes.

```html
<h1>Your Name</h1>
<h2>Your Description</h2>
```

## Editing social media icons

First open the project files and click edit index.html. Then make sure the code on line 38 is the same as below. If it's not the same code, you can search the code in index.html.

```html
<section class="main_icon">
```

The code on line 80 is where the code mentioned above ends. The code is as follows.

```html
</section>
```

We will add social media icons between these codes. As an example, I have added the Facebook social media icon code below. You can also make the #link text in the href="#link" text to the link address.

```html
<div class="main_icon_container">
    <a href="#link" target="_blank" rel="nofollow">
        <svg enable-background="new 0 0 24 24" viewBox="0 0 24 24">
            <path d="M23,12A11,11,0,1,0,10.279,22.865h0a11.08,11.08,0,0,0,3.436,0h0A10.952,10.952,0,0,0,23,12ZM10.859,21.935v-6.9a.5.5,0,0,0-.5-.5H8.193V12.5h2.166a.5.5,0,0,0,.5-.5V9.686c0-2.278,1.264-3.585,3.459-3.585a15.392,15.392,0,0,1,1.858.137V7.89h-.824l-.019,0a2,2,0,0,0-2.181,1.735,1.8,1.8,0,0,0-.011.4V12a.5.5,0,0,0,.5.5H15.97l-.312,2.035H13.641a.5.5,0,0,0-.5.5v6.9A10.124,10.124,0,0,1,10.859,21.935Zm3.282-.166V15.535h1.946a.5.5,0,0,0,.5-.425l.465-3.035a.5.5,0,0,0-.494-.575H14.141V10.016a1.267,1.267,0,0,1,.308-.821,1.218,1.218,0,0,1,.9-.3h1.324a.5.5,0,0,0,.5-.5V5.806a.5.5,0,0,0-.42-.494A16.661,16.661,0,0,0,14.325,5.1c-2.754,0-4.466,1.757-4.466,4.585V11.5H7.693a.5.5,0,0,0-.5.5v3.035a.5.5,0,0,0,.5.5H9.859v6.234a10,10,0,1,1,4.282,0Z"></path>
</svg>
    </a>
</div>
```

That's it. If you want to add more icons, you can find them below.



