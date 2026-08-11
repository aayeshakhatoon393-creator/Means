# Means
📘 AdaptML — अध्याय 2
Tags और Attributes
पिछले अध्याय में हमने जाना कि AdaptML (Adaptive Markup Language) एक custom markup language project हो सकता है। अब हम इसका Tag और Attribute System बनाएँगे।
2.1 Tag क्या होता है?
Tag किसी element को बताता है कि उसमें क्या मौजूद है।
उदाहरण:
<text>Hello World</text>
यहाँ:
<text> → opening tag
Hello World → content
</text> → closing tag
2.2 AdaptML के Basic Tags
हम शुरुआत में ये tags define कर सकते हैं:
<page>
  <text>Hello</text>
  <button>Start</button>
  <image src="logo.png"></image>
</page>
Tag
काम
<page>
Page/container
<text>
Text दिखाना
<button>
Button बनाना
<image>
Image दिखाना
<input>
Input field
<container>
दूसरे elements को रखना
2.3 Nested Tags
एक tag के अंदर दूसरा tag रखा जा सकता है।
<page>
  <text>Welcome</text>

  <container>
    <text>My App</text>
    <button>Start</button>
  </container>
</page>
इस structure को nesting कहते हैं।
इससे AdaptML document एक tree जैसा बनता है:
page
├── text
└── container
    ├── text
    └── button
2.4 Attribute क्या है?
Attribute किसी tag को अतिरिक्त information देता है।
उदाहरण:
<button id="startButton" type="primary">
  Start
</button>
यहाँ:
type="primary"
attributes हैं।
2.5 AdaptML में Common Attributes
हम कुछ standard attributes define कर सकते हैं:
<text
  id="title"
  class="heading"
  color="blue">
  Welcome
</text>
id
Element की unique पहचान:
<text id="title">Welcome</text>
class
Styling या grouping के लिए:
<text class="heading">Welcome</text>
color
Text का color:
<text color="blue">Hello</text>
2.6 Button Example
<button
  id="start"
  type="primary"
  action="startApp">
  Start
</button>
इसमें:
id → button की पहचान
type → button का प्रकार
action → button दबाने पर होने वाला action
2.7 AdaptML का पहला छोटा App
<adaptml>

  <page title="My First App">

    <text class="title">
      Welcome to AdaptML
    </text>

    <text>
      This is my first AdaptML application.
    </text>

    <button
      id="start"
      action="start">
      Start
    </button>

  </page>

</adaptml>
यह एक basic AdaptML document है।
2.8 HTML में इसका संभावित Conversion
Compiler इसे लगभग इस तरह HTML में बदल सकता है:
HTML
<div class="page">
  <h1 class="title">Welcome to AdaptML</h1>

  <p>This is my first AdaptML application.</p>

  <button id="start">Start</button>
</div>
इसका मतलब है कि AdaptML compiler AdaptML → HTML conversion कर सकता है।
2.9 Chapter 2 Summary
आज हमने सीखा:
Tag क्या है
Opening और closing tags
Nested tags
Attributes
id
class
color
action
Basic AdaptML application structure
AdaptML को HTML में compile करने का विचार
📗 अगला: अध्याय 3
AdaptML Document Structure और .adaptml File Format
इसमें हम बनाएँगे:
.adaptml
   ↓
Lexer
   ↓
Parser
   ↓
AST
   ↓
Compiler
   ↓
HTML
