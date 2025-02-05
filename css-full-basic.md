# CSS -  stand for cascading style sheet.
CSS described how HTML element are to be displayed on screen ,paper or in other media.  
it saves a lot of work. it can control the layout of multiple web pages all at once.  
external style-sheet are stored in CSS file.  
`h1 /* selector  */{
/* property:value; */ color:red  /*declaration*/;`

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


Css background - 
its properties are used to add background effect for element.

* background-color : red;
* background-image : url("img_tree");
* background-repeat : repeat-x (set horizontally)  or  repeat-y (set vertically)  or no-repeat ;
* background-attachment : fixed or scroll
* background-position : right-top(your choice)
* background : #ffffff url("img_tree") no_repeat right_top;
* background-size : the size of background image
* background-clip : the painting area of the background
* background-origin : where the BG image is positioned..

CSS border- 
the css border properties allow you to specicify the style,width and color of an element border.
border style - 
dotted,dashed,solid ,double,none,hidden,
 define a 3d border,the effect depend on the border color-value . === groove,inset, outset,ridge  .

CSS border width -- property specifies the width of the four border... 
the width can be set as a specific size(in px,pt,cm,em etc.) or by using one of the three pre-defined values thin , medium or thick .
specific side width -- border - width property can have from one to four values ( for the top border , right border , bottom border , and left border . 

border-color  --
* name - specify a color name like "red" .
* HEX - specify a HEX value like "#ffffff"
* rgb - like "rgb(255,6,7)"
* hsl  - like 'hsl(0,11%,100%)
* transparent

 border indivividual sides -- 
border-top-style : dotted;
border-right-style : dashed;
border-bottom-style : solid;
border-left-style : double;

css rounded border (border- radius).  -
border:width style color;
border-radius: 5px;

margin - it are used to create space around element outside of any defined border.
  you have full control over the margin.properties for setting the margin for each side of an element (top ,right ,bottom,left)