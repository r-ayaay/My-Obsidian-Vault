#XML #javascript #jquery #ajax #HTMLDom

XML stands for Extensible Markup Language. It is a markup language designed to store and transport data, making it a flexible and standardized way to organize and share structured information.

## XML Documents Must Have a Root Element
---

XML documents must contain one **root** element that is the **parent** of all other elements:
```XML
<root>  
  <child>  
    <subchild>.....</subchild>  
  </child>  
</root>
```

In this example `<note>`  is the root element:

```XML
<?xml version="1.0" encoding="UTF-8**"**?>  
<note>  
  <to>Tove</to>  
  <from>Jani</from>  
  <heading>Reminder</heading>  
  <body>Don't forget me this weekend!</body>  
</note>
```



## The XML Prolog
---

This line is called the XML **prolog**:
`<?xml version="1.0" encoding="UTF-8**"**?>`

The XML prolog is optional. If it exists, it must come first in the document.
XML documents can contain international characters, like Norwegian øæå or French êèé.
To avoid errors, you should specify the encoding used, or save your XML files as UTF-8.
UTF-8 is the default character encoding for XML documents.



## XML Naming Rules:
---

XML elements must follow these naming rules:
- Element names are case-sensitive
- Element names must start with a letter or underscore
- Element names cannot start with the letters xml (or XML, or Xml, etc)
- Element names can contain letters, digits, hyphens, underscores, and periods
- Element names cannot contain spaces

Any name can be used, no words are reserved (except xml).



## Common Naming Conventions:
---

|Style|Example|Description|
|---|---|---|
|Lower case|&ltfirstname&gt|All letters lower case|
|Upper case|&ltFIRSTNAME&gt|All letters upper case|
|Snake case|&ltfirst_name&gt|Underscore separates words (commonly used in SQL databases)|
|Pascal case|&ltFirstName&gt|Uppercase first letter in each word (commonly used by C programmers)|
|Camel case|&ltfirstName&gt|Uppercase first letter in each word except the first (commonly used in JavaScript)|



## XML Attributes
---

Just likeHTML, XML elements can have attributes. 

Attributes are designed to contain data related to the specific element.

**XML Attributes Must Be Quoted**
- Attribute values must always be quoted. Either single or double quotes can be used.

I aint giving examples bc I should know what an attribute is, if you're looking for one, you're a failure as a developer lmao.


## The XMLHttpRequest Object
---

All modern browsers have a built-in XMLHttpRequest object to request data from a server.

The XMLHttpRequest object can be used to request data from a web server.

The XMLHttpRequest object is a developers dream, because you can:
- Update a web page without reloading the page
- Request data from a server - after the page has loaded
- Receive data from a server  - after the page has loaded
- Send data to a server - in the background

## Sending an XMLHttpRequest

A common JavaScript syntax for using the XMLHttpRequest object looks much like this:
### Example
```javascript
var xhttp = new XMLHttpRequest();  
xhttp.onreadystatechange = function() {  
    if (this.readyState == 4 && this.status == 200) {  
       // Typical action to be performed when the document is ready:  
       document.getElementById("demo").innerHTML = xhttp.responseText;  
    }  
};  
xhttp.open("GET", "_filename_", true);  
xhttp.send();
```


## XML Parser
---
The **XML DOM (Document Object Model)** defines the properties and methods for accessing and editing XML.

However, before an XML document can be accessed, it must be loaded into an XML DOM object.

**All modern browsers have a built-in XML parser that can convert text into an XML DOM object.**



## Parsing a Text String
---
This example parses a text string into an XML DOM object, and extracts the info from it with JavaScript:

```javascript
<html>  
<body>  
  
<p id="demo"></p>  
  
<script>  
var text, parser, xmlDoc;  
  
text = "<bookstore><book>" +  
"<title>Everyday Italian</title>" +  
"<author>Giada De Laurentiis</author>" +  
"<year>2005</year>" +  
"</book></bookstore>";  
  
parser = new DOMParser();  
xmlDoc = parser.parseFromString(text,"text/xml");  
  
document.getElementById("demo").innerHTML =  
xmlDoc.getElementsByTagName("title")[0].childNodes[0].nodeValue;  
</script>  
  
</body>  
</html>
```



## The XMLHttpRequest Object
---

The XMLHttpRequest Object has a built in XML Parser.

The **responseText** property returns the response as a string.

The **responseXML** property returns the response as an XML DOM object.

If you want to use the response as an XML DOM object, you can use the responseXML property.

### Example
Request the file cd_catalog.xml and use the response as an XML DOM object:
```javascript
xmlDoc = xmlhttp.responseXML;  
txt = "";  
x = xmlDoc.getElementsByTagName("ARTIST");  
for (i = 0; i < x.length; i++) {  
    txt += x[i].childNodes[0].nodeValue + "<br>";  
}  
document.getElementById("demo").innerHTML = txt;
```