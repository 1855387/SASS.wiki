# Features / Functionality
* As you all know, the great thing about scss is that it writes the css for you, making it much less tedious. However, there are many aspects as to why it actually simplifies the process.

## Important Disclaimer
* When making SCSS files other than your main styles.scss file (I'll refer to the other files as "sub files"), make sure you begin the file name with an underscore so that the file watcher doesn't compile it. You will usually only want file watcher to be compiling your main styles.scss file where you would've imported your other "sub files".
![image](https://user-images.githubusercontent.com/72889453/149645411-25d66017-4dd9-4fa5-8728-2f92cc38eac9.png)

## Aspect 1: Defining Colors
* Rather than retyping the hexadecimal values of each color every single time, you can define all of the ones you want to use in a scss file and then just reference them with $[color] when you want to use it. However, make sure you import the scss color file into the scss file where you are going to use it in.
![image](https://user-images.githubusercontent.com/72889453/149645107-b026f93e-aedd-4e8d-bcf2-0e79e7b117df.png)
* Example shown here:
```
.navbar {
  background: $light; // see how instead of having to retype the hexadecimal, I can just reference it like this WOWOW so COOL
  height: 80px;
  display: flex;
  justify-content: space-between;
  padding: 0.5rem calc((100vw - 1200px) / 2);
  z-index: 10;
  position: relative;
```
## Aspect 2: Nested Styling
* Another unique aspect about scss is that you can actually nest styles, so if you want 