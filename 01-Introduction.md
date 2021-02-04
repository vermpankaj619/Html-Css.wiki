01 Introduction
Introduction to CSS
CSS stands for Cascading Style Sheets

CSS describes how HTML elements are to be displayed on screen.

CSS is used to define styles for web pages, including the design, layout and changes in display for different devices and screen sizes.

CSS saves a lot of work. It can control the layout of multiple web pages all at once i.e. same CSS can be applied to multiple HTML pages simultaneously.

Note that CSS is case-sensitive so be careful with your capitalization. CSS has been adopted by all major browsers and allows you to control:

color
fonts
positioning
spacing
sizing
decorations
transitions
CSS Syntax:
A CSS rule-set consists of a selector and a declaration block. The selector is the selected block for which the CSS must be applied and the declaration block declares various attributes in key value pairs. The keys are attributes like font-size, color, background etc.

The syntax looks like follows:

p {
  color: red;
  text-align: center;
}
The above code block denotes that the all <p> elements will be center-aligned, with a red text color. The type of selector used in the above code is known as Element Selector. The element includes all the tags we use, for eg, <p>, <li>, <h1>, <body>, etc.

Look at the complete code and see what effect is there on the actual HTML after CSS is applied. Consider that the element selector is defined by simply writing the tag-name as follows:

<html>
    <head>
        <style>
            p {
                text-align: center;
                color: red;
            } 
        </style>
    </head>
<body>

<p>The whole content within "<p>" tags will be affected.</p>
<p id="para1">Me too!</p>
<p>And me!</p>

</body>
</html>
To see how it looks, save the above file as index.html and open it in your browser. Once you opened it, you will be able to see your output in the article section.

In the above example, we used a <p> tag, which will be applied to all the <p> tags, but if we want to apply CSS only to a specific <p> tag, we can use id selector by using the following syntax:

#para1 {
  text-align: center;
  color: red;
}
The above CSS will only be applied to those blocks whose id is para1. id is given externally for all the elements within the HTML file. The id is selected by writing a # before id_value as defined externally in the HTML file.

To understand it more clearly, look at the following code:

<!DOCTYPE html>
<html>
    <head>
        <style>
            #para1 {
                text-align: center;
                color: red;
            }
        </style>
    </head>
    <body>

        <p id="para1">Happy coding!</p>
        <p>This paragraph is not affected by the style.</p>
    </body>
</html>
Consider that we have defined the id_value to be para1 and to denote it in CSS, we write a # before the id_value.

To see its output, modify your index.html file and copy the above code into it. and open it in your browser.

There is another way to chose a selector block. This is known as Class Selector. class is the property for each element which we need to define externally. The class-selector is denoted by a . before the class-name.

To define a class, the syntax is as follows:

<p class="myPara">paragraph</p>
To understand, look at the following code:

<!DOCTYPE html>
<html>
    <head>
        <style>
            .change {
                text-align: center;
                color: red;
            }
        </style>
    </head>
    <body>
        <h1 class="change">Css applied to heading</h1>
        <p class="change">Same CSS applied to the paragraph and the heading</p> 
    </body>
</html>
Consider that the class we have defined has the value change and to define CSS we write a . before the class_value which is change in this case.