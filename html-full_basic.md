HTML_BASIC   
(html stand for hyper text markup language,,  and it is the most widely used language to write web pages)
* HYPERTEXT MEANS  =  the way in which web pages (html document) are linked together ,thus  the link available on a webpage is called HYPERTEXT.
MARKUP LANGUAGE MEANS = you use html to simply "markup" a text document with tags that tell  a web browser how to structure it to display..
now html is being widely used to format web pages with the help of different tags available in html language. 
HTML TAG  =  html is a markup language and makes use of various tags to format the contebt . these tags are enclosed within angle braces <tag name> .except few tags,most of the have their corresponding closing tags.

TAG            DESCRIPTION
<!-- ... -->   specifies comment
<!DOCTYPE>     the tag define document type and html version
<html>         the tag enclose the complete html document and mainly comprises of document header which is represented by <head>.....</head> and document body  which is represented by <body>....</body> tags.
<head>         the tag represents the document headerwhich cankeep other html tags like <title > ,<link>etc
<title>        the <title> is used inside the <head> tag to mention the document title 
<,body>        the tag represent  the document's body which keeps other  html tags like <h1>,<p>,<div>,<br> etc
<h>            the tag represent heading
<P>            THE tag represent paragraph
<br>           break the line also called empty element
<center>       moves any content in the center of the page
<hr />         also it is empty elemement,create horizatal kine are used to visually break-up section of a document  (hr tag not valid in xhtml)
<a>  specifies an anchor
<abbr>   specifies abreviation
<acronym>  specifies an acronym
<address>  specifies an addredd element
<applet>  deperecated. specifies an applet
<area>    specifies an area inside an image mao
<article >  specifies article
<b>  bold text
<base>  a base url for alll the link in a page
<audio>  a sound content
<basefont>  depreciated .a base font
<aside>   some content loosely related to the page content. if is removed ,the remaininfg content still makes sence.
<bdo>  the direction of texr display 
<big>   big text
<bgsound>  background music
<blink>  a text which blink 
<blockquote>  a long quotation
<button>  a push button
<canvas >for making graphic with a script
<code >   computer code text
<col >   attribute table coullmn
<caption>   a table caption
<datalist>  a list of option for input value
<comment>   put a comment in a document
<colgroup>  group of table column
<cite>   citation
<center>   depreciated . centered text
<bdi>    represent text that must be isolated from its surrokunding for bidirectionnal text formattion.it allow embedding a span or text with a different or unknown direcionality
<dd>  definition description
<del>  delete text 
<dfn>  definition  term
<dialog>  a dialog box or window
<dir>   depreciated . directory list
<div>  a section in adocument \
<dl>  definition list
<dt>   dfefinition term
<em>   emphasized text
<embed>   a container for an external application
<fieldset>  specifies a fieldset
<figcaption>  a caption for a <figure> element
<figure>  self contained content
<font>  deprevciated .text font ,size ,color
<footer>  a footer for a document or section
<form>

`
*html-element is defined by starting tag .if the element contain other content ,it end with closing tag .
 <p>  ..... </p>  ,<h1></h1>  is an html element
 whiich does need to be closed -- <br />, <img..?>,<hr />  known as void element.

*html-attribute => an attribute is used to define the characteristic of an element and is placed inside the element opening tag all attributes are made up of two pars:
  a name and a value..
*  the name is a property you want to set . for example ,the paragaraph <p> element in the examole carrries whose name is align.
which you can use to indicate the alignment of paragraph on the page .
*  the value is what you want the value of the property to be set and always put within quotations .
the below example shows three possible values of align attribute :left ,center and right.

attribute value and attribute name are case insensitive .however ,the world wide web consortium(w3c) recommend lowercase attribute value in theiwr html 4 recommendation
core attribute the four core attribute that can be used on the majority of html element
1) the ID attribute =>  the id attrinbof an html tag can be used to uniquuely identity any element within an html page ,there are two primary reaason that you might want to use an id attribute on an element
 * if an element carries an id attribute as a unique identifier ,it is possible to identify just that element and its content
 *  if you have two element of the same name within an web page (or style sheet),you can use the id attribute to distinguish between elements that have the same name.
2) the TITLE attribute => the title attribute give a suggested title for the element .they symtax for the title attribute is similar as explained for id attribute
the behavior of this attribute will depend upon the element that carried it although it is often displayed as tooitip when cursor comes over the element or while the element is loading
3)  the CLASS attribute => the class attribute is used to associatedan element awith a  style sheet , and specifies the class of element you will learn ,more cascading style sheet(css) 
4)  the STYLE attribute => the sryle attribute allows you to specify cascading style sheet rule within the element
5)  intermationalization attribute=>  three types -- dir,lang ,xml:lang
  * the dir attribute => it allows you to indicate to the buowser about the direction in which the text should flow the dir attrubute can take one of two values, as you caan ssee in table that follo :
   ltr   left to right ,  rtl    right to left (language arabic are read )
  * the lang attribute =>  the lang attribute allows you to indicate the main language used in a document ,
    but this attribute was kept in html only for backward comatibility with earlier version html..(replaced by xml:lang attribute  in xhtml)
 *  the xml:lang=>it is repacer of lang

html - formatting
 
