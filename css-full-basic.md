# CSS -  stand for cascading style sheet.
three ways to insert CSS -<br>
 1) **external sheet** (in head section)- with an external sheet , you can change the look of entire website by changing just one file. <br>
each HTML page must include a reference to the external style sheet file inside the <link> element. inside the head section. <br>
an external style  sheet can be written in any text editor, and must be saved with .CSS extension <br>
the external .CSS file should not contain any HTML tags <br>
`<link rel ="style_sheet" Href="style.css" >` (in html tag)<br>
(style.css )
` body{ 
    color: red;  
  } `

2)  **internal CSS** (in head section)- an internal style sheet may be used if one single HTML page has a unique style. <br>
    it is defined inside the <style> element, inside the head section. <br>
` <style>
  body{ color: titen; }
 </style> `

3) **inline CSS** (inside an html element) - an inline style may be used to apply a uniqe style for a single element.
     to use inline style, add the style attribute to the relevant element . the style attribute can contain any CSS propety.
   `<p style ="color:red; " > Banty is coding. </p>`

## CSS comment -
comment are used to explain the code and may help when you edit the source code at a later date.  comment are ignored by browser.
CSS comment is placed inside the <style> element and start with /* and end with */  .

## CSS color - 1) background color 2) text color 3) border color