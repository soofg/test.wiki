# Minify Our CSS

> In the first week of our teamproject, I chose a topic to investigate and get to know so I can reduce the file size of our css files and javascript files.  
> The main reason for this topic is that the computer can still understand the code even if we remove whitespaces and little notes explaining and deviding our code in sections so the developer can understand the code but also so when other developers wanna read your code (readability) it is still clear and easy to understand. If you wanna read about minifying you can read this wiki page I wote (link)

So first I ran this code in my terminal:
```
npm install cssnano --save-dev
```
By running this we are installing cssnano and saving it as one a `devDependencies` in our `package.json`

Than I ran this code in my terminal:
```
npm install postcss-cli --global
```