## Work modular in Javascript:

* [Webpack](http://webpack.github.io/docs/tutorials/getting-started/) is a great managing tool to implement large scale web applications by using modularization. 

The build script takes care of all resource management that you can use javascript the same way as `NodeJS`.

* __entry.js__ :  `module.exports = "It works from content.js.";`

* __index.html__: 

```
<html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
    </body>
</html>
```

* run in terminal: `$ webpack ./entry.js bundle.js`

![test_webpack](/uploads/f992fcdf69ac57878b19b562228b794c/test_webpack.png)


